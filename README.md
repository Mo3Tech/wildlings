# Wildlings

An original creature-collecting adventure on a dual-screen clamshell handheld, played in the browser. The world is on the top screen, which has a 3D depth slider. The bottom touch screen holds the island map and the menus. Explore two islands and a crystal cave, catch and evolve 22 critters, and beat four trainers and Champion Wren.

**Play:** https://mo3tech.github.io/wildlings/ (or open `index.html` in a browser)

## Features

- **Dual-screen handheld.** A tilted top screen with a 3D depth switch you can slide (or turn off). The bottom touch screen shows a live minimap, battle commands, your team and the field guide.
- **A bigger world.** Mossy Isle, Whisperwood, the East Bank, the Long Bridge, Coral Isle with palms and a second hut, and the dark Glimmer Cave, lit by your lantern and glowing crystals.
- **22 critters**, including 7 evolution lines (Emberpup → Blazehound, Ripplet → Torrentail, Sprigling → Thornbloom, Zapling → Voltwing, Pebblit → Bouldron, Mossmite → Mossquill, Puddlewig → Lagoonie) and new species on Coral Isle and in the cave.
- **Evolutions**, with an animated sequence when a critter reaches its level.
- **Trainer battles.** Trainers spot you from up to 4 tiles away, walk over and challenge you. Their teams have several critters, and wins give you orbs and tonics. Captain Marlo guards the Long Bridge, and Champion Wren waits at the back of Glimmer Cave.
- A day and night cycle, typewriter dialog, Web Audio sound effects and autosave.

## Controls

| Action | Keyboard | Controller | Touch |
| --- | --- | --- | --- |
| Move | Arrows or WASD | D-pad or left stick | D-pad (slide your thumb) |
| Talk, confirm | Enter, Space or Z | A | A, or tap the screen |
| Back | Esc or X | B | B |
| Run | Hold Shift or X | Hold B | Hold B |
| Team | T | X (top face button) or Start | X, Start or Team |
| Field guide | G | Y (left face button) or Select | Y, Select or Guide |
| 3D depth | - and = | LB and RB | 3D slider |
| Sound on/off | M | | Sound |

Menus work with the d-pad and A, and battle options with keys 1 to 9.

## Types

Ember beats Sprout. Tide beats Ember and Stone. Sprout beats Tide and Stone. Spark beats Tide. Stone beats Ember and Spark. Normal has no strengths or weaknesses.

## Tech

One self-contained `index.html` with no build step and no dependencies apart from two Google Fonts. Saves from the earlier versions still load.
