# Agentia plugin for Claude Code

Salesforce developers can take AI-assisted changes through their Copado pipeline without leaving Claude Code. Describe what you need in plain language, and Claude runs the matching Agentia CLI commands on your Copado records, so Copado stays the system of record.

Agentia teaches Claude Code how to operate Copado from your terminal with the Agentia CLI. It adds skills that Claude loads when your request matches them:

| Skill              | Use it for                                                                                                                                                                                                                          |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `agentia`          | Route a Copado or Agentia request to the domain skill below                                                                                                                                                                         |
| `agentia-cicd`     | Copado CICD: user stories, commits, cloud commit and promote, local quality gates, publish and submit, promotions and merge conflicts, job executions, Functions, Job Templates, extensions, environments, credentials, pipelines, Slack notifications, release data templates; Org Intelligence (read Salesforce metadata in a sandbox or developer org); Copado metadata dependency list |
| `agentia-adv`      | Copado Pipelines Advanced: organizations, deployments, components, and deployment jobs                                                                                                                                              |
| `agentia-testing`  | Copado Robotic Testing: projects, robots, jobs, builds, schedules, data tables, variables, browser testing, Robot Framework runs, and QWeb and QForce keyword guidance                                                              |
| `agentia-ai`       | Copado AI agents and the interactive help agent: Plan, Build, Test, Release, Operate, Knowledge, and orchestrate, with workspace, user story, and Salesforce org context                                                            |

The skills tell Claude which Agentia commands to run, in what order, and which IDs to read first. You still install and authenticate the Agentia CLI yourself.

## What the plugin contains

The plugin ships Markdown skill files only. It has no MCP server, hooks, slash commands, scripts, or binaries, and it does not collect or send any data itself.

When a skill applies, Claude runs `agentia` commands on your machine through its normal shell tool, so Claude Code asks for your permission as it does for any other command. Those commands call the Copado services your Agentia credentials point to:

- The Copado CICD gateway for your region, for `agentia cicd` commands, including Org Intelligence (`agentia cicd metadata`)
- Copado Pipelines Advanced, for `agentia adv` commands
- Copado Robotic Testing, for `agentia testing` commands
- Copado AI, for `agentia ai` commands and `agentia help-agent` (the help agent signs in with your CICD credentials, not your AI credentials)

The skills tell Claude to read records before changing them, to use `--json` for results it parses, to confirm the target and your intent before destructive actions such as deletes or cancelling jobs, and never to print API keys, personal access tokens, or other secrets.

If Agentia MCP tools are already available in your Claude Code session, the skills prefer those tools for the same operations. This plugin does not install that MCP server.

## Requirements

- A Copado account with access to the products you want to use: CICD, Pipelines Advanced, Robotic Testing, or AI
- Node.js 22.22.2 or later, and npm
- The Agentia CLI, installed and authenticated. The plugin version matches the CLI release its skills were taken from, so use that CLI version or later.

Install the CLI:

```sh
npm install -g @copado/agentia-cli
```

## Install

In Claude Code, add the [GitHub repository](https://github.com/CopadoSolutions/agentia-cli-plugin) as a marketplace and install the plugin:

```text
/plugin marketplace add CopadoSolutions/agentia-cli-plugin
/plugin install agentia@agentia
```

Run `/plugin` to confirm that `agentia` is enabled and lists `agentia`, `agentia-cicd`, `agentia-adv`, `agentia-testing`, and `agentia-ai`.

The plugin replaces `agentia setup skills create --target claude`. If you already ran that command in a project, Claude sees two copies of each skill. Remove the copies under `.claude/skills/agentia*` in that project, or don't enable the plugin there.

## Troubleshooting

- **Claude says `agentia` is not found.** Install the CLI as shown above and make sure the npm global bin folder is on your `PATH`.
- **Commands fail with an authentication error.** To see which credential is missing, run `agentia auth get --cicd --json` (CICD and the help agent), `agentia auth get --crt --json` (Robotic Testing), `agentia auth get --ai --json` (AI agents), or `agentia adv auth status --json` (Pipelines Advanced). Then set it with `agentia auth set`.
- **A skill does not load.** Run `/plugin`, check that `agentia` is enabled, and run `/reload-plugins`. Mention Copado or Agentia in your request so Claude picks the right skill.
- **The CLI warns that an update is available.** Run `agentia update`, then update the plugin with `/plugin marketplace update agentia`. The CLI may suggest `agentia setup skills update`. You only need that for projects that use CLI-managed skills, not for this plugin.

## License

This plugin is released under the [MIT License](LICENSE).

## Documentation and support

- Copado developer documentation: https://developer.copado.com/docs
- Copado: https://www.copado.com
