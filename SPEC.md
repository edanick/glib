# Glib (`glib.qs`)

> **TL;DR for AIs:** Glib is the Silver game library — asset loading, audio playback, rendering, camera, and gameplay classes (`Player`, `Character`, `Projectile`, `GameObject`, `Npc`, etc.). It sits **on top of** `vulkan.qs` (`vulkan-silver/`) for all draw calls. It wraps low-level detail in C#-like high-level wrappers per `SILVER_REASON_OF_EXISTENCE.md`. This file is the contract — normative keywords (MUST / MUST NOT / SHOULD) apply to every implementation step.

## 0. How to read this spec (prerequisites)

Read in this order before writing any code:

1. `SILVER_REASON_OF_EXISTENCE.md` — the one layering rule: terse `private` guts + friendly `public` wrappers with full-word names in the same `.sr` syntax. Glib MUST follow it.
2. `REQUIRED_CODE_STYLE.md` — `i++` loops (never `i = i + 1` / `i += 1`); whole-string `==` / `startsWith` / `endsWith` checks, never per-char chains.
3. `vulkan-silver/SPEC.md` S0–S8 — what `vulkan.qs` provides (Instance/Device/Queue, render passes, pipelines, buffers, `drawText`, `drawAtlasText`, shape emitters). Glib MUST reuse it, not reimplement it.
4. `DOCS/222. qs lib files.md` — what a `.qs` bundle is, how to produce one (`type: quicksilver`), how to consume one (`imports` + `import`).
5. `DOCS/254. native modules.md` — the ONLY native bridge (`.srp` `nativeModules`). Glib adds NO new native bridge except through `vulkan.qs`.
6. `DOCS/225. keyboard input.md` + `DOCS/226. mouse input.md` — input event model Glib builds on.
7. `DOCS/194. image.md` — image/PNG handling reference.

## 1. Goal and non-goals

**Goal:** a Silver-importable `glib` module that makes a 2D/3D game look like C#:

```silver
import * from glib;

void main() {
    Game game = new Game("Silver Game", 1280, 720);
    Player player = new Player("hero", 100, 100);
    game.add(player);
    game.run();
}
```

That 5-line consumer hides: window + swapchain setup (via `vulkan.qs`), PNG decode to GPU texture, Opus decode to audio buffer, per-frame update/draw, camera transform, WASD input (S7).

**Non-goals (explicitly out of scope for v1):**

- A shader compiler, scene-graph editor, or physics engine.
- Reimplementing Vulkan inside Glib (all `vk*` work lives in `vulkan.qs`).
- macOS / MoltenVK support (inherits the `vulkan.qs` platform matrix).
- Vendored C headers, generated C stubs, or loader source.

## 2. Hard constraints (no exceptions)

- MUST be Silver (`.sr`) + emitted x86-64 only. MUST NOT add `.c/.h/.cpp/.hpp` anywhere.
- MUST NOT spawn `cmd` / `powershell` / `bash` / any shell, and MUST NOT ship `.ps1/.bat/.sh` helpers.
- MUST NOT shell out to `gcc`/`ld`/linkers. The compilers emit PE (Windows) / ELF (Linux) themselves.
- MUST NOT add own `vk*` grants. All Vulkan goes through `vulkan.qs`. Glib calls `vulkan.qs` public API only.
- MUST be memory-safe. Oversized read buffers are preferred over exact fits — never undersize a DLL-written struct.
- New code MUST run under both `silveri` (interpret) and `silverc` (compile) with identical behavior.

## 3. Deliverable: a `.qs` library

- The product is **one bundle**: `glib/build/glib.qs` (QuickSilver v2 container, magic `QSLIB2` — see `DOCS/222`).
- Producing manifest (`glib/glib.srp`, to be created):

```srp
{
    name: "glib",
    version: "0.1.0",
    type: "quicksilver",
    entry: "src/glib.sr",
    sources: [ "src/glib.sr", "src/asset.sr", "src/audio.sr", ... ],
    output: "build/glib.qs",
    imports: ["../vulkan-silver/build/vulkan.qs"]
}
```

- Consumers do **two** steps (both required):

```srp
{
    imports: ["path/to/glib.qs", "path/to/vulkan.qs"]
}
```

```silver
import * from glib;
```

## 4. Dependencies

| Dependency | Use | Rule |
|---|---|---|
| `vulkan.qs` (`vulkan-silver/`) | ALL draw calls, windows, swapchain, pipelines, textures, text | MUST reuse; MUST NOT duplicate `vk*` grants |
| PNG | Sprites, textures, atlas sources | Decode once at load → upload via `vulkan.qs` texture path; never decode per frame |
| Opus | Music / SFX playback | Decode to audio buffer once; `play()` / `stop()` are thin wrappers, no per-frame decode |

## 5. Architecture (layers — built bottom-up)

```text
Silver game
  └─ glib.qs public API (S6: Game, Camera, Asset, Audio, Player, Character, Projectile, GameObject, Npc)
       └─ vulkan.qs public API (windows, swapchain, pipelines, buffers, textures, text, shapes)
            └─ bare vulkan1 grants → vulkan-1.dll / libvulkan.so.1
```

| Layer | Responsibility | Notes |
|---|---|---|
| `Asset` / `Audio` | PNG / Opus load + decode + GPU/audio upload | Owns handles; `destroy()` idempotent |
| `Camera` | View transform (position, zoom, follow target) | Pure data + math, no OS calls |
| `Render` | Per-frame `update()` / `draw()` dispatch via `vulkan.qs` | Reads theme/atlas, never hardcodes colors at draw sites |
| `Entities` | `GameObject` base → `Player`, `Character`, `Projectile`, `Npc` | Position/velocity/hitbox + behavior hooks |
| `Game` | Window + loop + input routing + fullscreen | Owns the main loop; degrades gracefully headless (message + exit, never crash) |

## 6. Public API (v1 — names are normative, signatures use full words)

Module name is `glib` (`mod export glib;`). Every `src/*.sr` file declares `mod export glib;` so consumers keep writing exactly `import * from glib;`.

```silver
class Game {
    construct(string title, int width, int height);
    void add(GameObject entity);
    void remove(GameObject entity);
    void run();
    void close();
    void setFullscreen(bool isFullscreen);
    Camera camera();
}
class Camera {
    construct(int x, int y, int width, int height);
    int x(); int y(); int width(); int height();
    void setPosition(int x, int y);
    void setSize(int width, int height);
    void follow(GameObject target);
}
class GameObject {
    construct(string objectName, int x, int y);
    string name(); int x(); int y();
    void setPosition(int x, int y);
    void update(double deltaTime);
    void draw();
    void destroy();
}
class Player : GameObject {
    construct(string playerName, int x, int y);
    void update(double deltaTime);
}
class Character : GameObject {
    construct(string characterName, int x, int y);
    void update(double deltaTime);
}
class Npc : GameObject {
    construct(string npcName, int x, int y);
    void update(double deltaTime);
}
class Projectile : GameObject {
    construct(string projectileName, int x, int y, int velocityX, int velocityY);
    void update(double deltaTime);
}
class Asset {
    construct(string assetPath);
    bool valid(); string assetPath();
    void destroy();
}
class Audio {
    construct(string audioPath);
    bool valid();
    void play(); void stop();
    void destroy();
}
```

Rules:

- Coordinates are ALWAYS `x` / `y` (never `positionX`). Sizes are ALWAYS `width` / `height` (never `w` / `h`). See S9.
- Fallible setup returns an object that is ALWAYS non-null; check `valid()` (same convention as `vulkan.qs` `Instance`, because the language has no union types).
- Teardown (`destroy()` / `close()`) is null-safe + idempotent so partial setup + repeat calls are safe.
- Events/handlers are `void ()`-only — handlers read state (`text()` / `x()` / `y()`), they take no payload.

## 7. Input conventions (normative defaults)

| Input | Action |
|---|---|
| `W` / Up | Move up |
| `A` / Left | Move left |
| `S` / Down | Move down |
| `D` / Right | Move right |
| `Shift` | Sprint / speed modifier while held |
| `F12` | Toggle debug overlay |
| `Alt` + `Enter` | Toggle fullscreen |

- Defaults live in ONE place (input map / constants file), not scattered at call sites.
- Game code reads `game.isDown("w")` / `game.isPressed("shift")`-style helpers (exact helper names TBD in M1); raw keycodes never appear in gameplay code.

## 8. Assets

- **PNG:** the ONLY raster source format for v1. Load via `Asset`; missing file → invalid `Asset` (`valid()` == false), never a crash.
- **Opus:** the ONLY audio codec for v1. Load via `Audio`; missing/corrupt file → invalid `Audio`, never a crash.
- Both decode OFF the hot path (at load time). Per-frame work is buffer/texture handles only.

## 9. Style, naming, and testing

- Follows `SILVER_REASON_OF_EXISTENCE.md` S4 + `REQUIRED_CODE_STYLE.md`:
  1. Machine state is `private` + short (`cx/cy/cw/ch`, `buf`, `fd`, handles). Clamp/validate in `construct` and setters.
  2. Every public signature uses full words **including param names**: `construct(string playerName, int x, int y)`, `setSize(int width, int height)`, `setFullscreen(bool isFullscreen)`. Only `x`/`y` stay short everywhere.
  3. Internal cross-module helpers get a `glib`-prefixed globally-unique bare name (the `.qs` bundle merges flat — bare free-function names MUST NOT collide with `vulkan.qs` or each other).
  4. `for (int i = 0; i < n; i++)`, `i++`, whole-string `==` checks.
- Layout inside `glib/` (mirrors `vulkan-silver/`):

```text
glib/
  SPEC.md                // this file (normative)
  glib.srp               // type: quicksilver manifest (+ imports vulkan.qs, png.qs, opus.qs)
  src/                   // one file per class family, every file `mod export glib`
    glib.sr              // facade: module decl only
    asset.sr             // Asset (real PNG decode via png.qs)
    audio.sr             // Audio (real Opus framing via opus.qs; playback consumer-side)
    camera.sr            // Camera
    object.sr            // GameObject base (+ size, hitbox, overlaps, kind tags)
    player.sr            // Player + Character + Npc (+ health/damage)
    projectile.sr        // Projectile (+ damage, one-hit)
    collide.sr           // Hitbox + glibOverlap + glibCollideAll sweep
    movement.sr          // WASD math (base/sprint speeds + moveWithInput)
    sprite.sr            // SpriteFrame + SpriteSheet (+ fromAsset)
    game.sr              // Game (loop, input, fullscreen)
    input.sr             // default key map (S7 table) + InputState
  build/                 // glib.qs ONLY (pure library; the game lives in ../megaman)
```

- `#on WINDOWS` / `#on LINUX` regions are FORBIDDEN inside `.qs` bundle sources (bundles are not preprocessed at consumption — see `vulkan-silver/SPEC.md` S10.8). OS differences go in preprocessed consumer sources or behind per-OS constants the caller picks.
- Verification: `glib.qs` builds; the game in `../megaman` compiles `--os WINDOWS`, handles missing assets gracefully, and exits 0.

## 10. Roadmap (v1 definition of done)

- [x] `glib.srp` (`type: quicksilver` + `imports: vulkan.qs/png.qs/opus.qs`) builds `build/glib.qs`.
- [x] `Asset` (real PNG decode) + `Audio` (real Opus framing) load/destroy round-trip.
- [x] ONE game: `../megaman` (name megaman, entry `src/demo.sr`, 8 src files, output `build/megaman.exe`, imports glib.qs/vulkan.qs/png.qs/opus.qs; title/stage-select/3 stages/bosses/menus/audio) compiles `--os WINDOWS` and exits 0; retired single-purpose demos' golden logs kept in `../megaman/PROOFS_RETIRED_DEMOS.md`. Glib itself is a pure `.qs` library (no game code).
- [ ] No regressions in `vulkan-silver` demos.

## 11. Toolchain usage

```text
silveri app.sr             // interpret: fast to run, no build step
silverc app.sr -o app.exe  // compile: native x86-64 executable
silverc -i input.srp -o file.exe  // legacy project-manifest form (equivalent)
```

`silveri` is for iteration; `silverc` always wins on raw performance. Same `.sr` source either way.

## 12. References

- `../SILVER_REASON_OF_EXISTENCE.md`, `../REQUIRED_CODE_STYLE.md`
- `../vulkan-silver/SPEC.md`, `../vulkan-silver/references/EXPORTS.md`
- `../DOCS/` — esp. 222 (qs lib files), 194 (image), 225 (keyboard input), 226 (mouse input), 254 (native modules), 259 (function values are `void()`-only)
