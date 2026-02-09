# Building from Source

> This page is for developers. For installing the desktop app, see [Getting Started](Getting-Started).

---

## Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| .NET SDK | 10.0+ | Backend server |
| Node.js | 20+ | Frontend build and Electron |
| npm | 10+ | Package management |
| MongoDB | 7+ | Database |
| Git | Latest | Source control |

---

## Clone the Repository

```bash
git clone https://github.com/brianbruff/Log4YM.git
cd Log4YM
```

---

## Development with Hot Reload (Recommended)

Run three terminals simultaneously:

### Terminal 1: .NET Backend

```bash
cd src/Log4YM.Server
dotnet run
```

Backend starts on `http://localhost:5050`.

### Terminal 2: Vite Frontend

```bash
cd src/Log4YM.Web
npm install
npm run dev
```

Frontend starts on `http://localhost:5173` with hot module replacement.

Vite automatically proxies `/api/*` and `/hubs/*` to the backend, including WebSocket upgrades.

### Terminal 3: Electron Desktop (Optional)

```bash
cd src/Log4YM.Desktop
npm install
npm run dev:vite
```

> **Tip**: You can skip Terminal 3 and just use `http://localhost:5173` in your browser during development.

---

## Docker Development

For a fully containerized environment:

```bash
docker compose -f docker-compose.dev.yml up
```

This starts Nginx (port 8080), backend, frontend, and MongoDB.

---

## Running Tests

### Backend Tests

```bash
# Unit tests
dotnet test src/Log4YM.Server.Tests --filter "Category=Unit"

# Integration tests
dotnet test src/Log4YM.Server.Tests --filter "Category=Integration"

# AI live tests (requires API keys, costs money)
AI_LIVE_TESTS=true OPENAI_API_KEY=xxx dotnet test src/Log4YM.Server.Tests --filter "Category=LiveAI"

# QRZ rate-limited tests
QRZ_LIVE_TESTS=true QRZ_USERNAME=xxx QRZ_PASSWORD=xxx \
  dotnet test src/Log4YM.Server.Tests --filter "Category=RateLimited"
```

### Frontend Tests

```bash
cd src/Log4YM.Web
npm run test           # Run once
npm run test:watch     # Watch mode
npm run test:coverage  # With coverage
```

### Test Categories

| Category | When It Runs | Cost |
|----------|-------------|------|
| Unit | Always | Free |
| Integration | Always | Free |
| LiveAI | `AI_LIVE_TESTS=true` | ~$0.01/test |
| RateLimited | `QRZ_LIVE_TESTS=true` | Free but rate-limited |

---

## Building for Distribution

### Install Dependencies

```bash
cd src/Log4YM.Desktop && npm install
cd ../Log4YM.Web && npm install
```

### Build and Package

```bash
cd src/Log4YM.Desktop

npm run package:mac      # macOS (ARM64 DMG + ZIP)
npm run package:win      # Windows x64 (NSIS installer)
npm run package:win-x86  # Windows x86
npm run package:linux    # Linux (AppImage + DEB)
npm run package:all      # All platforms
```

Each package script: builds the React frontend, publishes the .NET backend as self-contained, copies the frontend to wwwroot, and packages everything with electron-builder.

### Build Output

Packages are created in `src/Log4YM.Desktop/dist/`:

| Platform | File |
|----------|------|
| Windows x64 | `Log4YM-{version}-win-x64.exe` |
| Windows x86 | `Log4YM-{version}-win-ia32.exe` |
| macOS ARM64 | `Log4YM-{version}-mac-arm64.dmg` |
| Linux x64 | `Log4YM-{version}-linux-x64.AppImage` |
| Linux x64 | `log4ym_{version}_amd64.deb` |

---

## CI/CD

GitHub Actions workflows:
- **Tests** — Run automatically on PRs targeting `main`
- **Release** — Build and publish packages for all platforms

### Required Secrets

| Secret | Purpose |
|--------|---------|
| `AI_LIVE_TESTS` | Enable AI tests |
| `OPENAI_API_KEY` | OpenAI API key |
| `ANTHROPIC_API_KEY` | Anthropic API key |
| `QRZ_LIVE_TESTS` | Enable QRZ tests |
| `QRZ_USERNAME` / `QRZ_PASSWORD` / `QRZ_API_KEY` | QRZ credentials |

---

## HTTPS for Remote Development

If accessing the dev server from another device on your network, WebGL requires a secure context:

```bash
cd src/Log4YM.Web
VITE_HTTPS=true npm run dev
```

---

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests (`dotnet test` + `npm run test`)
5. Submit a pull request targeting `main`
