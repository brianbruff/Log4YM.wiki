# Building from Source

## Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| **.NET SDK** | 10.0+ | Backend server |
| **Node.js** | 20+ | Frontend build and Electron |
| **npm** | 10+ | Package management |
| **MongoDB** | 7+ | Database |
| **Git** | Latest | Source control |

## Clone the Repository

```bash
git clone https://github.com/brianbruff/Log4YM.git
cd Log4YM
```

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

Frontend starts on `http://localhost:5173` with hot module replacement (HMR).

Vite automatically proxies:
- `/api/*` -> `http://localhost:5050`
- `/hubs/*` -> `http://localhost:5050` (including WebSocket upgrade)

### Terminal 3: Electron Desktop (Optional)

```bash
cd src/Log4YM.Desktop
npm install
npm run dev:vite
```

This launches the Electron app pointing to the Vite dev server.

> **Tip**: You can skip Terminal 3 and just use `http://localhost:5173` in your browser during development.

## Docker Development

For a fully containerized environment:

```bash
docker compose -f docker-compose.dev.yml up
```

This starts Nginx (port 8080), backend, frontend, and MongoDB.

## Running Tests

### Backend Tests

```bash
# All unit tests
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

| Category | When | Cost |
|----------|------|------|
| Unit | Always | Free |
| Integration | Always | Free |
| LiveAI | `AI_LIVE_TESTS=true` | ~$0.01/test |
| RateLimited | `QRZ_LIVE_TESTS=true` | Free but rate-limited |

## Building for Distribution

### Step 1: Install Dependencies

```bash
cd src/Log4YM.Desktop
npm install

cd ../Log4YM.Web
npm install
```

### Step 2: Build and Package

```bash
cd src/Log4YM.Desktop

# macOS (builds ARM64 DMG and ZIP)
npm run package:mac

# Windows x64 (NSIS installer)
npm run package:win

# Windows x86
npm run package:win-x86

# Linux (AppImage + DEB)
npm run package:linux

# All platforms
npm run package:all
```

Each package script:
1. Builds the React frontend (`npm run build` in Log4YM.Web)
2. Publishes the .NET backend as self-contained
3. Copies the frontend to the backend's wwwroot
4. Packages everything with electron-builder

### Build Output

Packages are created in `src/Log4YM.Desktop/dist/`:

| Platform | File |
|----------|------|
| Windows x64 | `Log4YM-{version}-win-x64.exe` |
| Windows x86 | `Log4YM-{version}-win-ia32.exe` |
| macOS ARM64 | `Log4YM-{version}-mac-arm64.dmg` |
| Linux x64 | `Log4YM-{version}-linux-x64.AppImage` |
| Linux x64 | `log4ym_{version}_amd64.deb` |

## Project Structure

```
src/
├── Log4YM.Server/           # .NET backend
│   ├── Controllers/         # 12 REST API controllers
│   ├── Hubs/                # SignalR hub (LogHub)
│   ├── Services/            # 18+ business logic services
│   └── Program.cs           # Startup and DI config
├── Log4YM.Web/              # React frontend
│   ├── src/plugins/         # 18+ panel components
│   ├── src/store/           # Zustand state stores
│   ├── src/hooks/           # SignalR hooks
│   ├── src/api/             # API client + SignalR service
│   └── src/components/      # Shared components
├── Log4YM.Desktop/          # Electron app
│   ├── main.js              # Main process (417 lines)
│   ├── preload.js           # IPC security bridge
│   └── updater.js           # GitHub release updater
├── Log4YM.Contracts/        # Shared DTOs
│   ├── Models/              # MongoDB document models
│   └── Events/              # SignalR event records
└── Log4YM.Server.Tests/     # Unit + integration tests
```

## CI/CD

GitHub Actions workflows:

- **Tests**: Run automatically on PRs targeting `main`
- **Release**: Build and publish packages for all platforms

### Required Secrets for CI

| Secret | Purpose |
|--------|---------|
| `AI_LIVE_TESTS` | Enable AI tests |
| `OPENAI_API_KEY` | OpenAI API key for AI tests |
| `ANTHROPIC_API_KEY` | Anthropic API key for AI tests |
| `QRZ_LIVE_TESTS` | Enable QRZ tests |
| `QRZ_USERNAME` | QRZ credentials for tests |
| `QRZ_PASSWORD` | QRZ credentials for tests |
| `QRZ_API_KEY` | QRZ API key for tests |

## HTTPS for Remote Development

If accessing the dev server remotely (e.g., from a tablet on the same network), WebGL requires a secure context:

```bash
cd src/Log4YM.Web
VITE_HTTPS=true npm run dev
```

This enables the Vite basic-SSL plugin for local HTTPS.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests (`dotnet test` + `npm run test`)
5. Submit a pull request targeting `main`
