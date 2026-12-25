# Christmas Trivia Match

A live, multiplayer Christmas matching game. No accounts or sign-in needed.

Reg's device runs the game. Every device talks to it through two free public message
relays (EMQX and HiveMQ, used together) over a normal secure web connection, so it
works on mobile data and Wi-Fi alike. Everything is in `index.html` (plus a local copy
of the `mqtt.min.js` client).

## Links (once GitHub Pages is on)

| Who | Link |
|---|---|
| Players | https://mrregrobinson.github.io/RFO/ |
| Reg (game master) | https://mrregrobinson.github.io/RFO/?host |
| Test game, Reg | https://mrregrobinson.github.io/RFO/?host&room=test |
| Test game, players | https://mrregrobinson.github.io/RFO/?room=test |

The test game has its own scores, test players to fill empty seats, and buttons to preview
the winner celebrations. Any other `room=` name makes another separate game.

## Running the game

- Reg opens the game master link first and keeps that page open for the whole game.
  It holds the game and the answers; if it closes or the device sleeps, players
  reconnect by themselves once it's back. A laptop on power works best.
- Only open the game master link on one device at a time.
- The relays are public, so the game's progress (names, picks, revealed answers) passes through them. Nothing private is in it.
- The game and players' seats are saved on Reg's device, so a reload picks up where it left off.
  "Reset game" in the game master view starts over.

## Note on the answers

The answer key is in `index.html`, lightly encoded so it isn't readable at a glance.
Anyone determined enough to dig through the page's code could decode it.
