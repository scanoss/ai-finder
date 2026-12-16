# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.5.1] - 2026-12-16

### Deprecated
- AI-Finder is deprecated in favour of `scanoss-cli ai-usage`; see MIGRATION.md.
  Installed versions keep working, but no new detections will be added.

## [0.5.0] - 2026-10-28

### Removed
- **Python 3.9 is no longer supported.** It reached end of life in October 2025.
  AI-Finder now requires Python 3.10 or later.

### Added
- MCP servers and clients are detected and identified against the knowledge base:
  in MCP client configs (Claude Desktop, `.mcp.json`, VS Code, Cursor, Cline,
  Windsurf), in code built on the MCP SDKs, and in code that launches a server with
  `npx`, `uvx`, `pipx` or `docker`. Each one is reported with its package URL,
  transport and the file and line it came from. Environment variables, launch
  arguments and URL credentials are never copied into the output.
- SDK imports are resolved through the knowledge base to the package that provides
  them, so `import strands` is reported as `strands-agents`.
- CycloneDX, SPDX 2.3 and SPDX 3.0 output records every place a component was found
  (`evidence.occurrences` in CycloneDX) and carries MCP properties.
- The bundled knowledge base now lists 212 SDKs, verified against PyPI, npm and the
  other package registries, and 2,456 MCP servers from the official MCP Registry.
- `scripts/seed_catalog/` rebuilds the SDK and MCP lists from the registries and
  reports drift.
- A CI check fails the build if proprietary model signature or calibration files are
  committed (see CONTRIBUTING.md).

### Changed
- `ai-finder kb update` now removes SDK and MCP server entries that the remote
  knowledge base no longer lists.
- README and PyPI page rewritten; they now state the exact-matching limitation.

### Fixed
- The scan never passed the knowledge base to the detectors, so SDK and MCP
  identification ran only against built-in lists; MCP configs were only counted.
- A project scan reached only 9 of the 12 model formats: JAX/Flax (`.msgpack`),
  MXNet (`.params`), PaddlePaddle (`.pdparams`, `.pdmodel`, `.pdopt`) and `.pickle`
  files were never discovered. The MXNet and JAX checks now require the real file
  header and structure, so other files with those extensions are not reported.

### Security
- `anyio` bumped to 4.14.2 (CVE-2026-63374), `urllib3` to 2.8.0 and `certifi` to
  2026.10.23, which fixes the advisory about emSign root CAs with compromised
  intermediate keys.

## [0.4.0] - 2026-08-17

### Added
- Model weight files are identified by content hash. A file's SHA-256 is looked up
  in a new `model_files` table and resolved to a purl, license and organization.
  This is what makes generically named files identifiable at all: 57% of real
  weight-file basenames are generic (`pytorch_model.bin`, `model.safetensors`) and
  99% for sharded safetensors, so no substring of
  `model-00003-of-00026.safetensors` can ever match a model name. Filename
  matching remains the fallback when a hash misses.
- `ai-finder scan` computes a streaming SHA-256 over each discovered model file.
  On by default; `--no-model-hash` skips it and falls back to filename matching.
  The cost is disk-bound, so the opt-out is worth having on large local model
  directories.
- CycloneDX, SPDX 2.3 and SPDX 3.0 output carries the file digest and the
  hash-resolved purl.
- The model seed carries eleven fields per model instead of six. `format`,
  `quantization`, `task`, `base_model_purl`, `source_url` and
  `architecture_family` already existed as columns and were silently dropped on
  seeding.
- A file hash claimed by more than one model is disclosed rather than resolved
  silently. A base model and its quantization legitimately share the shards
  quantization left untouched, so one digest can belong to several repos, and no
  amount of hashing can tell them apart. `ModelEnrichment` gains
  `candidate_purls`, the full candidate list ordered oldest registration first
  (`None` when the hash is unambiguous).
- The candidate set is carried in every output format. `identify --format json`
  reports it as `candidate_models` and the text output prints the ordered list;
  CycloneDX 1.6 uses an `ai-finder:model:candidate_purls` property, SPDX 2.3 a
  `candidate_purls` part in the package comment, and SPDX 3.0 an
  `ai-finder:model:candidate_purls=` comment. Disclosure is additive — the
  asserted purl is unchanged and an unambiguous hit emits nothing new.
- `models.repo_created_at` records the repository registration date from the
  seed (migration `v004`). Named separately from `models.created_at`, which is
  the row-insertion audit stamp.

### Changed
- On a multi-candidate hash the asserted purl is now the earliest-registered
  repository — the presumed original that was later forked or re-uploaded —
  rather than the alphabetically lowest, which made the answer an accident of
  naming. Ordering is deterministic: dated candidates before undated, oldest
  first, purl to break ties. The pick is a selection rule, not a confidence
  claim. A seed carrying no registration dates behaves exactly as before.
- Opening an existing knowledge base runs any pending migrations. Previously
  only a freshly created database was migrated, so a KB from an earlier release
  kept its old schema indefinitely and newer lookups silently fell back to
  filename matching.
- `seed.db` is no longer committed. It is built during the release from the seed
  JSONs, verified against them, and shipped in the wheel; the JSONs are not
  shipped. A source checkout builds it on demand. This removes the drift risk
  between the JSONs and a stale committed binary.

### Fixed
- `ai-finder kb update` no longer fails against a remote that does not publish
  file hashes. Previously a missing `model_files.json` aborted the sync.
- Migrations are now crash-atomic. `schema.sql` and the `v002` migration each
  ran as a series of autocommitted statements, so an interrupted run could leave
  a database with columns applied but the version unchanged. `ALTER TABLE ADD
  COLUMN` has no `IF NOT EXISTS` form, so the retry then failed with `duplicate
  column name` on every subsequent open. Both now run as a single transaction
  and roll back cleanly.
- A database with tables but no version stamp is now identified by the schema it
  actually has, rather than assumed to be the oldest shape and walked forward
  through migrations whose columns may already exist.
- Enrichment no longer writes to a database that is not a knowledge base. Since
  opening a KB now migrates it, `--kb-path` pointed at an unrelated SQLite file
  would have created the full KB schema in it. The path is probed first and left
  untouched unless it really is a KB.
- Registration dates are validated on the way in, from both the bundled seed and
  a remote sync. `repo_created_at` is compared as a string, which is only
  chronological while every value shares one format; a timezone offset, an epoch
  integer or an empty string would each have sorted wrongly and changed which
  repository was asserted. Non-canonical values are normalised where they denote
  the same instant and dropped to NULL otherwise, which sorts last and never
  wins the pick.

### Upgrading
- If you ran `ai-finder kb update` against a remote already advertising seed
  version 6 while on 0.3.9, your local KB recorded that version without the file
  hashes, and a later update will see no work to do. Run
  `ai-finder kb update --force` once to pull them.

## [0.3.9] - 2026-07-07

### Fixed
- Semantic detectors were never run. The scanner wired only the per-language SDK detectors; `AgentDetector`, `ToolsDetector`, `RAGDetector`, and `DatasetDetector` were exported but never instantiated, so a project's agents, tools, embeddings, and datasets were never detected. They now run on every source file alongside the SDK detector.
- `@tool` false positive: the tool detector matched `@tool` anywhere on a line, so a docstring or comment mentioning `@tool` was reported as a tool. The decorator pattern is now anchored to the start of the (optionally indented) line.

### Added
- Strands agent detection: `from strands import Agent` / `strands.Agent` are recognized (joining langchain, crewai, autogen, and langgraph), without counting tool-only imports as agents.

## [0.3.8] - 2026-05-29

### Fixed
- `python-tlsh` moved from hard dependencies to the optional `[fuzzy]` extra. `osslili` treats TLSH as optional and degrades gracefully without it, so forcing the install was unnecessary. This unblocks Windows users who lack a C compiler (MSVC / Build Tools).

## [0.3.7] - 2026-05-06

### Added
- Seed entries for vector databases (ChromaDB, Pinecone, Weaviate, Qdrant, Milvus, FAISS, LanceDB), AI safety (Guardrails AI, NeMo Guardrails, LLM Guard, AIProxyGuard), speech/audio (OpenAI Whisper, Faster Whisper, ElevenLabs, Bark), observability (Tavily, LangSmith, W&B, MLflow, Accelerate, Datasets), and additional agent frameworks (Strands, CrewAI, AutoGen). SDK seed grows from 119 to 150.

### Fixed
- The package README on PyPI was a one-paragraph stub. Replaced with the full project description so the PyPI page matches the GitHub one.

## [0.3.6] - 2026-05-06

### Changed
- Expanded the bundled model seed from 5 to 706 entries.

## [0.3.5] - 2026-05-05

### Fixed
- Telemetry was disabled in the 0.3.4 wheel because the build-time substitution rewrote every occurrence of `__TELEMETRY_INGEST_KEY__` in `telemetry.py`, including the literal in the placeholder check that detects un-substituted source installs. The substitution is now line-anchored to the `_INGEST_KEY = "..."` assignment, and the workflow asserts post-substitution that the placeholder constant is intact.

## [0.3.4] - 2026-05-04

### Fixed
- Telemetry was silently a no-op for PyPI installs: the wheel build never substituted the `__TELEMETRY_INGEST_KEY__` placeholder (the substitution step lived in the deleted `build-binaries.yml`), and `ptelemetry` was not declared as a runtime dependency. The release pipeline now substitutes the placeholder before building the wheel, and `ptelemetry>=0.2.2` is a runtime dep. Tests added for every documented opt-out path.

## [0.3.3] - 2026-05-04

### Fixed
- Telemetry events were being sent to the `ptelemetry` SDK's default endpoint (`producttelemetry.com`) instead of `telemetry.scanoss.com`. The client now passes `api_url` explicitly.

## [0.3.2] - 2026-04-30

### Changed
- Consolidated the previously separate `ai-finder`, `ai-finder-kb`, and `ai-finder-scanner` distributions into a single `ai-finder` PyPI package. The Python module names (`ai_finder_cli`, `ai_finder_kb`, `ai_finder_scanner`) are unchanged, so existing imports continue to work.
- Release pipeline now publishes to TestPyPI on tag push; PyPI publish is a manual `workflow_dispatch` (`Promote to PyPI`) that pulls the artifacts from the GitHub Release.

### Removed
- Standalone binary builds for macOS, Linux, and Windows. The project now ships exclusively via PyPI (`pip install ai-finder`). Removed `.github/workflows/build-binaries.yml` and the `ai-finder.spec` PyInstaller config.

## [0.2.1] - 2026-04-08

### Changed
- Upgraded ptelemetry SDK to 0.2.0 for improved telemetry reliability

### Added
- **Anonymous telemetry** for product improvement (enabled by default)
  - Tracks command usage, success/failure, duration, and error diagnostics
  - Discrete events for funnel analysis (format, enrichment, findings, errors)
  - Granular error classification (file_not_found, network_error, etc.)
  - No file paths, scan targets, or PII collected
  - Opt-out via `--no-telemetry` flag, `AI_FINDER_TELEMETRY=0`, `DO_NOT_TRACK=1`, or config file
  - Config file location: `~/.ai-finder/config.json` with `{"telemetry": false}`
- Customer journey documentation for funnel building
- Telemetry documentation (`docs/TELEMETRY.md`) explaining what is tracked and why

## [0.2.0] - 2026-04-08

### Added
- KB enrichment with live API fallback (HuggingFace, PyPI, npm)
- Component relationship graph with tree-sitter analysis
- SBOM dependency tracking (dependsOn/contains relationships)
- Data flow tracking for AI component outputs

## [1.0.0] - YYYY-MM-DD

### Added
- Initial release
- Core functionality
- Documentation
- Tests

[Unreleased]: https://github.com/scanoss/ai-finder/compare/v0.4.0...HEAD
[0.4.0]: https://github.com/scanoss/ai-finder/compare/v0.3.9...v0.4.0
[0.2.1]: https://github.com/scanoss/ai-finder/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/scanoss/ai-finder/releases/tag/v0.2.0
