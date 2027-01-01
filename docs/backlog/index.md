# Product backlog

The live queue is one file per feature under `current/`, `implemented/`, and `rejected/`. To implement one, tell a developer agent to refer to [llm-brief.md](llm-brief.md) and implement that `FEAT-<id>` from the current backlog.

## Product constraints (still true)

| Constraint | Meaning |
|------------|---------|
| **TV stays thin** | Kid only plays. No login, catalog, or HTTP on TV. |
| **TV is for kids** | Short, personal, game-like. Not a test paper. |
| **Mobile is for parents** | Setup and results must work without a manual — especially mixed-English, cheap Android, WhatsApp-first households. |
| **Mobile is the hub** | TV never talks to the backend. |

## Roles

Kid (TV) · Parent (mobile) · Second adult / shared phone · Content author · Operator (`study-shield-backend-admin`) · Engineering.

## Code status

On a feature file, `status` is Backlog, In Progress, or Implemented. `review` is empty, or Reject. A human is the only one who sets Reject.

## Stories

One file is one feature. The id is the filename. `legacy_id` is the old SS card, kept so a search still finds it. Components are the repos to open for that feature. For study-shield, mobile and tv name the Gradle module. The Friday job counts files in `current/`. It does not read this table.

The table below is generated from the feature files in `current/`, `implemented/`, and `rejected/` every time the site is built. Adding a story, moving it to implemented or rejected, or editing it updates this page on the next build. Do not edit the table by hand.

The compact list of the same stories is committed in [stories-context.md](stories-context.md). It is refreshed with `python3 scripts/stories_context.py`, and the docs build fails if it is out of date. Agents planning new stories read that file first and do not propose a feature already listed there, including implemented and rejected stories.

<!-- stories-table -->

## Current stories

Krushnat picked four stories from the January 1, 2027 research round. The first, FEAT-1798759301001, is implemented. The remaining three are listed below in priority order. Adding them to the backlog does not start implementation.

1. A finished quiz result is not lost when the phone is not listening: [FEAT-1798759301002](current/FEAT-1798759301002.md). Open questions for Krushnat to answer at refinement.
2. Parent can delete their account and the family's data: [FEAT-1798759301003](current/FEAT-1798759301003.md). Open questions for Krushnat to answer at refinement.
3. Content author sees parent feedback on questions: [FEAT-1798759301004](current/FEAT-1798759301004.md).

## Suggested next slice

Do not start pictures, paywall, or OTP until this path is obvious on a cheap phone and a cheap stick:

These three are implemented:

1. Quiz Setup Select sends that quiz: [FEAT-1793560481378](implemented/FEAT-1793560481378.md).
2. Prod boot validates the profile schema: [FEAT-1793560481379](implemented/FEAT-1793560481379.md).
3. Reject a user email that is not an email: [FEAT-1793560481380](implemented/FEAT-1793560481380.md).

Also implemented: [FEAT-1798401065229](implemented/FEAT-1798401065229.md), Record important mobile and TV flows as screen evidence, merged in [study-shield pull request #7](https://github.com/krushnatkhawale/study-shield/pull/7).

Also implemented: [FEAT-1798743398176](implemented/FEAT-1798743398176.md), Parent sign-in keeps the parent name and startup auth tests match decisions, merged in [study-shield pull request #8](https://github.com/krushnatkhawale/study-shield/pull/8).

Also implemented: [FEAT-1798756621511](implemented/FEAT-1798756621511.md), Open the pull request automatically after the fast gate passes, merged in [study-shield pull request #9](https://github.com/krushnatkhawale/study-shield/pull/9).

Also implemented: [FEAT-1798759301001](implemented/FEAT-1798759301001.md), Parent sees which questions the child missed, merged in [study-shield pull request #10](https://github.com/krushnatkhawale/study-shield/pull/10).

Pairing by room code and the three-step first-run stepper stay in `rejected/`.
