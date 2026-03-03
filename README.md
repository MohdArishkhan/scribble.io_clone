# Skribbl Clone

Live demo: https://skribble-clone.netlify.app/

Skribbl Clone is a real-time, multiplayer drawing and guessing game inspired by Skribbl.io. Players take turns drawing a secret word while others guess in real time. This repository contains a Vite + React client and a Node.js server for game logic and realtime communication.

**Features**
- **Real-time gameplay:** Drawing and guessing with socket-based updates.
- **Player management:** Join/leave, avatars, and score tracking.
- **Simple UI:** Canvas tools, color palette, and chat.

**Tech stack**
- **Client:** React, Vite, SCSS
- **Server:** Node.js, Express, WebSocket (or Socket.IO)
- **Optional:** MongoDB for persistence (if enabled)

**Quick Start (Local)**

Prerequisites: Node.js (16+) and npm

- **Client**

	1. Open a terminal and run:

		 `cd client`
		 `npm install`
		 `npm run dev`

- **Server**

	1. In another terminal run:

		 `cd server`
		 `npm install`
		 `node index.js`

	If a start script exists you can also run `npm start` inside the `server` folder.

The client usually runs on `http://localhost:5173` (Vite default) and the server on `http://localhost:3000` unless configured otherwise.

**Project Structure**
- [client](client/) — React frontend built with Vite
- [server](server/) — Node.js backend and realtime logic
- [config](config/) — game configuration files (words, players, game rules)

**Development Notes**
- Game configuration is in the `config` folder. See [config/words.js](config/words.js) for the word list.
- The canvas drawing code lives in `client/src/components/Canvas/Canvas.jsx` and styles in `client/src/components/Canvas/canvas.styles.scss`.

**Contributing**
- Bug reports and PRs welcome. Please open issues for feature requests or major changes.

**License**
- This project does not include a license file by default. Add a `LICENSE` if you want to publish under an open-source license (e.g., MIT).

**Contact**
- Live demo: https://skribble-clone.netlify.app/

Enjoy the game! Pull requests and improvements are welcome.
