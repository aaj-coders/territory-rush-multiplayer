# Territory Rush — Frontier

A mobile-friendly, full-screen territory-capture game.

## Two separate game modes

### Play vs Bots
Choose 2, 4, or 6 bot rivals and select Relaxed, Classic, or Sharp difficulty. Solo matches run locally in the browser and do not need a room code.

### Multiplayer
Open Multiplayer, enter a player name, then either create a room or join a friend's six-character code. The host shares the code and enters the arena; friends can join before or after the host enters. Up to 8 human players can share a room. The host must keep the tab open because the host runs the authoritative match simulation.

Online rooms use PeerJS/WebRTC and its public signalling service. Actual connection quality depends on network conditions and browser support. The game does not use a dedicated game server.

## Controls

- Desktop: WASD or arrow keys to steer; Space to dash.
- Mobile: drag the on-screen joystick; press DASH for a short burst.
- The top bar shows owned territory, tile count and live players. Use the rank button for standings, the sound button for effects, and pause to resume, read the rules or leave.

## Territory rules

Leave your territory to draw an exposed trail. Reconnect to your own colour to claim the area enclosed by the trail. Opponents can cut exposed trails. A player who loses a trail respawns while retaining any territory still owned. The capture flood-fill treats rival territory as traversable space, so one player's capture cannot accidentally erase every other player's disconnected base.

## Run locally

Open `index.html` in a modern browser. Solo mode is self-contained. PeerJS is loaded only when the Multiplayer screen is used.

## Deployment

GitHub Pages publishes the root of the `main` branch.
