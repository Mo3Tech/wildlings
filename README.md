# Wildlings

An original pocket creature-collecting adventure that runs in the browser. Explore Mossy Isle, meet wild critters in tall grass, win turn-based battles with type advantages, and catch critters to fill your field guide.

**Play:** open `index.html` in a browser, or play the GitHub Pages build for this repo.

## Features

- Smooth tile movement with running, a camera that eases after you, and continuous walking
- A day and night cycle: sunsets, glowing windows and lamps, fireflies, and a page background that follows the in-game clock
- Battles with a projectile and particle effect for each type, damage numbers, screen shake, and HP bars that drain smoothly
- Typewriter dialog, signs and islanders to talk to, and a hut that heals your team
- Sound effects made with the Web Audio API (no audio files)
- Saves progress automatically in your browser

## Controls

| Action | Keyboard | Controller | Touch |
| --- | --- | --- | --- |
| Move | Arrows or WASD | D-pad or left stick | D-pad (slide your thumb) |
| Talk, confirm | Enter, Space or Z | A | A |
| Back | Esc or X | B | B |
| Run | Hold Shift or X | Hold B | Hold B |
| Team | T | Start (Menu) | Team |
| Field guide | G | Select (View) | Guide |
| Sound on/off | M | Y | Sound |

Menus can be used with the d-pad and A, and battle options with keys 1 to 6.

## Types

Ember beats Sprout. Tide beats Ember and Stone. Sprout beats Tide and Stone. Spark beats Tide. Stone beats Ember and Spark.

## Tech

One self-contained `index.html` with no build step and no dependencies apart from two Google Fonts.
