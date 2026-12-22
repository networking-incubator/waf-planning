# WAF planning

Issues, epics and milestones for the Web Application Firewall (WAF) projects in
this organization. This repository holds no product code. Planning lives in one
place because a GitHub milestone cannot span repositories.

| Repository | What it is |
|---|---|
| [coraza-kubernetes-operator](https://github.com/networking-incubator/coraza-kubernetes-operator) | WAF for Kubernetes Gateways |
| [coraza-rs](https://github.com/networking-incubator/coraza-rs) | OWASP Coraza WAF components in Rust |

## How work is organized

- **[Milestones](https://github.com/networking-incubator/waf-planning/milestones)**
  group the work planned for a release.
- **[Epics](https://github.com/networking-incubator/waf-planning/issues?q=is%3Aissue+is%3Aopen+type%3AEpic)**
  are issues of type `Epic`. Their tasks are sub-issues.
- **Issues without a milestone** are not accepted yet.

## Reporting a bug or asking for a feature

Users: open the issue in the repository of the affected project. Maintainers
transfer it here once it is accepted, and the old link redirects.

Maintainers: open planning issues here, with the
[issue form](https://github.com/networking-incubator/waf-planning/issues/new/choose).
Start the title with the impacted projects, for example `cko: summary` or
`cko, coraza-rs: summary`. See [AGENTS.md](AGENTS.md) for all the rules.

Do not report security vulnerabilities in public issues. Report them privately to
[coraza-kubernetes-operator](https://github.com/networking-incubator/coraza-kubernetes-operator/security/advisories/new)
or [coraza-rs](https://github.com/networking-incubator/coraza-rs/security/advisories/new).

## Triage

A [workflow](.github/workflows/issue-management.yml) keeps these labels up to
date:

| Label | Meaning |
|---|---|
| `triage/needs-triage` | No milestone yet, waiting for a maintainer |
| `triage/needs-information` | Set by a maintainer: more information or discussion is needed |
| `triage/accepted` | Has a milestone |
| `triage/declined` | Set by a maintainer: the workflow removes the milestone and closes the issue |
| `tshirt-size/needs-sizing` | Accepted, but not sized yet |
| `project/*` | The projects named in the title |
| `project/missing` | The title does not start with a known project |

To accept an issue, set its milestone. The label follows.

## Closing issues from a pull request

Pull requests live in the project repositories, so use the full reference:

```text
Resolves networking-incubator/waf-planning#123
```
