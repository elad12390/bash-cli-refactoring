# Bash Gotchas and Pitfalls

Sources: k8s-dev-tool refactoring experience, bash manual, ShellCheck documentation

Covers: exit code masking, set -e behavior, pipefail hazards, ANSI quoting, arrays, dependency checks, traps, word splitting, subshell scope.

## 1. `local var=$(cmd)` Masks Exit Codes

`local` is a builtin that always returns exit code 0. Combined with command substitution on the same line, the substituted command's exit code is discarded — even with `set -e` active.

```bash
# BUG: if get_pod fails, pod is empty and script continues
cmd_restart() {
    local namespace=$1
    local pod=$(get_pod "$namespace")   # local returns 0, masking get_pod failure
    kubectl delete pod "$pod" -n "$namespace"
}
```

**Fix**: Declare and assign on separate lines:

```bash
cmd_restart() {
    local namespace=$1
    local pod
    pod=$(get_pod "$namespace")   # exit code now visible to set -e
    kubectl delete pod "$pod" -n "$namespace"
}
```

**When masking is intentional**: Strategy-fallback patterns deliberately use the single-line form to suppress failures from intermediate resolution attempts. If a failed strategy should not abort the function, `local var=$(cmd)` is correct. Reserve the two-line form for cases where failure must propagate.

---

## 2. `set -e` Behavior in Sourced Files

`set -e` is a shell option, not a scope modifier. Sourcing a file runs its contents in the current shell — the option is active because the parent set it, not because the file declared it. If the file is later executed directly (testing, debugging), it runs without `set -e`.

**Fix**: Add `set -e` to every library file. It is redundant when sourced from a `set -e` parent, but it documents the assumption, protects against direct execution, and makes per-file ShellCheck analysis accurate.

---

## 3. `set -o pipefail` Breaks grep Pipelines

`pipefail` fails a pipeline if any command in it returns non-zero. `grep` returns exit code 1 on no match — a normal, expected outcome in many scripts.

```bash
set -e
set -o pipefail

# Aborts script when no pods match — grep returns 1 on empty result
local pod=$(kubectl get pods -n "$ns" | grep "$app" | head -1)
```

**Fix**: Do not add `pipefail` to CLI tools where grep-returning-empty is a normal code path. Handle empty results explicitly:

```bash
local pod
pod=$(kubectl get pods -n "$ns" | grep "$app" | head -1)
if [ -z "$pod" ]; then
    print_error "No pods found for $app"
    return 1
fi
```

If `pipefail` is needed for a specific pipeline, scope it to a subshell:

```bash
( set -o pipefail; some_command | critical_transform | output )
```

---

## 4. ANSI-C Quoting for Escape Sequences

Single-quoted strings are literal — no escape processing. `'\033[1m'` is a 7-character string, not an escape sequence.

```bash
BOLD='\033[1m'    # literal backslash-zero-three-three — NOT an ESC byte
RESET='\033[0m'

echo -e "${BOLD}text${RESET}"   # works — echo -e processes \033 in its argument
cat << EOF
${BOLD}text${RESET}             # BROKEN — heredoc expands variable but does not process \033
EOF
```

**Fix**: Use ANSI-C quoting (`$'...'`) to embed real escape bytes at assignment time:

```bash
BOLD=$'\033[1m'    # real ESC byte stored in variable
RESET=$'\033[0m'

echo "${BOLD}text${RESET}"      # works — no -e needed
cat << EOF
${BOLD}text${RESET}             # works — variable contains real ESC byte
EOF
```

`$'...'` is processed by bash at parse time. Any context that expands the variable outputs the real escape sequence.

---

## 5. Heredoc Color Rendering

Heredocs perform variable expansion but not escape processing. `echo -e` explicitly processes escape sequences in its arguments. The distinction: `echo -e` processes the string; heredoc just passes it.

With `$'...'`-quoted color variables (see Gotcha 4), heredoc expansion works correctly because the variable already contains real escape bytes. The fix is identical: use `$'...'` for all color variable assignments.

For single-line colored output without relying on variable quoting, use `printf`:

```bash
printf '\033[0;31mError\033[0m: something failed\n'
```

---

## 6. Array Handling for Multi-Result Commands

Capturing multiple output lines into a string and iterating over it conflates "string" with "list" and breaks on whitespace.

```bash
# BUG: pods is a newline-separated string, not an array
local pods=$(kubectl get pods -n "$ns" -o name)
for pod in $pods; do ...   # word-splits on all whitespace
```

**Fix**: Use array assignment:

```bash
local pods
pods=($(kubectl get pods -n "$ns" -o name))   # word-splits into array elements

[ ${#pods[@]} -eq 0 ] && { print_error "No pods found"; return 1; }

for pod in "${pods[@]}"; do   # quoted — each element intact
    kubectl logs "$pod"
done
```

| Context | Form | Behavior |
|---------|------|----------|
| Populate array | `arr=($(cmd))` | Unquoted — word-splits output into elements |
| Iterate elements | `"${arr[@]}"` | Quoted — each element as separate word |
| Count elements | `${#arr[@]}` | No quotes needed |
| Single element | `"${arr[0]}"` | Quoted — protects against spaces |

---

## 7. `command -v` for Optional Dependency Checks

`which` is not POSIX and prints the path to stdout. `type` is a builtin but prints a description string. Neither is designed for silent boolean checks.

**Fix**: Use `command -v` with both stdout and stderr redirected:

```bash
if command -v fzf >/dev/null 2>&1; then
    fzf_select "$@"
else
    bash_select_fallback "$@"
fi
```

`command -v` is POSIX-specified, returns 0 if the command exists, and produces no output when redirected. Redirect stdout to suppress the path it prints; redirect stderr to suppress error messages on systems where the command is not found.

---

## 8. Trap Gotchas

### Traps Override Each Other

Each `trap` call replaces the previous handler for that signal. Multiple `trap` calls for the same signal do not stack.

```bash
# BUG: second trap replaces first — tmpdir never cleaned up
trap 'kill $bg_pid' EXIT
trap 'rm -rf "$tmpdir"' EXIT
```

### EXIT vs INT vs TERM

`EXIT` fires on normal exit. `INT` (Ctrl-C) and `TERM` (kill) do not automatically trigger `EXIT` unless the signal handler calls `exit`. Background processes are orphaned if only `EXIT` is trapped.

**Fix**: Use a single cleanup function registered on all relevant signals:

```bash
_cleanup_pids=()
_cleanup_tmpdirs=()

_run_cleanup() {
    for pid in "${_cleanup_pids[@]}"; do kill "$pid" 2>/dev/null || true; done
    for dir in "${_cleanup_tmpdirs[@]}"; do rm -rf "$dir"; done
}

_setup_cleanup() {
    trap '_run_cleanup' EXIT INT TERM
}

# Usage in a command
_setup_cleanup
bg_pid=$!
_cleanup_pids+=("$bg_pid")
tmpdir=$(mktemp -d)
_cleanup_tmpdirs+=("$tmpdir")
```

---

## 9. Word Splitting in Conditionals

Unquoted variable expansion in `[ ]` undergoes word splitting. An empty variable produces zero arguments where one is expected, causing a syntax error.

```bash
local app=$1

[ -z $app ]        # BUG: if app is empty, expands to [ -z ] — missing argument
[ $app = "name" ]  # BUG: if app has spaces, expands to multiple words
```

**Fix**: Always quote variable expansions in `[ ]`:

```bash
[ -z "$app" ]
[ "$app" = "name" ]
```

Use `[[ ]]` (bash extended test) to avoid word splitting entirely — unquoted variables are safe inside `[[ ]]`:

```bash
[[ -z $app ]]
[[ $app = "name" ]]
```

Prefer `[[ ]]` in bash scripts. Use `[ ]` only when POSIX portability is required.

---

## 10. Subshell Variable Scope

Variables assigned inside a subshell (`( )`) or on the right side of a pipe do not propagate to the parent shell.

```bash
# BUG: assignment in subshell — parent never sees it
found=""
( found="yes" )
echo "$found"    # prints empty string

# BUG: while loop right of pipe runs in subshell
count=0
kubectl get pods | while read -r pod; do
    count=$((count + 1))
done
echo "$count"    # prints 0
```

**Fix for pipe + while**: Use process substitution to avoid the subshell:

```bash
count=0
while read -r pod; do
    count=$((count + 1))
done < <(kubectl get pods -n "$ns")
echo "$count"   # correct
```

**Fix for `( )` subshells**: Use command substitution to return values:

```bash
result=$(
    # compute something
    echo "yes"
)
```

---

## Quick Reference

| Gotcha | One-Line Fix |
|--------|-------------|
| `local var=$(cmd)` masks exit codes | Declare `local var` then assign `var=$(cmd)` on separate lines |
| `set -e` not in sourced files | Add `set -e` to every library file |
| `pipefail` breaks grep pipelines | Omit `pipefail`; handle empty grep results explicitly |
| `'\033[1m'` is a literal string | Use `$'\033[1m'` (ANSI-C quoting) for real escape bytes |
| Heredoc ignores color variables | Fix variable quoting with `$'...'`; heredoc then works |
| Multi-result output as string | Use `arr=($(cmd))` and iterate with `"${arr[@]}"` |
| `which` / `type` for dep checks | Use `command -v tool >/dev/null 2>&1` |
| Multiple `trap` calls override | Use one cleanup function registered on EXIT INT TERM |
| Unquoted `[ $var ]` splits words | Always quote: `[ "$var" ]` or use `[[ $var ]]` |
| Pipe right-side loses variables | Use process substitution `< <(cmd)` instead of pipe |
