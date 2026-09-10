# Weekly Meetings

A record is written every week answering three questions: what was done, what comes next, and what is blocking. The project is carried out individually, so this page replaces a spoken stand-up and is written rather than discussed.

Entries are listed with the most recent first.

---

## Week 10 — 9 September 2026

Written the day after the sprint review date, which is itself the entry.

**What was done**

- Reorganised the repository: each app now owns its templates and its tests, `config` holds configuration only, the landing page moved to a new `pages` app, and the video tooling moved to `tools/`.
- Replaced five duplicated test factories with one shared `testing/factories.py`, and the repeated company lookup in three views with a single manager method.
- Served the whole interface in Spanish, closing UR04, the last unstarted requirement of the sprint.
- Found and fixed a bug outside the sprint scope: an approval was applied whatever status the company held, so posting straight to that address could approve a company that had been rejected or suspended.
- Ran the suite green against PostgreSQL 17 through continuous integration: 179 tests, up from 80 at the end of Sprint 1.
- Wrote the [Sprint 2 Review](Sprint-2-Review) and this sprint's retrospective.

**What comes next**

- Produce the Sprint 2 mockups and record the deliverable video, which are sections 2 and 4 of Deliverable 2.
- Export the three architecture diagrams to PNG and attach them to the wiki.
- Close the twenty-two Sprint 2 issues against the commit and the test that verify each one.

**What is blocking**

- Docker's engine returned an internal error for every API call on this machine, so the test database was unreachable and nothing could be verified locally. Continuous integration was the only thing that ran the suite. It passed, but the sprint closed with a single point of verification and that was not a choice.
- Primary research still has not started. Third sprint carried.

---

## Week 9 — 2 to 8 September 2026

**What was done**

- Built the Sprint 2 features in one pass: product registration with a generated passport code, the company's own product list with its status filter and its search, the passport edit that leaves the code alone, the downloadable QR image, and the public verification page with its three verdicts.
- Wrote a test for each acceptance criterion, including the time bounds UR06, FR24 and DBR10 state.
- Drew the deployment, component and data models required by Deliverable 2, section 1.
- Fixed a bug found by reading the rendered body of a passing test: a comment written across two lines is not stripped by Django and was being served to visitors as text. Added a check over every template so it cannot recur silently.

**What comes next**

- Close UR04, the interface in Spanish, which is the only requirement of the sprint still unstarted.
- Reorganise the repository before it grows any further.

**What is blocking**

- The sprint review is on 8 September and UR04 has not been started, so the sprint will close late.

---

## Weeks 7 and 8 — 19 August to 1 September 2026

**What was done**

Nothing. No commit was made in either week.

This entry is written rather than omitted because the gap is the fact worth recording: the sprint ran for four weeks and the work landed in two of them. It is the same pattern the [Sprint 1 retrospective](Retrospectives) said to stop, carried into a second sprint.

**What comes next**

- The Sprint 2 features, which at this point have not been started.

**What is blocking**

- Nothing external. The time was available and was not used.

---

## Week 6 — 12 to 18 August 2026

**What was done**

- Replaced the claim that the audit trail was immutable with something true: every record is signed with a key the database does not hold, and each one carries the signature of the one before it, so a rewrite invalidates a signature and a deletion breaks the chain. Neither is prevented; both are detectable.
- Added `verify_integrity`, a command that walks every chain and names the first record that does not hold up, and corrected the documentation that had overstated the guarantee.
- Raised FR56 for the limit that remains: the head of the chain has to be published somewhere the operator does not control. Assigned to Sprint 4.
- Licensed the project under AGPL-3.0 and wrote the reasoning into the README.
- Rebuilt the deliverable video from a script rather than by hand.

**What comes next**

- Start the Sprint 2 features.

**What is blocking**

- Primary research still has not started.

---

## Week 5 — 5 to 11 August 2026

**What was done**

- Published the fourteen documentation pages to the wiki and recorded the seventy-seven requirements as issues in the backlog, one per requirement, with acceptance criteria written for the eighteen in Sprint 1.
- Wrote the elevator pitch.
- Built the Django application: the project skeleton, the whole domain model across five apps, and the views, forms and templates for the eighteen Sprint 1 requirements.
- Wrote eighty tests, one or more per acceptance criterion, and ran them against PostgreSQL.
- Closed the eighteen Sprint 1 issues, each with the commit and the test that verifies it.
- Held the Sprint 1 review and wrote the retrospective. See [Sprint 1 Review](Sprint-1-Review).

**What comes next**

- Run the producer interviews and the buyer survey on the [Problem Validation](Problem-Validation) page.
- Start Sprint 2: product registration, passport codes and QR, and the public verification page.
- Add continuous integration so the test suite runs on every push rather than only when I remember.

**What is blocking**

- Primary research still has not started. It has been on the plan since week 4 and did not move, so the four assumptions behind the product are still untested. Nothing in the code depends on it, which is exactly why it keeps being postponed, and it is the item most likely to invalidate work already done.
- Weeks 1 to 3 of this page are still empty and were not written at the time.

---

## Week 4 — 29 July to 4 August 2026

**What was done**

- Reviewed the hackathon prototype that OriginPass is based on and extracted the domain: actors, state machines and business rules.
- Decided the architecture for the Django rebuild: no blockchain, with the guarantee met by server-side hashing and append-only records.
- Decided to restore the chain of custody, which existed in the first prototype and was dropped in the second for time.
- Wrote the product vision, the product vision board, the requirements specification, the MoSCoW prioritisation and the Deliverable 1 document.
- Set up the repository and the wiki structure.

**What comes next**

- Register the repository link and the product vision board link in the teams spreadsheet.
- Record the Must requirements as issues in the GitHub Backlog with acceptance criteria.
- Run the producer interviews and the buyer survey defined on the [Problem Validation](Problem-Validation) page.
- Record the Deliverable 1 video.
- Scaffold the Django project and the data model.

**What is blocking**

- Deliverable 1 is due on 6 August and the artefacts from earlier weeks were not recorded as they were produced, so several are being written at once. The cause was leaving documentation until the code direction was settled. The fix is to write each artefact in the week it belongs to rather than in a batch.
- Primary research has not started, so the assumptions on the Problem Validation page are still untested.

---

## Week 3 — 22 to 28 July 2026

*To be completed.*

**What was done**

**What comes next**

**What is blocking**

---

## Week 2 — 15 to 21 July 2026

*To be completed.*

**What was done**

**What comes next**

**What is blocking**

---

## Week 1 — 14 July 2026

*To be completed.* Course presentation, pedagogical agreement, team definition and first discussion of the product vision.
