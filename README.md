<p align="center"><img src="icons/icon-512.png" width="180" alt="Korean Game logo: a red and teal paper kite in front of a full moon"></p>

# Korean Game

A cinematic 3D story game that runs in the browser. No install, no account, one HTML file.

Three winters ago your brother Haru left the family kite shop on a snowy night and never came back. You spent everything looking for him. Then a letter with the same red seal arrives: someone has bought your debt, and Haru once sat at the same table.

You take the last ferry to Dalbit Island with a hundred other debtors. The masked host, Duduri, offers ten days and ten games. The last one left owes nothing and may ask him for one thing. Everyone else signs a contract, puts on a mask and works on the island in silence until the debt is paid. One of those masks is Haru.

The story, characters, places and music were made for this game. It is not connected to any film or TV series.

## The games

| # | Game | What it tests |
|---|------|---------------|
| 1 | Sleeping Tiger | Patience |
| 2 | Sugar Seal | A steady hand |
| 3 | Feather Kick (jegichagi) | Timing |
| 4 | Spinning Top (paengi) | Collisions on ice |
| 5 | Kite Fight (yeonnalligi) | Crossing and cutting lines |
| 6 | Rope (juldarigi) | Rhythm |
| 7 | Lotus River | Memory |
| 8 | Paper Tile (ttakji) | Aim and power |
| 9 | Marbles | Physics |
| 10 | Sash Wrestling (ssireum) | The final |

## Features

- A ten-day story with cutscenes, an evening between every two games, three endings and a secret fourth
- Character creator: face, hair, clothes and armband
- A ferry full of strangers: walk the deck and introduce yourself. Some turn you down at first, two are old friends
- Evenings you walk through yourself: talk to people among the bunk beds, repair a radio, build a kite, open the record room, say goodbye on the last night
- Thirteen notebook pages and a secret room
- Friendships that change what people tell you, and how you cope when they are gone
- Wooden tokens instead of lives: give one away to help a friend, and start the next game with one less
- Three dream scenes, and Haru's own chapter from behind the drum
- Story events between games: a storm, a night market, a stealth night watch
- Play with friends: one room code, everyone on their own phone with their own character, team rope and quick reactions
- Four difficulty levels, including Nightmare (one token, no retries)
- 17 achievements and a share card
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
