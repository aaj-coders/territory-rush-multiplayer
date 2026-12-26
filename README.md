# Territory Rush

A full-screen, mobile-first territory capture game.

## Controls
- Desktop: WASD / arrow keys to steer, Space to dash.
- Mobile: left-side joystick, DASH button.
- Close a loop by returning to your territory to capture enclosed neutral cells.
- The leaderboard is hidden by default and opens from the top-right list button.

## Multiplayer
Choose HOST ONLINE to create a room and share its code. Friends choose JOIN ROOM and enter the code. This uses PeerJS/WebRTC peer-to-peer signalling; the host tab must remain open. PLAY NOW starts a local AI arena and does not require network access.

## Hosting
Static site deployed with GitHub Pages. GitHub Pages serves the client; it is not a dedicated always-on multiplayer server.
