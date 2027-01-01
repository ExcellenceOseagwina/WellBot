# WellBot

WellBot is a student support web app for Wellspring University. Students can register with their matric number, verify their email, ask questions about university services, and view their recent chat history.

The browser UI is built with HTML, CSS, and JavaScript. An Express server serves the frontend and provides the API. Chat answers come from a curated JSON knowledge base; the app does not call an external AI service.

## What students can do

- Create an account and verify an email address.
- Sign in with a matric number and password.
- Ask questions and receive a matched answer with related suggestions.
- Request a password reset and review up to 50 recent conversations.

## Run the app locally

You need Node.js and npm. Supabase and SMTP are optional for local development.

```bash
npm install
```

Create `.env` from the example:

```powershell
Copy-Item .env.example .env
```

For a local session-only setup, set `USE_MEMORY_DB=true` in `.env`, and replace `JWT_SECRET` with a private value. Memory storage is cleared when the server stops. Without working SMTP credentials, the API returns verification and password reset links for development.

To persist data, configure `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` in `.env`, then run [`backend/schema.sql`](backend/schema.sql) in the Supabase SQL Editor. To deliver account emails, configure working SMTP values. The sample SMTP values in `.env.example` are placeholders and must be replaced or removed.

Start the development server:

```bash
npm run dev
```

Open `http://localhost:5000`. Run `npm start` to start without nodemon. The port can be changed with `PORT`.

## Configuration

| Variable | Description |
| --- | --- |
| `PORT` | Server port; defaults to `5000`. |
| `JWT_SECRET` | Secret used to sign seven day login tokens. Use a long, random value. |
| `USE_MEMORY_DB` | Set to `true` to use in memory storage even if Supabase credentials exist. |
| `SUPABASE_URL` | Supabase project URL. |
| `SUPABASE_SERVICE_ROLE_KEY` | Private server side Supabase key. Never expose it in frontend code. |
| `APP_BASE_URL` | Base URL placed in verification and reset links. Set this to the deployed app URL in production. |
| `SMTP_HOST` | SMTP server hostname. |
| `SMTP_PORT` | SMTP port; defaults to `587`. |
| `SMTP_USER` | SMTP login username. |
| `SMTP_PASS` | SMTP password or provider app password. |
| `EMAIL_FROM` | Optional sender address; defaults to the SMTP username. |

When valid Supabase credentials are unavailable, the server uses memory storage. A network or connection failure also switches the running process to memory storage; data written there is not synchronized back to Supabase.

## API routes

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/api/health` | Reports app, storage, and email configuration status. |
| `POST` | `/api/auth/signup` | Creates an account and initiates email verification. |
| `POST` | `/api/auth/login` | Signs in with `matricNumber` and `password`. |
| `POST` | `/api/auth/verify-email` | Verifies an account with a `token`. |
| `POST` | `/api/auth/resend-verification` | Requests a new verification link with an `email`. |
| `POST` | `/api/auth/forgot-password` | Requests a reset link with an `email`. |
| `POST` | `/api/auth/reset-password` | Changes a password with `token` and `password`. |
| `POST` | `/api/chat` | Answers a `question` and saves the result. Requires a verified login. |
| `GET` | `/api/conversations` | Lists the signed in student's recent conversations. Requires a verified login. |

Authenticated routes expect `Authorization: Bearer <token>`. Signup expects `email`, `username`, `matricNumber`, and `password`.

## Maintain the knowledge base

Add or update entries in [`backend/data/knowledgeBase.json`](backend/data/knowledgeBase.json). Entries contain categories, sample questions, answers, and matching terms. Keep university details current and verified. Matching and suggestion behavior is implemented in `backend/chatbotEngine.js`.

## Repository map

```text
backend/                 Express server, chatbot, email, storage, and schema
backend/data/            Chatbot knowledge base
frontend/                HTML pages, styles, browser scripts, and assets
docs/                    System and user documentation
```

## Deployment

`vercel.json` configures the Express server for Vercel. For a persistent production setup, configure Supabase and run the schema before deploying. Set production `JWT_SECRET`, `APP_BASE_URL`, and SMTP settings in the hosting environment; keep the Supabase service role key server side.

## Documentation

- [System documentation](docs/system-documentation.md)
- [User documentation](docs/user-documentation.md)
