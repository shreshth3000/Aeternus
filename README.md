# Aeternus

An AI-powered browser agent that can control a Chromium-based browser via natural language commands. Built on top of the browser-use library with a custom Electron frontend.

![Aeternus Logo](aeternus_logo.png)

## Features

- 🌐 **Custom Electron Browser** - A fully-featured browser with tabs, navigation, and URL bar
- 🤖 **AI Agent Sidebar** - Chat interface to control the browser with natural language
- 🔗 **CDP Integration** - Chrome DevTools Protocol for precise browser control
- 🎨 **Cosmic Dark Theme** - Sleek, modern UI with purple accents

## Architecture

```
aeternus/          # Core agent library (forked from browser-use)
aeternus_app/      # Electron + React frontend
backend/           # FastAPI WebSocket server
```

## Prerequisites

- **Python 3.11+** (3.13 recommended)
- **Node.js 18+**
- **uv** (Python package manager) - [Install uv](https://docs.astral.sh/uv/getting-started/installation/)

## Setup Instructions

### macOS

```bash
# 1. Clone the repository
git clone https://github.com/shreshth3000/Aeternus.git
cd Aeternus

# 2. Install Python dependencies
uv sync

# 3. Install Node.js dependencies
cd aeternus_app
npm install
cd ..

# 4. Set up environment variables
cp .env.example .env
# Edit .env and add your BROWSER_USE_API_KEY
```

### Windows

```powershell
# 1. Clone the repository
git clone https://github.com/shreshth3000/Aeternus.git
cd Aeternus

# 2. Install Python dependencies
uv sync

# 3. Install Node.js dependencies
cd aeternus_app
npm install
cd ..

# 4. Set up environment variables
copy .env.example .env
# Edit .env and add your BROWSER_USE_API_KEY
```

## Running the Application

### Terminal 1: Start the Electron App

```bash
cd aeternus_app
npm run electron:dev
```

### Terminal 2: Start the Backend Server

**macOS:**
```bash
uv run python backend/server.py
```

**Windows:**
```powershell
uv run python backend/server.py
```

The app will launch with:
- **Electron Browser** on your screen
- **Backend API** at `http://localhost:8000`
- **CDP DevTools** at port `9333`

## Usage

1. **Browse normally** - Use the URL bar, back/forward buttons, and tabs
2. **Open Agent Sidebar** - The right panel shows the Aeternus AI agent
3. **Give commands** - Type natural language instructions like:
   - "Search for the latest news about AI"
   - "Go to github.com and find popular Python projects"
   - "Fill out the contact form with my details"

## Environment Variables

Create a `.env` file in the root directory:

```env
BROWSER_USE_API_KEY=your_api_key_here
```

## Development

### Project Structure

```
├── aeternus/                 # Core agent library
│   ├── agent/               # Agent logic and prompts
│   ├── browser/             # Browser control and CDP
│   ├── dom/                 # DOM parsing and interaction
│   └── llm/                 # LLM integrations
├── aeternus_app/            # Electron frontend
│   ├── electron/            # Main process (main.ts, preload.cts)
│   ├── src/                 # React components
│   └── package.json
├── backend/                 # FastAPI server
│   └── server.py
└── pyproject.toml           # Python dependencies
```

### Building for Production

```bash
cd aeternus_app
npm run build
```

## Troubleshooting

### Buttons not working
- Ensure the Electron app compiled the preload script correctly
- Check DevTools console for `electronAPI available: true`

### Backend connection issues
- Verify the backend is running on port 8000
- Check that CDP port 9333 is not in use by another process

### Windows-specific issues
- Use PowerShell or Windows Terminal (not cmd.exe)
- Ensure Python and Node.js are in your PATH

## License

MIT License

## Credits

Built on top of [browser-use](https://github.com/browser-use/browser-use) library.
