# Project Plan

## Metadata
| Key | Value |
| --- | --- |
| ID | PP-001 |
| CrossReference | [BC-001], [SA-001], [MIL-001], [MIL-002], [MIL-003], [MIL-004], [MIL-005] |
| Language | en |
| Domain | education |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-11-04 | Deprecated | Jens Tirsvad Nielsen | S01 (AI as stand-in) | Initial version | [4cd695e] |
| 2026-11-04 | Deprecated | Jens Tirsvad Nielsen | S01 (AI as stand-in) | Accepted on RC-003 (Go)<br>Mode: autonomous, not independent | [4cd695e] |
| 2026-11-16 | Accepted | Jens Tirsvad Nielsen | AI as stand-in for S01 | Added the baseline gateway MIL-005 with its schedule row, scope coverage, dependency, risk and Gantt entries; linked the milestones of MIL-001 to MIL-004 on the git host; recorded the move of the end date, the domain and the live-site rule in the Planning Assumptions and Open Issues; set the domain to education; reviewed in autonomous mode, not independent | [92d923f] |

---

## Purpose

Schedule the four phases (and, since the baseline gateway, a fifth) that deliver the Instagram follower bot within the Business Case constraints (Python 3.13 or newer, one branch and pull request per milestone). The fifth gateway, the framework baseline ([MIL-005]), brings the finished project to the common baseline of the framework.

## Planning Assumptions

- Week 1 starts 2026-11-04 and the plan ends by 2026-11-07 (source: the user prompt asks for milestones with a branch each; the dates are the AI proposal accepted by S01 in chat).
- The baseline gateway MIL-005 starts 2026-11-16 and ends 2026-11-23, one week (source: [BC-001], Constraints). It brings the finished project to the baseline of the framework, a decision of S01. The decision dates of the earlier gateways stay as they were, so the end date of the plan moves from 2026-11-07 to 2026-11-23.
- For MIL-005 S01 has authorised the assistant to commit, push, open the pull request and merge it, and the review is done by an AI stand-in for S01 (source: [BC-001], Constraints and Risks).
- One phase per day; each phase is one branch and one pull request (source: [BC-001] Constraints).
- Tasks are plain technical tasks (`No` in the use-case column): the assignment is a single goal whose steps the lecture gives, so no separate use case or user story is modelled.

## Gateway Schedule

| Gateway | Document | Window | Decision date | Owner | Stories | Main deliverable | Milestone |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Project setup | [MIL-001] | 2026-11-04 | 2026-11-04 | S01 | none (technical tasks) | Config, tooling, README skeleton, repo metadata | [Milestone 326] |
| Follower bot | [MIL-002] | 2026-11-05 | 2026-11-05 | S01 | none (technical tasks) | InstaFollower bot, tests, Doxygen comments | [Milestone 327] |
| README and screenshots | [MIL-003] | 2026-11-06 | 2026-11-06 | S01 | none (technical tasks) | README with run/test steps and 5 screenshots | [Milestone 328] |
| Wiki | [MIL-004] | 2026-11-07 | 2026-11-07 | S01 | none (technical tasks) | Wiki in en, da, ms with screenshots | [Milestone 329] |
| Framework baseline | [MIL-005] | 2026-11-16 to 2026-11-23 | 2026-11-23 | S01 | none (technical tasks) | Branch `mil-005-framework-baseline` merged: the adopted framework release, the README, licence and project URL metadata, `.editorconfig`, `.env.example`, the traceability matrix and review records | [Milestone 571] |

```plantuml
@startgantt
Project starts 2026-11-04
[Project setup] starts 2026-11-04 and ends 2026-11-04
[Follower bot] starts 2026-11-05 and ends 2026-11-05
[README and screenshots] starts 2026-11-06 and ends 2026-11-06
[Wiki] starts 2026-11-07 and ends 2026-11-07
[MIL-001 Go/No-Go] happens 2026-11-04
[MIL-002 Go/No-Go] happens 2026-11-05
[MIL-003 Go/No-Go] happens 2026-11-06
[MIL-004 Go/No-Go] happens 2026-11-07
[Framework baseline] starts 2026-11-16 and ends 2026-11-23
[MIL-005 Go/No-Go] happens 2026-11-23
@endgantt
```

## Scope Coverage

| Business Case scope item | Gateway |
| --- | --- |
| Python 3.13, venv, pyproject, .gitignore, Doxyfile | [MIL-001] |
| Git host description and topics | [MIL-001] |
| Selenium bot, pytest tests, Doxygen comments | [MIL-002] |
| README and screenshots | [MIL-003] |
| Wiki in en, da, ms | [MIL-004] |
| The baseline: framework release, README, licence and project URL metadata, editor settings, environment template, traceability matrix, review records (objective 8) | MIL-005 |

## Dependencies

```
MIL-001 → MIL-002 → MIL-003 → MIL-004 → MIL-005
```

A No-Go on a phase stops the later phases until it is fixed and re-reviewed, and each later date moves by the days lost. S01 decides any move of the end date 2026-11-07.

## Plan Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Share-a-Naan needs the owner login for screenshots (Business Case risk: layout or login differs from the lecture) | MIL-003 and MIL-004 blocked | Stop and report; resume when credentials are provided in the environment |
| The wiki is not enabled on the host | Wiki not visible | Check at MIL-004 and report |
| The git host token lacks a scope (Business Case risk: token handling) | Metadata or issues fail | Report which call failed; never print the token |
| A continuous integration (CI) check fails on the pull request of MIL-005 | The merge is delayed past 2026-11-23 | The failure is fixed on the same branch and the checks run again; after three failed rounds on one cause the work stops and S01 decides (trace: success criterion 6 of [BC-001]) |

## Open Issues

- The `origin` path is `Tirsvad-Udemy-100-days-of-code/052-instagram-followers`; the prompt names `Tirsvad-Udemy-100_days_of_code`. The existing `origin` is used unless the user says otherwise.
- Share-a-Naan selectors are unknown until the page is inspected; locators are verified in MIL-002 and MIL-003.
- Domain: since [MIL-005] the plan, the Business Case and the baseline milestone have the domain `education`. The other documents (Stakeholder Analysis, Domain Dictionary, milestones MIL-001 to MIL-004 and the review records RC-001 to RC-010) keep the domain `it` they were accepted with; they are not changed by the baseline, and a change of their domain would need a new review of each. The project has no Architecture Decision Record.
- Live services: running the bot opens the mock service Share-a-Naan in Chrome and signs in with an account of the reader; automating a third-party service may violate its terms of use and the followers of an account are other people's profiles, so the reader checks the terms first. MIL-005 opens no web page, starts no browser, signs in to no site, follows no account and runs no container; the tests use fakes.
- The repository also has the open issues #12 (validate the README against the framework check, MIL-003) and #23 (framework submodule URL in lowercase); the pull request of MIL-005 delivers both and closes them.

---

[BC-001]: ./business-case.md
[SA-001]: ./stakeholder-analysis.md
[MIL-001]: ./milestones/mil-001-project-setup.md
[MIL-002]: ./milestones/mil-002-follower-bot.md
[MIL-003]: ./milestones/mil-003-readme-and-screenshots.md
[MIL-004]: ./milestones/mil-004-wiki.md
[4cd695e]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/052-instagram-followers/commit/4cd695e8db91dd3f01f69e097cdf02098de2c144
[Milestone 326]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/052-instagram-followers/milestone/326
[Milestone 327]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/052-instagram-followers/milestone/327
[Milestone 328]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/052-instagram-followers/milestone/328
[Milestone 329]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/052-instagram-followers/milestone/329
[MIL-005]: ./milestones/mil-005-framework-baseline.md
[Milestone 571]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/052-instagram-followers/milestone/571
[92d923f]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/052-instagram-followers/commit/92d923f719c33d98cdacf666c9a029cd9a6f5e23
