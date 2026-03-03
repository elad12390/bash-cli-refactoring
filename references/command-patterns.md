# Command Patterns for Bash CLIs

Sources: k8s-dev-tool architecture (40+ commands), CLI design best practices

Covers: entry point structure, command function template, two-path flow, argument parsing, aliases, module organization, help system, error handling, debug mode.

## Entry Point Architecture

The main script is a thin router: source library files, define `show_help`, delegate every command to a `cmd_*` function via a `case` statement.

```bash
#!/bin/bash
set -e

SCRIPT_DIR="$( cd "$( dirname "${BASH_SOURCE[0]}" )" && pwd )"

source "$SCRIPT_DIR/lib/core.sh"
source "$SCRIPT_DIR/lib/logs.sh"
source "$SCRIPT_DIR/lib/management.sh"
source "$SCRIPT_DIR/lib/debug.sh"
source "$SCRIPT_DIR/lib/discovery.sh"

main() {
    local command=$1
    shift || true          # shift || true: safe under set -e when no args given

    case "$command" in
        restart)            cmd_restart "$@" ;;
        scale)              cmd_scale "$@" ;;
        status|st)          cmd_status "$@" ;;
        rollback|rb|undo)   cmd_rollback "$@" ;;
        help|--help|-h|"")  show_help ;;
        *)
            print_error "Unknown command: $command"
            show_help; exit 1 ;;
    esac
}

main "$@"
```

**Why `case` over `if-else`:**

| Criterion | `case` | `if-else` |
|-----------|--------|-----------|
| Multiple aliases per command | Native pattern matching | Requires `\|\|` chains |
| Readability at 40+ commands | One line per command | Grows unreadable |
| Wildcard catch-all | `*)` built-in | Requires final `else` |

Source libraries using `$SCRIPT_DIR`, not relative paths. Scripts invoked from any working directory will still find their libraries.

## The Standard Command Function

Every command follows four steps: accept positional args → resolve resources → validate → execute.

```bash
# Command: restart
# Usage: k8s-dev restart [app_name] [namespace]
cmd_restart() {
    local app_name=$1
    local namespace=$2

    if [ -z "$app_name" ]; then
        namespace=$(select_namespace)
        app_name=$(select_resource "$namespace" "deployments" "Select deployment")
    else
        namespace=$(ensure_namespace "$app_name" "$namespace")
    fi

    if [ -z "$app_name" ] || [ -z "$namespace" ]; then
        print_error "Usage: k8s-dev restart <app/deployment> [namespace]"
        exit 1
    fi

    print_warning "Restarting deployment/$app_name in $namespace"
    kubectl rollout restart "deployment/$app_name" -n "$namespace"
    print_success "Restart initiated"
    kubectl rollout status "deployment/$app_name" -n "$namespace"
}
```

**Naming convention:** `cmd_<name>` for all public commands. The prefix makes commands grep-able and distinguishes them from helpers (`_logs_stream_stern`) and utilities (`resolve_namespace`).

Declare all function variables with `local`. Without it, variables leak into the global shell environment and corrupt subsequent commands in the same session.

## Two-Path Command Flow

Commands that operate on a named resource implement two paths: interactive (no args) and direct (args provided). Both paths converge at a guard clause before the kubectl operation.

**Resolution function roles:**

| Function | Behavior | Side effects |
|----------|----------|--------------|
| `resolve_namespace` | Returns namespace or empty string | None — pure lookup |
| `ensure_namespace` | Returns namespace; prompts if not found | May invoke fzf/select |
| `select_namespace` | Always prompts interactively | Requires TTY |
| `select_resource` | Always prompts interactively | Requires TTY |

Validate format constraints (numeric, regex) before resolution. Namespace auto-discovery is expensive; skip it when the input is already invalid.

## Argument Parsing

For commands with named flags, use a `while` loop with an inner `case`:

```bash
# Command: events
# Usage: k8s-dev events [namespace] [-n count]
cmd_events() {
    local namespace=""
    local count=20

    while [ $# -gt 0 ]; do
        case "$1" in
            -n)
                shift; count="${1:-20}" ;;
            -*)
                print_error "Unknown flag: $1"; exit 1 ;;
            *)
                [ -z "$namespace" ] && namespace="$1" ;;
        esac
        shift
    done

    [ -z "$namespace" ] && namespace=$(_quiet_kubectl config view \
        --minify --output 'jsonpath={..namespace}')
    [ -z "$namespace" ] && namespace="default"

    kubectl get events -n "$namespace" --sort-by='.lastTimestamp' | tail -"$count"
}
```

**Parsing rules:**

| Pattern | Use for |
|---------|---------|
| `shift` after value flag | Consume the flag's argument (`-n 20` → advance past `20`) |
| `${1:-default}` | Provide fallback when flag is last arg |
| `*)` positional collector | Assign to named variables in order |
| `-*)` catch-all | Reject unknown flags with error message |

For commands with only positional args (the majority), skip the loop. Use `local arg=$1; local arg2=$2` directly. The loop adds complexity only when named flags are needed.

## Command Aliases and Shortcuts

Map multiple patterns to the same function in the `case` block:

```bash
case "$command" in
    status|st)           cmd_status "$@" ;;
    rollback|rb|undo)    cmd_rollback "$@" ;;
    exec|sh|shell)       cmd_exec "$@" ;;
    port-forward|pf)     cmd_pf "$@" ;;
    image|img)           cmd_image "$@" ;;
    images|imgs)         cmd_images "$@" ;;
    events|ev)           cmd_events "$@" ;;
    history|hist)        cmd_history "$@" ;;
esac
```

**Alias design rules:**

| Rule | Rationale |
|------|-----------|
| Two-letter abbreviations for frequent commands | `st`, `rb`, `ev` — muscle memory |
| Semantic synonyms | `undo` alongside `rollback`, `shell` alongside `exec` |
| Plural variants for list commands | `images`/`imgs`, `secrets`/`secret` |
| Avoid shadowing shell builtins | `cp` is safe; `rm` or `ls` would cause confusion |

Document all shortcuts in `show_help` under a dedicated SHORTCUTS section.

## Library Module Organization

Split commands into modules by domain. Each module is a sourced file with `set -e` at the top.

```
lib/
├── core.sh        # Shared: color constants, print_*, resolve/ensure/select helpers
├── logs.sh        # Log streaming commands
├── management.sh  # Lifecycle: restart, scale, rollback, image, delete, clean, edit
├── debug.sh       # Inspection: describe, exec, port-forward, cp, events
├── discovery.sh   # Read-only: status, health, perf, find, apps, env, secret, yaml
├── amq.sh         # ActiveMQ-specific commands
├── rabbit.sh      # RabbitMQ-specific commands
└── sentry.sh      # Sentry integration commands
```

**Module boundary criteria:**

| Criterion | Example |
|-----------|---------|
| Shared by all other modules | `core.sh` — color constants, print helpers, resolution functions |
| Distinct external system | `amq.sh`, `rabbit.sh`, `sentry.sh` — each wraps a different API |
| Distinct operation category | `management.sh` (mutating) vs `discovery.sh` (read-only) |
| Shared internal helpers | Group commands that call the same private helpers in one file |

Include `set -e` in every library file. Even though the parent shell's `set -e` applies to sourced files, the explicit declaration documents intent and ensures the file fails correctly if executed directly during development.

Move a helper to `core.sh` only when two or more modules need it. Private helpers stay in their originating module.

## Help System

Use a heredoc with ANSI-C quoted color variables:

```bash
# In core.sh — ANSI-C quoting ($'...') produces real escape bytes
BOLD=$'\033[1m'
GREEN=$'\033[0;32m'
YELLOW=$'\033[1;33m'
NC=$'\033[0m'

show_help() {
    cat << EOF
${BOLD}k8s-dev${NC} - Simplified kubectl for developers

${BOLD}USAGE:${NC}
    k8s-dev ${GREEN}<command>${NC} [options]

${BOLD}MANAGEMENT:${NC}
    ${GREEN}restart${NC}     Restart a deployment
    ${GREEN}scale${NC}       Scale a deployment

${BOLD}SHORTCUTS:${NC}
    ${YELLOW}ql${NC} = quick-logs,  ${YELLOW}st${NC} = status,  ${YELLOW}rb${NC} = rollback

${BOLD}EXAMPLES:${NC}
    ${YELLOW}# Auto-find namespace and stream logs${NC}
    k8s-dev ql my-app -f

EOF
}
```

Use `$'\033[1m'` (ANSI-C quoting), not `'\033[1m'` (single quotes). Single-quoted strings are literal — the escape sequence is never interpreted, and `cat << EOF` outputs raw `\033[1m` text instead of bold.

**Help structure:**

| Section | Contents |
|---------|----------|
| Header | Tool name, one-line description, version |
| USAGE | Canonical invocation pattern |
| Command groups | Commands grouped by category with one-line descriptions |
| SHORTCUTS | Full alias map |
| ENVIRONMENT VARIABLES | Env vars that affect behavior |
| EXAMPLES | 8-12 concrete invocations covering common workflows |

Route `help`, `--help`, `-h`, and the empty string to `show_help`. An empty command (user typed the tool name with no args) should print help, not an error.

## Error Handling in Commands

Apply three levels of feedback:

```bash
print_error "Deployment $app_name not found in $namespace"   # fatal — exit 1 follows
print_warning "Restarting deployment/$app_name in $namespace" # proceeding with side effects
print_success "Restart initiated"                             # operation completed
```

**Guard clause placement:** Validate format before resolution; validate resolved values before expensive operations.

```bash
# 1. Format validation — before any I/O
if ! [[ "$replicas" =~ ^[0-9]+$ ]]; then
    print_error "Replica count must be a positive number"
    exit 1
fi

# 2. Resolution
namespace=$(ensure_namespace "$app_name" "$namespace")

# 3. Existence check — after resolution, before kubectl write
local container=$(_quiet_kubectl get deployment "$app_name" -n "$namespace" \
    -o jsonpath='{.spec.template.spec.containers[0].name}')
if [ -z "$container" ]; then
    print_error "Deployment $app_name not found in $namespace"
    exit 1
fi
```

Confirm before destructive operations:

```bash
echo -e "${BOLD}Delete pod $target in $namespace? (y/N)${NC}"
read -p "> " confirm
[[ "$confirm" =~ ^[Yy]$ ]] || { echo "Cancelled"; return; }
kubectl delete pod "$target" -n "$namespace"
```

Do not suppress `kubectl` exit codes with `|| true` unless the failure is expected and handled. Let `set -e` propagate unhandled failures.

## Debug Mode

Implement debug mode via an environment variable. This enables debug output for any command without modifying argument parsing in each function.

```bash
# In core.sh
log_debug() {
    [ "${K8S_DEV_DEBUG:-0}" = "1" ] && echo "[DEBUG] $*" >&2
}

# Debug-aware kubectl wrapper — suppresses stderr normally, shows it in debug mode
_quiet_kubectl() {
    if [ "${K8S_DEV_DEBUG:-0}" = "1" ]; then
        kubectl "$@"
    else
        kubectl "$@" 2>/dev/null
    fi
}
```

**Usage in commands:**

```bash
cmd_restart() {
    local app_name=$1
    local namespace=$2

    log_debug "cmd_restart: app=$app_name ns=$namespace"
    namespace=$(ensure_namespace "$app_name" "$namespace")
    log_debug "cmd_restart: resolved ns=$namespace"

    kubectl rollout restart "deployment/$app_name" -n "$namespace"
}
```

**Enabling debug mode:**

```bash
K8S_DEV_DEBUG=1 k8s-dev restart my-app   # per-invocation
export K8S_DEV_DEBUG=1                    # session-wide
```

**Debug output rules:**

| Rule | Rationale |
|------|-----------|
| Write to stderr (`>&2`) | Debug output must not corrupt stdout (piped output, captured values) |
| Prefix with `[DEBUG]` | Distinguishable from normal output when both appear |
| Log at entry and after resolution | Captures both input args and resolved values |
| Never log secrets or credentials | Env vars like `SENTRY_AUTH_TOKEN` must be redacted |

To support `--verbose` as a flag, pre-scan args in `main` before routing and set `K8S_DEV_DEBUG=1`. This keeps flag handling in one place and avoids adding `--verbose` parsing to every command function.
