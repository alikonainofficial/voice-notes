# Voice Notes

[![CI](https://github.com/alikonainofficial/voice-notes/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/alikonainofficial/voice-notes/actions/workflows/ci.yml)

Speak, watch your words appear as you talk, and keep the result as a note, with an optional AI clean-up.

**Live demo:** https://alikonainofficial.github.io/voice-notes/

The server runs on a free plan and sleeps when nobody uses it. The first visit after a quiet spell shows a "waking up" banner for up to a minute. Recordings are limited to 60 seconds and a few minutes per day.

<!-- Demo GIF: record → live text → stop → Enhance with AI. Replace this comment with:
![Voice Notes demo](docs/demo.gif) -->

## Features

- **Live transcription** as you speak: grey text is the current guess, normal text is final.
- **No lost words:** audio sent before the connection opens is buffered, pauses don't drop the stream, and Stop waits for the last results.
- **Notes saved in your browser:** search, edit (saved when you click away), copy, download as Markdown, delete.
- **Enhance with AI:** Gemini removes filler words, fixes punctuation, and suggests a title, summary and tags. Applying the AI title or the cleaned text can be undone.
- **Keyboard and accessibility:** the Space bar starts and stops recording, live text is announced to screen readers, and the focus is always visible. Light and dark mode follow your system.

## Architecture

```mermaid
flowchart LR
    subgraph Browser["Browser (GitHub Pages)"]
        UI["React app"] --> W["AudioWorklet<br/>16 kHz PCM"]
        UI --> LS[("localStorage<br/>notes")]
    end
    W -- "Socket.IO (wss)" --> S["Express + Socket.IO<br/>(Render free)"]
    UI -- "HTTPS POST /api/notes/enhance" --> S
    S -- "wss" --> DG["Deepgram streaming<br/>nova-3"]
    S -- "HTTPS" --> GM["Gemini<br/>gemini-3.5-flash-lite"]
```

Notes live only in the browser: there is no database and there are no accounts.

### Socket events

| Direction | Event | Payload | Meaning |
|---|---|---|---|
| client → server | `configure-stream` | `{ sampleRate }` (integer 8000–48000) | Start a stream. Sending it again replaces the current stream. |
| client → server | `incoming-audio` | Int16 PCM chunk (≤ 64 KB) | Audio for the active stream; ignored otherwise. |
| client → server | `stop-stream` | none | Finish the stream; the last results still arrive. |
| server → client | `transcriber-ready` | none | The stream is open. Audio sent earlier is not lost. |
| server → client | `partial` | `string` | Interim text for the phrase being spoken. |
| server → client | `final` | `string` | Final text for a phrase. |
| server → client | `stream-ended` | `{ reason }` | `stopped`, `time-limit`, `closed` or `server-shutdown`. |
| server → client | `stream-error` | `{ code, message }` | `INVALID_CONFIG`, `BUSY`, `DAILY_LIMIT` or `TRANSCRIBER_ERROR`. |

### HTTP endpoints

| Method and path | Response |
|---|---|
| `GET /health` | `{ status: "ok", uptime }` |
| `GET /api/config` | `{ aiEnabled, maxSessionSeconds }` |
| `POST /api/notes/enhance` with `{ text }` (1–6000 characters) | `{ title, summary, tags, cleanedText, model }` |

Errors are JSON: `{ error: { code, message } }`.

## Engineering highlights

- **AudioWorklet pipeline at 16 kHz.** The microphone is captured on the browser's audio thread, downsampled from 44.1/48 kHz to 16 kHz Int16 PCM in 100 ms chunks, and fully released on Stop (every track stopped, the AudioContext closed).
- **No lost words.** The server buffers early audio (up to 10 s) until Deepgram's socket opens, sends `KeepAlive` during silence so pauses don't end the stream, and on Stop sends `CloseStream` and waits for the final results before ending.
- **A pure transcript reducer.** Final text and the current partial guess are kept apart, so a partial can never be saved into a note. That separation fixes the duplicated-words bug by design.
- **Limits for a public demo.** 60 s per recording, 3 recordings at once, 10 minutes per IP per day, 10 AI requests per IP per hour, an origin allow-list enforced before the socket connects, and a 64 KB message cap.
- **Structured AI output, validated.** Gemini is asked for JSON in a fixed schema, and a stricter zod schema checks every answer. The transcript is fenced so it can't act as instructions, and a transient failure is retried once.
- **Tests with fakes and no network.** The server takes the transcriber and the AI service as parameters, so the tests use fakes (including a local fake Deepgram socket server). The suite passes with networking switched off, and CI uses no secrets.

## Run it locally

Requirements: Node 22 (see `.nvmrc`), a [Deepgram](https://console.deepgram.com) API key, and optionally a [Gemini](https://aistudio.google.com/) API key.

```bash
git clone https://github.com/alikonainofficial/voice-notes.git voice-notes
cd voice-notes
npm --prefix server ci && npm --prefix client ci
cp server/.env.example server/.env   # then add your keys
npm run dev                           # server on :8080, client on :5173
```

Open http://localhost:5173.

### Environment variables

**Server** (`server/.env`, or the hosting dashboard):

| Variable | Default | Purpose |
|---|---|---|
| `DEEPGRAM_API_KEY` | none | Deepgram key. Required in production. |
| `ALLOWED_ORIGINS` | `http://localhost:5173` | Comma-separated browser origins allowed to connect. Required in production. |
| `GEMINI_API_KEY` | none | Turns on AI clean-up. Without it, AI is hidden. |
| `GEMINI_MODEL` | `gemini-3.5-flash-lite` | Gemini model for AI clean-up. |
| `PORT` | `8080` | HTTP port. |
| `NODE_ENV` | `development` | `production` makes missing required settings stop the server at startup. |
| `TRUST_PROXY` | `0` | `1` behind a proxy (Render), so per-IP limits use `X-Forwarded-For`. |
| `MAX_SESSION_SECONDS` | `60` | Longest recording. |
| `MAX_CONCURRENT_STREAMS` | `3` | Recordings at once across the server. |
| `DAILY_SECONDS_PER_IP` | `600` | Recording seconds per IP per UTC day. |
| `ENHANCE_PER_HOUR` | `10` | AI requests per IP per hour. |

**Client** (build time):

| Variable | Default | Purpose |
|---|---|---|
| `VITE_SERVER_URL` | `http://localhost:8080` | Where the server is. |
| `VITE_BASE` | `/` | Base path; the Pages workflow sets `/<repo-name>/`. |

## Testing

```bash
npm run lint
npm test        # server and client (Vitest)
npm run build
```

The server tests start the real Socket.IO server with a fake transcriber, a local fake Deepgram server and a fake Gemini client. The client tests use Testing Library with fake microphone and socket hooks. CI (`.github/workflows/ci.yml`) runs lint, tests and the client build for both packages on every push and pull request. Deployment steps and rollback are in [`docs/DEPLOY.md`](docs/DEPLOY.md).

## Known limitations

- **One server instance.** The limits are kept in memory, so they reset when the server restarts or falls asleep, and they wouldn't be shared across several instances.
- **Notes stay in one browser.** Clearing site data deletes them; use **Download .md** to keep a copy.
- **Cold starts.** The free server sleeps after 15 minutes without traffic and takes about a minute to wake.
- **English only**, with a 60-second limit per recording in the public demo.

## Origin

Started in 2024 as a take-home exercise; rebuilt and extended in 2026.

## License

[MIT](LICENSE) © 2026 Ali Konain
