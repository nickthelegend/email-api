# Email API

**A tiny serverless endpoint for sending transactional emails via [Resend](https://resend.com).**

## Overview

Email API is a minimal Vercel serverless function that exposes a single HTTP endpoint for sending emails. It wraps the Resend SDK so front-end apps and other services can trigger emails with a simple `POST` request, without embedding the Resend API key client-side. It was built to power email notifications for [nickthelegend.tech](https://nickthelegend.tech).

## Features

- **Single `POST /api/send-email` endpoint** — accepts a JSON body with `to`, `subject`, and `html`.
- **Resend integration** — sends mail through the Resend API using the `RESEND_API_KEY` environment variable.
- **Fixed sender** — messages are sent from `events@nickthelegend.tech`.
- **CORS enabled** — permits cross-origin `POST` and `OPTIONS` requests, with preflight handled.
- **Clear responses** — returns `{ success: true, data }` on success, or a JSON error with the appropriate `400`/`405`/`500` status code.

## Tech Stack

- **Runtime:** Node.js (Vercel Serverless Functions)
- **Email:** [`resend`](https://www.npmjs.com/package/resend) `^3.2.0`
- **Hosting:** Vercel

## Getting Started

```bash
# clone
git clone https://github.com/nickthelegend/email-api.git
cd email-api

# install dependencies
npm install

# set your Resend API key (locally or in the Vercel dashboard)
export RESEND_API_KEY=your_resend_api_key

# run locally with the Vercel CLI
npm i -g vercel
vercel dev
```

### Example request

```bash
curl -X POST http://localhost:3000/api/send-email \
  -H "Content-Type: application/json" \
  -d '{
    "to": "someone@example.com",
    "subject": "Hello",
    "html": "<h1>Hi there</h1>"
  }'
```

## Project Structure

```
email-api/
├── api/
│   └── send-email.js   # Serverless function: POST endpoint that sends email via Resend
├── package.json
├── package-lock.json
├── vercel.json
└── .gitignore
```

---

Built by [nickthelegend](https://github.com/nickthelegend) · [nickthelegend.tech](https://nickthelegend.tech)
