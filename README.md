# HAKIM AI CODER 1.0.0

Open-source AI coding assistant starter: responsive web frontend, Node.js/Express backend, SQLite persistence, OpenAI-compatible and Ollama providers, and Android Kotlin WebView shell.

## Important
- This is a runnable foundation, not a hosted service. You must configure an AI provider.
- Never put provider API keys in the frontend or Android app. Put them in the backend `.env`.
- The security lab is educational and defensive. It does not automate unauthorized access, credential theft, malware, spyware, or bypasses.
- Code execution is intentionally not implemented. Review generated code before running it, and use an isolated sandbox you control.

## Requirements
- Node.js 20+
- npm
- Android Studio (for APK build)
- An OpenAI-compatible API key OR a local Ollama server

## Backend setup
```bash
cd backend
cp .env.example .env
npm install
npm run dev
```
Edit `backend/.env`:
- `AI_PROVIDER=openai` or `ollama`
- `AI_BASE_URL=https://api.openai.com/v1` (or your compatible endpoint)
- `AI_API_KEY=...`
- `AI_MODEL=...`
- For Ollama: `AI_PROVIDER=ollama`, `AI_BASE_URL=http://127.0.0.1:11434`, `AI_MODEL=your-installed-model`

The API listens on `http://localhost:3000`. The web UI is served from `frontend/` by Express.

## First use
Open `http://localhost:3000`. Create an account, then start a conversation.
For local Ollama on a phone, the backend and Ollama must be reachable from the phone's network; `127.0.0.1` refers to the backend machine itself.

## Android APK
1. Open `android/` in Android Studio.
2. Let Gradle sync.
3. For emulator, set `BASE_URL` in `app/build.gradle.kts` to `http://10.0.2.2:3000`.
4. For a physical phone, set it to your computer's LAN IP and use HTTPS for production.
5. Build > Build Bundle(s) / APK(s) > Build APK(s).

The Android app is a WebView shell for the same responsive web client. Do not ship cleartext HTTP in production.

## Production deployment
- Use HTTPS behind a reverse proxy.
- Set a long random `SESSION_SECRET`.
- Set `COOKIE_SECURE=true`.
- Set a strong `ADMIN`-managed deployment process and backups.
- Use PostgreSQL or a managed database for multi-instance deployments.
- Add an isolated execution service only if you can enforce CPU, memory, filesystem, network, and time limits.
- Configure CORS/origin restrictions and monitoring for your domain.
- Do not expose the backend directly without TLS.

## Project structure
```text
backend/       Express API, auth, SQLite, AI provider abstraction
frontend/      Responsive chat interface
android/       Kotlin Android shell + Gradle
```

## License
MIT. See `LICENSE`.
