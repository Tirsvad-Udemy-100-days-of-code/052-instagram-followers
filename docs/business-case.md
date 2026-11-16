# Business Case

## Metadata
| Key | Value |
| --- | --- |
| ID | BC-001 |
| CrossReference | [SA-001], [PP-001], [MIL-005] |
| Language | en |
| Domain | education |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-11-04 | Deprecated | Jens Tirsvad Nielsen | S01 (AI as stand-in) | Initial version | [4cd695e] |
| 2026-11-04 | Deprecated | Jens Tirsvad Nielsen | S01 (AI as stand-in) | Accepted on RC-001 (Go)<br>Mode: autonomous, not independent | [4cd695e] |
| 2026-11-16 | Accepted | Jens Tirsvad Nielsen | AI as stand-in for S01 | Added objective 8, success criterion 6, a scope item, an out-of-scope item, two risks and a constraint for the baseline milestone MIL-005; set the domain to education; reviewed in autonomous mode, not independent | [92d923f] |

---

## Executive Summary

Day 52 of Udemy's "100 Days of Code: The Complete Python Pro Bootcamp" asks the course participant to build an Instagram follower bot with Selenium. The bot logs in, opens a target account, scrolls its followers list and follows each follower. This project delivers that assignment as a readable, runnable, tested Python repository against the Share-a-Naan mock service, with a README and a three-language wiki (English, Danish, Bahasa Malaysia) that explain what each lecture step teaches.

## Methodological and Standards Foundation

The project follows the software quality assurance (SQA) and quality control (QC) framework mounted at `framework/`: artifacts are reviewed against their QC checklists, and quality criteria are tagged with ISO/IEC 25010:2023 characteristics. Code is structured by Clean Architecture and reviewed against `QC-PY-001` (Python).

## Problem Statement

- The assignment is described only as lecture prose; there is no tested, documented reference solution to compare against.
- Following accounts by hand does not scale, and automating it against the real Instagram risks an account ban and breaks when XPaths change.
- Course solutions shared online often lack tests, setup instructions and an explanation of what was learned.

## Business Opportunity

A small, well-documented repository helps the participant prove the skill, helps other course participants compare solutions, and gives GitHub visitors an example of a Selenium bot that is testable and safe to run against a mock service.

## Objectives

1. Deliver the `InstaFollower` class with `login()`, `find_followers()` and `follow()` as the assignment names them.
2. Run safely against the Share-a-Naan mock; the real Instagram is out of the default path.
3. Keep all constants in `constants.py` and all secrets out of the repository.
4. Test the logic with pytest without a live browser or network.
5. Document run and test instructions, including a local `.venv`, in the README.
6. Publish a wiki in English, Danish and Bahasa Malaysia, with a screenshot per lecture step and a note on what each step teaches.
7. Set a repository description and topics on the git host.
8. Bring the finished project to the common baseline of the framework: the adopted framework release, a README that lists only the documents of the repository and names the terms-of-use caveat, licence and project URL metadata, the editor settings of the baseline and an `.env.example` that also names the settings of the program ([MIL-005]).

## Scope

### In Scope

- Python 3.13 or newer, `venv`, `pyproject.toml`, Python `.gitignore`.
- Selenium bot for the Share-a-Naan mock (login, cookie/pop-up dismissal, follower modal scroll, follow with ElementClickIntercepted handling).
- pytest unit tests with a fake driver; Doxygen comments and a `Doxyfile`.
- README from the framework template; wiki in `en`, `da`, `ms`; screenshots per lecture step.
- Git host metadata (description, topics) and one pull request per milestone.
- The baseline milestone [MIL-005]: the framework release, the README without the private framework files in its appendix, licence and project URL metadata, `.editorconfig`, `.env.example`, review records and an updated traceability matrix. It changes no behaviour of the program.

### Out of Scope

- Running the bot against the real Instagram, or any evasion of bot detection.
- Committing, printing or testing the contents of `.env` (tokens are for the maintainer's own use).
- Packaging for PyPI; any runtime dependency other than Selenium.
- Any change to `src/`, `tests/`, the workflow files or the wiki pages in the baseline milestone [MIL-005]. That milestone starts no browser, opens no web page, signs in to no site, follows no account and runs no container; the tests use fakes.

## Expected Benefits

### Tangible Benefits

- A runnable solution with passing tests and documented set-up.
- A wiki in three languages with one screenshot per lecture step.

### Intangible Benefits

- Practice with Selenium, XPath, exceptions and a class-based design.
- A reusable pattern for later bootcamp days.

## Strategic Alignment

The repository belongs to the Tirsvad-Udemy-100-days-of-code collection and shows consistent use of the SQA and QC framework on a small project.

## Success Criteria

| # | Criterion | Target | Measure |
| --- | --- | --- | --- |
| 1 | Unit tests pass | 100 % of tests green | `pytest` exit code 0 |
| 2 | Wiki completeness | 3 languages with the same page set | file listing in `docs/wiki/` |
| 3 | Lecture-step screenshots | one per step 1 to 5 in README and wiki | image files referenced |
| 4 | Secrets in repository | 0 | scan for token values |
| 5 | Runtime dependencies | only `selenium` | `pyproject.toml` |
| 6 | The baseline milestone is done (objective 8) | `framework/scripts/check-readme.sh`, `check-languages.sh` and `check-editorconfig.sh` exit with code 0, `python -m pytest` passes, 100 % of the continuous integration (CI) checks of the pull request of [MIL-005] pass | The script exit codes and the pull request status on the git host |

## Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Share-a-Naan page layout differs from the lecture | Locators fail | Keep locators in `constants.py`; use `contains()` and `text()` |
| Login to the mock needs credentials the AI does not have | Screenshots cannot be captured | Credentials come from environment variables; capture screenshots of the public pages and mark what needs the owner's login |
| Token leaks into history | Security incident | `.env` in `.gitignore`; never read into code; stop on any exposure |
| GUI test takes the host desktop | Disturbs the user | Run the browser headless or in a container, as `gui-testing.md` says |
| Automating a third-party service can break its terms of use, and the followers of an account are other people's profiles | The reader's account may be blocked or limited, and other people are affected | The README and the wiki say so in a neutral note; the mock service Share-a-Naan is the supported target and the real Instagram is out of scope; the reader reads the terms before running the bot |
| The documents of the baseline milestone [MIL-005] change documents that were accepted earlier, and an AI stand-in for S01 reviews them | A defect is missed because the review is not independent | Every review record of the baseline says `Mode: autonomous, not independent`, `src/` and `tests/` are not changed, the tests run before and after, and the end-of-run summary lists the reviews for challenge |

## Assumptions

- The Product Owner (S01) is also developer and reviewer, and reaches the other stakeholders.
- The git host accepts the token in `.env` for the repository and its wiki.
- Python 3.13 or newer is installed locally.

## Constraints

- Python 3.13 or newer; `venv`; `pytest`; constants in `constants.py`; `pyproject.toml`.
- Layout `src/`, `tests/`, `docs/`.
- Product Owner (PO) language English and PO domain education (it was IT until [MIL-005]; the documents that [MIL-005] does not change keep the domain `it`, see the Open Issues of [PP-001]).
- One branch and pull request per milestone.
- The baseline milestone [MIL-005] starts 2026-11-16 and is finished within one week, by 2026-11-23. For that milestone only, an AI stand-in for S01 reviews and accepts the changed documents.

## Cost–Benefit Assessment

| Costs | Benefits |
| --- | --- |
| Qualitative: a few hours of the participant's time and AI assistance; no licence cost. | Qualitative: a documented, tested learning artifact that other participants and visitors can reuse. |

## Stakeholders

| Stakeholder ID (SA) | Interest in this project |
| --- | --- |
| S01 | Owns the product, builds it and reviews it |
| S02 | Wants readable, runnable code and run instructions |
| S03 | Wants a clear description, topics and README, with no runtime dependencies |

## Recommendation

Proceed — the scope is small, the risk is contained by the mock service, and the deliverable is verifiable.

---

[SA-001]: ./stakeholder-analysis.md
[4cd695e]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/052-instagram-followers/commit/4cd695e8db91dd3f01f69e097cdf02098de2c144
[PP-001]: ./project-plan.md
[MIL-005]: ./milestones/mil-005-framework-baseline.md
[92d923f]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/052-instagram-followers/commit/92d923f719c33d98cdacf666c9a029cd9a6f5e23
