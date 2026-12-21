# MXRacer - Minna Xpress

**"Minna to Everywhere. No Brake."**

A 3D arcade road racing game set on Minna, Niger State roads. Race an okada, keke, danfo or mail van through Bosso Road, Tunga to Maitumbi, and the Minna to Suleja Express. Dodge traffic, potholes, road blocks and police checkpoints, and finish 3 laps ahead of 3 rivals.

## Play

Open `index.html` in a modern browser. No install or build step. The 3D engine ([Three.js](https://threejs.org/) r128) loads from cdnjs, so you need an internet connection the first time.

## Play online with friends

1. Press **🌐 Play Online with Friends**, type your name and press **Create a Room**.
2. Send your friends the 5-letter room code (or the invite link from **Copy invite** when the game is hosted on a website). They press **Join** with that code. Up to 4 players.
3. Everyone picks a ride. The host picks the track and the opponents: **Fill with AI** (always 4 racers) or **Humans only** (2–4 racers).
4. The host presses **Start Race**.

There is no server to run. Players first try a direct browser-to-browser connection using [PeerJS](https://peerjs.com/) and its free public matchmaking server. If a network blocks that (common on mobile data and some home, office or school Wi-Fi), the game switches to a free public relay ([EMQX](https://www.emqx.com/en/mqtt/public-mqtt5-broker) or [HiveMQ](https://www.hivemq.com/mqtt/public-mqtt-broker/) over MQTT) after about 7 seconds. The lobby shows which connection each player uses. Relay traffic passes through a public server, so it only carries game data: names, rides and positions.

The host's browser runs the AI rivals and traffic, so the host should keep the game open until everyone finishes. Online races can't be paused.

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Gas | ↑ / W | GAS |
| Brake / reverse | ↓ / S | BRAKE |
| Steer | ← → / A D | ◀ ▶ |
| Nitro | Space / Shift | N2O |
| Pause | P / Esc | ❚❚ button |
| Mute | M | 🔊 button |
| Horn | H | |

## Riders

| Rider | Speed | Handling | Strength | Special |
|---|---|---|---|---|
| Okada King | 5 | 2 | 1 | Fastest, slips through traffic, fragile |
| Keke Master | 3 | 4 | 3 | Balanced, sharpest turns |
| Danfo Driver | 2 | 3 | 5 | Takes about half the crash damage |
| Mail Van | 3 | 4 | 3 | Stamps give 3× nitro |

## Tracks

1. **Bosso Road** (Easy): light traffic, trees and Minna rocks.
2. **Tunga to Maitumbi** (Medium): busy town traffic, shops, hawkers and lots of potholes.
3. **Minna to Suleja Express** (Hard): fast 3-lane road with lorries, tankers and police checkpoints. Pass checkpoints under 60 km/h or get stopped and fined.

## Pickups

- **₦ Coins**: cash plus a little nitro
- **Fuel**: refills the tank (an empty tank is slow)
- **Stamps**: big nitro boost

Best times are saved per track in your browser. Add `?touch=1` to the URL to force the touch controls on desktop.
