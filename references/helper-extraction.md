# Helper Extraction Patterns

Sources: k8s-dev-tool refactoring (1500-line Bash CLI), bash best practices

Covers: five reusable helper patterns extracted from real CLI refactoring — debug-aware wrappers, generic interactive pickers, domain selection layers, two-tier resolution, and standardized trap cleanup.

## When to Extract a Helper

| Signal | Threshold | Action |
|--------|-----------|--------|
| Duplication | 3+ call sites with identical logic | Extract unconditionally |
| Duplication | 2 call sites, different modules | Extract to `core.sh` |
| Length | Block >15 lines, single concern | Extract if independently testable |
| Concern mismatch | Block handles different concern than host | Extract to enforce SRP |
| Boilerplate | Same setup/teardown repeated | Extract to lifecycle helper |

Do not extract for length alone. A 30-line block called once and not independently testable belongs inline.

---

## Pattern 1: Debug-Aware Wrappers

### Problem

Wrapping a CLI tool with `2>/dev/null` at every call site silences errors unconditionally. In a 1500-line CLI, this appeared 84 times. Debugging failures becomes impossible.

### Before

```bash
# Scattered across 84 call sites
kubectl get pods -n "$namespace" 2>/dev/null
kubectl get deployments -n "$namespace" 2>/dev/null
```

### After

```bash
# lib/core.sh — defined once
_quiet_kubectl() {
    if [ "${K8S_DEV_DEBUG:-0}" = "1" ]; then
        kubectl "$@"
    else
        kubectl "$@" 2>/dev/null
    fi
}

# Call sites — uniform, debug-aware
_quiet_kubectl get pods -n "$namespace"
_quiet_kubectl get deployments -n "$namespace"
```

### Generic Pattern

```bash
_quiet_<tool>() {
    if [ "${<TOOL>_DEBUG:-0}" = "1" ]; then
        <tool> "$@"
    else
        <tool> "$@" 2>/dev/null
    fi
}
```

Reserve raw `2>/dev/null` for probe/existence checks where failure is expected:

```bash
command -v fzf >/dev/null 2>&1                          # optional dep check
kubectl get secret "$name" -n "$ns" >/dev/null 2>&1     # existence probe
```

---

## Pattern 2: Generic Interactive Pickers

### Problem

Every command needing interactive selection duplicated 5-7 lines of fzf/bash-select boilerplate. Nine commands contained this pattern with inconsistent edge-case handling.

### Before (duplicated in 9 commands)

```bash
local selected
if command -v fzf >/dev/null 2>&1; then
    selected=$(echo "$items" | fzf --prompt="Select: ")
else
    select selected in $items; do
        [ -n "$selected" ] && break
    done
fi
[ -z "$selected" ] && { echo "No selection made"; exit 1; }
```

### After

```bash
# lib/core.sh
_fzf_select() {
    local prompt="$1"
    local items="$2"

    [ -z "$items" ] && { echo "Error: no items available" >&2; return 1; }

    local count
    count=$(echo "$items" | wc -l | tr -d ' ')
    if [ "$count" -eq 1 ]; then
        echo "$items"; return 0
    fi

    if command -v fzf >/dev/null 2>&1; then
        echo "$items" | fzf --prompt="$prompt: "
    else
        local selected
        select selected in $items; do
            [ -n "$selected" ] && break
        done
        echo "$selected"
    fi
}
```

### Edge Case Handling

| Condition | Behavior |
|-----------|----------|
| Empty list | Print error to stderr, return 1 |
| Single item | Return immediately, skip prompt |
| Multiple items, fzf present | Launch fzf with prompt |
| Multiple items, no fzf | Fall back to bash `select` |
| User cancels (fzf ESC) | Return empty string; caller checks |

Callers own the cancel decision — `_fzf_select` never calls `exit`:

```bash
local selected
selected=$(_fzf_select "Select deployment" "$items")
[ -z "$selected" ] && { echo "Cancelled"; exit 0; }
```

---

## Pattern 3: Domain-Specific Selection Layers

### Problem

`_fzf_select` is generic. Commands need to fetch kubectl resources and present them. Mixing fetch logic with picker logic in every command creates coupling.

### Pattern: Fetch → Delegate

```bash
# lib/core.sh
select_resource() {
    local namespace="$1"
    local resource_type="$2"
    local prompt="$3"

    local items
    items=$(_quiet_kubectl get "$resource_type" -n "$namespace" \
        --no-headers -o custom-columns=NAME:.metadata.name)

    _fzf_select "$prompt" "$items"
}

select_namespace() {
    local namespaces
    namespaces=$(_quiet_kubectl get namespaces \
        --no-headers -o custom-columns=NAME:.metadata.name)
    _fzf_select "Select namespace" "$namespaces"
}
```

### Layering

```
cmd_restart()
    └── select_resource()      ← domain layer: fetches kubectl data
            └── _fzf_select()  ← generic layer: handles UI + fallback
```

Add a domain layer when: the fetch logic is non-trivial, or three or more commands select the same resource type. Call `_fzf_select` directly for one-off selections.

---

## Pattern 4: Two-Tier Resolution

### Problem

Twelve commands each contained ~5 lines of resolve-or-ask logic for namespace resolution. Copy-pasted with minor variations, impossible to fix consistently.

### After: Two-Tier Pattern

Separate pure resolution (no side effects) from interactive fallback:

```bash
# lib/core.sh

# Tier 1: Pure — returns value or empty string, never prompts, never exits
resolve_namespace() {
    local app_name="$1"
    local explicit="$2"

    [ -n "$explicit" ] && { echo "$explicit"; return 0; }
    [ -n "${NAMESPACE:-}" ] && { echo "$NAMESPACE"; return 0; }

    local ctx_ns
    ctx_ns=$(kubectl config view --minify \
        -o jsonpath='{.contexts[0].context.namespace}' 2>/dev/null)
    [ -n "$ctx_ns" ] && { echo "$ctx_ns"; return 0; }

    if [ -n "$app_name" ]; then
        _quiet_kubectl get namespaces --no-headers \
            -o custom-columns=NAME:.metadata.name | \
            grep -i "$app_name" | head -1
        return 0
    fi

    echo ""
}

# Tier 2: Ensure — calls resolve, adds interactive fallback, exits on failure
ensure_namespace() {
    local app_name="$1"
    local explicit="$2"

    local ns
    ns=$(resolve_namespace "$app_name" "$explicit")

    [ -z "$ns" ] && ns=$(select_namespace)
    [ -z "$ns" ] && { echo "Error: namespace required" >&2; exit 1; }
    echo "$ns"
}
```

### Two-Tier Design Rules

| Tier | Prefix | Side effects | Returns | Used by |
|------|--------|--------------|---------|---------|
| Pure resolution | `resolve_` | None | Value or empty | Tests, `ensure_` |
| Interactive fallback | `ensure_` | Prompts, may exit | Value or exits | Commands |

Commands always call `ensure_X`. Tests call `resolve_X` to verify resolution logic without triggering interactive prompts.

---

## Pattern 5: Standardized Trap Cleanup

### Problem

Commands launching background processes or creating temp files need cleanup on exit, interrupt, and termination. Ad-hoc trap handlers in individual commands are inconsistent and easy to forget.

### Before (ad-hoc, in one command only)

```bash
trap "kill ${pids[*]} 2>/dev/null; rm -rf '$tmpdir'" EXIT INT TERM
```

### After

```bash
# lib/core.sh
_setup_cleanup() {
    _CLEANUP_PIDS=()
    _CLEANUP_DIRS=()
    trap '_run_cleanup' EXIT INT TERM
}

_cleanup_add_pid() { _CLEANUP_PIDS+=("$1"); }
_cleanup_add_dir() { _CLEANUP_DIRS+=("$1"); }

_run_cleanup() {
    local pid
    for pid in "${_CLEANUP_PIDS[@]:-}"; do
        kill "$pid" 2>/dev/null || true
    done
    local dir
    for dir in "${_CLEANUP_DIRS[@]:-}"; do
        rm -rf "$dir"
    done
}
```

### Usage

```bash
cmd_logs() {
    _setup_cleanup

    local tmpdir
    tmpdir=$(mktemp -d)
    _cleanup_add_dir "$tmpdir"

    kubectl logs -f "$pod" -n "$namespace" > "$tmpdir/pod.log" &
    _cleanup_add_pid $!

    wait   # cleanup runs automatically on EXIT/INT/TERM
}
```

Always register EXIT, INT, and TERM in a single `trap` call. Separate registrations overwrite each other.

---

## Naming Conventions

| Pattern | Prefix | Example | Rule |
|---------|--------|---------|------|
| Public command | `cmd_` | `cmd_restart` | Routed from main case statement |
| Private module helper | `_<module>_` | `_logs_stream_stern` | Not called outside its module |
| Generic utility | `verb_noun` | `resolve_namespace`, `select_pod` | Shared across modules, no leading underscore |
| Infrastructure helper | `_verb_noun` | `_quiet_kubectl`, `_fzf_select` | `core.sh` only, no module prefix |
| Pure resolution | `resolve_` | `resolve_namespace` | Never prompts, never exits |
| Interactive resolution | `ensure_` | `ensure_namespace` | Always has interactive fallback |

---

## Extraction Checklist

- [ ] Function has a single, nameable responsibility
- [ ] Name follows the naming convention table above
- [ ] All internal variables declared with `local`
- [ ] Return value via `echo` (string) or exit code (boolean) — not both
- [ ] Function does not call `exit` unless it is an `ensure_` function
- [ ] Placed in correct module: `core.sh` for shared, domain module for single-module use
- [ ] All original call sites updated
- [ ] Function is independently testable

For god-function decomposition (breaking large single-use functions into sub-functions), see `references/god-function-decomposition.md`. For bash pitfalls when writing helpers (exit code masking with `local`, `set -e` in sourced files), see `references/bash-gotchas.md`.
