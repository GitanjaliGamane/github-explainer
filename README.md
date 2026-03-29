# RepoLens 🔍
### AI-Powered GitHub Repository Explainer

A full-stack web app that takes any GitHub URL and returns:
- **AI-generated summary** — plain-English explanation of what the repo does
- **Architecture diagram** — visual SVG diagram of key components
- **File tree browser** — collapsible interactive file structure
- **Language breakdown** — color-coded language usage bar
- **Top contributors** — avatars, usernames, commit counts
- **Tech stack detection** — AI-identified technologies

Built with **React** (frontend) + **Node/Express** (backend) + **Claude AI** (Anthropic).

---

## 🚀 Setup & Run

### 1. Clone and install dependencies

```bash
git clone <your-repo-url>
cd github-explainer
npm run install:all
```

### 2. Configure the server

```bash
cd server
cp .env.example .env
# Edit .env and add your ANTHROPIC_API_KEY
```

Get your API key at: https://console.anthropic.com

### 3. Run the app

```bash
# From root — runs both server (port 3001) and client (port 3000)
npm run dev
```

Then open: **http://localhost:3000**

---

## 📁 Project Structure

```
github-explainer/
├── server/
│   ├── index.js        # Express API server
│   └── package.json
├── client/
│   ├── public/
│   │   └── index.html
│   └── src/
│       ├── App.jsx              # Main app component
│       ├── index.js             # Entry point
│       ├── index.css            # Global styles
│       └── components/
│           ├── FileTree.jsx     # Collapsible file tree
│           ├── ArchDiagram.jsx  # SVG architecture diagram
│           └── LangBar.jsx      # Language usage bar
└── package.json        # Root with concurrently
```

---

## 🔌 API

### `POST /api/explain`

**Request body:**
```json
{
  "url": "https://github.com/facebook/react",
  "githubToken": "ghp_optional_token"
}
```

**Response:**
```json
{
  "owner": "facebook",
  "repo": "react",
  "meta": { "fullName": "...", "stars": 0, ... },
  "languages": { "JavaScript": 1234567 },
  "contributors": [{ "login": "...", "avatar": "...", "contributions": 0 }],
  "tree": [...],
  "ai": {
    "summary": "...",
    "purpose": "...",
    "techStack": [...],
    "keyFeatures": [...],
    "architecture": "...",
    "diagramNodes": [...],
    "diagramEdges": [...],
    "gettingStarted": "..."
  }
}
```

---

## ⚙️ Environment Variables

| Variable | Required | Description |
|---|---|---|
| `ANTHROPIC_API_KEY` | ✅ Yes | Your Anthropic API key |
| `PORT` | No | Server port (default: 3001) |

---

## 📝 Notes

- GitHub's API has a rate limit of **60 requests/hour** for unauthenticated requests. Add a GitHub Personal Access Token in the UI for higher limits.
- The optional GitHub token is **never stored** — it's sent with each request and used only server-side.
- AI analysis uses **Claude Sonnet** via the Anthropic API.
