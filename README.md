# Semgrep Static Analysis

Static analysis of a Node.js application (`server_1.js`) using [Semgrep](https://semgrep.dev/), combining the community `p/owasp-top-ten` ruleset with custom rules, and integrated into a Jenkins pipeline.

## Contents

- `server_1.js` - the analyzed Node.js application.
- `my-rules.yaml` - custom Semgrep rules:
  - `custom-node-exec-injection` - unsafe `child_process.exec()` calls with non-literal commands (CWE-78).
  - `custom-prototype-pollution-loop` - unsanitized object merge loops (CWE-1321).
- `Jenkinsfile` - Jenkins pipeline that runs Semgrep in a Docker container.
- `test_results_1.json` - scan results from the initial run.
- `test_results_2.json` - scan results from the follow-up run.

## Running locally

```bash
semgrep scan \
  --config p/owasp-top-ten \
  --config my-rules.yaml \
  --metrics=off \
  --json -o semgrep-report.json \
  server_1.js
```

## CI/CD

The `Jenkinsfile` runs Semgrep in the `semgrep/semgrep` Docker image with both the `p/owasp-top-ten` ruleset and `my-rules.yaml`:

- Findings mark the build as **UNSTABLE** (exit code 1).
- Semgrep errors fail the build.
- The JSON report `semgrep-report.json` is archived as a build artifact.

## Results

| File | Description |
|------|-------------|
| `test_results_1.json` | Initial scan results |
| `test_results_2.json` | Follow-up scan results |

## Requirements

- [Semgrep](https://semgrep.dev/docs/getting-started/) or Docker
- Jenkins with the Docker Pipeline plugin
