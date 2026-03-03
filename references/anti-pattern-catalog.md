# Bash CLI Anti-Pattern Catalog

Sources: k8s-dev-tool refactoring (9 anti-patterns resolved), ShellCheck, bash best practices

Covers: detection signals, impact, brief fix recipes, before/after examples, and grep commands for each anti-pattern. Fix implementations are in the cross-referenced files.

## Summary Table

| # | Anti-Pattern | Detection Grep | Effort | Impact |
|---|---|---|---|---|
| 1 | Blind Stderr Suppression | `grep -rn '2>/dev/null' lib/` | Low | Hides real errors |
| 2 | Interactive Boilerplate Duplication | `grep -c 'command -v fzf' lib/*.sh` | Medium | Diverging edge cases |
| 3 | Resource Resolution Copy-Paste | `grep -n 'resolve_namespace' lib/ \| grep -v core` | Medium | Bugs fixed in one place only |
| 4 | God Functions | `awk` line-count scan (see §4) | High | Untestable, unmaintainable |
| 5 | Missing `set -e` in Library Files | `for f in lib/*.sh; do grep -qL '^set -e' "$f"; done` | Low | Silent failures |
| 6 | Ad-Hoc Trap Cleanup | `grep -n '^trap ' lib/*.sh \| grep -v core` | Low | Leaked processes and temp files |
| 7 | Dead Code | function-vs-router diff (see §7) | Low | Confusion, maintenance burden |
| 8 | Hardcoded Credentials | `grep -n "PASSWORD='" lib/*.sh \| grep -v ':-'` | Low | Security risk, no override path |
| 9 | Missing Input Validation | `grep -n 'kubectl.*\$1\b' lib/*.sh \| grep -v ensure_` | Medium | Cryptic errors, injection risk |

---

## 1. Blind Stderr Suppression

### Detection Signal

`2>/dev/null` on `kubectl` or other external calls that fetch data (not existence probes). In k8s-dev-tool: 84 occurrences, most on data-fetching calls.

### Problem and Impact

Every external call is silenced. Auth failures, network timeouts, and missing resources disappear. Users see empty output; debugging requires manually removing `2>/dev/null` across dozens of call sites.

### Fix Recipe

Replace with a debug-aware wrapper on data-fetching calls. Reserve `2>/dev/null` for existence/probe checks where failure is expected and handled by the caller.

```bash
# Before — data-fetching call silenced
pods=$(kubectl get pods -n "$namespace" -o name 2>/dev/null)

# After — debug-aware wrapper; existence probe keeps 2>/dev/null
pods=$(_quiet_kubectl get pods -n "$namespace" -o name)
exists=$(kubectl get ns "$namespace" 2>/dev/null)   # probe: ok to suppress

_quiet_kubectl() {
    if [ "${K8S_DEV_DEBUG:-0}" = "1" ]; then
        kubectl "$@"
    else
        kubectl "$@" 2>/dev/null
    fi
}
```

See `references/helper-extraction.md` for the full `_quiet_kubectl` pattern.

---

## 2. Interactive Boilerplate Duplication

### Detection Signal

The same fzf-with-bash-select-fallback block (5-7 lines) in more than one function. In k8s-dev-tool: 9 commands each had their own copy.

### Problem and Impact

Edge cases (empty list, single item) are handled inconsistently across copies. A fix in one command's picker does not propagate. Adding a new command requires copying and potentially mis-adapting the block. Empty-list handling was missing in most copies.

### Fix Recipe

Extract a single generic picker. Layer domain-specific selection on top.

```bash
# Before — duplicated in every command
if command -v fzf >/dev/null 2>&1; then
    app=$(echo "$items" | fzf --prompt="Select: ")
else
    select app in $items; do break; done
fi

# After — one generic picker, one domain wrapper
app=$(select_resource "$namespace" "deployments" "Select deployment")

select_resource() {
    local ns=$1 kind=$2 prompt=$3
    _fzf_select "$prompt" "$(_quiet_kubectl get "$kind" -n "$ns" -o name)"
}
```

See `references/helper-extraction.md` for the full `_fzf_select` pattern including empty-list and single-item handling.

---

## 3. Resource Resolution Copy-Paste

### Detection Signal

Namespace or pod resolution logic (env var check, label match, fuzzy search, interactive fallback) appearing outside the designated core module. In k8s-dev-tool: ~60 lines duplicated across 12 commands.

### Problem and Impact

Resolution strategy changes must be applied to every copy. Inconsistent behavior: some commands support `NAMESPACE` env var override, others do not.

### Fix Recipe

Two-tier pattern: `resolve_X` is a pure function returning a value or empty string; `ensure_X` adds interactive fallback. Commands call `ensure_X`.

```bash
# Before — resolution logic inline in every command
cmd_scale() {
    local app=$1 ns=$2
    if [ -z "$ns" ]; then
        ns=${NAMESPACE:-$(kubectl get pods --all-namespaces -l "app=$app" \
            -o jsonpath='{.items[0].metadata.namespace}' 2>/dev/null)}
        [ -z "$ns" ] && ns=$(select_namespace)
    fi
}

# After — single call to ensure_namespace
cmd_scale() {
    local app=$1 ns=$2
    ns=$(ensure_namespace "$app" "$ns")
}
```

See `references/helper-extraction.md` for the full two-tier resolve/ensure pattern.

---

## 4. God Functions

### Detection Signal

Any function exceeding 80 lines, or any function whose body contains multiple distinct phases: argument parsing, resource resolution, data fetching, business logic, output formatting. In k8s-dev-tool: `cmd_logs` was 210 lines handling 6 concerns.

```bash
# Scan for functions over 80 lines
awk '/^[a-z_]+\(\) \{/{fn=$0; c=0} /^\}$/{if(c>80) print fn": "c" lines"; c=0} {c++}' lib/*.sh
```

### Problem and Impact

The function cannot be tested without a live cluster. Any change risks breaking unrelated behavior. Reading it requires holding the entire execution context in mind simultaneously.

### Fix Recipe

Identify concerns. Extract each into a named sub-function. Reduce the original to an orchestrator (~50 lines). Name sub-functions with the `_module_concern` convention.

```bash
# Before — 210-line monolith
cmd_logs() { local app=$1 ns=$2 tail=${3:-100}; ... 200 more lines ... }

# After — orchestrator delegates to focused sub-functions
cmd_logs() {                                    # ~50 lines
    local app=$1 ns=$2 tail=${3:-100}
    ns=$(ensure_namespace "$app" "$ns")
    local pods; pods=$(_logs_collect_pods "$app" "$ns")
    if command -v stern >/dev/null 2>&1; then
        _logs_stream_stern "$app" "$ns" "$tail"
    else
        _logs_stream_kubectl "$pods" "$ns" "$tail"
    fi
}
_logs_collect_pods()  { ... }   # pod resolution only
_logs_stream_stern()  { ... }   # stern path only
_logs_stream_kubectl(){ ... }   # kubectl path only
_logs_pod_prefix()    { ... }   # name abbreviation only
```

See `references/god-function-decomposition.md` for the full extraction procedure and naming conventions.

---

## 5. Missing `set -e` in Library Files

### Detection Signal

```bash
for f in lib/*.sh; do grep -qL '^set -e' "$f" && echo "MISSING: $f"; done
```

### Problem and Impact

The main entry script has `set -e`, but sourced library files do not. A failed command inside a library function does not abort execution. Subsequent commands operate on empty or stale data with no error signal.

### Fix Recipe

Add `set -e` as the first non-comment line of every library file.

```bash
# Before — lib/management.sh has no set -e
cmd_restart() {
    local ns; ns=$(resolve_namespace "$1")   # fails silently
    kubectl rollout restart deployment/"$1" -n "$ns"
}

# After
set -e   # first line of lib/management.sh

cmd_restart() {
    local ns; ns=$(resolve_namespace "$1")
    kubectl rollout restart deployment/"$1" -n "$ns"
}
```

Note: `local var=$(cmd)` still masks exit codes because `local` always returns 0. Separate declaration from assignment when the exit code matters. See `references/bash-gotchas.md` for the full list of `set -e` edge cases.

---

## 6. Ad-Hoc Trap Cleanup

### Detection Signal

```bash
grep -n '^trap ' lib/*.sh | grep -v 'core.sh'
```

### Problem and Impact

Commands that launch background processes or create temp files define their own `trap` handlers inline. Each handler is slightly different. When a command is refactored, the trap is often forgotten, leaving background processes alive and temp files on disk.

### Fix Recipe

Centralize cleanup registration. Commands register PIDs and temp dirs; a single helper installs a trap covering EXIT, INT, and TERM.

```bash
# Before — ad-hoc trap per command
kubectl port-forward "$pod" "$port" -n "$ns" &
local pf_pid=$!
trap "kill $pf_pid 2>/dev/null" EXIT INT TERM

# After — register with centralized helper
_setup_cleanup
kubectl port-forward "$pod" "$port" -n "$ns" &
_CLEANUP_PIDS+=($!)
```

See `references/helper-extraction.md` for the full `_setup_cleanup` and `_run_cleanup` pattern.

---

## 7. Dead Code

### Detection Signal

```bash
grep -h '^[a-z_]*()' lib/*.sh | sed 's/().*//' | while read fn; do
  grep -rq "\b${fn}\b" k8s-dev || echo "DEAD: $fn"
done
```

### Problem and Impact

Deprecated commands are removed from the router but their implementing functions remain in library files. Contributors waste time reading unused code; grep searches return false positives.

### Fix Recipe

Remove the function from the library file. Search for all references in the router and other library files. Verify removal: `grep -rn 'cmd_old_name' .` must return zero results.

See `references/command-patterns.md` for router conventions and routing completeness audits.

---

## 8. Hardcoded Credentials

### Detection Signal

```bash
grep -n "PASSWORD='\|PASSWORD=\"\|USER='" lib/*.sh | grep -v '^\s*#\|:-\|{\$'
```

### Problem and Impact

Literal credentials in source control are a security risk even after removal (git history retains them). There is no override path for different environments; password rotation requires a code change.

### Fix Recipe

Replace literal assignments with env var overrides using `${VAR:-default}`. Warn when falling back to defaults.

```bash
# Before
local user="admin"
local password="admin"

# After
local user="${AMQ_USER:-admin}"
local password="${AMQ_PASSWORD:-admin}"
if [ -z "${AMQ_USER:-}" ]; then
    print_warning "AMQ_USER not set, using default. Export AMQ_USER to override."
fi
```

See `references/command-patterns.md` for the full env var override pattern and warning conventions.

---

## 9. Missing Input Validation

### Detection Signal

```bash
grep -n 'kubectl.*\$1\b\|kubectl.*\$app\b' lib/*.sh | grep -v 'ensure_\|resolve_'
```

### Problem and Impact

Malformed input produces cryptic kubectl error messages instead of actionable CLI feedback. No early-exit before expensive operations (namespace resolution, pod listing). Specially crafted input can alter the kubectl command structure.

### Fix Recipe

Add a regex guard at the top of any function accepting user-supplied identifiers. Kubernetes resource names follow RFC 1123: lowercase alphanumeric and hyphens, no leading or trailing hyphens.

```bash
# Before — $app passed directly to kubectl
cmd_describe() {
    local app=$1 ns=$2
    ns=$(ensure_namespace "$app" "$ns")
    kubectl describe deployment/"$app" -n "$ns"
}

# After — validate before any kubectl calls
cmd_describe() {
    local app=$1 ns=$2
    if [[ -n "$app" && ! "$app" =~ ^[a-z0-9][a-z0-9-]*[a-z0-9]?$ ]]; then
        print_error "Invalid app name: '$app'. Must match [a-z0-9-]+"
        exit 1
    fi
    ns=$(ensure_namespace "$app" "$ns")
    kubectl describe deployment/"$app" -n "$ns"
}
```

See `references/bash-gotchas.md` for input validation patterns and injection risks.

---

## Cross-Reference Map

| Anti-Pattern | Fix Reference |
|---|---|
| Blind Stderr Suppression | `references/helper-extraction.md` — `_quiet_kubectl` |
| Interactive Boilerplate Duplication | `references/helper-extraction.md` — `_fzf_select` |
| Resource Resolution Copy-Paste | `references/helper-extraction.md` — two-tier resolve/ensure |
| God Functions | `references/god-function-decomposition.md` — extraction procedure |
| Missing `set -e` in Library Files | `references/bash-gotchas.md` — `set -e` edge cases |
| Ad-Hoc Trap Cleanup | `references/helper-extraction.md` — `_setup_cleanup` |
| Dead Code | `references/command-patterns.md` — router conventions |
| Hardcoded Credentials | `references/command-patterns.md` — env var override pattern |
| Missing Input Validation | `references/bash-gotchas.md` — validation and injection |
