# Magic Memory & Tic Tac Toe

Two classic mini-games in one repo:

- **Magic Memory** — flip cards and match pairs.
- **Tic Tac Toe** — X vs O with human or AI opponent.

This README explains setup, gameplay, developer scripts, testing, and how to extend or theme both games.

---

## 🔧 Quick Start

### Option A — Open statically (no backend)
1. Clone repo
2. Open either game’s `index.html` in a browser:
   - `apps/magic-memory/index.html`
   - `apps/tic-tac-toe/index.html`

### Option B — Serve locally (recommended)
```bash
# from repo root
npm i -g http-server
http-server . -p 5173
# open http://localhost:5173/apps/magic-memory/ or /apps/tic-tac-toe/
 
