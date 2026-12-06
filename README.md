# Little English classroom

Multi-page English-learning site with separate teacher and student accounts. The server stores users, classes, topics, assignments, attempts, and progress in MySQL.

## Run locally

1. Install Node.js 22 or later and MySQL 8.
2. Create an empty database, for example:

   ```sql
   CREATE DATABASE little_english CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
   ```

3. Copy `.env.example` to `.env` and set `DATABASE_URL` to the connection for that database. Keep `.env` private.
4. Install packages and start the server:

   ```powershell
   npm.cmd install
   npm.cmd start
   ```

5. Open `http://localhost:3000`. The app creates its tables on first startup.

## User flow

- A teacher registers at `/login/teacher` and gets a private teacher dashboard.
- In **Ученики**, create a one-use invitation. Send its link to one student.
- The student registers at that link, creates a password, and gets only the student cabinet.
- A teacher creates ordered topics with an explanation and vocabulary/translation pairs, then edits that material as needed.
- Assignments are attached to a topic and can mix multiple-choice, typed-answer, and matching questions. The teacher selects students, sets a deadline, and sets a pass percentage.
- Students see only topics assigned to them, in the teacher's creation order. They must mark each topic's material as read and pass all assignments attached to it before the next topic unlocks.
- The server grades the submitted answers. A failed attempt is recorded, but the assignment remains open and the student starts it again. Only a passing attempt marks it complete.
- The next page load in either account shows the saved result from MySQL. The teacher dashboard includes class progress, attempts, and CSV export.

The teacher and student pages and API routes enforce account roles on the server. Correct answers are kept server-side and are not included in the student's assignment response. On startup, the app adds the lesson, topic-order, read-progress, and question-type columns to an existing database without deleting its users or attempts.

## Deployment and notifications

For students to use invitation links from different devices, deploy this server to a host reachable on the internet and point it at the same MySQL database. Put it behind HTTPS and set `COOKIE_SECURE=1`.

Completion results are saved centrally and appear in both profiles. Telegram reports are sent after a passing attempt when a teacher has saved their chat ID and the server has `TELEGRAM_BOT_TOKEN` in `.env`. Email delivery is not configured; it needs an SMTP provider and credentials.

To enable Telegram, create a bot with Telegram's @BotFather, put its token in `.env`, restart the server, then enter your Telegram chat ID in **Отчёты → Уведомления в Telegram**. Start a chat with your bot and send `/start` first.

The previous vocabulary game is available as `index.html` when opened directly. The account-based site is served by `server.mjs` and starts at `/`.
