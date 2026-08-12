# Retrospectives

One entry per sprint, answering three questions:

- **Continue** — practices that worked and are worth keeping
- **Start** — improvements to the process
- **Stop** — problems and bottlenecks to remove

---

## Sprint 1 — 15 July to 11 August 2026

Eighteen of eighteen committed requirements delivered, verified by eighty automated tests. The detail is on the [Sprint 1 Review](Sprint-1-Review) page.

**Continue**

- Deriving requirements from the product rather than from a required count. The specification ended up covering the whole product, and the required minimum was passed without padding.
- Checking the Must set against available hours before committing to it. That check changed the plan, which is what a check is for.
- Writing a test for each acceptance criterion instead of clicking through the application. At the end of the sprint the question "is this done" had an answer that did not depend on my memory, and the time bounds the requirements state were measured rather than assumed.
- Taking the business rules from the prototype contracts rather than rewriting them from the requirement text. They had already been thought through once, and porting them was faster and produced fewer gaps than starting from prose.

**Start**

- Writing each artefact in the week it belongs to. Batching a sprint's documentation into its final days is what made this sprint tight.
- Recording the reason for a scope decision next to the decision itself, so that a choice made in August can still be explained in November.
- Treating primary research as scheduled work with a date, not as something to fit in around the code. It was on the plan for four weeks and did not happen, because nothing forced it to.

**Stop**

- Leaving the whole sprint's code to the final days. Every requirement was delivered, but the schedule left no room for anything to go wrong, and the risk was carried rather than managed.
- Postponing decisions that block other work. The database engine, the styling approach and the scope of the first migration were all settled on the last day; each of them could have been settled in week one at no cost.
- Filling tracking pages retroactively. Weeks 1 to 3 of the [Weekly Meetings](Weekly-Meetings) page are still empty because the entries were not written as the weeks passed, and what happened in them is now harder to reconstruct honestly than it would have been to record.

**Carried into the next sprint**

- Run the producer interviews and the buyer survey. This is the largest open item in the project and it does not depend on the code.
- Write the weekly entry at the end of each week rather than at the end of the sprint.
- Start Sprint 2 work in its first week, so that the last week is spare capacity rather than the plan.

---

## Template for later sprints

```
## Sprint N — dates

**Continue**
-

**Start**
-

**Stop**
-

**Carried into the next sprint**
-
```
