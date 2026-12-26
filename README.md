# Territory Rush

A mobile-friendly territory-capture arena inspired by the paper-io genre.

## Play
Open the GitHub Pages site on desktop or mobile.
- Desktop: WASD or arrow keys to steer; Space to dash.
- Mobile: drag the on-screen joystick; tap DASH for a burst.
- Leave your colour, draw a trail, and return to your territory to capture enclosed neutral tiles.

## Multiplayer model
The first browser session to claim the room becomes the peer host. Other players connect directly through PeerJS/WebRTC using the shared room ID. The host tab must remain open for that live room; if it closes, refresh and a new visitor can host a new session. If the signalling service is unavailable, the game falls back to local AI rivals. GitHub Pages hosts the static game; it does not run a dedicated always-on game server.

## Tech
Vanilla HTML/CSS/JS, Canvas 2D, PeerJS 1.5.4 (CDN).
