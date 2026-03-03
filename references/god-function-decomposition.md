# God Function Decomposition

Sources: k8s-dev-tool refactoring (1500-line Bash CLI), Fowler (Refactoring), Martin (Clean Code)

Covers: identifying oversized bash functions, the orchestrator pattern, extraction by concern, naming conventions, inter-function communication, and a step-by-step extraction procedure.

## Identifying God Functions

| Signal | Threshold | Example |
|--------|-----------|---------|
| Line count | > 80 lines | `cmd_logs()` at 210 lines |
| Concern count | > 2 distinct concerns | Arg parsing + pod resolution + streaming + formatting |
| Nesting depth | > 3 levels | `if` inside `for` inside `if` inside `while` |
| Description requires "and" | Always | "parses args AND resolves pods AND streams logs" |
| Multiple tool invocations | > 2 external tools | `kubectl`, `stern`, `grep`, `sed` all in one function |
| Conditional tool paths | Branching on `command -v` | `if command -v stern` spanning 60+ lines each branch |
| Repeated `local` declarations | > 10 locals | Signals multiple sub-problems being solved |
| Comment blocks separating sections | Any | `# --- Pod resolution ---` names an extractable concern |

### The One-Sentence Test

Describe the function in one sentence without using "and", "then", or "also". If you cannot, the function has more than one responsibility.

```
FAIL: "Parses arguments, resolves the namespace, collects matching pods,
      then streams logs using stern or kubectl depending on availability."
PASS: "Orchestrates log streaming by delegating to specialized sub-functions."
```

The failing description maps directly to extraction targets. Size is a symptom; multiple concerns are the disease. A 100-line pure data transformation with one input and one output may not need decomposition.

---

## The Orchestrator Pattern

The orchestrator pattern replaces a god function with a thin coordinator that calls focused sub-functions. The orchestrator owns the high-level flow; sub-functions own individual concerns.

### Decomposition Structure

```
cmd_logs()                    ← orchestrator: flow control only
  _logs_collect_pods()        ← concern: resolve app names → pod names
  _logs_stream_stern()        ← concern: stern-specific streaming
  _logs_stream_kubectl()      ← concern: kubectl-based streaming
  _logs_pod_prefix()          ← concern: abbreviate pod names for display
```

### Before: 210-Line God Function (abbreviated)

```bash
cmd_logs() {
    local app_name=$1
    local namespace=$2
    local follow=false
    local grep_pattern=""
    # ... 8 more local declarations ...

    # Argument parsing (30 lines)
    while [[ $# -gt 0 ]]; do
        case "$1" in
            -f|--follow) follow=true; shift ;;
            -g|--grep)   grep_pattern="$2"; shift 2 ;;
        esac
    done

    # Namespace resolution (20 lines)
    if [ -z "$namespace" ]; then
        namespace=$(select_namespace)
        app_name=$(select_resource "$namespace" "deployments" "Select app")
    else
        namespace=$(ensure_namespace "$app_name" "$namespace")
    fi

    # Pod collection (25 lines)
    local pods=()
    for name in $app_name; do
        local found
        found=$(kubectl get pods -n "$namespace" -l "app=$name" \
            --field-selector=status.phase=Running -o name 2>/dev/null)
        [ -z "$found" ] && found=$(kubectl get pods -n "$namespace" \
            -o name 2>/dev/null | grep "$name")
        pods+=($found)
    done

    # Tool selection and streaming (100+ lines)
    if command -v stern >/dev/null 2>&1; then
        local stern_args=()
        # ... 50 lines of stern flag construction ...
        stern "${stern_args[@]}"
    else
        for pod in "${pods[@]}"; do
            kubectl logs -n "$namespace" "$pod" --prefix --timestamps &
        done
        wait
    fi
}
```

### After: Orchestrator + 4 Sub-Functions

```bash
cmd_logs() {
    local app_name=$1
    local namespace=$2

    _LOGS_FOLLOW=false
    _LOGS_GREP=""
    _logs_parse_flags "$@"

    if [ -z "$app_name" ]; then
        namespace=$(select_namespace)
        app_name=$(select_resource "$namespace" "deployments" "Select app")
    else
        namespace=$(ensure_namespace "$app_name" "$namespace")
    fi

    local pods
    pods=$(_logs_collect_pods "$app_name" "$namespace") || return 1

    if command -v stern >/dev/null 2>&1; then
        _logs_stream_stern "$app_name" "$namespace"
    else
        _logs_stream_kubectl "$pods" "$namespace"
    fi
}
```

The orchestrator is ~30 lines and reads as a table of contents for the operation. Each sub-function can be read, tested, and modified independently.

---

## Extraction by Concern

Concerns in bash functions cluster into five categories. Identify the category before naming or extracting.

| Category | Description | Extract When |
|----------|-------------|--------------|
| Argument parsing | Flag loop, `case` on `$1`, shift | Flag loop > 10 lines |
| Resource resolution | kubectl queries to find pods/namespaces | Reused or > 15 lines |
| Data transformation | `sed`, `awk`, `grep` pipelines | > 5 lines or reused |
| Output formatting | Color codes, prefix construction | Called from multiple paths |
| Tool-specific logic | Branching on `command -v`, tool flags | Each tool path as its own function |

### Boundary Markers Inside Large Functions

| Marker | Signal |
|--------|--------|
| `# --- Section name ---` comment | Already names the concern for you |
| Three or more blank lines between blocks | Natural boundary between concerns |
| `if command -v tool` spanning 30+ lines | Each branch is a separate tool concern |
| `for` loop over a collection | Loop body is often an extractable transformation |
| `local` variables used only in one section | Those variables belong in that section's function |

### Argument Parsing Extraction

Extract the flag loop when it exceeds 10 lines. Use module-scoped globals to communicate parsed values — avoids threading every flag as an argument through every sub-function.

```bash
# Before: inline in cmd_logs()
while [[ $# -gt 0 ]]; do
    case "$1" in
        -f|--follow) follow=true; shift ;;
        -g|--grep)   grep_pattern="$2"; shift 2 ;;
    esac
done

# After: extracted, communicates via module-scoped globals
_logs_parse_flags() {
    _LOGS_FOLLOW=false
    _LOGS_GREP=""
    _LOGS_TAIL_LINES=100
    while [[ $# -gt 0 ]]; do
        case "$1" in
            -f|--follow) _LOGS_FOLLOW=true; shift ;;
            -g|--grep)   _LOGS_GREP="$2"; shift 2 ;;
            -n|--lines)  _LOGS_TAIL_LINES="$2"; shift 2 ;;
        esac
    done
}
```

---

## Naming Extracted Functions

Convention: `_<module>_<action>()` — underscore prefix marks private (not routed from the main case statement); module matches the library file (`logs`, `rabbit`, `amq`, `debug`); action is a verb phrase describing what the function does.

### Examples from k8s-dev-tool

| Function | Concern |
|----------|---------|
| `_logs_collect_pods` | Resolve app names to running pod names |
| `_logs_stream_stern` | Stream logs using stern with constructed flags |
| `_logs_stream_kubectl` | Stream logs in parallel using kubectl |
| `_logs_pod_prefix` | Abbreviate pod name for display prefix |
| `_amq_list_queues` | Fetch queue list from ActiveMQ broker |
| `_rabbit_purge` | Purge a RabbitMQ queue via management API |

### Naming Anti-Patterns

| Anti-Pattern | Problem | Fix |
|--------------|---------|-----|
| `_logs_helper()` | Describes nothing | `_logs_collect_pods()` |
| `_logs_do_stuff()` | Vague verb | `_logs_stream_kubectl()` |
| `_process_logs()` | No module prefix | `_logs_process()` |
| `logs_stream()` | Missing underscore | `_logs_stream_kubectl()` |
| `_cmd_logs_part2()` | Positional, not semantic | Name the concern, not the position |

---

## Communication Between Functions

Bash has no return values beyond exit codes. Use the right mechanism for each type of data.

| Mechanism | Use For | Example |
|-----------|---------|---------|
| stdout | Data output (strings, lists) | Pod names, formatted output |
| Module-scoped globals | Configuration from flag parsing | `_LOGS_FOLLOW`, `_LOGS_GREP` |
| Arguments | Per-call inputs | `"$namespace"`, `"$app_name"` |
| Exit codes | Success/failure signal | `return 1` on resolution failure |

### stdout for Data

```bash
_logs_collect_pods() {
    local app_name=$1
    local namespace=$2
    local pods=()
    for name in $app_name; do
        local found
        found=$(_quiet_kubectl get pods -n "$namespace" \
            -l "app=$name" --field-selector=status.phase=Running -o name)
        [ -n "$found" ] && pods+=($found)
    done
    printf '%s\n' "${pods[@]}"
}

# Orchestrator captures it
pods=$(_logs_collect_pods "$app_name" "$namespace") || return 1
```

### Module-Scoped Globals for Configuration

Prefix globals with the module name (`_LOGS_`) to avoid collisions. Initialize all globals inside the parse function — not at the top of the file — so defaults reset on each invocation. Pass namespace, app name, and other per-invocation values as positional arguments; do not use globals for data that changes between calls.

```bash
# Set by _logs_parse_flags(), read by _logs_stream_stern() and _logs_stream_kubectl()
_LOGS_FOLLOW=false
_LOGS_GREP=""
_LOGS_TAIL_LINES=100
```

---

## Extraction Criteria Checklist

A block that passes two or more criteria is a strong extraction candidate.

| Criterion | Threshold |
|-----------|-----------|
| Size | > 20 lines |
| Single concern | Does exactly one thing |
| Reusability | Used or likely to be used elsewhere |
| Independent testability | Can be tested without the rest of the function |
| Tool specificity | Specific to one external tool (stern, kubectl, jq) |

Do not extract if:

- Fewer than 5 lines and not reused.
- Extracting it requires passing more than 4 arguments (signals the block is not a coherent concern).
- The extracted function would only ever be called from one place AND is under 15 lines.
- The block is a simple guard clause (`[ -z "$x" ] && return 1`).

---

## Step-by-Step Extraction Procedure

Extract one concern at a time. Test after each extraction — a failing test after a single extraction pinpoints the problem immediately. A failing test after five simultaneous extractions requires bisecting.

### Step 1: List All Concerns

Read the god function top to bottom. Write a numbered list of every distinct concern before extracting anything.

```
cmd_logs concerns:
1. Flag parsing (-f, -g, -n, -s flags)
2. Namespace and app resolution (interactive or explicit)
3. Pod collection (app names → running pod names)
4. Stern streaming (stern-specific flag construction and execution)
5. kubectl streaming (parallel kubectl logs with cleanup trap)
6. Pod prefix abbreviation (sed transformation for display)
```

### Step 2: Prioritize Extraction Order

Extract in this order: largest block first (reduces the god function fastest), most reusable next (benefits other commands), tool-specific paths (each tool branch becomes its own function), argument parsing last (requires deciding on the globals communication pattern).

### Step 3: Name Before Extracting

Write the function signature and a one-line description before moving any code. Confirm the name passes the one-sentence test.

```bash
# _logs_stream_kubectl: streams logs from a list of pods in parallel using kubectl
# Arguments: $1=pod_list (newline-separated), $2=namespace
# Reads globals: _LOGS_FOLLOW, _LOGS_GREP, _LOGS_TAIL_LINES
```

### Step 4: Extract and Replace

Move the code block into the new function. Replace the original block with a single call.

```bash
# Before (inside cmd_logs, ~50 lines of kubectl loop):
for pod in "${pods[@]}"; do
    kubectl logs -n "$namespace" "$pod" --prefix --timestamps &
done
wait

# After:
_logs_stream_kubectl "$pods" "$namespace"
```

### Step 5: Verify the Orchestrator Is Thin

The orchestrator is done when it reads as a sequence of named steps with no inline implementation. If it still contains logic blocks longer than 10 lines, continue extracting.

### Step 6: Verify Final Structure

| Check | Target |
|-------|--------|
| Orchestrator line count | < 50 lines |
| Each sub-function line count | < 60 lines |
| Each sub-function passes one-sentence test | No "and" in description |
| No inline tool invocations in orchestrator | All tool calls in sub-functions |
| All sub-functions use `_module_action` naming | Consistent |
| BDD tests pass | No regressions |

---

## cmd_logs Decomposition Summary

| Before | After |
|--------|-------|
| 1 function, 210 lines | 5 functions, ~50 lines each |
| 6 concerns in one scope | 1 concern per function |
| Untestable as a unit | Each sub-function independently testable |
| Tool paths interleaved | `_logs_stream_stern` and `_logs_stream_kubectl` fully separated |
| Pod prefix logic inline | `_logs_pod_prefix` reusable by other commands |

For patterns on extracting reusable helpers shared across multiple commands — rather than decomposing a single large function — see `references/helper-extraction.md`.
