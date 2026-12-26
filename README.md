<p align="center"><picture>
  <source media="(max-width: 600px)" srcset="docs/header-phone.svg">
  <img src="docs/header.svg" width="960" alt="Chesu no Kai. Two players on a video call with a chess board between them, taking turns.">
</picture></p>

I'm not working on this anymore. The code is here as I left it.

# Chesu no Kai

"Chesu no Kai" is meant as "Chess with Friends". It is an online chess game you play with a friend by sending them a link, with a video call alongside the board.

This is the frontend. The server is in [Chesu-no-Kai-backend](https://github.com/desmonub/Chesu-no-Kai-backend). Built with React, Konva, Socket.IO and WebRTC (simple-peer).

## Run it locally

Start the [backend](https://github.com/desmonub/Chesu-no-Kai-backend) first (it listens on port 8000), then:

```bash
git clone https://github.com/desmonub/Chesu-no-Kai.git
cd Chesu-no-Kai
npm ci
npm start
```

Open http://localhost:3000, pick a name, and open the invite link in a second window.

## Before you deploy it

| What | Where |
|---|---|
| server address | `src/connection/socket.js` |
| address used in invite links | `domainName` in `src/chess/ui/chessgame.js` |

Both point at localhost, so change them first. `firebase.json` is set up to serve the `public` folder; point it at `build` to host the built app.

## Notes

- Pawns always promote to a queen.
- There is no text chat.
- Piece images are loaded from Wikimedia, so the board needs an internet connection.
- `npm test` fails: the one test is still the Create React App placeholder.
- The frontend uses Socket.IO client 2, so it needs a 2.x server.

## Credits

The code started from Jack He's [multiplayer-chess-game](https://github.com/ProjectsByJackHe/multiplayer-chess-game), and the app still says "Made with ❤️ by devTech".
