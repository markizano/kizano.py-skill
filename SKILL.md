---
name: kizano
description: Read and update Jira issues with the kizano package's jira_tool command. Use when
  Atlassian MCP tools are unavailable or keep failing and a Jira read, comment, transition or
  attachment is still needed, or when your instructions name jira_tool.
---

# kizano

The `kizano` Python package installs `jira_tool`, a direct Jira Cloud REST client, and
`jira_format`, which renders its output as text for people. Full reference:
[jira_tool](https://github.com/markizano/libkizano.py/wiki/jira_tool) and
[jira_format](https://github.com/markizano/libkizano.py/wiki/jira_format).

## When to use it

- Use the Atlassian MCP tools when they work.
- Use `jira_tool` when MCP isn't available, still fails after one retry, or your instructions
  name `jira_tool`.
- Change only the tickets your instructions name, in the ways they describe.

## Check the setup

~~~bash
jira_tool --help
~~~

If the command isn't found, `jira_tool` isn't installed. Install it with `pip install kizano`
(Python 3.12 or later) only if your instructions allow installs; otherwise report it.

`jira_tool` reads `ATLASSIAN_BASE_URL`, `ATLASSIAN_EMAIL` and `ATLASSIAN_API_KEY`. Never print,
echo or log their values. If they're missing, every command exits `2` and names the missing ones.

## Commands

Run each command on its own. None of them needs a pipe or a redirect.

| Task | Command |
|---|---|
| Read an issue as JSON | `jira_tool get KIZANO-123` |
| Move to a status | `jira_tool transition KIZANO-123 "Ready for Review"` |
| Add a comment | `jira_tool comment KIZANO-123 report.md` |
| Upload files | `jira_tool attach KIZANO-123 run.log` |
| Download every attachment | `jira_tool download KIZANO-123 -o attachments` |
| Download one attachment | `jira_tool download KIZANO-123 --name run.log -o run.log` |

- Every command prints JSON to stdout. Read the result from the command's output.
- `get` prints the key, summary, status, issue type, parent, active sprint, `agent_model`,
  `agent_effort`, assignee, reporter, labels, description, links, comments, attachments and
  subtasks (in key order). Unset values read `N/A`.
- `transition` takes the target status name, ignoring case, not the transition name.
- `comment` takes a Markdown file and converts it to Jira wiki markup. Write the file with your
  file tools first.
- `download` never overwrites a file unless you add `--force`.
- `jira_format` is for people at a terminal. Read the JSON from `get` instead.

## When a command fails

- Exit `2`: missing environment variables or bad arguments. Fix the arguments, or report the
  missing variables.
- Exit `1` with `HTTP 401` or `HTTP 403`: the credentials or permissions are wrong. Report it;
  don't retry.
- Exit `1` with `HTTP 404`: the key is wrong or hidden from this account. Check the key.
- Exit `1` with `can't move from ... available statuses: ...`: use a listed status only if your
  instructions allow it; otherwise report it.
- Exit `1` with `HTTP 0`: no response arrived (network or DNS). Retry once, then report it.

`transition` to the status the issue already has exits `0`, so it's safe to retry.
