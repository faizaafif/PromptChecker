# PromptCheck

PromptCheck is a lightweight, extensible toolkit for running repeatable prompt tests against AI model providers. You describe prompts and expected responses in YAML, and PromptCheck runs them, evaluates the responses and reports the results.

## Features
- Define prompt test suites in YAML
- Run a suite against one provider, or compare several providers on the same tests
- Test against a local Ollama model, or a mock provider that needs no network
- Check responses with four built-in evaluators
- Write JSON and self-contained HTML reports

## Requirements
- Python 3.13+
- [Ollama](https://ollama.com), only if you want to test against a real local model

## Installation (development)
From the repo root, create and activate a virtual environment:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

On macOS or Linux, activate it with `source .venv/bin/activate` instead.

Then install PromptCheck with its development dependencies:

```powershell
python -m pip install -e ".[dev]"
```

The `dev` extra includes everything the Ollama provider needs. To use Ollama without the test tools, install `".[ollama]"` instead.

## Usage
Installing PromptCheck also adds a `promptcheck` command, so `promptcheck run ...` works the same as `python -m promptcheck run ...` while the environment is active.

### Run a suite
```powershell
python -m promptcheck run examples/basic-suite.yaml
```

Example output:

```
Suite: basic-suite
Provider: mock
Total: 1  Passed: 1  Failed: 0  Errors: 0
Duration: 0.0001s
  [PASS] greet
```

### Compare providers
```powershell
python -m promptcheck compare examples/compare-suite.yaml
```

Example output:

```
Suite: compare-models
Providers compared: 2
Total duration: 0.0001s

--- Provider: mock ---
  Total: 2  Passed: 2  Failed: 0  Errors: 0
  [PASS] greeting
  [PASS] french-translation

--- Provider: mock ---
  Total: 2  Passed: 2  Failed: 0  Errors: 0
  [PASS] greeting
  [PASS] french-translation
```

### Write reports
Both `run` and `compare` accept `--report` for JSON and `--html` for HTML. You can use either or both:

```powershell
python -m promptcheck run examples/basic-suite.yaml --report reports/result.json --html reports/result.html
```

### Exit codes
| Code | Meaning |
| --- | --- |
| `0` | All tests passed |
| `1` | A test failed or errored, or the run or a report could not be completed |
| `2` | The suite file was not found or failed validation, or the command-line arguments were invalid |

## Suite format
### Single provider (`run`)
```yaml
suite_name: "basic-suite"
provider:
  name: "mock"
  config:
    responses:
      hello: "Hello world"
tests:
  - name: "greet"
    prompt: "hello"
    expect:
      evaluator: "exact_match"
      value: "Hello world"
```

### Multiple providers (`compare`)
Use a `providers` list with at least two entries in place of `provider`. The `tests` section is the same. See [examples/compare-suite.yaml](examples/compare-suite.yaml) for a complete file.

```yaml
providers:
  - name: "mock"
    config:
      responses:
        hello: "Hello world"
  - name: "ollama"
    config:
      model: "llama3.2"
```

## Evaluators
All evaluators are case-sensitive.

- `exact_match`: passes if the response exactly equals the expected value
- `contains`: passes if the expected value appears anywhere in the response
- `starts_with`: passes if the response starts with the expected value
- `regex_match`: passes if the expected regular expression matches anywhere in the response

## Providers
### `mock`
Returns fixed responses from the `responses` mapping in the suite. It gives the same result every time and uses no network.

### `ollama`
Sends prompts to a running Ollama server. The model must already be available there, for example through `ollama pull llama3.2`.

| Setting | Required | Default |
| --- | --- | --- |
| `model` | Yes | |
| `base_url` | No | `http://localhost:11434` |
| `timeout` | No | `30` (seconds) |

Real models can answer the same prompt differently each time, so `contains`, `starts_with` or `regex_match` usually suit them better than `exact_match`.

## Tests
```powershell
python -m pytest -v
```

The tests use mocked HTTP, so they don't need Ollama.

## License
[MIT](LICENSE)
