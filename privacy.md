# Premortem privacy policy

Last updated: December 14, 2026

Premortem is a pair of Atlassian Forge apps: **Premortem for Bitbucket** (a Bitbucket workspace app) and
**Premortem** (a Jira and Confluence site app). They are built by the Premortem developer (GitHub: [Adhvik408](https://github.com/Adhvik408)) as an entry to Atlassian
Codegeist 2026 and are provided free of charge. This policy explains what the apps read, store and send, and why.

Contact: open an issue at https://github.com/Adhvik408/premortem-legal/issues

## What the apps read

When a pull request is opened or updated in a repository where Premortem for Bitbucket is installed, the apps
read, as the app (not as you):

- the pull request's title, branch names, commit hashes and diff, and source files from the repository at the
  base and source commits;
- Jira work items, Jira Service Management requests and Confluence pages linked to that pull request, or named
  in its title or branch.

When you open a Premortem surface yourself (the Jira issue panel, the admin page, Rovo chat or the MCP tools),
the site app may also read the Atlassian Teamwork Graph as you, to find related work items, pull requests and
owners. That data is used only to route the investigation and to cite sources. It is never sent to a model.

## What the apps store

Everything is stored inside Atlassian's Forge platform for your site or workspace (Forge storage, Forge SQL
and Forge Object Store). Nothing is stored on servers we run.

- **Investigation records:** the pull request, commits, experiments run, their measured results, the verdict and
  the evidence the verdict cites (excerpts of code and of linked Jira, JSM and Confluence content).
- **Pairing data:** the Bitbucket workspace and site that are paired, and a shared signing secret.
- **Operational records:** model usage (model, token counts, latency) for cost control, without prompt contents.
- **Atlassian account IDs** of people who start an action (for example a Rovo or MCP request), so the request
  can be run with their permissions. We do not store names, email addresses or profile data.

Records stay until the app is uninstalled. On uninstall, Atlassian deletes the app's Forge storage. Teamwork
Graph documents the app wrote are deleted by Atlassian when the connector is disconnected.

## What leaves Atlassian

To analyse a change, the site app sends **excerpts of the pull request's code and diff, and of linked Jira, JSM
and Confluence content**, to the Anthropic API (Anthropic PBC, United States) under our own API account.

- Secrets that match common credential patterns are removed before sending.
- Teamwork Graph data is never sent.
- Anthropic processes this data under its commercial terms. Under its published policy, Anthropic does not
  train models on API data, keeps API inputs and outputs for a limited period (up to 30 days) and then deletes
  them, and may keep content flagged by its safety systems for longer. See
  [Anthropic's privacy center](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data).

The apps make no other outbound connections except to each other, over signed requests.

## What we do not do

- We do not sell data, show ads or track you across sites.
- We do not use your data to train models.
- The model never decides a verdict. Verdicts come from the experiments the code runs.

## Your choices

- An admin can uninstall either app at any time, which removes its stored data.
- An org admin can disconnect the Teamwork Graph connector in Atlassian Administration.
- To ask what we hold or to request deletion, open an issue at https://github.com/Adhvik408/premortem-legal/issues.
  Do not put personal data in the issue itself; we will reply with a private way to continue.

## Changes

If this policy changes, the new version is published at this address with a new date.
