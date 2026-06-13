# 🌟 Aventura Pixel (Pixel Quest)

A self-contained, pixel-art educational game for kids, written in plain HTML +
Canvas + JavaScript. It runs **entirely in the browser** — no build step, no
dependencies, no internet, no install. Everything (code, sprites, sounds) lives
in a single file: **`index.html`**.

The game UI and content are in **Portuguese**; this README (developer-facing) is
in English.

---

## How to play

Open `index.html` in any modern browser:

```bash
xdg-open index.html      # Linux
open index.html          # macOS
# or just double-click the file
```

From the main menu you pick one of three games. Every game uses the same
"progress bar" idea: **10 correct answers completes a stage**, and there is
**no way to lose** — a wrong answer just lets you try again. Each correct answer
advances an animated mini-scene (see *Scenes* below).

### The three games

| Game | Button | Levels | What you do |
|------|--------|--------|-------------|
| **Jogo de Palavras** (Words) | 🐾 | 4 | An animal/object/etc. picture is shown with blanks for its word. Level _N_ asks you to pick _N_ letters that are hidden in the word. After a correct guess the word is revealed and a **"Próxima palavra ▶"** button lets you study the picture before moving on. |
| **Jogo de Matemática** (Math) | ➕ | 4 | Single-digit arithmetic on an on-screen keypad. Level 1 addition, 2 subtraction (never negative), 3 multiplication, 4 division (always exact). Auto-advances after each correct answer. |
| **Ache o Intruso** (Odd-one-out) | 🔍 | 1 | Three pictures are shown — two from the same category and one intruder. Tap the one that doesn't belong. |

Word and Math have 4 levels each (difficulty rises per level); Odd-one-out is a
single level. Beating all of a game's levels shows a win screen.

### Controls

- **Mouse / touch**: click letters, digits, the keypad, or the pictures.
- **Keyboard**:
  - Words: type `A`–`Z` to pick letters, `Enter`/`Space` to check or go to the next word.
  - Math: type `0`–`9`, `Backspace` to delete, `Enter` to submit.
  - Odd-one-out: press `1`, `2`, or `3` to choose a picture.
  - **`Esc`** (or the **◀ Menu** button in the top-right) returns to the main menu from anywhere.

---

## Scenes (the reward/progression animation)

Behind every game, each correct answer advances a randomly chosen animated
scene. The scene is re-rolled at the start of every level, so the same game
feels different each time. There are four scene types:

1. **Plataformas** — a Super Mario–style side-scroller. Your character walks
   toward a flag/castle, one step per correct answer.
2. **Corrida de Kart** — a kart race toward a checkered finish line.
3. **Construção Cúbica** — a Minecraft-style scene where a **randomly generated
   building** (house, tower, or pyramid, in wood/stone/brick) is assembled
   **block by block**: each correct answer drops in the next chunk until the
   structure is complete and a victory flag appears.
4. **Batalha Pokémon** — Pikachu battles a random opponent. Each correct answer
   is a thunderbolt that drains the opponent's HP bar; the **10th answer throws
   a Poké Ball and captures it**.

The platform and kart scenes feature a **random Super Mario character**
(Mario, Luigi, Wario, Peach, Toad, or Yoshi). In the kart scene each character
drives their **own colored kart**. The current driver is shown in the status
bar, e.g. `CORRIDA DE KART - PEACH`.

---

## The image library

There are **200 hand-authored pixel sprites**, each tagged with a category.
They are reused by both the Word game (the picture you guess) and the
Odd-one-out game (the category drives which one is the "intruder").

| Category | Examples | Count |
|----------|----------|-------|
| `animais` | GATO, LEÃO, TUBARÃO, PINGUIM, PAVÃO | 56 |
| `objetos` | LIVRO, RELÓGIO, MARTELO, MOCHILA | 41 |
| `comida` | MAÇÃ, PIZZA, ABACAXI, HAMBÚRGUER | 36 |
| `transporte` | CARRO, AVIÃO, FOGUETE, SUBMARINO | 19 |
| `natureza` | SOL, LUA, ARCOIRIS, VULCÃO | 18 |
| `roupa` | CHAPÉU, VESTIDO, GRAVATA, LUVA | 14 |
| `corpo` | OLHO, MÃO, CORAÇÃO, DENTE | 7 |
| `instrumentos` | VIOLÃO, PIANO, TAMBOR, TROMPETE | 6 |
| `criaturas` | DRAGÃO, DINOSSAURO, FANTASMA | 3 |

All words are **variant-neutral Portuguese** (work in both European and
Brazilian Portuguese). Accented words are handled by an accent-insensitive
matcher, so the A–Z keyboard works for words like `CÃO`, `ÁRVORE`, or `LIMÃO`
(picking `A` matches `Ã`/`Á`, `C` matches `Ç`, etc.) — the reveal still shows
the correctly accented spelling.

---

## Code overview

Everything is in **`index.html`** (~3,100 lines): a `<style>` block, the HTML
markup for the panels, and one `<script>`. The script is plain ES5-style
JavaScript (`"use strict"`), organized top-to-bottom into clearly commented
sections.

### Layout of the `<script>`

| Section | What's there |
|---------|--------------|
| **helpers** | `mulberry32` (seeded RNG), `$` (getElementById), `clamp`. |
| **sound** | Tiny WebAudio bleeps: `sCorrect`, `sWrong`, `sLevel`, `sClick`. |
| **sprites** | All pixel-art data. Each sprite is `{word, cat, colors, rows}` where `rows` is an array of strings; each character is a key into `colors` (`.` = transparent). `drawSprite(ctx, sprite, x, y, scale)` paints it; `drawSpriteTint(...)` paints a single-color silhouette (used for hit-flash / capture fade). |
| **characters** | `MARIO_CHARS` — the 6 Mario cast members, each with a `walk` sprite (platform) and a `kart` sprite. `PIKACHU` + `POKE_OPPONENTS`, `STEVE`, `CREEPER`. |
| **scene generation** | Theme palettes (`PLAT_THEMES`, `KART_THEMES`, `MC_THEMES`, `PK_THEMES`), `makeBuild(rng)` (random Minecraft structure), and `makeScene()` which randomly picks a mode and rolls its decorations. |
| **scene drawing** | `drawPlatformScene`, `drawKartScene`, `drawMinecraftScene`, `drawPokemonScene` (+ helpers like `drawBlock`, `drawPokeball`, `drawHPBox`, `drawBolt`). |
| **game state + render loop** | The `state` object and `frame(t)`, a `requestAnimationFrame` loop that interpolates progress and dispatches to the right scene drawer. |
| **UI plumbing** | `show(panelId)`, `setMsg`, `setHud`, `renderPips`, `modeName`. |
| **the three games** | `startWordRound`/`tapLetter`/`btnCheck`, `startMathRound`/`tapDigit`/`btnOk`, `startOddRound`/`tapOdd`. |
| **progression** | `stepForward` (advance one pip + start the move animation), `levelComplete`, `startLevel`, `goMenu`, and the keyboard handler. |

### Key data structures

```js
// One image. Used by the Word game and Odd-one-out.
{ word:"GATO", cat:"animais",
  colors:{ X:"#e8902a", B:"#222", ... },
  rows:[ "....X.....X.....", ... ] }     // each char indexes `colors`, "." = transparent

// Global game state
state = {
  screen,        // "menu" | "play" | "complete" | "win"
  game,          // "word" | "math" | "odd"
  level, maxLevel, progress,             // progress 0..GOAL(10)
  scene,         // result of makeScene(): { mode, theme, char, build, ... }
  anim,          // { from, to, t0 } current step animation, or null
  confetti
}
```

### How a turn flows

1. A game's "round" function shows a question (`startWordRound` / `startMathRound` / `startOddRound`).
2. On a correct answer the game calls **`stepForward()`**, which increments
   `state.progress`, plays a sound, and sets `state.anim`.
3. The `frame()` loop sees `state.anim`, eases the character/build forward, and
   when progress reaches `GOAL` (10) calls **`levelComplete()`**.
4. `levelComplete()` shows the next-level or win screen depending on
   `state.level` vs `state.maxLevel` (4 for word/math, 1 for odd-one-out).

---

## Extending the game

Because it's one file with uniform data, additions are easy:

- **Add a picture/word**: append a `{word, cat, colors, rows}` object to the
  `WORD_SPRITES` array. It's instantly available to the Word game (if it has
  enough distinct letters for a level) and to Odd-one-out.
- **Add a Mario character**: add an entry to `MARIO_CHARS` with a `walk` sprite
  (12×13 grid like `HERO`) and a `kart` sprite (20×11 grid like `KART`).
- **Add a Pokémon opponent**: append to `POKE_OPPONENTS` (`{name, colors, rows}`).
- **Add a scene type**: add the name to the `modes` array in `makeScene()`,
  generate its data there, write a `drawXxxScene(...)`, and dispatch to it in
  `frame()`.

Sprite tips: keep rows ≤ ~16 wide and every non-`.` character defined in
`colors`. Words should be accent-safe (the normalizer maps `Á/Ã/Â`→`A`,
`É/Ê`→`E`, `Í`→`I`, `Ó/Ô/Õ`→`O`, `Ú/Ü`→`U`, `Ç`→`C`).

---

## How it was verified

The game was developed and checked with headless Node scripts that stub the DOM
and Canvas so the real game logic can be driven without a browser:

- **End-to-end playthroughs** of all three games (every level → win screen),
  including the manual "next word" flow and the odd-one-out correctness
  (exactly one valid choice per round).
- A **quit-to-menu** test (button + `Esc`, including quitting mid-animation).
- **Pixel rasterization** of every sprite and scene into PNGs for visual
  inspection (sprite grids, Pokémon catch sequence, Minecraft build stages, and
  each Mario character in both walker and kart form).

These checks live outside the shipped file — `index.html` itself stays
dependency-free.

---

## File summary

```
pixel-quest/
├── index.html   # the entire game: markup, styles, sprites, logic
└── README.md    # this file
```

That's it. One file to share, one file to play.
