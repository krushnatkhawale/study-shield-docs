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

## Held quiz results

Added by FEAT-1798759301002, "A finished quiz result is not lost when the phone is not listening".

- Both copies of `InterruptionCommand` gain the optional trailing field `heldResultPort: Int? = null`: the port on the mobile that accepts results the TV held. `QuizResultMessage`, including `kidName` and `missedQuestions`, is unchanged. An older TV ignores the field, and an older phone never sends it.
- Mobile starts one held-result listener on a random port and keeps it while the app process lives. `sendCommand` and `probeTtsLanguages` add `heldResultPort`. When the app comes to the foreground, and when the network returns while the app is open, mobile sends one `TTS_CAP_CHECK` with `mobileIp` and `heldResultPort`, and no `resultCallbackPort`, to `lastTvIp` if known.
- TV `QuizResultsScreen` builds the result as before. If there is no callback, or the connect (3-second timeout) or write fails, it stores the serialized line in `SharedPreferences` file `held_results`. A successful send stores nothing.
- Limits: at most 3 held results; a 4th drops the oldest. A result older than 30 days is dropped; one exactly 30 days old is kept. Limits are checked only when a result is held or a phone connects. No timers.
- When the TV receives a command with `heldResultPort > 0` and a non-blank `mobileIp`, and results are held, it connects once to that command's `mobileIp:heldResultPort`, writes each held line oldest first, and clears them only if all writes succeed. Stored callback addresses are never used. A malformed stored list is treated as empty.
- Mobile reads lines until the TV closes, saves each under its own `kidName` with its missed questions, and skips a result that matches a stored row on `completedAt`, `childName`, `contentName`, `score`, and `totalQuestions`. A malformed line is skipped. No Room migration; the database stays at version 16.
- A held result goes to whichever phone connects with `heldResultPort`, which is treated as the family's phone, the same trust the LAN already uses.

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
