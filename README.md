# Remote Browser Control System

A local-only, full-stack application that streams a headless Chromium browser from a Docker container to a web UI and lets you interact with it remotely — like a lightweight TeamViewer for the browser.

Everything runs on your machine. No cloud deployment is required.

## Project Overview

| Layer | Stack |
|-------|-------|
| Frontend | Next.js (App Router), React, TypeScript, Tailwind CSS, Socket.IO Client |
| Backend | Node.js, Express, Socket.IO, Playwright, Dockerode |
| Container | Docker, Chromium (Playwright base image) |

### How it works

1. Click **Start Browser** in the web UI.
2. The backend builds (if needed) and starts a Docker container running headless Chromium with Chrome DevTools Protocol (CDP) on port `9222`.
3. Playwright connects to Chromium via `connectOverCDP`.
4. The backend captures JPEG screenshots ~10 times per second and streams them over Socket.IO.
5. Mouse clicks, keyboard input, scroll, and URL navigation from the UI are forwarded to Playwright and executed in the remote browser.

## Architecture Diagram

```mermaid
flowchart LR
  subgraph Client["Next.js Client :3000"]
    UI[Web UI]
    SOC_C[Socket.IO Client]
    UI --> SOC_C
  end

  subgraph Server["Express + Socket.IO :3001"]
    SH[socketHandler]
    BM[browserManager]
    ST[streaming]
    AC[actions]
    DM[dockerManager]
    SH --> DM
    SH --> BM
    SH --> ST
    SH --> AC
    ST --> BM
    AC --> BM
  end

  subgraph Docker["Docker Container"]
    CHR[Chromium Headless :9222 CDP]
  end

  SOC_C <-->|WebSocket| SH
  DM -->|create/start/stop| Docker
  BM <-->|connectOverCDP| CHR
  ST -->|screenshots| SOC_C
```

## Folder Structure

```
TeamBLD/
├── client/                    # Next.js frontend
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   └── globals.css
│   ├── components/
│   │   ├── BrowserViewport.tsx
│   │   ├── Toolbar.tsx
│   │   ├── AddressBar.tsx
│   │   └── ControlPanel.tsx
│   ├── hooks/
│   │   └── useSocket.ts
│   └── types/
├── server/                    # Express + Socket.IO backend
│   ├── index.ts
│   ├── socket/
│   │   └── socketHandler.ts
│   ├── browser/
│   │   ├── browserManager.ts
│   │   ├── streaming.ts
│   │   └── actions.ts
│   ├── docker/
│   │   └── dockerManager.ts
│   └── types/
├── docker/
│   ├── Dockerfile
│   └── entrypoint.sh
├── package.json
└── README.md
```

## Prerequisites

- **Node.js** 18+ (20+ recommended)
- **npm**
- **Docker Desktop** (or Docker Engine + daemon running)
- **Windows / macOS / Linux** — local development only

> The backend uses Dockerode to talk to the Docker socket. On Windows and macOS, Docker Desktop must be running.

## Setup Instructions

### 1. Clone and install dependencies

```bash
cd TeamBLD
npm install
npm run install:all
```

### 2. Install Playwright browsers (host connection library)

Playwright is used on the **host** to connect over CDP. Install its browser bindings:

```bash
cd server
npx playwright install chromium
```

### 3. Configure the client (optional)

```bash
cp client/.env.local.example client/.env.local
```

Default Socket.IO URL: `http://localhost:3001`

### 4. Ensure Docker is running

```bash
docker info
```

If this fails, start Docker Desktop and try again.

## Run Commands

### Development (recommended)

From the project root:

```bash
npm run dev
```

This starts:

- **Backend** — http://localhost:3001
- **Frontend** — http://localhost:3000

### Run separately

```bash
# Terminal 1 — backend
npm run dev:server

# Terminal 2 — frontend
npm run dev:client
```

### Production build

```bash
npm run build
npm run start:server   # Terminal 1
npm run start:client   # Terminal 2
```

## Usage

1. Open http://localhost:3000
2. Confirm **Server: Connected** (green indicator)
3. Click **Start Browser** — first run builds the Docker image (may take a few minutes)
4. Wait for **Browser: running** and the stream to appear
5. **Click** the viewport to focus it, then:
   - **Click** anywhere to interact with the page
   - **Type** to send keyboard input
   - **Scroll** with the mouse wheel
6. Enter a URL in the address bar and click **Navigate**
7. Click **Stop Browser** when finished

## WebSocket Events

### Client → Server

| Event | Payload |
|-------|---------|
| `start-browser` | — |
| `stop-browser` | — |
| `mouse-click` | `{ x, y }` |
| `keyboard-input` | `{ key }` |
| `scroll` | `{ deltaY }` |
| `navigate` | `{ url }` |

### Server → Client

| Event | Payload |
|-------|---------|
| `frame` | `{ image, width, height }` |
| `status` | `{ state, message? }` |
| `error` | `{ message }` |

## Design Decisions

| Decision | Rationale |
|----------|-----------|
| **Docker + CDP + Playwright** | Keeps Chromium isolated in a container while reusing Playwright's robust automation API on the host |
| **JPEG screenshots over Socket.IO** | Simple, reliable streaming without WebRTC complexity; good enough for local LAN-speed latency |
| **~100 ms capture interval** | Balances smoothness vs CPU/network load on a single machine |
| **Coordinate scaling on the client** | Viewport may be displayed at a different size than the 1280×720 capture; clicks are mapped proportionally |
| **Auto Docker image build** | First `start-browser` builds `remote-browser-chromium` if missing — no manual `docker build` step |
| **Session survives client disconnect** | Browser keeps running if you refresh the page; stop explicitly via **Stop Browser** |

## Error Handling

The app surfaces user-friendly messages for:

- Docker not installed or daemon not running
- Container launch / Chromium CDP timeout (includes container logs when available)
- Invalid URLs
- Actions attempted while browser is not running
- WebSocket disconnects (reconnects automatically)
- Browser / screenshot failures during navigation or shutdown

## Troubleshooting

### "Chromium remote debugging port did not become ready in time"

This usually means the Docker container started but Chromium was not reachable on port `9222`. Common causes on Windows:

1. **Stale Docker image** — remove old images and restart:
   ```powershell
   docker rm -f remote-browser-chromium
   docker rmi remote-browser-chromium remote-browser-chromium:v2
   ```
   Then click **Start Browser** again (builds `remote-browser-chromium:v3` automatically).

2. **Check container logs**:
   ```powershell
   docker logs remote-browser-chromium
   ```

3. **Verify CDP from host** (container must be running):
   ```powershell
   curl http://127.0.0.1:9222/json/version
   ```
   You should see JSON with a `Browser` field.

4. **Restart the backend** after pulling code updates so the new Docker image tag is used.

## Limitations

- **Single session** — one browser container at a time
- **Screenshot-based streaming** — not true video; frame rate depends on CPU and page complexity
- **Fixed viewport** — 1280×720; no dynamic resize yet
- **Single tab** — no multi-tab UI
- **Keyboard modifiers** — Ctrl/Cmd/Alt combos are not forwarded (basic typing and special keys only)
- **First start is slow** — Docker image build on first run
- **Local only** — no authentication; do not expose ports to untrusted networks

## Future Improvements

- [ ] WebRTC or MJPEG for smoother streaming
- [ ] Multiple tabs and tab switching
- [ ] Resizable viewport
- [ ] Clipboard copy/paste support
- [ ] Screenshot download button
- [ ] Session recording (frame capture to video)
- [ ] Reconnect / session persistence across server restarts
- [ ] Browser history navigation (back/forward)
- [ ] Modifier key support (Ctrl+C, etc.)

## Health Check

```bash
curl http://localhost:3001/health
```

Returns Docker availability status:

```json
{ "status": "ok", "docker": true }
```

## License

MIT
