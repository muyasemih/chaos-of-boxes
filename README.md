# 📦 Chaos of Boxes

> A physics-based multiplayer party brawler — grab weapons, dodge banana peels and knock your friends off a living, moving arena.

**Status:** In development · Coming to Steam · Built with **Unity 6 (C#)**

> 🔒 This is a **showcase repository**. The game is a commercial project, so the source code and assets are kept private.
> Code samples or a walkthrough can be shared with recruiters on request.

---

## 🎮 About the Game

Chaos of Boxes is a chaotic couch + online party game. Players fight on arenas full of interactive objects — moving platforms, piano keys, toasters, candles — and use whatever they can pick up to win the round.

- ⚔️ Weapon pickups, bombs, banana traps and throwable crates
- 🏠 Dynamic arenas with interactive, moving pieces
- 🤖 AI bots to fill empty slots
- 🛋️ Local multiplayer (2 players per PC) **and** online play at the same time
- 🏆 Steam achievements

## 🛠️ Technical Highlights

The most interesting part of this project is the **custom netcode**, written from scratch instead of using an off-the-shelf networking library:

- **Host-authoritative architecture** — the host simulates the game; clients send only inputs
- **State snapshots at 30 Hz** — the full visible game state is serialized and sent to clients
- **Client-side prediction & reconciliation** — the local player is predicted and re-simulated when the authoritative snapshot arrives, keeping controls responsive under latency
- **Pluggable transport layer** — raw **UDP** transport for direct connections and a **Steam** transport for online lobbies, behind a common interface
- Custom binary protocol, timeouts and ping measurement
- Data-driven design for characters and weapons

## 📸 Media

_Gameplay GIFs and screenshots coming soon._

---

👤 Developed by **[Yener Topal](https://github.com/muyasemih)** · Muya Games
