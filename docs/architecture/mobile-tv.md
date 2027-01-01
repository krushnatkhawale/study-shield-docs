# Mobile & TV apps

Source: `study-shield/` (Android Studio project with `mobile/` and `tv/` modules).

## Component diagram (C4 Level 3)

The internal components of the **Mobile app** and **TV app** containers and how they map
to the external connections shown in the [container diagram](system.md).

![Mobile & TV component diagram (C4 Level 3)](../images/c4-mobile-tv-component.svg)

Source: `diagrams/mobile-tv-component.puml` (rendered with PlantUML + C4-PlantUML via
`./scripts/diagrams.sh`).

## Mobile app

- Parent auth/signup, kid profiles ("Kid 1" default, grade "Trial"), quiz presentation config.
- **Content is server-first**: `QuizLoader` issues `POST /api/v1/quiz-bundles` and returns
  what the backend provides. **No bundled quiz assets** ship in the APK.
- Parent login, signup, session restore, parent selection, and guest sessions do not write
  the question bank. The former `TrialContentDownloader` seed is no longer called. Trial
  (mapped to Nursery) content comes from the backend through `POST /api/v1/quiz-bundles`.
- Sends `InterruptionCommand` to the TV with `mobileIp` + `resultCallbackPort` and listens
  for the `QuizResultMessage` on that port.

## TV app

- Plays content; shows quizzes during ad breaks.
- Runs the quiz and returns `QuizResultMessage`, including the optional `missedQuestions` list, to the mobile's callback port.
- `checkSavedLock()` must not replay a stale `saved_command` with an old account's
  `kar`/`mobileIp`/callback fields.

## Cross-app invariant

Both mobile and TV keep their **own** `InterruptionCommand` / `QuizResultMessage` copies.
Any new field (e.g. `kidName`) must be added to BOTH or result attribution breaks.

## Missed questions in QuizResultMessage

Added by [FEAT-1798759301001](../backlog/implemented/FEAT-1798759301001.md) in [study-shield pull request #10](https://github.com/krushnatkhawale/study-shield/pull/10). Both copies of `QuizResultMessage`, in `mobile/src/main/java/com/kaushalya/interrupter/data/Models.kt` and `tv/src/main/java/com/kaushalya/interrupter/InterruptionCommand.kt`, have the optional trailing field `missedQuestions`. `kidName` and `InterruptionCommand` are unchanged.

Each entry contains:

| Field | Meaning |
|---|---|
| `questionNumber` | Number of the missed question |
| `question` | Question text, at most 300 Unicode code points |
| `childAnswer` | The child's answer, at most 150 Unicode code points |
| `correctAnswer` | The correct answer, at most 150 Unicode code points |

- The list has at most 20 entries, in quiz order, and the whole serialized list is at most 32 KiB.
- A non-empty list shows the missed questions. An empty list means nothing was missed. Null or an absent field means the details are unavailable, for example with an older TV or an older stored result.
- The Room migration from 15 to 16 adds the nullable `missedQuestionsJson` TEXT column to the mobile `quiz_results` table. Existing results are kept.
- Mobile Result Details lists the missed questions with both answers, or shows a sentence when nothing was missed or when the details are unavailable.
- The details stay on the phone and are not sent to the backend. The TV shows nothing new.

## Build

```bash
export JAVA_HOME="/Users/hulk/Library/Java/JavaVirtualMachines/corretto-21.0.2/Contents/Home"
cd REPOS/study-shield
./gradlew :mobile:assembleDebug :tv:assembleDebug
```

## Key docs on disk

- `study-shield/docs/01-product-vision/design-document.md`
- `study-shield/docs/SCREEN_FLOWS_MOBILE.md`, `SCREEN_FLOWS_TV.md`
- `study-shield/quiz-schema.md`, `quiz-design-proposal.md`
- `study-shield/development-history/` (dated phase notes)
