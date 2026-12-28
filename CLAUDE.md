# Marble Serpent

French title "Serpent de billes". A marble-chain shooter Robert asked for on 2026-12-28 ("snake or balls
rolling with different colors where the player aims and shoot the ball of similar color. this blows up
those balls and the snake is pulled back. the player looses when the balls enter the hole"). An original
game of that kind: own name, look and levels. Do not copy the name, art or levels of any existing game.

## Status

Built and tested locally 2026-12-28. NOT published yet: no repo, no home tile, no stats entry until Robert says yes.
Planned address pocketgamehouse.com/serpent/ (repo `rjjeutong/serpent`, branch main, GitHub Pages).

## Look

Robert found Hold the Gate "too childish" (2026-12-28) and wants graphics good enough for adults. This game is
dark stone, brass rims and glass marbles, Cinzel headings, no cartoon faces. Keep it that way.

## Structure

`index.html` is the whole game (HTML, CSS, JavaScript). No build step, no dependencies. Same family parts as
the other games: home button (`../`), `?` rules, gear settings, `STR` English/French through `L()`, language
in `localStorage` `pgh-lang`, `<script id="stats">` (`pghCount('serpent', key)`: `start`, `cleared`, `over`),
Cloudflare line before `</body>`. Accents in JavaScript are `\u` escapes; straight ASCII quotes only.

- Field: a 360 x 560 design space scaled to the screen. `D=24` is a marble's width.
- `SHAPES` (5 track shapes: two spirals, three made of straight runs with rounded corners, `poly:true`),
  `LEVELS` (10: shapes repeat mirrored from level 6, more marbles, more colours, more speed), `THEMES` (5 stones).
- `G` is the game. `G.balls[0]` is the head (nearest the pit); each ball has `s`, its distance along the track.
  `step(dt)` is the rules and knows nothing about the screen; it reports through `onEvent`.
  - The tail is pushed forward and pushes everything touching it. A gap stays open unless both sides are the
    same colour: then the front part is pulled back, and if that makes three or more they burst (a combo,
    which also recoils the chain).
  - A shot marble is inserted before or after the marble it hits and grows in (`w` 0 to 1), then `match` runs.
  - Speed: `G.speed` is the level speed scaled by track length (short tracks roll slower). A short chain
    hurries in (x3.2 below 22% of the track, x1.7 below 40%) and crawls near the pit (x0.75 past 82%).
  - Marked marbles (`sp`): `back` pulls the chain back, `slow` slows it 7 s, `bomb` takes two neighbours each side.
  - Stars by how far the head ever got (`maxHead`): under 60% three, under 85% two, else one. Saved in
    `localStorage` `serpent-stars`; a level opens when the one before has a star. Sound `serpent-sound`, off by default.
- Screen: `paintBg()` draws the slab, track and pit once per level; `makeSprites()` draws one turning picture
  per colour plus one fixed shine; `draw()` each frame. Touch the field to aim, lift to shoot; tap the
  launcher to swap. The game stands still while any box is open.
- `window.__ser` exposes the game for tests (`step`, `fire`, `swap`, `startLevel`, `paused`).

## Tested (2026-12-28, headless Chrome, phone size)

A bot playing through the page's own functions won levels 1 to 9 with two or three stars and level 10 two
times out of three; no overlapping marbles or bad numbers. Real pointer events: aim and shoot, launcher swap.
French screens checked. Not tested: a real phone, sound, how hard it feels to a person.
