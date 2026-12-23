<p align="center"><img src="icons/icon-512.png" width="180" alt="Korean Game logo: a red and teal paper lantern in front of a full moon"></p>

# Korean Game

A cinematic 3D story game that runs in the browser. No install, no account, one HTML file.

Three winters ago your brother Haru walked out into the snow and vanished. You spent everything looking for him. On the longest night of the year a letter arrives, and a hundred people in debt wake up on Dalbit Island. The host, Duduri, offers nine games, one wish, and a price: when your lantern goes out, you forget why you came.

The story, characters, places and music were made for this game. It is not connected to any film or TV series.

## The games

| # | Game | What it tests |
|---|------|---------------|
| 1 | Sleeping Tiger | Patience |
| 2 | Sugar Seal | A steady hand |
| 3 | Feather Kick (jegichagi) | Timing |
| 4 | Spinning Top (paengi) | Collisions on ice |
| 5 | Rope (juldarigi) | Rhythm |
| 6 | Lotus River | Memory |
| 7 | Paper Tile (ttakji) | Aim and power |
| 8 | Marbles | Physics |
| 9 | Sash Wrestling (ssireum) | The final |

## Features

- Story mode with cutscenes and three endings
- Character creator: face, hair, clothes and lantern
- Nights in the dormitory: walk around, make friends, find nine diary pages and a secret room
- Friendships that change what people tell you, and how you cope when they are gone
- Story events between games: a storm, a night market, a stealth night watch
- Play with friends: one room code, everyone on their own phone
- Four difficulty levels, including Nightmare (one flame, no retries)
- 14 achievements and a share card
- English, German and Turkish, with optional spoken dialogue that uses your device's voices

## Controls

| | Touch | Keyboard and mouse | Gamepad |
|---|---|---|---|
| Move | Left stick on screen | WASD or arrow keys | Left stick or D-pad |
| Interact / main action | Button on the right | E or Space | A |
| Run (Sleeping Tiger) | Push the stick all the way | Shift | Stick all the way, or RT |
| Aim and draw | Drag | Hold and drag | Left stick moves the cursor, hold A |
| Skip scene | Button | Button | Y |
| Pause | Button | Esc | Start |

The gamepad needs a standard layout (Xbox, PlayStation and most Bluetooth controllers). PlayStation: A is Cross, Y is Triangle, RT is R2.

## Play

**Offline, the simple way:** download `index.html` and open it in a browser. The 3D engine and fonts are inside the file.

**On your own page:** host this folder, for example with GitHub Pages (Settings → Pages → Deploy from a branch → `main`, `/ (root)`). After the first visit the game also works without internet, and it can be installed on a phone or computer as an app.

**Updates:** the hosted game checks `version.json` when it starts. If there is a newer version, it shows a loading screen, downloads it and lists what's new. Saved progress is kept.

Playing with friends always needs an internet connection and a hosted page. It uses the public PeerJS server to connect players.

You need a current version of Chrome, Edge, Safari or Firefox with WebGL 2.

## Files

- `index.html`: the whole game
- `sw.js`: keeps the game available offline
- `version.json`: the current version number, used for updates
- `manifest.webmanifest`, `icons/`: app name and icons

## Credits

- Human models based on [MakeHuman](http://www.makehumancommunity.org/) (CC0)
- [Three.js](https://threejs.org/) (MIT) and [PeerJS](https://peerjs.com/) (MIT)
- Fonts: Black Han Sans, Figtree, Young Serif, Orbitron, Share Tech Mono (SIL Open Font License)

© Qulvaris Studios. All rights reserved.
