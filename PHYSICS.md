# Physics, gameplay and validation notes

## Reference research
The official Fingersoft Google Play and Apple App Store descriptions characterize Hill Climb Racing as a 2D physics-driven uphill game. They call out balancing over bumps, jumps and landings, air stunts, fuel pickups, coins, vehicle upgrades and terrain/stage variety. This prototype uses those broad mechanics as design references; it does not reproduce the original source code, tuning data, character or proprietary art.

Sources:
- Google Play: https://play.google.com/store/apps/details?id=com.fingersoft.hillclimb
- Apple App Store: https://apps.apple.com/app/hill-climb-racing/id564540143

## Current implementation
- HTML Canvas rendering with responsive sizing and device-pixel-ratio scaling.
- Procedural rolling ground from layered sine waves.
- Vehicle translation, velocity, chassis angle and angular velocity integrated each animation frame.
- Ground contact approximated from front/rear chassis sample points; slope drives chassis pitch toward terrain.
- Throttle accelerates on ground and rotates the chassis in air; brake reverses/slows on ground and applies opposite air rotation.
- Fuel drains over time and speed; red cans replenish fuel.
- Coins are collectible once per run; earned coins and best distance persist in localStorage.
- Touch/coarse-pointer devices show large on-screen pedals; desktop uses A/D or arrow keys and hides touch pedals.
- Pause and restart controls.

## Known limitations
This is a playable arcade prototype, not a pixel-perfect or engine-accurate remake. The current physics is intentionally lightweight: it uses a simplified two-point terrain contact approximation rather than a full rigid-body solver with wheel joints, tire friction curves, collision manifolds and a skeletal driver model. The driver and jeep are original vector-drawn approximations. There is no audio, garage, multi-vehicle roster, stage selection or upgrade shop yet.

## Manual QA checklist
- [ ] Desktop: A/D and arrow keys drive and air-pitch the jeep.
- [ ] Touch: GAS/BRAKE pedals respond to press and release.
- [ ] Resize: canvas remains full-screen and crisp.
- [ ] Fuel can refills fuel; coins are not collected more than once in a run.
- [ ] Fuel depletion and crash conditions end the run.
- [ ] Best distance and coin rewards survive reload.
- [ ] Pause and restart work on desktop and touch devices.

No automated browser/device test runner is configured in this repository yet. The checklist is provided for real-device verification; it is not a claim that every item has been executed on physical hardware.
