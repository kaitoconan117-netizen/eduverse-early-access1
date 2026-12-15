# EDUVERSE — Legends of Knowledge (Early Access v0.1.0)

A browser-based 3D fantasy education RPG prototype built with Three.js. The current build includes a stylized procedural 3D academy environment, a playable adventurer, keyboard/touch movement, jumping, training slimes, a knowledge quest and an optional WebSocket presence server.

> This is an early playable prototype, not a finished commercial MMORPG. The current server broadcasts player presence/state but does not yet render remote player avatars, persist accounts, or provide secure authentication. Those are later milestones.

## 1. Run locally

Requirements: Node.js 20+ recommended.

### Frontend
From the project root, start a static server. For example:

```bash
npx serve .
```

Open the local URL printed in the terminal. Do not open `index.html` directly as a file; ES modules need an HTTP server.

### Multiplayer server (optional)
Open a second terminal:

```bash
cd server
npm install
npm start
```

The server listens on port 2567 by default.

To connect the frontend to the server, edit `src/config.js`:

```js
export const SERVER_URL = 'ws://localhost:2567';
```

Refresh the game. For a hosted server use its secure WebSocket URL, usually `wss://...`.

## 2. Deploy the frontend with GitHub Pages

1. Create a new GitHub repository named `eduverse-early-access`.
2. Upload the contents of this folder (not the ZIP file itself).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. Open the URL shown in the Pages section.

The frontend is static and can run on GitHub Pages. Multiplayer only works when a separate WebSocket server is deployed and `src/config.js` is updated.

## 3. Deploy the multiplayer server

Deploy the `server` folder as a separate Node.js web service on a host that supports persistent WebSocket connections (for example Render or Railway).

Typical settings:
- Root directory: `server`
- Build command: `npm install`
- Start command: `npm start`
- Runtime: Node.js

After deployment, copy the service's public secure WebSocket URL (wss://...) into `src/config.js`, commit and push the change. Confirm the hosting provider supports WebSocket upgrades and does not sleep when active players need a persistent connection.

## 4. Controls

Desktop:
- W A S D or arrow keys: move
- Space: jump
- Click: cast basic attack animation
- Menu button: open menu

Android:
- Use the on-screen directional pad
- JUMP and ✦ action buttons

Quest:
- Walk towards the glowing blue crystal
- Answer 7 × 8 correctly to complete the first knowledge trial

## 5. Project structure

```text
eduverse-early-access/
├── index.html
├── style.css
├── README.md
├── src/
│   ├── main.js
│   ├── config.js
│   └── network.js
└── server/
    ├── package.json
    └── server.js
```

## 6. Next development milestones

- v0.2: remote player avatar interpolation, proper authoritative movement, party and chat.
- v0.3: GLB character models and animation, equipment and inventory.
- v0.4: quest database, more subjects, NPC dialogue and dungeon.
- v0.5: accounts, PostgreSQL persistence, moderation and anti-cheat.
- v1.0: expanded world, guilds, raids and production operations.

## 7. Security and production notes

This starter server is a prototype. Do not collect real personal data or expose secrets in frontend code. Before public launch, add authenticated accounts, input validation, rate limiting, database persistence, moderation/reporting tools, backups, privacy policy and server monitoring. Never put database passwords or private API keys in `src/` or any GitHub Pages frontend file.

## 8. Browser support

Use a current Chrome, Edge or Firefox browser with WebGL enabled. Android performance depends on device GPU and memory. The renderer limits pixel ratio to reduce mobile load.
