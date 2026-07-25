# CLAUDE.md

Guidance for AI assistants working in this repository.

## What this is

**Aventura Pixel** (Pixel Quest) is a self-contained, pixel-art educational
game for kids. It is written in plain HTML + Canvas + vanilla JavaScript and
runs **entirely in the browser** — no build step, no package manager, no
dependencies, no network. The whole game (markup, styles, sprites, sounds,
logic) lives in a **single file: `index.html`**.

The player-facing UI and all game content are in **Portuguese**. Developer
docs (`README.md`, this file) are in English.

```
pixeladventure/
├── index.html   # the entire game (~3,130 lines): <style> + markup + one <script>
├── README.md    # detailed developer overview (read this too)
└── CLAUDE.md    # this file
```

## Running / verifying

There is nothing to build or install. To run the game, open the file in a
browser:

```bash
xdg-open index.html   # Linux
open index.html       # macOS
```

There is **no test framework, linter, CI, or `package.json`** in the repo.
Historically the game logic was validated with throwaway headless Node scripts
that stub `document`/Canvas and drive the real functions (end-to-end
playthroughs, quit-to-menu, and PNG rasterization of every sprite/scene for
visual inspection). Those scripts are **not committed** — `index.html` stays
dependency-free. If you need to verify logic changes, write a temporary Node
harness in the scratchpad (not in the repo) that requires the functions after
stubbing the DOM, or verify visually in a browser.

## The game in one paragraph

Three mini-games (Words `word`, Math `math`, Odd-one-out `odd`), each driven by
a single "get 10 correct answers to finish a stage" loop with **no lose
condition**. Every correct answer advances one step (`GOAL = 10`) of a randomly
chosen animated background **scene** (Mario platformer, kart race, Minecraft
build, or a Pokémon battle). Word and Math have 4 levels (`MAX_LEVEL = 4`);
Odd-one-out has 1.

## Architecture of `index.html`

The file is: a `<style>` block, static HTML markup (all game panels are
present at once and toggled via a `hidden` class), then **one `<script>`**
(`"use strict"`, ES5-style — `var`, no modules, no arrow-heavy code). The
script is organized top-to-bottom into clearly comment-banner-delimited
sections (`/* ===== section ===== */`). Search for the banner to jump around:

| Section | Contents |
|---|---|
| `helpers` | `mulberry32` (seeded RNG), `$` (getElementById alias), `clamp` |
| `sound` | WebAudio bleeps: `sCorrect`, `sWrong`, `sLevel`, `sClick` (lazy `AudioContext`) |
| `pixel sprites` | `WORD_SPRITES` array (200 sprites) grouped by category comment banners |
| characters | `MARIO_CHARS` (6 cast members, each `walk` + `kart` sprite), `PIKACHU`, `POKE_OPPONENTS`, `STEVE`, `CREEPER` |
| `drawSprite` / `drawSpriteTint` | paint a sprite (or single-color silhouette) to a canvas ctx |
| `scene generation` | theme palettes `PLAT_THEMES`/`KART_THEMES`/`MC_THEMES`/`PK_THEMES`, `makeBuild(rng)`, `makeScene()` |
| scene drawing | `drawPlatformScene`, `drawKartScene`, `drawMinecraftScene`, `drawPokemonScene` + helpers |
| `game state` | the `state` object, constants `MAX_LEVEL`/`GOAL`/`OPS`, `frame(t)` rAF loop |
| `UI plumbing` | `show(panelId)`, `setMsg`, `setHud`, `renderPips`, `modeName`, `panels` array |
| `word game` | `startWordRound`, `tapLetter`, `btnCheck`, plus `normalize`/`distinctLetters` |
| `math game` | `startMathRound`, `tapDigit`, `btnOk` |
| `odd-one-out game` | `startOddRound`, `tapOdd` |
| `progression` | `stepForward`, `levelComplete`, `startLevel`, `goMenu`, button wiring, keyboard handler |

### Key data structures

```js
// One sprite/image. Used by the Word game (picture to guess) and Odd-one-out.
{ word:"GATO", cat:"animais",
  colors:{ X:"#e8902a", B:"#222", ... },   // 1-char key -> hex color
  rows:[ "....X.....X....." , ... ] }       // each char indexes colors; "." = transparent

// Global mutable game state
var state = {
  screen,   // "menu" | "play" | "complete" | "win"
  game,     // "word" | "math" | "odd" | null
  level, maxLevel, progress,  // progress is 0..GOAL(10)
  scene,    // makeScene() result: { mode, theme, char, build, ... }
  anim,     // { from, to, t0 }  current step tween, or null
  confetti
};
```

### Turn flow (how a correct answer propagates)

1. A round function shows a question: `startWordRound` / `startMathRound` / `startOddRound`.
2. On a correct answer the game calls **`stepForward()`** — increments
   `state.progress`, plays `sCorrect()`, and sets `state.anim`.
3. The `frame(t)` `requestAnimationFrame` loop eases the character/scene forward
   and, when `state.progress` reaches `GOAL`, calls **`levelComplete()`**.
4. `levelComplete()` shows the next-level (`nextUI`) or win (`winUI`) screen
   based on `state.level` vs `state.maxLevel`.

`Esc` or the **◀ MENU** button calls `goMenu()` from anywhere (including
mid-animation).

## Conventions (match these when editing)

- **Single file, zero deps.** Do not add build tooling, npm packages, external
  scripts/fonts/CDN links, or split into multiple files. Everything goes in
  `index.html`. This constraint is the whole point of the project.
- **Style:** vanilla ES5-flavored JS — `var`, `function` declarations, terse
  one-liners, `"use strict"`. Keep the existing dense formatting and the
  `/* ===== banner ===== */` section headers. No transpilation is available;
  don't use syntax that assumes a bundler.
- **Player-facing text is Portuguese**, using HTML entities in markup
  (e.g. `&Aacute;`, `&#9654;`) and accented literals in JS strings. Keep code
  identifiers and comments in English.
- **Canvas is pixel-art:** `image-rendering:pixelated`, integer coordinates,
  small logical sizes (scene is 320×180, sprites 24×24). Preserve crisp scaling.
- **Determinism:** scene/build randomness that must be reproducible uses the
  seeded `mulberry32` RNG passed around as `rng`; incidental gameplay
  randomness uses `Math.random()`.
- **Accent-insensitive matching:** the Word game compares letters through
  `normalize()`, which folds `Á/À/Â/Ã→A`, `É/Ê→E`, `Í→I`, `Ó/Ô/Õ→O`,
  `Ú/Ü→U`, `Ç→C`. Any new word must be spelled with accents in `word` but must
  remain solvable via the A–Z keyboard — verify with `distinctLetters()` that
  it has enough distinct letters for the level it will appear in.

## Common extensions (all are append-only edits)

- **Add a picture/word:** append `{word, cat, colors, rows}` to `WORD_SPRITES`.
  Keep `rows` ≤ ~16 wide; every non-`.` char must be a key in `colors`. It is
  then automatically available to both the Word game and Odd-one-out. Use an
  existing `cat` category so Odd-one-out has siblings/intruders.
- **Add a Mario character:** add to `MARIO_CHARS` with a `walk` sprite (like
  `HERO`) and a `kart` sprite (like `KART`).
- **Add a Pokémon opponent:** append `{name, colors, rows}` to `POKE_OPPONENTS`.
- **Add a scene type:** add its name to the `modes` array in `makeScene()`,
  generate its data there, write a `drawXxxScene(...)`, and dispatch to it in
  `frame()` (and give it a label in `modeName()`).

## Git / workflow

- Active development branch for this repo: **`claude/claude-md-docs-z0uvyw`**.
  Develop, commit, and push there; do not push to `main` without explicit
  permission. Do not open a PR unless asked.
- Commit messages: clear and descriptive.

> Note: the sibling repo `viriatox/Bichomon` is in this workspace's scope but is
> currently an empty repository (no commits). This file documents
> `pixeladventure` only.
