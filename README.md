# Glib

The Silver game library — a high-level, C#-like layer for building 2D/3D games in
[Silver](https://github.com/). It provides asset loading, audio, rendering helpers, a camera,
input state, collision, sprite sheets, and gameplay classes (`GameObject`, `Player`, `Character`,
`Npc`, `Projectile`, `Game`).

Glib is a **pure `.qs` library**. It does not contain a game and does not implement Vulkan
itself: every draw call goes through [`vulkan.qs`](../vulkan-silver/).

> Status: **M1 core landed.** The API surface below is implemented. `Game.run()` is currently a
> documented headless stub; window/swapchain/render-loop wiring through `vulkan.qs` is the next
> milestone. See [Roadmap](#roadmap).

## Quick start

Glib ships as one QuickSilver v2 bundle: `build/glib.qs` (magic `QSLIB2`).

Consumers need both steps:

```srp
// game.srp
{
    imports: ["path/to/glib.qs", "path/to/vulkan.qs",
              "path/to/png.qs", "path/to/opus.qs"]
}
```

```silver
import * from glib;

void main() {
    Game game = new Game("Silver Game", 1280, 720);
    Player player = new Player("hero", 100, 100);
    game.add(player);
    game.run();
}
```

Same `.sr` source runs under both the interpreter and the compiler:

```text
silveri app.sr             // interpret: fast iteration, no build step
silverc app.sr -o app.exe  // compile: native x86-64 executable
```

## Requirements

| Dependency | Purpose |
| --- | --- |
| [Silver toolchain](../../) (`silveri` / `silverc`) | Interpret and compile `.sr` sources |
| `vulkan.qs` (`../vulkan-silver/`) | All windows, swapchains, pipelines, textures, text, and draw calls |
| `png.qs` (`../png-codec/`) | PNG decoding for sprites and textures |
| `opus.qs` (`../opus-codec/`) | Opus decoding for music and SFX |

Native modules are declared in `glib.srp` and resolve per target OS: `vulkan-1.dll`,
`XInput1_4.dll`, and `winmm.dll` on Windows (`libvulkan.so.1` / `libX11.so.6` placeholders on
Linux). Glib adds no native bridge of its own beyond these declarations — Vulkan natives live in
`vulkan.qs`.

Platform matrix: Windows is the supported target for the game; macOS/MoltenVK is out of scope and
Linux inherits the `vulkan.qs` platform support.

## Building the library

`glib.srp` is the producing manifest (`type: quicksilver`). It lists all `src/*.sr` sources, the
entry `src/glib.sr`, the output `build/glib.qs`, and the imports above. Build with the Silver
toolchain from this directory so `build/glib.qs` is regenerated from source.

Every `src/*.sr` file declares `mod export glib;`, so the bundle merges flat and consumers keep
writing exactly `import * from glib;`.

## Public API

Names and signatures are normative. Coordinates are always `x` / `y` and sizes are always
`width` / `height`. Fallible setup returns a non-null object with a `valid()` check; `destroy()`
and `close()` are null-safe and idempotent.

| Class | Responsibility |
| --- | --- |
| `Game` | Entity list, camera, input state, focus, fullscreen flag, main loop entry |
| `Camera` | View rect plus `follow(target)`; pure data/math, no OS calls |
| `GameObject` | Base entity: name, position, visibility, size, hitbox, update/draw/destroy |
| `Player`, `Character`, `Npc` | Gameplay entities with health/damage (`Player`/`Character`) |
| `Projectile` | Moving entity with velocity, damage, and one-hit behavior |
| `Asset` | PNG load/decode handle with `valid()` and idempotent `destroy()` |
| `Audio` | Opus framing/PCM handle with `play()`, `stop()`, volume, loop, pause/resume |
| `SpriteFrame`, `SpriteSheet` | Uniform grid regions over one asset, sized from real PNG dimensions |
| `InputState` | Held-key set (`setKeyDown`/`setKeyUp`/`isDown`/`clear`) |
| `XInputPad`, `DirectPad` | Gamepad/legacy joystick bindings (poll, buttons, sticks, triggers, rumble) |
| `Hitbox` + `glibOverlap` / `glibCollideAll` / `glibStrikeTarget` | Pure-math collision helpers |

Default input map: `W/A/S/D` (or arrow semantics) to move, `Shift` to sprint, `F12` debug overlay,
`Alt+Enter` fullscreen. Key codes live in one place (`src/input.sr`); gameplay code uses the
`MOVE_*` names, never raw keycodes.

For the full contract — including style rules and the normative class signatures — see
[`SPEC.md`](SPEC.md).

## Layout

```text
glib/
  README.md          this file
  SPEC.md            normative specification
  glib.srp           quicksilver manifest (sources, output, imports, native modules)
  src/               one file per class family; each declares `mod export glib`
    glib.sr            facade / module index (no logic)
    object.sr          GameObject base + size/hitbox/overlaps/kind tags
    camera.sr          Camera
    input.sr           default key map + InputState
    movement.sr        WASD math + sprint speeds
    asset.sr           Asset (real PNG decode via png.qs)
    audio.sr           Audio (real Opus framing/PCM via opus.qs)
    player.sr          Player + Character + Npc
    projectile.sr      Projectile
    collide.sr         Hitbox + collision sweep
    sprite.sr          SpriteFrame + SpriteSheet
    game.sr            Game
    xinput.sr          XInput gamepad binding
    directinput.sr     WinMM legacy joystick binding
  build/
    glib.qs            built QuickSilver v2 bundle (deliverable)
```

The consumer game lives outside this repo (`../megaman`); glib stays a library with no game code.

## Design rules

- Pure Silver (`.sr`) and emitted x86-64 only — no `.c`/`.h`/`.cpp`, no shell/script helpers.
- Reuse `vulkan.qs`; never duplicate `vk*` grants or reimplement Vulkan.
- Decode PNG/Opus once at load time, never per frame.
- Machine state is `private` and short; public signatures use full words including parameter names.
- `i++` loops and whole-string comparisons; no `#on WINDOWS` / `#on LINUX` regions inside bundle
  sources (bundles are lexed raw, not preprocessed).
- Free-function names are globally unique across the flat bundle; internal helpers are
  `glib`-prefixed.

## Roadmap

- [x] `glib.srp` builds `build/glib.qs`
- [x] `Asset` (PNG decode) and `Audio` (Opus framing/PCM) load/destroy round-trip
- [x] Gameplay classes, collision, sprites, input, and gamepad bindings
- [x] Consumer game (`../megaman`) compiles for Windows and exits cleanly
- [ ] Full render/window loop in `Game.run()` via `vulkan.qs`
- [ ] No regressions in `vulkan-silver` demos

## License

Copyright 2026 Silver.
