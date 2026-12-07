# Chaos of Boxes

A 2–4 player party brawler built with Unity 6 and C#. Crates rain onto the arena carrying weapons like rubber chickens and boomerang fish. In Classic mode, one hit can end your round. The last player standing wins.

**Steamworks identity verification is pending.** The planned release platform is Windows via Steam.

Play on the same computer or online through a Steam lobby. Two players can share a computer in an online match, and bots can fill empty slots. Each arena changes the fight: piano keys collapse underfoot, and a toaster can launch a player into the air.

## Jumping from a moving platform

In an online round, waiting for the host to confirm a jump would make the button feel late. The client moves its own character as soon as it reads the input. When the host sends an update, the client starts from the position the host recorded and replays the inputs the host has yet to acknowledge. A moving platform makes this trickier. Replaying the jump against the platform’s current position could put the floor somewhere else at takeoff. During replay, the client moves the platform to its position at each simulation step before moving the character. This prediction only covers locally controlled players. Opponents move toward positions received from the host, and the host’s state settles disagreements.

Developed by [Yener Topal](https://github.com/muyasemih) · Muya Games. This repository documents the commercial game. Its source and assets are private.
