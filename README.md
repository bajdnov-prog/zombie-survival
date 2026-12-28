# ZOMBIE SURVIVAL — Greyhaven District 0.2

A new single-map browser survival foundation for the original **Zombie Survival** project.

## What changed in 0.2

- One focused map only: **Greyhaven District**. Other maps are intentionally deferred until this one is polished.
- New environment foundation with procedural asphalt, plaster, brick, concrete and wood textures; street layout, debris, curb detail, lamps, dumpsters and environmental vehicles.
- Four enterable buildings with hinged doors, open interior layouts, room partitions, furniture and searchable supply containers.
- Third-person and first-person camera toggle (TPP / FPP).
- Mobile joystick, touch camera look, fire, sprint, reload and interaction controls.
- Basic survival loop: zombies, health, ammunition, reloading and searchable ammunition/medical supplies.
- Desktop controls: WASD / arrows to move, mouse/touch drag to look, E to interact, V to switch camera, R to reload, Space to fire, Shift to sprint.

## Important scope and realism notes

This version is a **technical foundation**, not yet a PUBG Mobile-equivalent finished game. World surfaces and building materials are procedurally generated and the current survivor/zombie characters are temporary procedural placeholders. The buildings can be entered, but their interiors are currently simple open-plan layouts with basic furniture and supply containers—not fully simulated multi-storey buildings. Cars are environmental props, not drivable yet. Zombies use basic pursuit/attack behaviour; full navigation, pathfinding through buildings, multiplayer, accounts and cloud saves are not included.

The path to a more realistic visual target requires properly licensed high-detail character models, animations, modular architectural assets, PBR texture sets, audio and performance optimization. These should be added deliberately after the new controller/building foundation has been tested on the target iPhone.

## Run locally or publish

Serve `index.html` from an HTTPS static host. The game loads Three.js `0.188.0` as an ES module from jsDelivr, so an internet connection is needed at first load.

For GitHub Pages, keep `index.html` in the repository root and select **Settings → Pages → Deploy from a branch → main → /(root)**.

## Project principle

Build and polish one complete survival map first. Additional maps are deferred until Greyhaven's movement, camera, interiors, combat, AI and mobile performance are in good shape.
