# Nexora AI — beginner starter

A student-focused personalised AI assistant prototype.

## What works in this starter

- Futuristic responsive web interface
- Chat screen and saved chat history (SQLite)
- Editable personalisation profile
- Simple study task list and progress counters
- Demo chat mode without an AI key
- Optional AI API connection using an OpenAI-compatible Chat Completions endpoint
- Basic PWA setup for Android browser installation

## Important prototype limitations

This is a **single-user local prototype**, not a production service. It has no user authentication, multi-user separation, billing, parental-consent workflow, or production security review. Do not expose it publicly or put real student records into it. Before a public student launch, add secure authentication, per-user database access controls, rate limits, abuse protection, privacy notices, data deletion/export, backup, and an age-appropriate consent process with qualified adult/legal guidance.

The planner tasks are held in browser memory and reset on refresh. The profile and chat history are stored in the local SQLite database.

## Requirements

- Node.js 20 or newer
- VS Code or another code editor
- Internet connection for package installation

## Run locally

1. Extract the ZIP.
2. Open the `nexora-ai` folder in VS Code.
3. Open Terminal → New Terminal.
4. Run:

   ```bash
   npm install
   ```

5. Copy `.env.example` to `.env`.
6. For the first run, leave AI settings blank. Demo mode will work without an AI key.
7. Run:

   ```bash
   npm start
   ```

8. Open `http://localhost:3000`.

## Enable live AI

Use an AI provider account and endpoint that explicitly supports the OpenAI-compatible Chat Completions API. Put the provider's exact endpoint, model identifier and secret key in the server-side `.env`:

```env
AI_API_URL=YOUR_PROVIDER_CHAT_COMPLETIONS_ENDPOINT
AI_API_KEY=YOUR_SECRET_KEY
AI_MODEL=YOUR_MODEL_IDENTIFIER
```

Restart the server after changing `.env`.

Never put an API key in `public/app.js`, HTML, CSS, a mobile app bundle, GitHub, or a public website. Check the provider's age, account, billing and usage rules with a parent or guardian. Set spending limits if available.

## Android

For a local test, open the site on your laptop and use Chrome's install option when the site is served over HTTPS. For a phone on the same Wi-Fi, use the laptop's local network address and allow the server through the local firewall if needed. For a real Android release, deploy the backend securely over HTTPS and consider a Trusted Web Activity or Capacitor wrapper.

The service worker provides a basic static cache. Chat and profile API calls still need the server connection.

## Suggested next development steps

1. Add proper user authentication and separate data for each account.
2. Persist study tasks in the database.
3. Add subject-specific learning tools and quizzes.
4. Add accessible language and font settings.
5. Add tests, privacy controls and deployment monitoring.
6. Conduct a security and child-safety review before inviting student users.
