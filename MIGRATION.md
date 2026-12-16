# Migrating from ai-finder to scanoss-cli ai-usage

ai-finder is deprecated. Its replacement is the `ai-usage` command of
[scanoss-cli](https://github.com/scanoss/scanoss-cli). This guide maps
ai-finder 0.5.0 to `scanoss-cli ai-usage` (v0.32.2 or later).

The main difference: ai-finder lists the AI a project *imports or declares*;
`ai-usage` reports where the code *calls* AI, and what each call does.

## Install and run

| | ai-finder | scanoss-cli |
|---|---|---|
| Install | `pip install ai-finder` | a binary from the [releases page](https://github.com/scanoss/scanoss-cli/releases), `go install github.com/scanoss/scanoss.go/cmd/scanoss-cli@latest`, or the `ghcr.io/scanoss/scanoss` image |
| Account | none | a SCANOSS API key (`--api-key` or `SCANOSS_API_KEY`); the detection rules are downloaded with it, verified and cached |
| Scan, JSON | `ai-finder scan . -f json -o ai.json` | `scanoss-cli ai-usage . -o ai.json` |
| Scan, AI-BOM | `ai-finder scan . -f cyclonedx -o aibom.json` | `scanoss-cli ai-usage . -f cyclonedx -o aibom.json` |
| Fail a build | not available | `--fail-on high` exits with code 2 on a finding of that risk or higher |
| Test files | no option | skipped unless `--include-tests` |

## Output formats

| ai-finder `-f` | ai-usage `-f` |
|---|---|
| `json` | `raw` (default), see the shape below |
| `cyclonedx` (CycloneDX 1.6) | `cyclonedx` or `aibom` (CycloneDX 1.7) |
| `spdx` (2.3 or 3.0) | not available |
| `text` summary | not available |

In the raw output, findings are under `ai_usage.findings[]`. Each one has
`rule_id`, `category`, `file`, `line`, `reachability`, an `entry_point` when
reachable, and its details in `metadata.ai` (`risk`, `owasp`, `cwe`, `model`,
`provider`, `mcp`, `verdict`). `ai_usage.summary` counts them by category and
by risk.

## Findings

| ai-finder `type` | ai-usage | Notes |
|---|---|---|
| `sdk_usage` | `model_usage` | One finding per AI SDK call, with the model and provider. An import alone is not reported. |
| `model_file` | `model_load` for code that loads a model | `model_load` flags loads that can run code (`torch.load` without `weights_only=True`, `pickle`, `trust_remote_code=True`). Model files themselves are not identified. |
| `mcp_server` (from client configs) | `mcp_server` | Same config formats, plus Zed. Each launched npm or PyPI package gets a verdict: malicious, vulnerable, clean or unknown. |
| `tool` | `agent_tool` | Reported when an agent tool reaches a dangerous call, not for every tool definition. |
| — | `prompt_flow` | New: LLM output that reaches a shell, `eval`/`exec` or SQL (OWASP LLM05), across files. |
| `manifest_dep` | not reported | |
| `mcp_client`, `mcp_server` in code | `mcp_server` | MCP servers the code launches (`npx`, `uvx`, `pipx`, `docker`, ...), connects to or defines with an MCP SDK or agent framework. A URL shows only its host and known path words; other segments appear as `***`. |
| `agent`, `embedding`, `vector_store`, `prompt`, `guardrail`, `dataset`, `ai_component` | not reported as such | Their SDK calls appear as `model_usage` where a rule covers them. |

## What is new

- **Reachability.** Each finding says whether it runs from an entry point (a
  web route, a CLI command, `main`) and names that entry point.
- **Risk.** Every finding carries `critical`, `high`, `medium`, `low` or `info`,
  an OWASP LLM Top 10 category and CWE ids.
- **MCP verdicts.** Launched MCP packages are checked against SCANOSS
  vulnerability and malware data.

## Not covered yet

- Languages: `ai-usage` reads Python, JavaScript and TypeScript, plus MCP
  client configs. ai-finder also read imports in Go, Rust, Java, Kotlin, Scala,
  Ruby, PHP, C#, C/C++ and Swift.
- AI dependencies declared in manifests (`requirements.txt`, `package.json`,
  `pom.xml` and the rest).
- Model file identification (`ai-finder identify`).
- SPDX output.

ai-finder releases stay on PyPI, so pinned installs keep working.
