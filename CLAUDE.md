# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

CodeInterviewAssist is an Electron-based desktop application that helps users during technical interviews by providing AI-powered analysis of coding problems and generating solutions. The application operates as an invisible window that can capture screenshots of interview questions and provide real-time assistance using OpenAI, Google Gemini, or Anthropic Claude APIs.

**Key characteristics:**
- Free, open-source alternative to paid interview prep tools
- Runs locally with complete privacy
- Supports multiple AI providers (OpenAI, Gemini, Anthropic)
- Uses global keyboard shortcuts for stealth operation
- Window remains invisible to specific screen-sharing tools

## Architecture

### Core Structure

The application follows an Electron architecture with clear separation between main process and renderer:

**Main Process (`electron/`):**
- `main.ts` - Application entry point, window management, and state orchestration
- `ProcessingHelper.ts` - Handles all AI API communication (OpenAI, Gemini, Anthropic)
- `ScreenshotHelper.ts` - Manages screenshot capture, storage, and queue management
- `shortcuts.ts` - Registers and handles global keyboard shortcuts
- `ConfigHelper.ts` - Manages configuration persistence (API keys, model settings, preferences)
- `ipcHandlers.ts` - IPC communication bridge between main and renderer processes
- `preload.ts` - Exposes secure API to renderer via context bridge

**Renderer Process (`src/`):**
- `App.tsx` - Root component, handles initialization and global state
- `_pages/` - Main view components (Queue, Solutions, Debug, SubscribedApp)
- `components/` - Reusable UI components organized by feature
- `contexts/` - React contexts (toast notifications)
- `types/` - TypeScript type definitions

### Data Flow

1. **Screenshot Capture**: User presses Ctrl/Cmd+H → `shortcuts.ts` → `ScreenshotHelper.ts` captures screen → stores in queue
2. **Processing**: User presses Ctrl/Cmd+Enter → `ProcessingHelper.ts` sends screenshots to AI API → extracts problem → generates solution
3. **Display**: Results sent via IPC → React components update → user sees solutions
4. **State Management**: Main process maintains authoritative state, renderer uses React Query for data synchronization

### AI Provider Integration

The app supports three AI providers with a unified interface:

- **OpenAI**: Uses GPT-4o and GPT-4o-mini models
- **Gemini**: Uses Gemini 1.5 Pro and Gemini 2.0 Flash models
- **Anthropic**: Uses Claude 3.7 Sonnet, Claude 3.5 Sonnet, and Claude 3 Opus models

All API integration logic is centralized in `electron/ProcessingHelper.ts`. The app allows selecting different models for three stages:
- Problem extraction (from screenshots)
- Solution generation
- Debugging assistance

To add a new AI provider, modify:
1. `electron/ProcessingHelper.ts` - Add API client and request handling
2. `src/components/Settings/SettingsDialog.tsx` - Add UI controls for provider selection
3. `electron/ConfigHelper.ts` - Update configuration schema

## Development Commands

### Setup and Development
```bash
# Install dependencies
npm install

# Clean build artifacts (RECOMMENDED before running)
npm run clean

# Run in development mode with hot reload
npm run dev

# Run without cleaning (faster restarts during development)
npm start

# Build for production
npm run build

# Run production build
npm run run-prod
```

### Platform-Specific Launch Scripts

**Windows:**
```bash
stealth-run.bat
```

**macOS/Linux:**
```bash
chmod +x stealth-run.sh
./stealth-run.sh
```

These scripts automatically clean, build, and launch the app in invisible mode.

### Building Distributables
```bash
# macOS (DMG + ZIP)
npm run package-mac

# Windows (NSIS installer)
npm run package-win

# Generic build
npm run package
```

Output location: `release/` directory

### Testing and Linting
```bash
# Run linter
npm run lint

# Tests (currently not implemented)
npm test
```

## Global Keyboard Shortcuts

These shortcuts work globally even when the app window is not focused:

- `Ctrl/Cmd + B` - Toggle window visibility
- `Ctrl/Cmd + H` - Take screenshot
- `Ctrl/Cmd + L` - Delete last screenshot
- `Ctrl/Cmd + Enter` - Process screenshots and generate solution
- `Ctrl/Cmd + R` - Start new problem (reset state and queues)
- `Ctrl/Cmd + Q` - Quit application
- `Ctrl/Cmd + [` - Decrease window opacity
- `Ctrl/Cmd + ]` - Increase window opacity
- `Ctrl/Cmd + -` - Zoom out
- `Ctrl/Cmd + 0` - Reset zoom
- `Ctrl/Cmd + =` - Zoom in
- `Ctrl/Cmd + Arrow keys` - Move window position

Shortcuts are registered in `electron/shortcuts.ts`.

## Configuration and State

### Configuration Storage

User settings are stored in platform-specific locations:
- **Windows**: `C:\Users\[USERNAME]\AppData\Roaming\interview-coder-v1\config.json`
- **macOS**: `/Users/[USERNAME]/Library/Application Support/interview-coder-v1/config.json`
- **Linux**: `~/.config/interview-coder-v1/config.json`

Configuration includes:
- API provider selection (openai/gemini/anthropic)
- API key (stored locally, never transmitted except to chosen AI provider)
- Model selections for extraction, solution, and debugging
- Language preference
- Window opacity

### Screenshot Storage

Screenshots are stored temporarily in the user data directory:
- Main screenshots: `[userData]/screenshots/`
- Debug screenshots: `[userData]/extra_screenshots/`
- Temporary captures: `[temp]/interview-coder-screenshots/`

Screenshot directories are cleaned on app startup to ensure fresh state.

### Application State

The main process in `electron/main.ts` maintains the authoritative state:
- Current view (`queue` | `solutions` | `debug`)
- Screenshot queues (max 5 screenshots)
- Window position, size, visibility
- Processing status and problem information

## Adding Programming Languages

Language support is dynamic and keyboard-navigable. To add a new language:

1. Add language to `src/components/shared/LanguageSelector.tsx`
2. The system automatically adapts - no hardcoded limits
3. User preference is persisted in config

## Important Development Notes

### Window Invisibility

The app uses Electron's window manipulation features to remain invisible to certain screen capture tools. This is achieved through:
- `setIgnoreMouseEvents()` for click-through capability
- `setVisibleOnAllWorkspaces()` for multi-desktop visibility
- `setAlwaysOnTop()` for persistent foreground presence
- Specific window flags and settings in `electron/main.ts`

### IPC Communication

All communication between renderer and main process goes through the secure context bridge defined in `electron/preload.ts`. Available APIs:
- `window.electronAPI.takeScreenshot()`
- `window.electronAPI.processScreenshots()`
- `window.electronAPI.saveApiKey()`
- `window.electronAPI.onSolutionStart()` (and other event listeners)

### React Query Usage

The renderer uses TanStack Query (React Query) for data fetching and caching:
- Query keys: `["screenshots"]`, `["problem_statement"]`, `["solution"]`, `["new_solution"]`
- Stale time: 0 (always fresh)
- Garbage collection time: Infinity (never auto-cleanup)
- No automatic refetch on window focus

## Code Style and Patterns

- TypeScript strict mode enabled
- React functional components with hooks
- Async/await for all async operations
- Event-driven architecture with EventEmitter
- Error handling with try-catch and proper error propagation
- Console logging for debugging (visible in Electron DevTools)

## Dependencies

Key dependencies to be aware of:
- `electron` - Desktop app framework
- `react` + `react-dom` - UI framework
- `openai` - OpenAI API client
- `@anthropic-ai/sdk` - Anthropic API client
- `axios` - HTTP client (used for Gemini API)
- `screenshot-desktop` - Cross-platform screenshot capture
- `electron-store` - Configuration persistence
- `@radix-ui/*` - Headless UI components
- `tailwindcss` - Styling
- `vite` - Build tool and dev server

## Build Configuration

- **Vite**: Port 54321 for dev server (configured in `vite.config.ts`)
- **Output**: `dist/` for renderer, `dist-electron/` for main process
- **TypeScript**: Separate configs for main (`tsconfig.electron.json`) and renderer (`tsconfig.json`)
- **Electron Builder**: Configuration in `package.json` under `build` key

## Troubleshooting

Common issues and solutions:

1. **App won't start**: Run `npm run clean` before building
2. **Window not visible**: Press Ctrl/Cmd+B multiple times, adjust opacity with Ctrl/Cmd+[/]
3. **API key issues**: Delete config file and re-enter API key
4. **Screenshot permission denied**: Enable Screen Recording permission in system settings
5. **Window movement issues**: Some window managers (e.g., Rectangle Pro) may interfere

## Community and Contributions

This is a community-driven project with no commercial backing. Feature additions should come through community contributions. The project exists as a free alternative to expensive paid tools.

## License

AGPL-3.0-or-later - Modifications must be shared under the same license.
