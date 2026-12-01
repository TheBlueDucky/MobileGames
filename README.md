# MobileGames

## Bus Brawl (`bus-brawl/`)

A party game for **one phone and 2 to 8 friends**, made for long bus rides. A match is a "trip" of 6, 10 or 15 stops (about 10, 20 or 30 minutes). Each stop is a random mini-game. Points add up across the trip, and the last stop is worth double.

| Mini-game | Style | How it plays |
|---|---|---|
| Quick Draw | Face-off | Tap first when your zone flashes TAP!. Watch for fakes. |
| Tap Sprint | Face-off | Mash your zone to drive your bus to the flag. |
| Colour Clash | Face-off | Tap only when the word matches its ink colour. |
| Snap! | Face-off | Tap when the same picture shows twice in a row. |
| Odd One Out | Face-off | Find the one emoji that's different. |
| Blind Timer | Pass it on | Stop a hidden clock as close to the target as you can. |
| Memory Lane | Pass it on | Repeat a growing pattern of lights. |
| Maths Dash | Pass it on | Most quick sums in 20 seconds. |
| Hot Potato | Huddle | Name something in the category and pass before it blows. |
| Doodle Dash | Huddle | One player draws and everyone shouts guesses. |

**Face-off** games split the screen into one coloured zone per player (up to 4 at a time; with more players, people take turns sitting out). Lay the phone flat between you. Hold the **II** button in the middle to pause.

### Separate phones (online)
Tap **Host a room** on one phone and share the 4-letter code. Friends tap **Join a room** on their own phones. The host phone runs the game and every phone shows its own player's screen: in face-offs you get your zone full screen (all players can join, up to 8), and the other games mirror the shared screen so whoever's turn it is plays on their own phone. Connections are peer-to-peer over WebRTC using [PeerJS](https://peerjs.com/) (MIT, bundled as `peerjs.min.js`), with PeerJS's free public server used only to find each other. Every phone needs internet to connect, and the host's taps arrive a little sooner than everyone else's in reaction games.

For local testing you can point it at your own signaling server with `?peer=host:port`.

### Play it
It's a single static page with no dependencies. Open `bus-brawl/index.html`, or host the repo with GitHub Pages and open `/bus-brawl/` on your phone. Once it has loaded over HTTPS it's cached for offline play, and you can "Add to Home Screen" to get full screen. A trip in progress is saved, so a locked phone or a closed tab can pick up where it left off.
