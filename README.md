# WellBot

WellBot is a web based student support assistant for Wellspring University. Students can create an account, verify their email, ask questions from a curated university knowledge base, and revisit recent conversations.

## Features

- Responsive pages for the home screen, about page, signup, login, email verification, password reset, chatbot, and conversation history.
- Express API for student accounts, email verification, password recovery, chat, and conversation history.
- A local question matching engine that uses `backend/data/knowledgeBase.json` to choose answers and related suggestions.
- Supabase persistence, with temporary in memory storage when Supabase is not configured or unavailable.
- Optional SMTP delivery for verification and password reset emails. Without SMTP, development links are returned by the API.

## Requirements

- Node.js and npm
- Supabase project for data that should persist across server restarts (optional for local development)
- SMTP account for sending email to inboxes (optional for local development)

## Run locally

1. Install packages:

   ```bash
   npm install
   ```

2. Create a local environment file:

   ```powershell
   Copy-Item .env.example .env
   ```

   Set at least a private `JWT_SECRET`. For the quickest local setup, set `USE_MEMORY_DB=true`; this keeps data in the running process and clears it when the server restarts. To use Supabase instead, set `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` and run [`backend/schema.sql`](backend/schema.sql) in the Supabase SQL Editor.

3. Start the server:

   ```bash
   npm run dev
   ```

   `npm start` runs the server without nodemon. Open `http://localhost:5000`, or use the port configured by `PORT`.

When SMTP is not configured, signup and password reset responses include a development link. Configure SMTP to deliver those links by email.

## Environment variables

| Variable | Purpose |
| --- | --- |
| `PORT` | HTTP port. Defaults to `5000`. |
| `JWT_SECRET` | Secret used to sign seven day authentication tokens. Set a long, random value. |
| `USE_MEMORY_DB` | Set to `true` to force temporary in memory storage. |
| `SUPABASE_URL` | Supabase project URL. |
| `SUPABASE_SERVICE_ROLE_KEY` | Server side Supabase key. Keep it private and never put it in frontend code. |
| `APP_BASE_URL` | Base URL used to create verification and password reset links. Defaults to the local app URL in the email service. |
| `SMTP_HOST` | SMTP server hostname. |
| `SMTP_PORT` | SMTP server port. Defaults to `587`. |
| `SMTP_USER` | SMTP account username. |
| `SMTP_PASS` | SMTP account password or app password. |
| `EMAIL_FROM` | Optional sender address; defaults to the SMTP username. |

If usable Supabase credentials are missing, the app uses memory storage. If Supabase encounters a network or connection error, it switches to memory storage for the process. Memory data is not copied back to Supabase.

## API

| Method | Route | Description |
| --- | --- | --- |
| `GET` | `/api/health` | Reports server, database, and email configuration status. |
| `POST` | `/api/auth/signup` | Creates an account and starts email verification. |
| `POST` | `/api/auth/login` | Logs in using matric number and password after verification. |
| `POST` | `/api/auth/verify-email` | Verifies an account using a token. |
| `POST` | `/api/auth/resend-verification` | Requests another verification link. |
| `POST` | `/api/auth/forgot-password` | Requests a password reset link. |
| `POST` | `/api/auth/reset-password` | Sets a new password using a reset token. |
| `POST` | `/api/chat` | Answers a question and saves the conversation. Requires a verified login. |
| `GET` | `/api/conversations` | Returns up to 50 recent conversations for the logged in student. Requires a verified login. |

Authenticated requests use `Authorization: Bearer <token>`. Signup expects `email`, `password`, `username`, and `matricNumber`; login expects `matricNumber` and `password`; chat expects `question`.

## Knowledge base

Edit `backend/data/knowledgeBase.json` to add or correct answers. Each entry contains a category, question, answer, and terms used for matching. Keep university details checked against an authoritative source. The matching logic lives in `backend/chatbotEngine.js`.

## Project structure

```text
backend/
  data/knowledgeBase.json  Chatbot questions and answers
  schema.sql               Supabase tables and migration helpers
  server.js                Express API and static frontend server
  chatbotEngine.js         Question matching logic
  emailService.js          Verification and reset email delivery
  supabaseClient.js        Supabase setup and memory fallback
frontend/                  HTML pages, CSS, browser scripts, and assets
docs/                      System and user documentation
```

## Deployment

The repository includes a Vercel configuration in `vercel.json`. Configure the production environment variables in the hosting provider, run the Supabase schema, and set `APP_BASE_URL` to the deployed site URL so email links use the correct host. Use a private production `JWT_SECRET` and keep the Supabase service role key server side.

## More documentation

- [System documentation](docs/system-documentation.md)
- [User documentation](docs/user-documentation.md)
