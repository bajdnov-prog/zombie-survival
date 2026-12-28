# ZOMBIE SURVIVAL — Greyhaven District (Prototype 0.1)

A small, original third-person zombie-survival browser prototype designed to be opened from Safari on an iPhone.

## What is in this prototype

- Original fictional location: **Greyhaven District — Sector 01**.
- Third-person camera following a procedurally assembled survivor.
- Touch joystick, sprint, fire button, and camera swipe on touch devices.
- Keyboard controls for desktop testing (WASD / arrows, Shift to sprint, Space to fire).
- Procedurally generated low-poly city blocks, roads, buildings, trees, street lights, barriers, and wrecked vehicles.
- Zombies that spawn, pursue the player, attack at close range, and can be eliminated.
- 15-second preparation countdown followed by a 5- or 10-minute round.
- 10–15 coins for each eliminated zombie.
- Local save for coins, total eliminations, owned weapons, and selected weapon.
- Starter armory with Pistol, SMG, and Rifle.

## Important scope notes

This is **a first playable prototype**, not the finished game. The map is a compact test district representing the direction of a future 1 × 1 km map; it is not yet a full kilometre-scale open world. The additional maps, drivable vehicles, vehicle powers, grenades, Molotovs, bosses, base-building, missions, and full realistic character/animation assets are planned for later milestones.

The prototype has no multiplayer, accounts, remote servers, or in-game purchases. Progress is stored locally in the browser. The browser needs an internet connection when first loading the Three.js module from the CDN. The game loop itself runs on the device after the page is loaded.

## How to run

Serve `index.html` from a static HTTPS host. A simple free option is GitHub Pages:

1. Create a public GitHub repository.
2. Upload `index.html` to the root of the repository.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. Open the generated `https://<username>.github.io/<repository>/` address in Safari.

Do not open the HTML as a local `file://` page; browser module loading and WebGL security restrictions can prevent it from running.

## Touch controls

- Left virtual joystick: move.
- Hold **FIRE**: shoot.
- Hold **SPRINT**: run faster.
- Drag on the right half of the 3D scene: rotate the camera.

## Originality and asset register

No third-party character models, maps, textures, music, sound effects, logos, or game screenshots are bundled in this prototype. The world geometry and simple character/vehicle shapes are created procedurally in `index.html` specifically for this project. The project name and fictional place names are working names and should be checked for trademark conflicts before public release.

The only external runtime library is Three.js, imported from jsDelivr at version `0.188.0`. Three.js is licensed under the MIT License. Its required license notice is included in `THIRD_PARTY_NOTICES.txt`.

Before adding any external asset in future versions, record its source URL, creator, exact license, commercial-use permission, modification permission, attribution requirements, and a review of whether its design is confusingly similar to protected game content.

## Project roadmap

- **0.1 — Greyhaven prototype:** basic city, survivor, zombies, shooting, round timer, coins, starter armory.
- **0.2 — Survival loop:** better zombie behaviours, pickups, medkits, ammo, grenades/Molotovs, sound and effects.
- **0.3 — Vehicles:** driving, vehicle health, garage, first special vehicle ability.
- **0.4 — World expansion:** city districts, forest edge, road network, multiple POIs and a more complete 1 × 1 km map.
- **0.5 — Content expansion:** additional maps, boss zombies, missions, weather/time-of-day.
- **Later:** evaluate native mobile builds and optional online features.

## Compatibility note

Performance depends on the iPhone model and Safari/WebGL support. This prototype limits pixel ratio for mobile performance but has not yet been device-tested on the user's iPhone. It may need visual/performance tuning after the first real test.
