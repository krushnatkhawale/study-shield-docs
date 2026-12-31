# Per-repo guide: study-shield (mobile & TV)

`REPOS/study-shield` — Android Studio project with `mobile/` and `tv/` modules.

## Own documentation

- `docs/` — product vision, screen flows, plans
- `quiz-schema.md`, `quiz-design-proposal.md` — quiz data design
- `development-history/` — dated phase notes

## Quick commands

```bash
export JAVA_HOME="/Users/hulk/Library/Java/JavaVirtualMachines/corretto-21.0.2/Contents/Home"
cd REPOS/study-shield
./gradlew :mobile:assembleDebug :tv:assembleDebug
```

## CI and screen evidence

Added by [FEAT-1798401065229](../backlog/implemented/FEAT-1798401065229.md) in [study-shield pull request #7](https://github.com/krushnatkhawale/study-shield/pull/7). The workflow is `study-shield/.github/workflows/ci.yml`.

| Gate | When | What runs |
|------|------|-----------|
| Fast gate | Every push | `./gradlew testDebugUnitTest` and `./gradlew validateDebugScreenshotTest`, for mobile and TV, plus the screen evidence script tests |
| Heavy gate | Pull requests only | `python3 -u .github/screen-evidence/parallel_heavy.py --out build/screen-evidence-input --build`, on separate mobile and TV emulators started in parallel. Job limit 20 minutes; script budget 1080 seconds |

The heavy gate logs when each emulator is waiting to start, when each has started, and when the tests started. Both apps keep applicationId `com.kaushalya.interrupter`.

To capture evidence for a change, name the important flows in its brief and select them in `study-shield/.github/screen-evidence/flows.json`. The `screen-evidence` artifact contains screenshots labeled by flow, app, and commit, and a report of missing evidence. Attach or link those screenshots in the pull request.

- In CI, the test harness relays the `quiz-send-play-return` quiz between the emulators. It is not a direct product LAN socket. The TV answers only with D-pad presses and returns the result for `kidName` to mobile.
- System UI and system-process "isn't responding" dialogs are dismissed with Wait, and each dismissal is recorded in the evidence JSON.
- Heads-up notifications are turned off during the TV captures and restored afterward.
- TV captures are verified against the expected screen before saving. If recurring system ANR dialogs interrupt a capture, it retries after each dismissal, with at most 5 recoveries and 120 seconds per capture ([FEAT-1798743398176](../backlog/implemented/FEAT-1798743398176.md)).

## Related

- [Architecture: mobile & TV](../architecture/mobile-tv.md)

## Recent changes — January 2027

- **Parent sign-in keeps the parent name** ([FEAT-1798743398176](../backlog/implemented/FEAT-1798743398176.md), [study-shield pull request #8](https://github.com/krushnatkhawale/study-shield/pull/8)): mobile `AuthViewModel.handleAuthResponse` and `handleParentSelection` keep the parent id and name in the stored profile, so the home greeting and drawer show the parent's name. Startup still keeps the stored session when validation fails, following the 2026-09-05 ADR.

## Recent changes — September 2026

All paths below are under `mobile/src/main/java/com/kaushalya/interrupter/` unless noted.

- **Quiz Stats screen** (`ui/QuizAnalyticsScreen.kt`, via chart icon): donut of 4-band
  distribution, 14-day bars, attempt history, plus a "needs attention" banner for attempts <30%.
- **4-band system** shared via `bandStringRes` (`ui/KidDetailScreen.kt`): Best ≥80 /
  Better 50–79 / Good 30–49 / Needs attention <30 (`band_attention` in `res/values/strings.xml`),
  surfaced on kid profile, session results, and Home2 attention shelf.
- **Kid avatars** (`data/Avatars.kt` via `Models.kt`, `data/AppDatabase` v12→v13 `avatar`
  column, `KidAvatar` composable): photo or initials everywhere, including the kid-form
  mascot picker (`ui/KidFormScreen.kt`).
- **Light-theme enforcement**, animated splash fused to routing (`MainActivity.kt` splash
  overlay gating on routing resolution), and drawer back-stack fix (`ui/StudyScreens.kt`
  `popBackStack` wiring that preserves nav history).
- **Home2 experimental parent hub** (`StudyScreens.kt` `Home2Screen`): greeting,
  continue-learning, attention shelf, backend goals section, 2×2 shortcuts
  (Start Quiz / Results / Kids / Quick Actions).
- **Quick Actions screen** (`StudyScreens.kt` `QuickActionsScreen`): unified block/break/
  scheduled TV commands.
- **Kid delete syncs to backend** (`data/KidProfileRepository.kt`, `data/PendingOp.kt`,
  `network/ApiService.kt deleteKid`): remote delete attempt with offline `PendingOp`
  (`DELETE_KID`) queue drained on reconnect; sticky Delete bar on kid detail.
