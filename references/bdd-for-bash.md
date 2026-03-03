# BDD Testing for Bash CLI Tools

Sources: k8s-dev-tool BDD test suite (27 scenarios), pytest-bdd documentation, BDD in Action (Smart & Molak)

## Why BDD for Bash

Bash has no native unit test framework. Testing a CLI tool means running the binary and inspecting output — which is exactly what BDD's subprocess-based approach provides. pytest-bdd bridges the gap: Gherkin feature files describe expected behavior in plain language, Python step definitions drive subprocess calls against the real binary.

For a kubectl wrapper like k8s-dev, 27 scenarios run in ~24 seconds and require only Python and the bash script itself. No cluster, no external services, no test doubles.

## Directory Structure

Place all BDD artifacts under `.bdd/` at the project root.

```
.bdd/
  features/
    cli/
      help.feature
      command_routing.feature
      input_validation.feature
  steps/
    cli_steps.py
  interactions/
    cli_runner.py
  support/
    conftest.py
  pytest.ini
  requirements.txt
  .venv/
```

`interactions/` holds the CLI runner — the only place that knows how to invoke the binary. `steps/` holds step definitions organized by domain. `support/conftest.py` holds pytest fixtures.

## CLI Runner Pattern

The interaction layer wraps `subprocess.run`. Keep it as the single entry point for all CLI invocations.

```python
# .bdd/interactions/cli_runner.py

import os
import re
import subprocess
from dataclasses import dataclass
from pathlib import Path


@dataclass
class CLIResult:
    exit_code: int
    stdout: str
    stderr: str

    @property
    def output(self) -> str:
        """Combined stdout + stderr, stripped of ANSI codes."""
        raw = self.stdout + self.stderr
        return re.sub(r"\x1b\[[0-9;]*m", "", raw)


def run_k8s_dev(*args: str, env_overrides: dict | None = None) -> CLIResult:
    project_root = Path(__file__).resolve().parent.parent.parent
    script = project_root / "k8s-dev"

    env = os.environ.copy()
    env.pop("FZF_DEFAULT_OPTS", None)  # prevent user fzf config from interfering
    if env_overrides:
        env.update(env_overrides)

    result = subprocess.run(
        [str(script), *args],
        capture_output=True,
        text=True,
        timeout=10,       # prevents hangs if a command waits for input
        env=env,
    )

    return CLIResult(
        exit_code=result.returncode,
        stdout=result.stdout,
        stderr=result.stderr,
    )
```

**ANSI stripping**: Bash CLIs emit color codes via `echo -e "\033[1m..."`. The `output` property strips them with `\x1b\[[0-9;]*m` so assertions work regardless of terminal color settings.

**Combined output**: The `output` property merges stdout and stderr. Merging lets step definitions assert on either stream without knowing which was used.

**Resolve from project root**: `Path(__file__).resolve().parent.parent.parent` walks up from `interactions/` to the project root, making the runner work regardless of where pytest is invoked from.

## Feature File Categories

Three categories cover the testable surface of a bash CLI that wraps an external tool like kubectl.

### Category 1: Help Output

Verify that documentation is accurate and complete. Catches regressions when commands are added or renamed without updating help text. Test all entry points: no args, `help`, `--help`, `-h`.

```gherkin
Feature: CLI Help and Usage
  As a developer using k8s-dev
  I want clear help output
  So that I can discover available commands

  Scenario: Show help with no arguments
    When I run k8s-dev with no arguments
    Then the exit code should be 0
    And the output should contain "USAGE"
    And the output should contain "DEBUGGING & LOGS"
    And the output should contain "MANAGEMENT"

  Scenario: Help documents NAMESPACE environment variable
    When I run k8s-dev with no arguments
    Then the exit code should be 0
    And the output should contain "NAMESPACE"
    And the output should contain "Set default namespace"

  Scenario: Debug mode does not break help output
    When I run k8s-dev with arguments "help" and K8S_DEV_DEBUG enabled
    Then the exit code should be 0
    And the output should contain "USAGE"
```

### Category 2: Command Routing

Verify that aliases and shortcuts route to the correct command, and that unknown commands produce clear errors. Catches regressions when the case statement is modified.

```gherkin
Feature: Command Routing
  As a developer using k8s-dev
  I want unknown commands to produce clear errors
  So that I know when I mistype a command

  Scenario: Unknown command shows error
    When I run k8s-dev with arguments "nonexistent-command"
    Then the exit code should be 1
    And the output should contain "Unknown command: nonexistent-command"

  Scenario: st shortcut routes to status command
    When I run k8s-dev with arguments "st"
    Then the output should not contain "Unknown command"
    And the output should contain "Pod Status"

  Scenario: ev shortcut routes to events command
    When I run k8s-dev with arguments "ev"
    Then the output should not contain "Unknown command"
    And the output should contain "Events in"
```

The pattern — assert the expected header appears AND assert "Unknown command" does not appear — verifies routing without a live cluster. The command fails when it calls kubectl, but the routing assertion fires first.

### Category 3: Input Validation

Verify that invalid arguments are rejected before any destructive operation runs.

```gherkin
Feature: Input Validation
  As a developer using k8s-dev
  I want invalid input rejected early with clear messages
  So that I don't accidentally misconfigure my cluster

  Scenario: Scale rejects non-numeric replica count
    When I run k8s-dev with arguments "scale myapp abc"
    Then the exit code should be 1
    And the output should contain "must be a positive number"

  Scenario: Scale rejects decimal replica count
    When I run k8s-dev with arguments "scale myapp 2.5"
    Then the exit code should be 1
    And the output should contain "must be a positive number"

  Scenario: Scale shows the invalid value in error message
    When I run k8s-dev with arguments "scale myapp hello"
    Then the exit code should be 1
    And the output should contain "hello"
```

## Testing Without External Dependencies

A kubectl wrapper cannot run most commands without a live cluster. The three feature categories above test behavior that fires before kubectl is invoked.

| What to test | Why it works without a cluster |
|---|---|
| Help output | Printed before any kubectl call |
| Unknown command error | Handled in the case statement |
| Shortcut routing | Header printed before kubectl runs |
| Input validation | Guard clause fires before kubectl |
| Version number | Hardcoded in the script |
| Environment variable docs | Part of help text |

The test does not care that kubectl subsequently fails — the routing assertion has already passed by the time kubectl exits with a connection error.

## Step Definition Patterns

```python
# .bdd/steps/cli_steps.py

import sys
from pathlib import Path

from pytest_bdd import when, then, parsers, scenarios

scenarios("../features/cli/help.feature")
scenarios("../features/cli/command_routing.feature")
scenarios("../features/cli/input_validation.feature")

sys.path.insert(0, str(Path(__file__).resolve().parent.parent / "interactions"))
from cli_runner import run_k8s_dev


@when("I run k8s-dev with no arguments", target_fixture="result")
def run_no_args():
    return run_k8s_dev()


@when(parsers.parse('I run k8s-dev with arguments "{args}"'), target_fixture="result")
def run_with_args(args):
    return run_k8s_dev(*args.split())


@when(
    parsers.parse('I run k8s-dev with arguments "{args}" and K8S_DEV_DEBUG enabled'),
    target_fixture="result",
)
def run_with_args_debug(args):
    return run_k8s_dev(*args.split(), env_overrides={"K8S_DEV_DEBUG": "1"})


@then(parsers.parse("the exit code should be {code:d}"))
def check_exit_code(result, code):
    assert result.exit_code == code, (
        f"Expected exit code {code}, got {result.exit_code}.\nOutput: {result.output}"
    )


@then(parsers.parse('the output should contain "{text}"'))
def check_output_contains(result, text):
    assert text in result.output, (
        f"Expected output to contain '{text}'.\nActual output:\n{result.output}"
    )


@then(parsers.parse('the output should not contain "{text}"'))
def check_output_not_contains(result, text):
    assert text not in result.output, (
        f"Expected output NOT to contain '{text}'.\nActual output:\n{result.output}"
    )
```

Use `target_fixture="result"` on When steps to pass `CLIResult` to Then steps via pytest's fixture injection. Use `parsers.parse(...)` for steps with string parameters — `{code:d}` coerces to int automatically. Include the actual output in assertion failure messages; without it, debugging requires re-running with `-s`. Keep step definitions generic: "the output should contain" works for any text.

## Conftest and Fixtures

The `conftest.py` in `support/` is minimal for CLI testing — the CLI runner handles all setup internally. For scenarios requiring environment isolation (custom kubeconfig, temp HOME), add fixtures using `monkeypatch`:

```python
@pytest.fixture
def isolated_env(tmp_path, monkeypatch):
    monkeypatch.setenv("HOME", str(tmp_path))
    return tmp_path
```

### PEP 668 Workaround

Modern Linux distributions (Ubuntu 23.04+, Debian 12+) prevent `pip install` into the system Python. Create a virtualenv manually:

```bash
cd .bdd
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Add `.venv/` to `.gitignore`. The `requirements.txt` needs only `pytest>=8.0` and `pytest-bdd>=7.0`.

## Scenario Outline for Input Validation

Use `Scenario Outline` with an `Examples` table for exhaustive input validation. This makes the full set of invalid inputs visible at a glance and avoids repeating identical scenario structure.

```gherkin
Scenario Outline: Scale rejects invalid replica counts
  When I run k8s-dev with arguments "scale myapp <value>"
  Then the exit code should be 1
  And the output should contain "must be a positive number"

  Examples:
    | value | reason              |
    | abc   | non-numeric         |
    | 2.5   | decimal             |
    | -3    | negative            |
    | 1e5   | scientific notation |
    | +5    | plus-prefixed       |
    | 10abc | mixed               |
    | @#$   | special characters  |
```

The `reason` column is documentation only — pytest-bdd ignores unreferenced columns. Reserve individual `Scenario` blocks for cases with distinct assertions, such as verifying the invalid value appears in the error message.

## TTY Considerations

`subprocess.run` with `capture_output=True` provides no TTY. Two consequences:

**fzf exits immediately**: When the CLI calls fzf and no TTY is present, fzf exits with a non-zero code immediately. This is the desired behavior — commands that would normally prompt interactively fail fast instead of blocking the test run.

**bash `select` exits on empty stdin**: The bash `select` builtin reads from stdin (which is empty) and exits. Design interactive fallbacks to fail gracefully when stdin is not a terminal.

Do not test interactive selection behavior in BDD tests. Test only non-interactive paths. To verify a command routes correctly without triggering interactive selection, pass a required argument so the command skips the interactive path:

```gherkin
# Passes app name — skips interactive namespace/pod selection
Scenario: Scale rejects non-numeric replica count
  When I run k8s-dev with arguments "scale myapp abc"
  Then the exit code should be 1
```

## Running Tests

```bash
cd .bdd && python3 -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt
python -m pytest -v          # all tests
python -m pytest -v -k "help"  # single feature
```

### pytest.ini

```ini
[pytest]
testpaths = .
bdd_features_base_dir = features/
python_files = steps/*.py
python_classes =
python_functions = test_*
```

`bdd_features_base_dir = features/` sets the base path for `scenarios()` calls. The path `"../features/cli/help.feature"` in step files resolves correctly when pytest runs from `.bdd/`.

### Interpreting Failures

A failing scenario shows the step that failed and the assertion message, which includes the actual CLI output:

```
FAILED features/cli/input_validation.feature::Scale rejects decimal replica count
  AssertionError: Expected exit code 1, got 0.
  Output: Scaling myapp to 2.5 replicas...
```

A failure in input validation with exit code 0 means the guard clause is missing or the regex does not match the input. Fix the bash validation logic, not the test.
