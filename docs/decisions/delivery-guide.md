# StudyShield delivery guide

`study-shield-docs` on `main` is the source of truth for product vision, architecture, the backlog, and how work is delivered. An enhancement asked for in any repo is thought through here first, across every StudyShield repo, before anyone implements it.

## Repos

| Repo | Role in delivery |
|------|------------------|
| `study-shield-docs` | Source of truth. Holds the feature brief, evidence links, and release notes. |
| `study-shield` | Android mobile (parent) and TV (kid). |
| `study-shield-backend` | Spring Boot modulith API. |
| `study-shield-backend-admin` | Vaadin admin console. |
| `open-school` | A separate product. Not part of normal StudyShield delivery. See Open-School below. |
| `my-private-digital-school` | Companion to Open-School. Same boundary. |

## Who does what

| Who | Responsibility |
|-----|----------------|
| Krushnat | Asks for the enhancement, approves the brief, approves merges, and decides when a major point has been reached. |
| Orchestrator (Jarvis) | Intake, vision and invariant check, cross-repo impact, the feature brief, coordination, review against the brief, and the release checklist. |
| Mobile and TV developer agent | Implements only the `study-shield` part of an approved brief, including tests and screen-flow notes. |
| Backend developer agent | Implements only the `study-shield-backend` part of an approved brief, including tests. |
| Admin developer agent | Implements only the `study-shield-backend-admin` part of an approved brief, including tests. |

A developer agent does not start work until the brief is approved. It does not merge. It does not move a feature file to `implemented/` or set `review`.

## How an enhancement moves

1. **Intake.** Restate the ask, the persona, and what done looks like. If the ask is unclear, ask before planning.
2. **Vision and invariants.** Read the architecture, the backlog index, and `docs/backlog/llm-brief.md` on `main`. Flag conflicts before planning code. The standing invariants include:
   - The TV has no HTTP client and does not call the backend.
   - The mobile app is the hub. Quiz data and results travel between mobile and TV on the local network.
   - `InterruptionCommand` and `QuizResultMessage` exist in both the mobile and TV modules. A new field is added to both.
   - The parent initiates. The kid only plays. No menus, login, or browsing on the TV.
   - Results are attributed by `kidName`.
   - Do not implement a rejected feature.
3. **Cross-repo impact.** For each StudyShield repo, say whether it changes, and name the contract that ties it to the others. Note any Open-School integration point without scheduling Open-School work. For each change, also identify which other StudyShield components, apps, or repos are impacted, including callers of the changed behavior, and say whether tests cover that impacted part. A test in the changed repo does not by itself show that an impacted app is covered.
4. **Feature brief.** Write one `FEAT-<id>` file in the existing format: user story, components, technical context, acceptance with a success case and a failure case, API or data contract impact, and testing requirements. Add the sections below for testing evidence and release impact. Krushnat reviews the brief before implementation.
5. **Delivery.** Each affected code repo gets a branch `FEAT-<id>-<slug>` and a pull request titled `FEAT-<id>: <feature name>`. Docs changes for the same feature use the same branch name and commit subject. Pull requests stay open until Krushnat asks to merge. In `study-shield`, the workflow opens the pull request automatically; see [Automatic pull requests](#automatic-pull-requests).
6. **Test and evidence.** See below. A feature is not ready for review without test results and evidence.
7. **Review.** The orchestrator checks each pull request against the brief, the invariants, the tests, and the evidence. The review also names the other StudyShield components, apps, or repos impacted by the change, and whether tests cover that impacted part. Gaps go back to the developer agent.
8. **Close the loop.** After merge, the Friday backlog job moves the feature from `current/` to `implemented/`. The orchestrator checks that the docs match what shipped.
   - When a story is completed and its work is merged, the corresponding documentation is pushed as well. That includes architecture, guides, and screen-flow notes that still describe the behavior from before the change.
   - Docs changes for that story use the same branch name and commit subject, `FEAT-<id>-<slug>` and `FEAT-<id>: <feature name>`, and are opened as a pull request. They are not merged until Krushnat asks.
   - The documentation pull request description links every relevant pull request for that story, including the code pull requests.
   - A story is not closed while those documentation updates are only local.

## Automatic pull requests

On 2026-12-31 at 23:31 IST, Krushnat decided that the pull request opens automatically after the fast gate passes on a feature-branch push. The heavy gate then runs on the pull request. This was delivered by [FEAT-1798756621511](../backlog/implemented/FEAT-1798756621511.md) in [study-shield pull request #9](https://github.com/krushnatkhawale/study-shield/pull/9).

- **Scope is `study-shield` only.** The `open-pull-request` job opens a pull request to `main` for a `FEAT-<id>-<slug>` branch. If an open pull request already exists, the job skips.
- **Token and repository setting.** The job uses `GITHUB_TOKEN`, with the repository setting "Allow GitHub Actions to create and approve pull requests" turned on.
- **Approval of runs.** Workflow runs on a pull request created with `GITHUB_TOKEN` wait for approval. Krushnat accepts manually approving the pull-request workflow runs. After approval, the heavy gate, coverage check, and screen evidence report run.
- The workflow never merges, approves, or pushes. Add test results and visual evidence to the pull request before review. Merging stays with Krushnat.

| Repository | "Allow GitHub Actions to create and approve pull requests" | Automatic pull request workflow |
|---|---|---|
| `study-shield` | On | Yes, `open-pull-request` |
| `study-shield-backend` | On | None yet |
| `study-shield-backend-admin` | On | None yet |
| `study-shield-docs` | Off | None |

## Stories page and stories context

- The backlog page on the docs site lists the stories in `docs/backlog/current/`, `implemented/`, and `rejected/`. The table is generated from those feature files when the site is built, so it updates when a story is added, moved, or edited. Nobody maintains that table by hand.
- `docs/backlog/stories-context.md` is the one committed context file of stories. It lists each story's id, name, folder, status, and components. It is generated from the feature files by `python3 scripts/stories_context.py`, a deterministic script, not rewritten by an agent. The docs build fails if it is out of date, so refresh it in the same change that adds, moves, or edits a story.
- Agents planning or suggesting new stories must read `docs/backlog/stories-context.md` first. They must not propose a feature that is already listed there, including implemented and rejected stories. Do not add a second context file of stories.

## Testing

Every feature brief names the tests before work starts.

- Unit or slice tests for the changed behavior, including the failure case in the brief.
- For `study-shield`, the relevant mobile or TV checks, and an update to `SCREEN_FLOWS_MOBILE.md` or `SCREEN_FLOWS_TV.md` when the UI changes.
- For `study-shield-backend`, `./gradlew :ss-modulith:test`.
- For a change that crosses mobile and TV, a check that the command and the result still agree, including `kidName`.
- For `study-shield`, both gates run for mobile and TV ([FEAT-1798401065229](../backlog/implemented/FEAT-1798401065229.md)):
  - **Fast gate, on every push:** `./gradlew testDebugUnitTest`, including unit tests and Robolectric Compose behavior tests, and `./gradlew validateDebugScreenshotTest`.
  - **Heavy gate, on pull requests only:** instrumented tests on separate mobile and TV emulators, because both apps share applicationId `com.kaushalya.interrupter`. The emulators start in parallel. The job limit is 20 minutes and the script budget is 1080 seconds.
- The pull request description lists what was run and the result. A failing test blocks review.
- **Coverage must not decrease.** A new feature or code change must not lower code coverage compared with `main`. This applies to `study-shield` (mobile and TV), `study-shield-backend`, and `study-shield-backend-admin`. The metric is JaCoCo line coverage. On a pull request, CI measures the pull request and the base branch and fails the coverage check if line coverage goes down.
- **Pull requests include coverage information.** The coverage check posts or updates a comment on the pull request with line coverage for the pull request, line coverage on the base, the change, whether the check passed, and a summary of the test results. A module with no tests is reported as having no tests, not given an invented baseline.

## Evidence

Each delivered feature includes visual evidence that the behavior works, attached to the pull request or linked from it. A written summary in the pull request description is not that evidence.

- The evidence shows a before and after, or it highlights what is new.
- The form depends on the app type:
  - Web apps with a UI: Playwright videos.
  - Backend apps: screenshots of the tested steps.
  - TV and mobile apps: screenshots. A GIF or video is not required.
- For other changes, such as documentation: screenshots of the changed pages, before and after.
- For a backend or admin change with no useful screen, attach the test output or a screenshot of the request and response, and mark the before and after or the new result.
- Evidence shows the success case. If the brief has a visible failure case, include that too when it is practical.
- Keep the file small enough to attach to a pull request. Do not use evidence as a substitute for the tests.
- A pull request is not ready for review until that visual evidence is on it.
- For mobile and TV, the feature brief names the important flows. Select those flows in `study-shield/.github/screen-evidence/flows.json`, and attach or link the heavy gate's screenshots for each app the flow needs. See [mobile & TV screen evidence](../per-repo/mobile-tv.md#ci-and-screen-evidence). If a required screenshot is missing, the pull request says so and is not ready for review.

## Token use

- Read the brief, the matching short checklist, and only the files that task touches.
- Do not reload the full delivery history, unrelated repos, or raw logs when a short summary is enough.
- Pass summaries between agents. Keep raw test logs and screenshots as attachments, not pasted into the coordination chat.
- Use `docs/backlog/stories-context.md` before planning or suggesting a story.
- Do not start parallel implementations or extra review agents for the same change.

## Releases and tags

None of `study-shield`, `study-shield-backend`, `study-shield-backend-admin`, or `study-shield-docs` has a tag or a GitHub release yet. The first major point therefore starts the shared version line.

A major point is a milestone Krushnat names, such as a slice that is ready to ship together. It is not every merged feature.

When a major point is reached:

1. Krushnat confirms that this is a major point and names the version, for example `v0.1.0`.
2. The orchestrator lists what is included, from the merged features since the previous tag, and checks that each included feature has tests and evidence.
3. These repos are released and tagged together, with the same version:
   - `study-shield`
   - `study-shield-backend`
   - `study-shield-backend-admin`
   - `study-shield-docs`
4. Each tag points at the commit on `main` that belongs to that release. Each GitHub release uses the same version and notes which features are included, plus links to the evidence.
5. `study-shield-docs` records the release: the version, the date, the commit in each repo, and the features included.
6. Nothing is tagged or released until Krushnat approves that release.

Open-School is not tagged as part of a StudyShield release unless Krushnat says that release includes an Open-School integration.

## Open-School

Open-School is a different project. It may connect to or be integrated into the StudyShield apps later.

- Do not add Open-School to a StudyShield feature unless the ask says so.
- When an enhancement changes a contract, account model, content model, or API that a later integration could depend on, the brief gets an **Open-School note**: what might need to stay compatible, or "none".
- Keep Open-School's own docs and backlog separate from the StudyShield queue.

## What this guide does not decide

- The exact first version number.
- Whether developer agents are created now, and how they will be allowed to push branches.
- Where evidence files are stored if a pull request cannot hold them.
