# Telando

**English** · [Português](README.pt-BR.md)

Share your screen with friends through a link. You share from the app, send the link, and their Telando opens straight into your stream.

- Pick a screen or a window from its thumbnail, with your computer's audio included.
- A fixed personal link (`/your-name`) that friends save, which joins automatically when you go live.
- Viewers can ask for a turn and share their own screen.
- Stays in the Windows tray while streaming.

Windows only. What changed in each version is in the [CHANGELOG](CHANGELOG.md) (in Portuguese).

## Download

Get the installer from the [releases page](https://github.com/dukefissura/telando/releases/latest). It is not code-signed yet, so Windows may warn you the first time: click "More info" and then "Run anyway".

## Stack

| Part | What it is |
| --- | --- |
| `apps/desktop` | Electron + React app that captures and plays the stream |
| `apps/server` | Hono server: rooms, fixed links and LiveKit tokens |
| `apps/web` | The page behind each shared link: opens it in the app or offers the download |
| `packages/core`, `packages/ui`, `packages/config` | Shared logic, UI components and tooling config |
| `e2e` | Playwright tests that launch real app instances |

Streaming runs on [LiveKit](https://livekit.io) (WebRTC). The monorepo uses pnpm workspaces and Turborepo, with Biome for linting and formatting.

## Develop

Requires Node 22 or newer and pnpm (`npm i -g pnpm`).

```bash
pnpm install
cp .env.example .env
pnpm dev:livekit   # in one terminal: downloads and runs LiveKit in dev mode
pnpm dev           # in another: the server and the website
pnpm dev:desktop   # and the app
```

To test the viewer side on the same machine, open a second app with another profile and paste the link into "Entrar com um link" (join with a link):

```bash
pnpm --filter @telando/desktop build
TELANDO_PERFIL=/tmp/telando-amigo pnpm --filter @telando/desktop exec electron .
```

Tests (the `pre-push` hook runs the first three):

```bash
pnpm lint
pnpm typecheck
pnpm test
pnpm e2e   # launches real apps and captures the screen
```

The app's interface is in Portuguese.
