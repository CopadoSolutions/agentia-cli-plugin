---
name: agentia
description: Use when working with Agentia or Copado CICD, Robotic Testing, AI, pipelines, user stories, commits, promotions, deployments, jobs, environments, credentials, or data templates.
---

<!-- Agentia managed skill file: agentia setup skills -->

# Agentia CLI

Use Agentia to manage Copado work items. Prefer registered Agentia MCP tools; otherwise use the CLI with `--json`.

Authentication must be configured before operational commands. Never print credentials, tokens, or unmasked environment variables.

## Project-local state

- Canonical project state lives under `.copado/agentia/` (`config.json`, `config.user.json`, Apex failure caches, and related files). Writes always go there.
- Project-root discovery walks upward for `.copado/agentia/` or `.git` (legacy `.agentia/` is still accepted as a marker). Prefer creating/using `.copado/agentia/` in new work.
- The first `cicd` command (and MCP start) moves a leftover `.agentia/` tree into `.copado/agentia/` when safe. Reads still fall back to the same relative path under `.agentia/` only when the `.copado/agentia/` file is missing. Do not write new state under `.agentia/`.
- Root `.agentia_quality_gates.sh` / `.agentia_quality_gates.cmd` and global `~/.config/agentia-cli/` are unchanged.

## Copado workflow

Start with `agentia cicd workflow get --json` and honor its value (`local`, `cloud`, or unset).

- **Local:** `list → get → work set → (implement & git commit) → test → publish → submit [--done|--deploy]`
- **Cloud:** `list → get → cloud set → (implement locally and push to the source org) → cloud commit → cloud promote [--deploy]`

Read records before changing them and use IDs returned by Copado. Activate the story (`work set` locally or `cloud set` for cloud) before coding on that path; use one story per feature branch for local Git work. Keep the working tree clean for lifecycle commands, and confirm promotion/deployment intent before `done`.

## Agent Skills

Use the applicable installed domain skill for detailed instructions:

- `agentia-cicd`: Copado stories, commits, publish, submit, done, promotions, jobs, Functions, Job Templates, git-hosted extensions, environments, credentials, projects, repositories, pipelines, Org Intelligence metadata explore, metadata index and dependency, Slack notification configure, and data.
- `agentia-testing`: Copado Robotic Testing operations.
- `agentia-ai`: Copado AI operations.
- `agentia-adv`: advanced pipeline workflows.

Project-specific instructions take precedence over managed Agentia skills. Refresh managed skills with `agentia setup skills update`; do not hand-edit managed files.

For CLI upgrades, use `agentia update --check` (or `--check --json` for automation). Self-update runs `npm install --global` only from a global npm install; other layouts need `--force` or the manual npm command printed on failure. Behind TLS-inspecting proxies, the CLI merges the OS trust store on first outbound request; use `NODE_EXTRA_CA_CERTS=/path/to/corp-ca.pem` when the root is not in the OS store, or set `AGENTIA_TLS_SYSTEM_CA=false` to disable automatic merging. `agentia update` retries the version check through `npm view` so npm `cafile`/proxy settings apply. After a successful update, the CLI repairs Agentia Git excludes (global `core.excludesFile` for `.copado/`, with `.git/info/exclude` fallback) when applicable and warns about outdated MCP *config* entries, legacy `AGENTS.md` sections, and missing Salesforce tooling. Use `agentia setup doctor` for a read-only report, or run the focused commands (`setup mcp`, `setup gitignore`, `setup quality-gates`, `setup agents-md --yes`) instead of the full interactive `agentia setup` wizard when automating. Run `agentia setup skills update` in each project for managed skills, and reload Agentia MCP in your IDE when the CLI warns that older MCP *server processes* are still running, or when an Agentia MCP tool result ends with a notice that a newer version is installed (`--no-refresh` skips the automatic project refresh).
