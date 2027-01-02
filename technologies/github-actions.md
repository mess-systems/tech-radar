# GitHub Actions

| Category | Ring | Kind |
|---|---|---|
| [`sdlc`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Trial](../README.md#rings) | Product |

## What it is

CI/CD service built into GitHub that runs workflows defined in `.github/workflows`. Proprietary hosted service; the runner is open source. Official documentation: [GitHub Actions documentation](https://docs.github.com/en/actions).

## Why mess.systems uses it

Checks on pull requests of repositories hosted on GitHub. The company Skills repository runs `mess-skills validate`, `mess-skills report`, Gitleaks and report-only skill scanners in GitHub Actions. The [`adlc-app-pipeline`](https://github.com/mess-systems/blueprints/tree/main/adlc-app-pipeline) blueprint lists GitHub Actions for CI and notes that it has no radar card yet.

Trial: used for repositories on GitHub. Forgejo Actions stays the CI default for internal repositories, as recorded on the [Actions Runner Controller](actions-runner-controller.md) card.

## Alternatives considered

Forgejo Actions, GitLab CI, [Jenkins](jenkins.md).

## Where it applies

- [Capability codes: `ci`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`ci`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | [`adlc-app-pipeline`](https://github.com/mess-systems/blueprints/tree/main/adlc-app-pipeline), [`sdlc-ci-runners`](https://github.com/mess-systems/blueprints/tree/main/sdlc-ci-runners) |

## Review trigger

A decision on CI for GitHub repositories, a change of GitHub Actions pricing or terms, or the result of the self-hosted runner pilot.

## History

| Date | Ring | Change |
|---|---|---|
| 2027-01-02 | Trial | Initial entry for CI of GitHub repositories, including the company Skills repository. |
