# Browser port roadmap

## Goal

Run the real Horizon Rust game client in a browser tab from this web client. This is a port of Horizon itself, not a JavaScript recreation, screenshot, remote desktop, or fake WebGL demo.

The web client is a static GitHub Pages site. It cannot launch native executables, access arbitrary local files, or provide a server process. A playable browser build therefore needs a browser-targeted Rust client and a browser-safe platform layer.

## Evidence checked

The current upstream source is `nezbut/horizon-atlas`, a fork of `horizon-rust/horizon`.

- The playable client is the `horizon-client` crate; upstream's `docs/native-client.md` describes it as a native Rust client.
- `horizon-client` depends on `winit`, `wgpu`, `pollster`, the native client/render/input crates, and filesystem, process, networking and system integrations.
- `horizon-client-render` currently enables Vulkan/Metal-oriented wgpu features and GLES on non-macOS targets. A browser build needs a separately tested browser graphics configuration; the native feature set is not proof of WebGPU/WebGL support.
- `horizon-client-input` uses `winit` and `arboard` for desktop input/clipboard behavior.
- `horizon-client-lib` includes native-oriented dependencies such as `socket2`, `mio`, `cap-std`, `fs4`, `ureq`, and thread/runtime support. Browser networking and storage cannot simply reuse all of these unchanged.
- Upstream's native build guide says resource preparation imports the player's own Minecraft installation and that prepared resources are private and must not be committed.

These facts make a one-file WebGL wrapper insufficient. The full game loop, not just the renderer, must compile and run on a browser target.

## Architecture decision

Keep the existing Pages site as the launcher/discovery shell. Build the game as a separate Rust-to-Wasm artifact, loaded by the site only after the browser runtime and required resources are ready.

The browser port must preserve Horizon's actual game logic and renderer. It must not claim to be playable until it can join or create a real world, render the actual world, accept input, and save/reload a world.

### Browser platform adapters required

1. **Graphics:** isolate the renderer behind a browser-capable wgpu configuration, initially WebGPU where available, with a separately tested WebGL2 fallback if the selected wgpu release supports the required features.
2. **Window and input:** replace desktop window assumptions with a canvas surface, browser resize handling, pointer lock, keyboard, touch controls and Gamepad API input.
3. **Scheduling:** replace blocking waits and native thread assumptions with browser event-loop scheduling and Web Workers. Shared-memory threading must be optional and correctly gated by cross-origin isolation.
4. **Storage:** implement a browser save backend using Origin Private File System (OPFS) or IndexedDB. Never assume native paths, file locks, symlinks or unrestricted filesystem access.
5. **Networking:** browser clients cannot open arbitrary raw TCP sockets. Audit protocol paths and use browser-compatible WebSocket transports or a documented relay where the protocol requires it.
6. **Audio and clipboard:** replace native audio/clipboard device access with browser Web Audio and Clipboard APIs, with permission/error handling.
7. **Resources:** provide a user-controlled import/preparation path for files the user is entitled to use. Do not bundle, mirror or redistribute Minecraft jars, assets, credentials or proprietary code in this repository.

## Milestones and acceptance gates

### 0. Foundation compile probe (this repository)

A GitHub Actions workflow checks whether dependency-light upstream crates can compile for `wasm32-unknown-unknown`. This is a diagnostic gate only; it is not a game build.

Pass condition: upstream `horizon-core` and `horizon-assets` compile for the browser target. A failure is retained in Actions logs and must be resolved before deeper port work.

### 1. Browser platform inventory

Create a crate-by-crate target audit for the client dependency graph. Every native-only dependency must be removed, feature-gated, or given a browser implementation. Record each blocker with a reproducible build error and owning crate.

Pass condition: a minimal client dependency graph can be built for `wasm32-unknown-unknown` without silently disabling gameplay systems.

### 2. Real canvas renderer

Create a browser entry point that initializes the actual Horizon renderer against a canvas surface. Use a real loaded world and actual Horizon block/entity assets; no placeholder scene.

Pass condition: a known test world renders in-browser, resizes correctly, and reports renderer/device failures clearly.

### 3. Playable single-player loop

Port input, scheduling, resource loading, world generation/loading, player movement, block interaction and browser persistence.

Pass condition: a user can enter a real world, move, interact with blocks, leave, reload the page and recover the saved world.

### 4. Multiplayer and polish

Port compatible network transports, chat, audio, controls, settings, mod compatibility and performance diagnostics.

Pass condition: documented supported multiplayer paths work in at least two major browser engines, with unsupported native features explicitly listed.

## Non-goals and safety rails

- Do not ship a mock Minecraft clone or a static WebGL scene and label it playable.
- Do not bundle proprietary Minecraft files or download them on behalf of users without a supported, authorized flow.
- Do not collect Microsoft credentials in this static site.
- Do not claim a milestone passed based only on a successful compile of a low-level crate.
- Keep the native desktop launcher fully functional; browser support is an additional target, not a replacement.

## Current status

**Milestone 0 is being added. The browser game is not playable yet.** The existing web page remains a companion until the actual Horizon client passes the later acceptance gates.
