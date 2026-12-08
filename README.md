# HARDWOOD — Pro Basketball

A 3D basketball game in one self-contained HTML file: a custom WebGL2 engine, no frameworks, no build step and no asset downloads.

**Play it now:** https://nba-opus55max.vercel.app

You can also open `index.html` directly in a modern browser (Chrome, Edge, Firefox or Safari 15+).

## Features

- Full 5-on-5 games with a 24-second shot clock, fouls, free throws, the bonus, out-of-bounds, quarters, halftime and overtime
- AI teammates and opponents that run pick-and-rolls, cut, help on defense, switch, box out, block and steal; defenders reach, lunge or jump into passing lanes, and players predict where a loose ball will go before diving for it
- A timed shot meter, pump fakes, crossovers, layups and dunks, with instant replays
- Broadcast, courtside and skybox cameras, a pre-game intro and a free-throw camera
- Two-voice TV commentary (play-by-play and analyst) that reacts to the game, recorded with a neural voice model and embedded in the page, with excited takes for big plays and live calls of clutch shots
- Two broadcast crews to choose from, the Classic Crew and the Prime Time Crew (different voices and wording), and four booth styles: Balanced, Chatty, Big Moments Only and Vintage Radio
- A halftime show: the home dance team's pom-pom routine with its own music, a light show and camera cuts (skip it at any time, or turn it off in Settings)
- Synthesized crowd noise and arena music (Web Audio)
- Keyboard, several gamepads at once (co-op or head-to-head) and on-screen touch controls
- 8 fictional teams, difficulty and quarter-length settings, and a CPU-vs-CPU watch mode
- Real-time shadows, floor reflections, bloom, an instanced crowd of animated fans who react to the game, and dynamic resolution scaling

## Controls

| Action | Keyboard | Gamepad |
|---|---|---|
| Move | WASD / Arrows | Left stick / D-pad |
| Sprint | Shift | RT / LT |
| Shoot (hold, release at the top) | J / Space | X / Y |
| Pump fake | Tap J | Tap X |
| Drive & dunk | Shift + J near the rim | RT + X near the rim |
| Pass (aim with the stick) | K | A |
| Crossover / step-back | L (+ direction) | B |
| Defense: block / contest (jump a pass in the air) | J | X |
| Defense: steal (reach for a pass in the air) | L | B |
| Switch player / call for the ball | K | A |
| Camera | V | View |
| Pause | Esc / P | Menu |
| Skip replay, intro or halftime show | Enter / Space | A |

On phones and tablets, play in landscape with the on-screen controls; tap the skip prompt to skip a replay or the halftime show.

## Notes

All teams, players and arenas are fictional. This project isn't affiliated with or endorsed by any professional basketball league.

The only network request is for Google Fonts; without it the game falls back to system fonts.

The commentary voices were generated with [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) (Apache-2.0).
