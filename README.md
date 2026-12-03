# kizano.py-skill

Agent skill for the [kizano](https://github.com/markizano/libkizano.py) Python package. It teaches
agents when and how to use `jira_tool` and `jira_format` as a fallback for Atlassian MCP.

## Install

Install the skill with the [skills CLI](https://github.com/vercel-labs/skills), which copies it into
the skills folder of each agent it supports (OpenCode, Claude Code, Codex, Cursor, and more):

```bash
npx skills add markizano/kizano.py-skill
```

Useful options:

- `--list`: show the skills in this repo before you install.
- `-g`: install for every project on this machine instead of the current one.
- `-a claude-code`: install for one agent only. Repeat `-a` to pick more agents.
- `-y`: skip the prompts, for CI or scripted installs.

Then install the package with `pip install kizano`.

To install by hand instead, clone this repo into your agent's skills directory, for example
`~/.agents/skills/kizano.py-skill`.
