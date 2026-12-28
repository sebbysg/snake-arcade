# Snake Arcade

A single-file Snake game for the browser, built with Claude in June 2026 (version vB from the chat "Game: Snake").

## Features

- Arrow keys, WASD or swipe to steer; P or Space to pause; M to mute
- Five stage layouts, then an endless stage with debris and patrolling drones
- Points per apple rise with speed; chain apples within 3.5 seconds for a combo up to ×4
- Golden apple bonus (5×) that disappears after a few seconds
- Hall of fame with 3-character initials, on a personal and a household board
- Screen-reader announcements and reduced-motion support

## Run it

Open `index.html` in a browser. No build step.

## Notes

- The game was first built as a Claude artifact, which saves scores through `window.storage`. The second commit adds a small fallback that keeps scores in the browser's `localStorage` when that API isn't there. Outside Claude, the "household" board is per browser, not shared.
- Fonts load from Google Fonts, so the first load needs a connection.
