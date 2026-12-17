# Hill Driver — browser hill-climb prototype

A responsive, browser-playable 2D hill-climb game made with vanilla HTML, CSS and JavaScript. It is an original homage to the broad arcade mechanics of classic hill-climb games, not an official Fingersoft product.

## Play
Open [index.html](index.html) in a modern browser. The game has no build step, dependencies or network requirement.

## Controls
- Desktop: **A / ←** brake, **D / →** gas, **Space** pause.
- Touch devices: use the on-screen **BRAKE** and **GAS** pedals.
- In the air, the pedals rotate the jeep to help control its landing angle.

## Current features
- Responsive Canvas renderer and touch-only pedals.
- Procedural countryside hills, drawn jeep and driver.
- Simplified vehicle motion, slope response and airborne rotation.
- Fuel drain and fuel-can pickups.
- Coin pickups, run distance, best-distance persistence and local coin rewards.
- Pause and restart.

## Development status
This is an early playable prototype. It is not yet a full clone or a verified match for the original game's physics. A full suspension/tire-contact solver, improved driver crash animation, garage, vehicle/stage progression, audio and automated browser testing remain future work.

See [PHYSICS.md](PHYSICS.md) for the reference-informed mechanics, current simulation limits and manual QA checklist.
