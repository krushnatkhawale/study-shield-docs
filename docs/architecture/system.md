# Overall system

StudyShield is an ad-break "learning instead of watching" product: when a kid watches TV,
quizzes interrupt ad breaks and a parent views results on the mobile app.

## Container diagram (C4 Level 2)

The high-level deployable building blocks and how they communicate.

![Container diagram (C4 Level 2)](../images/c4-container.svg)

Source: `diagrams/container.puml` (rendered with PlantUML + C4-PlantUML via `./scripts/diagrams.sh`).

> ⚠️ **The TV app does NOT talk to the backend.** It has no HTTP client. All TV ↔ backend
> data (content, results) flows through the **mobile app** as the intermediary.

### Data-flow detail

| Edge | Transport | Direction | Payload |
|------|-----------|-----------|---------|
| Mobile ↔ Backend | **HTTPS REST** (Retrofit, `onrender.com`) | two-way | auth, kid profiles, quiz bundles, pushed results, feedback |
| Mobile → TV | **LAN TCP** to TV's own `ServerSocket(8888)` | one-way | `InterruptionCommand` (with `mobileIp` + `resultCallbackPort`, optional `heldResultPort`) |
| TV → Mobile | **LAN TCP** to the mobile's `callbackPort`, or to `heldResultPort` for results the TV held | one-way | `QuizResultMessage` (score, kidName, optional `missedQuestions`) |
| Backend → DB | **JDBC / HikariCP** | two-way | SQL over rows in module schemas |

> For the internals of the backend container see the
> [Component diagram (C4 L3)](backend.md#component-diagram-c4-level-3); internals of the
> mobile and TV containers live in [mobile & TV](mobile-tv.md).

## Trust/communication model

- Mobile and TV connect over a **local network** (`ServerSocket` callback pattern): mobile
  sends `InterruptionCommand` (containing `mobileIp` + `resultCallbackPort`) to the TV's
  listener socket; the TV then opens its own socket back to the mobile's `callbackPort` and
  sends the `QuizResultMessage`.
- Both mobile and TV maintain **their own** copies of `InterruptionCommand` /
  `QuizResultMessage` — any new field must be added to BOTH.
- `QuizResultMessage` carries an optional `missedQuestions` list from TV to mobile: the question
  number, question, child's answer, and correct answer for each missed question. Mobile stores
  it locally and shows it on Result Details. This list is not sent to the backend. `kidName`
  is unchanged. See [missed questions in QuizResultMessage](mobile-tv.md#missed-questions-in-quizresultmessage).
- FEAT-1798759301002: commands from the mobile can also carry an optional `heldResultPort`. When the TV cannot deliver a `QuizResultMessage` (the phone is not listening, or the quiz was replayed after a TV restart without a callback), it keeps the exact result line on the TV. It holds at most 3 results, dropping the oldest when a 4th is held, and none older than 30 days; a result exactly 30 days old is kept. When a command with `heldResultPort` arrives, the TV opens one connection to that command's `mobileIp:heldResultPort` and sends the held results, oldest first, one JSON line each. The TV never retries on its own and runs no timer or scheduled work. The mobile stores each held result under its own `kidName`, and skips one that matches a stored result on `completedAt`, child, content, score, and total. `QuizResultMessage` and `kidName` are unchanged.
- The mobile is the only app that reaches the backend; it is therefore the sync point for
  quiz content (read via `POST /api/v1/quiz-bundles`) and results. Parent sessions do not write the question bank, and the backend allows question writes only for admins.
- Result attribution is keyed by `kidName` so results stay correct across account switches
  (the TV must not replay a stale callback port from a previous account).

## Repos

| Repo | Role |
|------|------|
| `study-shield` | mobile + TV Android apps |
| `study-shield-backend` | Spring Boot modulith |
| `study-shield-backend-admin` | admin tooling |
| `open-school` | Open-School / digital school |
