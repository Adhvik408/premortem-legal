# Premortem privacy policy

Last updated: December 15, 2026

Premortem is a pair of Atlassian Forge apps: **Premortem for Bitbucket** (a Bitbucket workspace app) and
**Premortem** (a Jira and Confluence site app). They are built by the Premortem developer (GitHub: [Adhvik408](https://github.com/Adhvik408)) as an entry to Atlassian
Codegeist 2026 and are provided free of charge. This policy explains what the apps read, store and send, and why.

Contact: open an issue at https://github.com/Adhvik408/premortem-legal/issues

## What the apps read

When a pull request is opened or updated in a repository where Premortem for Bitbucket is installed, the apps
read, as the app (not as you):

- the pull request's title, description, branch names, commit hashes and diff, and source files from the
  repository at the
  base and source commits, including the repository's `premortem.yml`;
- Jira work items and Jira Service Management requests named in the pull request's title or branch, and the
  work items directly linked to them;
- Jira work items and Jira Service Management requests that carry the Jira labels or components the
  repository's `premortem.yml` names;
- the last few comments on each of those work items;
- Confluence pages linked from those work items (in their web links, descriptions or comments), and Confluence
  pages that carry the Confluence labels the repository's `premortem.yml` names.

When you open the Premortem panel on a Jira work item, or a Jira admin presses **Sync context** on the admin page,
the site app may also read the Atlassian Teamwork Graph as you, to find related work items, pull requests,
deployments and owning teams, and read a work item's parent, child work items and issue links from Jira as you.
That data is used only to route the investigation and to cite sources. It is never sent to a model.

When you ask Premortem to extract invariants from a Confluence page (the page's Premortem action, or Rovo), the
site app reads that page as you, so it can only read a page you can view.

## What the apps store

Everything is stored inside Atlassian's Forge platform for your site or workspace (Forge storage, Forge SQL
and Forge Object Store). Nothing is stored on servers we run.

- **Investigation records:** the pull request, commits, experiments run, their measured results, the verdict and
  the evidence the verdict cites (excerpts of code and of linked Jira, JSM and Confluence content). Quoted Jira,
  JSM and Confluence text can contain people's names as written there; a mention of a person is not stored by name.
- **Repository copies:** Premortem for Bitbucket caches the source files and folder listings it reads at the base
  and source commits for 30 days, so a run can resume without reading them again. Investigation records include
  the system map read from the base commit's `premortem.yml` (system names, file paths and settings).
- **Run progress:** while an investigation runs, a working copy of it, including the text sent to the model and
  the model's replies, so an interrupted run can resume. The model text is removed from it when the run
  finishes; a run that never finishes keeps it with the other records.
- **Invariant library:** rules proposed from Confluence pages, each with the line of text it came from and a link
  to its page, and, once an admin approves or rejects it, that admin's Atlassian account ID and the time. If an
  admin later retires an approved rule (it stays listed but is no longer checked), that admin's Atlassian account
  ID and the time are kept as well.
- **Cached Teamwork Graph facts:** for a work item whose Premortem panel someone opened, or that a Jira admin
  synced from the admin page, the related work items, pull requests, deployments and owning teams the graph
  returned, and the parent, child and linked work items Jira returned to that person, kept for 14 days. They are
  used to route investigations and cite sources, and are never sent to a model. Investigation records keep no
  account ID from them. A run uses the other facts only while it is in progress, and its stored report keeps a
  fact only if the report's explanation cites it.
- **Pairing data:** the Bitbucket workspace and site that are paired, and a shared signing secret.
- **Operational records:** model usage (model, token counts, latency) for cost control, without prompt contents.
- **Atlassian account IDs:** of the person whose Premortem panel or Sync context read the Teamwork Graph, and of
  a work item's assignee and reporter from the Teamwork Graph, cached for 14 days; of the Jira admin who approves,
  rejects or retires an invariant; and of the admin who presses Set up demo. A request to extract invariants is
  run with the requester's permissions, and their ID is not stored. To report these IDs to Atlassian (below), the
  site app keeps a list of the account IDs it has stored, and where, until the account is closed or the app is
  uninstalled. We do not collect names, email addresses or profile data about people.
  Only the Jira and Confluence site app keeps account IDs; Premortem for Bitbucket removes them from the
  reports it stores and posts. Once a day the site app reports the account IDs it holds to Atlassian, as
  Atlassian asks apps to, and when an account has been closed it deletes or overwrites that ID wherever
  the app stored it.

Records stay until the app is uninstalled, and some expire sooner: cached Teamwork Graph facts after 14 days, run
working copies too large for a database row (kept in Object Store) and cached repository files after 30 days, and
the reports Premortem for Bitbucket keeps for its pull request panel after 120 days. On uninstall, Atlassian
deletes the app's Forge storage. Teamwork Graph documents the app wrote are deleted by Atlassian when the
connector is disconnected.

## Where results appear

Results stay inside your Atlassian products:

- On the pull request: a comment, a Code Insights report and the Premortem panel (Premortem for Bitbucket).
- On each Jira work item the pull request names: a short comment with the verdict and a summary of the
  experiments (no excerpts of Jira, JSM or Confluence content), and the Premortem panel. The panel shows a
  report's cited Jira, JSM and Confluence sources, its explanation and the pull request's title only to people who
  can view every source it cites (a failed rule from the invariant library is still named with the Confluence
  page it came from). It does not check access to the Bitbucket repository: anyone who can view the work item
  sees the pull request's number, link and commits and the experiments' results, including the values used and
  the files whose changes a control run reverted.
- If an org admin connects Premortem's Teamwork Graph connector, the site app writes one document to the
  Teamwork Graph after each completed investigation of a change that `premortem.yml` covers, linked to the
  work items the pull request names. It holds the verdict, a summary of the experiments, the commits and links to
  the pull request and work items (no model explanation, no excerpts and no source titles). Everyone on the site
  can see it.
- If an admin presses **Set up demo** on the admin page, the site app creates demo work items, an optional
  JSM request and optional Confluence pages in the projects and space the admin chooses. Pressing it again
  restores that demo content; it never deletes anything.
- If someone presses **Open fix PR** on a pull request's Premortem panel, Premortem for Bitbucket creates a
  branch, one commit and a pull request in that repository **as that person**, with their own Bitbucket
  permissions. The commit changes only the settings files the verified fix names.

## What leaves Atlassian

To analyse a change, the site app sends **excerpts of the pull request's code and diff, and of the Jira, JSM and
Confluence content found as described above**, to the Anthropic API (Anthropic PBC, United States) under our own API account.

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
