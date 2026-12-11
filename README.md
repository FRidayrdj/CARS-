# CARS- 🏎️ Multiplayer Car Racing Game

A real-time, 4-player car racing game that runs in the browser. Built with **p5.js**, **p5.play** and **Firebase Realtime Database**.

**▶ Play it:** https://fridayrdj.github.io/CARS-/

> This is the **final version** of the project. Earlier prototypes are kept for history: [Check-racing](https://github.com/FRidayrdj/Check-racing), [car](https://github.com/FRidayrdj/car), [ccar2](https://github.com/FRidayrdj/ccar2), [carm](https://github.com/FRidayrdj/carm) and [Cars-2](https://github.com/FRidayrdj/Cars-2).

---

## How to play

1. Open the game, type your name and click **Play**.
2. The race starts automatically once **4 players** have joined. (To try it alone, open the page in 4 browser tabs.)
3. **Hold the UP arrow key** to drive your car forward. Your car is the one marked with a red circle.
4. Reach the finish line to see your rank on the **Game Over** screen.
5. The **RESET** button (top right) clears the lobby for everyone and reloads every open page. Use it to start a new race or to fix a stuck lobby.

## How it works

There is no custom server. All players' browsers share one Firebase Realtime Database that acts as the game's shared state:

| Path | Meaning |
|---|---|
| `GameState` | `0` = lobby, `1` = racing, `2` = finished |
| `PlayerCount` | how many players have joined |
| `players/playerN` | each player's `name` and `distance` |
| `CARatEnd` | how many cars have finished (used for ranking) |
| `ResetAt` | timestamp written by RESET so every open page reloads |

Each browser writes only its own distance and listens for everyone else's, which is how all four cars move on every screen.

## Project structure

```
CARS-/
├── index.html      # page, library imports and Firebase config
├── sketch.js       # p5.js setup() and draw() loop
├── style.css
├── p5.play.js      # p5.play library
├── js/
│   ├── Game.js     # game states: lobby, play, end
│   ├── Player.js   # player data + Firebase reads/writes
│   └── Form.js     # name input, Play and RESET buttons
└── images/         # cars, track, background, trophy
```

## Run it locally

```bash
git clone https://github.com/FRidayrdj/CARS-.git
cd CARS-
python3 -m http.server 8000
```

Then open http://localhost:8000. Any static file server works.

## Use your own Firebase backend

The game talks to the Firebase project configured in `index.html`. To run your own copy:

1. Create a project at [console.firebase.google.com](https://console.firebase.google.com) and add a **Web app**.
2. Open **Build → Realtime Database** and create a database.
3. In the **Rules** tab, publish:
   ```json
   {
     "rules": {
       ".read": true,
       ".write": true
     }
   }
   ```
   This is fine for a hobby game, but it lets anyone with your config edit the data. Don't store anything sensitive here.
4. Replace the `firebaseConfig` object in `index.html` with your own.

## Troubleshooting

- **The page loads but there's no name box or Play button:** check the Firebase **Rules** tab. Databases created in "test mode" stop allowing access after 30 days. Use the rules above.
- **The lobby is stuck** (for example someone closed their tab mid-race): press **RESET**. Or in the Firebase console set `PlayerCount`, `GameState` and `CARatEnd` to `0` and delete the `players` node.
- **The race never starts:** it needs exactly 4 players.

## Built with

- [p5.js](https://p5js.org/) 0.9.0
- [p5.play](https://p5play.org/)
- [Firebase Realtime Database](https://firebase.google.com/docs/database) (JS SDK 8.2.4)

## Known limitations

- Needs exactly 4 players to start; a fifth player can't join.
- Refreshing during a race drops you out of that race.
