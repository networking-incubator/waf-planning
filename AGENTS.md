# AGENTS.md

This file provides guidance to coding agents (Claude Code, CodeRabbit and others) and people working in this repository. `CLAUDE.md` imports it.

## What this repository is

Issues, epics and milestones for the WAF projects. There is no product code here: code changes and their pull requests go to the project repositories.

**This repository is public.** Never put a vulnerability, a reproducer for one, or content from a private repository in an issue here. Report vulnerabilities privately, as the README explains.

## Opening an issue

1. **Search first**, closed issues included: `gh issue list -R networking-incubator/waf-planning --state all --search "<words>"`.
2. **Title:** `<project>[, <project>]: <summary>`, for example `cko: publish the Helm chart to GHCR` or `cko, coraza-rs: report the rule that blocked a request`.
3. **Body:** the sections below. The issue form asks for the same ones.

```markdown
## What?

What changes, or what is wrong. For a bug, the steps to reproduce it.

## Why?

The problem this solves, and for whom.

## How does it impact?

What changes for users, APIs, upgrades, performance or security, in each project.

## Projects impacted

- cko
- coraza-rs

## Done when

Optional. How we know the work is finished.
```

Create it with:

```bash
gh issue create -R networking-incubator/waf-planning --title "cko: <summary>" --body-file <file>
```

Add `--type` (`Bug`, `Feature`, `Task`, `Spike` or `Epic`), and `--parent <epic number>` when it belongs to an epic.

Do not set a milestone unless a maintainer asked for it: a milestone means the issue is accepted.

### Projects

| In the title | Label | Repository |
|---|---|---|
| `cko` or `coraza-kubernetes-operator` | `project/cko` | `networking-incubator/coraza-kubernetes-operator` |
| `coraza-rs` | `project/coraza-rs` | `networking-incubator/coraza-rs` |

Every name before the colon must be in this table. Otherwise the issue gets `project/missing` until the title is fixed. Commit-style titles such as `fix(helm): ...` are not valid here.

To add a project, change this table, the list in `.github/workflows/issue-management.yml`, the options in `.github/ISSUE_TEMPLATE/planning.yml`, and create the label.

## Labels

`.github/workflows/issue-management.yml` owns the `project/*` and `triage/*` labels and corrects manual changes on the next issue event:

- Change `project/*` by editing the title.
- Accept an issue by setting its milestone.
- Set `triage/needs-information` or `triage/declined` by hand. `triage/declined` removes the milestone and closes the issue.

Set `area/*` and `tshirt-size/*` by hand. Use labels that exist (`gh label list`); do not invent new ones.

## Epics

- An epic is an issue of type `Epic`, with the same title and body rules. Its tasks are sub-issues, not a checklist in the body.
- Put an epic and its tasks in the same milestone when they ship together.
- Before you close an epic, move its open sub-issues to another one.

## References

- In an issue here, `#123` means this repository. Write `networking-incubator/<repository>#123` for anything else.
- In a pull request of a project repository, write `Resolves networking-incubator/waf-planning#123`.
- Put rule operators and directives such as `@rx` in code spans, so GitHub does not notify users with those names.

## Transferring an issue from a project repository

1. Transfer it: `gh issue transfer <number> networking-incubator/waf-planning -R networking-incubator/<repository>`.
2. Wait until the old URL redirects. The transfer finishes in the background, and changes to sub-issues fail until then.
3. Fix the title so that it starts with the project.
4. Check the parent, and `#123` references in the body: GitHub misses some when it rewrites them, for example inside bold text.

Transfer issues one at a time. GitHub drops labels that do not exist here, and milestones whose name and due date do not match one here.

## Rules for agents

- Read an issue's comments before you change or close it. They often hold the current state.
- Do not post comments, close issues, or change milestones unless a maintainer asked for it.
- Do not change many issues at once without showing the list to a maintainer first.
- Report honestly: say what you did not check.

## Changing this repository

- Every change goes through a pull request. Commits follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/), and are signed and signed off (`git commit -s -S`), without a `Co-authored-by` trailer for an AI agent.
- Pin actions to a full commit SHA. The repository only allows listed actions, so a new one also needs a settings change.
- Check workflow changes with `actionlint` and `zizmor .`. The `zizmor` check is required to merge.
