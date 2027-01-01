# WellBot

WellBot is a student support web app for Wellspring University. Students can create and verify an account, sign in with a matric number, ask questions about university services, and revisit recent conversations.

The app uses a browser frontend served by an Express backend. Chat responses are selected from a local JSON knowledge base with token, phrase, and keyword matching. WellBot does not call an external AI service.

## Features

- Student signup with email verification
- Login using a matric number and password
- Password reset by email
- Student support chatbot with related question suggestions
- Conversation history for the latest 50 questions
- Supabase persistence, with in-memory storage available for local development

## Requirements

- Node.js and npm
- A Supabase project for persistent storage (optional for local development)
- SMTP credentials for delivering verification and reset emails (optional for local development)

## Run locally

Install dependencies:

```bash
npm install
```

Create a local environment file:

```powershell
Copy-Item .env.example .env
```

For a simple local session, set `USE_MEMORY_DB=true` in `.env` and replace `JWT_SECRET` with a long random value. Memory storage is cleared when the server stops. If SMTP is not configured, the app logs email contents in the server output and returns development links to the browser.

Start the development server:

```bash
npm run dev
```

Open [http://localhost:5000](http://localhost:5000). To start without automatic restarts, use `npm start`. Set `PORT` to use a different port.

## Persistent storage and email

To use Supabase, set `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` in `.env`, then run [`backend/schema.sql`](backend/schema.sql) in the Supabase SQL Editor. Keep the service role key on the server; do not put it in frontend code.

When Supabase configuration is missing or `USE_MEMORY_DB=true`, WellBot uses in-memory storage. If Supabase initialization or a later request fails with a network or connection error, the running process switches to memory storage. Data written to memory is not synchronized back to Supabase.

To deliver email, set `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, and `SMTP_PASS`. `EMAIL_FROM` is optional and defaults to the SMTP username. Set `APP_BASE_URL` to the public app URL so verification and password reset links point to the right deployment.

## Environment variables

| Variable | Purpose |
| --- | --- |
| `PORT` | HTTP port. Defaults to `5000`. |
| `JWT_SECRET` | Secret used to sign seven-day login tokens. Set a long random value. |
| `USE_MEMORY_DB` | Set to `true` to force in-memory storage. |
| `SUPABASE_URL` | Supabase project URL. |
| `SUPABASE_SERVICE_ROLE_KEY` | Private server-side Supabase key. |
| `APP_BASE_URL` | Base URL used in email links. Defaults to `http://localhost:5000`. |
| `SMTP_HOST` | SMTP server hostname. |
| `SMTP_PORT` | SMTP port. Defaults to `587`. |
| `SMTP_USER` | SMTP login username. |
| `SMTP_PASS` | SMTP password or provider app password. |
| `EMAIL_FROM` | Optional sender address. Defaults to the SMTP username. |

## API

All routes return JSON except the frontend routes. Authenticated chat and history requests require `Authorization: Bearer <token>`. A student must verify their email before logging in or using those routes.

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/api/health` | Reports app, storage, and email status. |
| `POST` | `/api/auth/signup` | Creates an account. Body: `email`, `username`, `matricNumber`, `password`. |
| `POST` | `/api/auth/login` | Signs in. Body: `matricNumber`, `password`. |
| `POST` | `/api/auth/verify-email` | Verifies an account. Body: `token`. |
| `POST` | `/api/auth/resend-verification` | Requests a new verification email. Body: `email`. |
| `POST` | `/api/auth/forgot-password` | Requests password reset instructions. Body: `email`. |
| `POST` | `/api/auth/reset-password` | Sets a new password. Body: `token`, `password`. |
| `POST` | `/api/chat` | Answers and saves a question. Body: `question`. Requires a verified login. |
| `GET` | `/api/conversations` | Returns up to 50 recent conversations. Requires a verified login. |

## Knowledge base

Add or update answer entries in [`backend/data/knowledgeBase.json`](backend/data/knowledgeBase.json). Each entry includes a category, question, answer, and matching keywords or phrases. Keep university information current and verified. Matching and suggestion behavior lives in [`backend/chatbotEngine.js`](backend/chatbotEngine.js).

## Project structure

```text
backend/
  data/knowledgeBase.json   Chatbot answers and matching terms
  schema.sql                Supabase tables and indexes
  server.js                 Express app and API routes
  chatbotEngine.js          Question matching and suggestions
  emailService.js           Verification and reset email delivery
  supabaseClient.js         Supabase setup and storage fallback
  tokenUtils.js             Email token helpers
frontend/
  *.html                    App pages
  css/styles.css            Shared styles
  js/                       Browser-side app, auth, chat, and history code
  assets/                   Images and icons
```

## Deployment

[`vercel.json`](vercel.json) configures deployment on Vercel. For persistent production data, configure Supabase and apply the schema before deployment. Add production values for `JWT_SECRET`, `APP_BASE_URL`, and the Supabase and SMTP variables in the hosting environment. Do not commit `.env` or expose the Supabase service role key to the browser.
