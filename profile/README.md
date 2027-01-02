[![WARN-LLM GENERATED](https://img.shields.io/badge/WARN-LLM%20GENERATED-FF6347)](https://github.com/40ants/ai-badges)

# 24 Client
The 24 Client is the OFFICIAL BEST and hottest client and jh24-endorsed client on the market. \
It brings COMPELTE (all the features I use) Lunar parity AND has some extra BANGERS thrown in. \
i have NO idea how to code Ornithe mods so this is ENTIRELY AI-generated I haven't read a WORD of the code. \
Therefore use at your own risk 💀⚠️☢️☣️🚫

<!-- MODS:START -->
# 24Client Mod Modifications (1.8.9 Ornithe)

Tracks 24Client's forks and standalone mods for Minecraft 1.8.9 Ornithe, the upstream versions and commits they are based on, active feature branches, and custom features added to each mod.

> Mod version numbers are intentionally kept identical to upstream so it stays clear which upstream release each fork is based on and rebases stay conflict-free.

## Overview

| Mod | Upstream | Base Version | Base Commit | Branch | Last Updated | Built JAR | Features |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [**PolyCrosshair**](https://github.com/24Client/PolyCrosshair) | [Polyfrost/PolyCrosshair](https://github.com/Polyfrost/PolyCrosshair) | `2.1.0` | `4f417cb` | [`feat/outline-corners`](https://github.com/24Client/PolyCrosshair/tree/feat/outline-corners) | 2026-12-23 | `polycrosshair-2.1.0+1.8.9.jar` | Outline Corners (8-neighbour diagonal outline) |
| [**PolySprint**](https://github.com/24Client/PolySprint) | [Polyfrost/PolySprint](https://github.com/Polyfrost/PolySprint) | `1.3.8` | `579cbe8` | [`feat/toggle-indicator-huds`](https://github.com/24Client/PolySprint/tree/feat/toggle-indicator-huds) | 2026-12-23 | `polysprint-1.3.8+1.8.9.jar` | Independent Toggle Sprint & Toggle Sneak HUDs |
| [**VanillaHUD**](https://github.com/24Client/VanillaHUD) | [Polyfrost/VanillaHUD](https://github.com/Polyfrost/VanillaHUD) | `3.5.26` | `c955f0e` | [`feat/container-scale`](https://github.com/24Client/VanillaHUD/tree/feat/container-scale) | 2026-12-23 | `vanillahud-3.5.26+1.8.9.jar` | Independent Container GUI Scale |
| [**PolyPlus**](https://github.com/24Client/PolyPlus) | [Polyfrost/PolyPlus](https://github.com/Polyfrost/PolyPlus) | `2.8.0` | `ccc7a516` | [`custom/pause-menu-animations`](https://github.com/24Client/PolyPlus/tree/custom/pause-menu-animations) | 2026-12-29 | `polyplus-2.8.0+1.8.9.jar` | Pause menu & OneClient screen animations, tab-matched Chatting emoji button + shadow toggle, Toggle F3 on Key Release, Pause on Unfocus toggles + instant unfocus pause |
| [**KeepOpen**](https://github.com/24Client/KeepOpen) | Standalone (from PolyTime template) | `1.0.0` | — | [`custom/initial`](https://github.com/24Client/KeepOpen/tree/custom/initial) | 2026-12-24 | `keepopen-1.0.0+1.8.9.jar` | Persist chat drafts & safe client menus across world changes and server warps |
| [**RenderTweaks**](https://github.com/24Client/RenderTweaks) | [MicrocontrollersDev/RenderTweaks](https://codeberg.org/MicrocontrollersDev/RenderTweaks) (`1.8.9` branch) | `2.2.1` | `cb00d69` | [`custom/render-barriers`](https://github.com/24Client/RenderTweaks/tree/custom/render-barriers) | 2027-01-02 | `rendertweaks-2.2.1+1.8.9-fabric.jar` | Block-textured Render Barriers (built-in red border + pack override, toggle keybind, customizable indicator HUD, optional face fill, Creative particle suppression), Entity Render Distance (50%–1000% + Unlimited, entities & block entities), opt-in Clear Arrows on Respawn, behind-block nametag text opacity & background dimming sliders |
| [**Chatting**](https://github.com/24Client/Chatting) | [Polyfrost/Chatting](https://github.com/Polyfrost/Chatting) | `3.2.9` | `76e71fa` | [`custom/chat-scale-and-polish`](https://github.com/24Client/Chatting/tree/custom/chat-scale-and-polish) | 2026-12-27 | `chatting-3.2.9+1.8.9.jar` | Independent Chat GUI Scale, custom input background, copy notification toggle, Shift-copy without sender, 12px tab-matched buttons & scale, button icon drop shadows, tab hotkeys |
| [**HyBedWars**](https://github.com/24Client/HyBedWars) | [TomekoYT/HyBedWars](https://github.com/TomekoYT/HyBedWars) | `2.0.0` | `0494e4e` | [`custom/interaction-priority`](https://github.com/24Client/HyBedWars/tree/custom/interaction-priority) | 2026-12-31 | `HyBedWars-2.0.0-1.8.9_ornithe.jar` | 3-tier BedWars right-click priority (block chests with throwables/deployables + optional auto-switch safe hotbar slot, prioritize shop NPCs, deprioritize decorative containers); Height Overlay fixes (GL/chunk/Debug Mode, configurable block filter, Dream/Duels/Rush Duels/Practice/`bedwarspractice.club` support, live auto-learning, `/hybedwars height`) |
| [**SneakFixes**](https://github.com/24Client/SneakFixes) | Standalone (from PolyTime template) | `1.0.0` | — | [`main`](https://github.com/24Client/SneakFixes/tree/main) | 2026-12-24 | `sneakfixes-1.0.0+1.8.9.jar` | Backports MC-2334 & MC-2404 sneaking fixes with Singleplayer Only, Hypixel auto-disable, and server exclude list |
| [**SoundRange**](https://github.com/24Client/SoundRange) | Standalone (from PolyTime template) | `1.4.1` | — | [`main`](https://github.com/24Client/SoundRange/tree/main) | 2026-12-27 | `soundrange-1.4.1+1.8.9.jar` | Psychoacoustic spatial audio: perceptual $1/r^p$ range decay, air-absorption LPF, OpenAL EFX outdoor reverb, logarithmic occlusion, remote footsteps/blocks/combat/explosions, fireball throw synthesis, procedural 3D projectile flight audio with physics Doppler & live `0%–1000%` overlay slider, and 3-mode output switching (`Headphones` HRTF, `Speakers` stereo, `Binaural Speakers (Experimental)` with RACE crosstalk cancellation & calibration UI) + cycle hotkey & minimal Audio Mode HUD |
| [**SoundRangeTester**](https://github.com/24Client/SoundRangeTester) | Standalone (from PolyTime template) | `1.0.0` | — | [`main`](https://github.com/24Client/SoundRangeTester/tree/main) | 2026-12-25 | `soundrangetester-1.0.0+1.8.9.jar` | Singleplayer BedWars/PvP audio testing arena with virtual multiplayer-packet NPCs, 11 scenarios (incl. Doppler projectile flybys & sky-drop TNT), chest GUI, hotbar kit, occlusion walls/floors, and `/soundrangetest` / `/next` / `/setdistance` |
| [**ModernCommands**](https://github.com/24Client/ModernCommands) | Standalone (from PolyTime template) | `1.0.2` | — | [`main`](https://github.com/24Client/ModernCommands/tree/main) | 2026-12-30 | `moderncommands-1.0.2+1.8.9.jar` | Modern 1.13+ command suggestions box, Brigadier syntax highlighting, usage & error hints, command block support, Hypixel proxy command schemas, mid-command player completion, optional single-Escape close, and F3+F4 Game Mode Switcher |
| [**PolyCompose**](https://github.com/24Client/PolyCompose) | [Polyfrost/PolyCompose](https://github.com/Polyfrost/PolyCompose) | `3.3.0` | `f0d66a6` | [`feat/emoji-hud-fixes`](https://github.com/24Client/PolyCompose/tree/feat/emoji-hud-fixes) | 2027-01-02 | `polycompose-1.8.9-ornithe-3.3.0.jar` | Text HUD emoji width/bounding-box & sequential spacing fixes, tinted alpha-mask emoji shadows & outlines, and inline Minecraft item icons (`:apple:` / `[item:...]`) with resource-pack 2D/3D rendering & optional shadow |
| [**OneConfigFixes**](https://github.com/24Client/OneConfigFixes) | Standalone (from PolyTime template) | `1.2.0` | — | [`main`](https://github.com/24Client/OneConfigFixes/tree/main) | 2026-12-29 | `oneconfigfixes-1.2.0+1.8.9.jar` | Seeds OneConfig `FileBackend` SHA-256 watcher cache to stop spurious cloud-sync config reloads/HUD resets, clears Windows read-only attributes before deleting profile directories, removes the locked root `Default` profile, and adds a persistent `Recently viewed` mod list sort order |
| [**EvergreenHUD**](https://github.com/24Client/EvergreenHUD) | [Polyfrost/EvergreenHUD](https://github.com/Polyfrost/EvergreenHUD) | `3.10.7` | `b01bb88` | [`feat/keystrokes-sprint-crouch-row`](https://github.com/24Client/EvergreenHUD/tree/feat/keystrokes-sprint-crouch-row) | 2026-12-28 | `evergreenhud-3.10.7+1.8.9.jar` | Side-by-side half-width Keystrokes Sprint & Sneak row when both are enabled, compact modifier key labels (`Control`/`Shift` → `CTRL`/`SHFT`), `Sprint & Sneak Labels` toggle, and fit-to-key text scaling |

---

## Mod Details

### PolyCrosshair
- **Repository:** https://github.com/24Client/PolyCrosshair
- **Upstream:** https://github.com/Polyfrost/PolyCrosshair
- **Base Version / Commit:** `2.1.0` (`4f417cb`)
- **Branch / Head:** [`feat/outline-corners`](https://github.com/24Client/PolyCrosshair/tree/feat/outline-corners) (`7b36ed6`)
- **Prompt Spec:** [PROMPT.md](https://github.com/24Client/PolyCrosshair/blob/feat/outline-corners/PROMPT.md)
- **Custom Features:**
  - **Outline Corners (`outlineCorners`):** Adds an `Outline Corners` boolean switch inside each crosshair profile's OneConfig `Outline` group (default off). When enabled, outline generation switches from 4-neighbour / Euclidean dilation to 8-neighbour / Chebyshev dilation so diagonal corner pixels are filled (Lunar Client style), updating both in-game rendering and the OneConfig live preview with proper texture cache invalidation and share-code/copy-paste support.

### PolySprint
- **Repository:** https://github.com/24Client/PolySprint
- **Upstream:** https://github.com/Polyfrost/PolySprint
- **Base Version / Commit:** `1.3.8` (`579cbe8`)
- **Branch / Head:** [`feat/toggle-indicator-huds`](https://github.com/24Client/PolySprint/tree/feat/toggle-indicator-huds) (`9801dab`)
- **Prompt Spec:** [PROMPT.md](https://github.com/24Client/PolySprint/blob/feat/toggle-indicator-huds/PROMPT.md)
- **Custom Features:**
  - **Toggle Sprint HUD & Toggle Sneak HUD:** Keeps the existing `PolySprint State` HUD intact and registers two independent minimal OneConfig `TextHud` widgets (`Toggle Sprint HUD` and `Toggle Sneak HUD`), each with a single editable text field (defaulting to `"Toggle Sprint"` and `"Toggle Sneak"`) and full native OneConfig styling. In-game, each widget only renders when its respective toggle state is ON (ignoring physically held Ctrl/Shift, flying, etc.) and completely disappears with no background box when OFF; in the OneConfig HUD Editor, both render their preview text even while toggled off.

### VanillaHUD
- **Repository:** https://github.com/24Client/VanillaHUD
- **Upstream:** https://github.com/Polyfrost/VanillaHUD
- **Base Version / Commit:** `3.5.26` (`c955f0e`)
- **Branch / Head:** [`feat/container-scale`](https://github.com/24Client/VanillaHUD/tree/feat/container-scale) (`e1918b6`)
- **Prompt Spec:** [PROMPT.md](https://github.com/24Client/VanillaHUD/blob/feat/container-scale/PROMPT.md)
- **Custom Features:**
  - **Container GUI Scale (`Containers` category):** Adds OneConfig settings under VanillaHUD (`Enable Container Scale`, `Container Scale` dropdown supporting `Vanilla`, `1x`–`6x`, and `Auto`, plus independent `Player Inventory` and `Other Containers` toggles). Hooks `Window`, `Minecraft` (`openScreen`, `resize`, `tick`/`handleInputs`), and `GameRenderer.render` via Mixins to apply the overridden scale only during container screen init, resize, input, and rendering—preserving pixel-perfect hitboxes, dragging, tooltips, and keeping the underlying HUD, menus, and `GameOptions.guiScale` completely untouched.

### PolyPlus
- **Repository:** https://github.com/24Client/PolyPlus
- **Upstream:** https://github.com/Polyfrost/PolyPlus
- **Base Version / Commit:** `2.8.0` (`ccc7a516`)
- **Branch / Head:** [`custom/pause-menu-animations`](https://github.com/24Client/PolyPlus/tree/custom/pause-menu-animations) (`99aa16d6`)
- **Prompt Spec:** [PROMPT.md](https://github.com/24Client/PolyPlus/blob/custom/pause-menu-animations/PROMPT.md)
- **Custom Features:**
  - **Pause Menu Animations (`OneClient -> Pause screen -> Animations`):** Adds `Pause Menu Animations` toggle (default on), `Fade In Duration` (`0`–`1000` ms, default `160` ms), and `Fade Out Duration` (`0`–`1000` ms, default `160` ms) sliders, wired to all 4 pause screen styles (Full, Spotlight, Classic, Compact), background blur fade, Pause Settings overlay transition, Spotlight camera pan, and the in-pause Customize panel. Disabling or setting `0` ms opens/closes instantaneously without getting stuck.
  - **OneClient Screen Animations (`OneClient -> Screens -> Animations`):** Adds `Screen Animations` toggle (default on) and `Fade In Duration` (`0`–`1000` ms, default `220` ms) slider controlling OneClient Settings/World/Realms open reveal and blur fade.
  - **Tab-Matched Chat Emoji Button & Shadow (`ChattingButtonRow`, `EmojiChatPicker` & `EmojiFont`):** Reads `ChatButtons.globalButtonSize()` from Chatting so the chat Emoji Picker button matches the `12×12` padded layout, alignment, and shared `Chat Bar Button Scale` alongside Chatting's Search button and tabs, skips background fill when resolved RGBA alpha is 0, and adds an `Emoji Button Shadow` toggle (default on, hidden when `Chat Emoji` is off) that draws a silhouette drop shadow behind the emoji button icon.
  - **Toggle F3 on Key Release (`PolyPlus (OneClient)`):** Defers vanilla's key-down F3 debug overlay toggle in 1.8.9 `Minecraft.tick()` until F3 is released without a debug combo (`F3+B`, `F3+H`, `F3+A`, `F3+D`, `F3+T`, `F3+S`, `F3+F`, `F3+P`, `F3+G`, `F3+C`, `F3+Q`, `F3+N`, `F3+I`, `F3+F4`), ignores repeated keydown events from key-repeat mods (such as Keyyyyyyyy), resets held state cleanly when screens open (e.g. `F3+F4`), and preserves `Shift+F3`/`Alt+F3`, movement keys, and PolyPlus's Custom F3 keybind. Includes JUnit 5 tests (`DebugKeyToggleTest`).
  - **Pause on Unfocus & Instant Unfocus Pause (`Pause Screen (OneClient) -> Menu`):** Adds `Pause on Unfocus` (default on) and `Pause on Unfocus in Singleplayer` (default on, disabled while `Pause on Unfocus` is enabled) switches evaluated in 1.8.9 `GameRenderer.render(FJ)V` via `PauseOnUnfocusLogic` (treating published LAN worlds as multiplayer), and overrides vanilla's hardcoded `500L` ms focus-loss delay to `-1L` so pausing triggers immediately on the first unfocused frame for both OneClient and Vanilla pause screens. Includes JUnit 5 tests (`PauseOnUnfocusLogicTest`).

### KeepOpen
- **Repository:** https://github.com/24Client/KeepOpen
- **Upstream:** Standalone mod (build template scaffolded from [Polyfrost/PolyTime](https://github.com/Polyfrost/PolyTime))
- **Version / Head:** `1.0.0` (`b62ca32`)
- **Branch:** [`custom/initial`](https://github.com/24Client/KeepOpen/tree/custom/initial)
- **Prompt Spec:** [PROMPT.md](https://github.com/24Client/KeepOpen/blob/custom/initial/PROMPT.md)
- **Custom Features:**
  - **Keep Chat Open on World Change & Keep Client Menus Open on World Change:** Hooks `Minecraft.setWorld`, `Minecraft.openScreen`, `Minecraft.tick`, `ChatScreen.init`, `ClientPlayNetworkHandler.handlePlayerMove`, and `LocalClientPlayerEntity.doCloseMenu` to preserve open chat drafts (text, cursor, and selection range) and allowlisted safe client-side menus (OneConfig/Polyfrost UI including `HudEditorUIScreen` and `OneConfigUIScreen`, vanilla pause/options/video/controls/sounds/language/resource packs, Argentum, Packed Packs) across world changes, `DownloadingTerrainScreen`, skip-terrain mods such as Sarcio, and server `CloseInventoryMenuS2CPacket` packets, while strictly blocking container/inventory/death/disconnect/title/server GUIs and clearing state on disconnect.

### RenderTweaks
- **Repository:** https://github.com/24Client/RenderTweaks
- **Upstream:** https://codeberg.org/MicrocontrollersDev/RenderTweaks (`1.8.9` branch)
- **Base Version / Commit:** `2.2.1` (`cb00d69`)
- **Branch / Head:** [`custom/render-barriers`](https://github.com/24Client/RenderTweaks/tree/custom/render-barriers) (`07a4392`)
- **Prompt Spec:** [PROMPT.md](https://github.com/24Client/RenderTweaks/blob/custom/render-barriers/PROMPT.md)
- **Custom Features:**
  - **Render Barriers (`Render Barriers` category & `RenderBarriersHud`):** Renders barrier blocks natively through the chunk mesher (`BlockLayer.CUTOUT`, compatible with both Vanilla and Argentum) using a custom `assets/minecraft/textures/blocks/barrier.png` resource-pack texture when present or a built-in 16×16 `#FF0000` 1px border fallback (`assets/rendertweaks/textures/blocks/barrier.png`), leaving `assets/minecraft/textures/items/barrier.png` untouched. Includes OneConfig settings for `Render Barriers` (master toggle), `Toggle Render Barriers` (keybind, unbound by default, persisting across restarts and profile switches), `Cull Internal Faces` (default on, applies to both meshed blocks and face fills), `Fill Faces` + RGBA `Fill Color` + `Fill Render Distance` (16–128 blocks, backed by the per-chunk `BarrierCache` bitset and inset depth-tested batched quads so the crisp block border always renders cleanly on top of the tinted fill), suppresses vanilla Creative `ParticleType.BARRIER` spawning while enabled (`ClientWorldMixin`), and registers a `Render Barriers` OneConfig `TextHud` with customizable `Enabled Text` (default `"Render Barriers"`) and `Disabled Text` (default `""`, completely hiding in-game including background when empty while showing a preview in the HUD Editor). Includes JUnit 5 tests (`BarrierCacheAndGeometryTest`, `RenderBarriersHudTest`).
  - **Entity Render Distance (`Entity Distance` category):** Adds `Unlimited Entity Distance` (default off), `Entity Render Distance (%)` (`50%`–`1000%`, step `25%`, default `100%`), and `Scale Block Entities` (default on). Scales or bypasses client-side distance culling in `Entity.shouldRender(DDD)Z` (covering `Entity` and subclasses overriding `shouldRender(D)Z`) and `BlockEntityRenderDispatcher.render` (`BlockEntity.getSquaredViewDistance()`), keeping frustum and Argentum occlusion culling intact. Includes JUnit 5 tests (`EntityDistanceTest`).
  - **Clear Arrows on Respawn (`Stuck Arrows` category):** Adds an opt-in `Clear Arrows on Respawn` toggle (default off) that clears client-side visible stuck arrows on death, removal, spectator/non-creative flight states, remote player teleports of at least 8 blocks, and paired local fake-respawn signals (a server teleport of at least 4 blocks within 5 ticks of a full-health or full player inventory reset packet). Reconciles raw server metadata (`syncedData` index `9`) by delta so stale server counts never resurrect cleared arrows while keeping vanilla arrow decay untouched when alive. Includes JUnit 5 tests (`StuckArrowRespawnStateTest`).
  - **Nametags Behind Blocks (`Nametags -> Behind Blocks`):** Adds `Text Opacity (%)` (`0%`–`100%`, default `13%` preserving vanilla alpha `0x20`) and `Background Dimming (%)` (`0%`–`100%`, default `0%`) sliders controlling occluded nametag readability behind blocks. Uses `GL_GREATER` depth-tested extra background darkening without affecting unobstructed pixels or sneaking entities, stays compatible with PolyNametag's shaped backgrounds and text shadows, and orders Argentum's `NameTagBatch` occluded background pass before behind-block text (`NameTagBatchPassMixin`). Includes JUnit 5 tests (`NametagBehindBlocksTest`).

### Chatting
- **Repository:** https://github.com/24Client/Chatting
- **Upstream:** https://github.com/Polyfrost/Chatting
- **Base Version / Commit:** `3.2.9` (`76e71fa`)
- **Branch / Head:** [`custom/chat-scale-and-polish`](https://github.com/24Client/Chatting/tree/custom/chat-scale-and-polish) (`a09b687`)
- **Prompt Spec:** [PROMPT.md](https://github.com/24Client/Chatting/blob/custom/chat-scale-and-polish/PROMPT.md)
- **Custom Features:**
  - **Independent Chat GUI Scale (`Chat Window -> Chat GUI Scale`):** Overrides `Window` scale exclusively during `GameGui` chat history rendering, `ChatScreen` init/resize/render/input handling, and `ChatComponent.getMessageAt` hit-testing without mutating global `guiScale`, composing cleanly with vanilla's `chatScale` slider and clamping viewport width/height.
  - **Custom Input Background (`General -> Custom Input Background` & `Input Background Color`):** Full RGBA color picker for the chat input bar (default `#80000000`); alpha `0` skips drawing the rectangle completely while keeping text, cursor, and selection visible.
  - **Show Copy Notification (`Buttons -> Show Copy Notification`):** Toggles OneConfig's `"Copied to clipboard"` toast popup when copying chat messages.
  - **Shift-Copy Without Sender (`Shift + Right-Click` on chat messages or the Copy button):** Strips recognized vanilla (`<user>`), Hypixel ranked/channel/PM (`[MVP+] user:`, `Guild > ...:`, `Party > ...:`, `From ...:`), and known online player prefixes while preserving body formatting codes with Alt and leaving server/system messages untouched.
  - **Tab-Matched Chat Bar Buttons, Shared Scale & Button Icon Shadows (`Buttons -> Chat Bar Button Scale` & `Button Shadow`):** Matches the Search/Screenshot/Clear History buttons to the `12px`-tall Chat Tabs (`12×12` padded box with centered `9×9` icon, flush at `y = height - 26 .. height - 14`, `2px` margin/gaps), exposes `ChatButtons.globalButtonSize()` for PolyPlus's Emoji Picker, scales tabs and buttons proportionally together (`0.75x`–`2.5x`), wires `Button Shadow` to all Chatting button icons (Search, Screenshot, Clear History, Copy, Delete) with scaled shadow offsets in addition to Chat Tabs, and skips drawing 0-alpha button/tab backgrounds.
  - **Chat Tab Hotkeys (`Tabs -> Switch to All / Party / Guild / Private Messages`):** Four OneConfig keybinds persisting across restarts that switch tabs in-game and inside `ChatScreen` for non-typing triggers (Ctrl/Alt/Meta combos, mouse buttons, or function/navigation keys). Includes JUnit 5 tests (`ChatGuiScaleTest`, `ChatCopyTextTest`, `ChatButtonsTest`, `ChatTabsTest`, and `MixinTest`).

### HyBedWars
- **Repository:** https://github.com/24Client/HyBedWars
- **Upstream:** https://github.com/TomekoYT/HyBedWars
- **Base Version / Commit:** `2.0.0` (`0494e4e`)
- **Branch / Head:** [`custom/interaction-priority`](https://github.com/24Client/HyBedWars/tree/custom/interaction-priority) (`a01a310`)
- **Prompt Spec:** [PROMPT.md](https://github.com/24Client/HyBedWars/blob/custom/interaction-priority/PROMPT.md)
- **Custom Features:**
  - **Right-Click Priority (`Interactions -> Right-Click Priority`):** Adds 3-tier client-side right-click gating inside `Minecraft.rightClickMouse()` (active in BedWars games by default, or in Debug Mode, with an `Only in BedWars` toggle). Protects Chests, Trapped Chests, and Ender Chests by blocking clicks while holding server-side `RIGHT_CLICK_BLOCK` hazards (fireballs, Dream Defender spawn eggs, Bedbug snowballs, Bridge Eggs, and Compact Pop-up Towers) and suppressing `sendUseItem` fallthrough, with an off-by-default `Auto-Switch Slot for Chests` toggle that switches to the safest hotbar slot (empty → passive/tools → sword → regular blocks, falling back to blocking if none exists) before opening. Also prioritizes BedWars Shop NPCs (Villagers + any cosmetic shopkeeper skin via floating hologram ArmorStand detection, excluding real players) over held items, and deprioritizes decorative containers (crafting tables, furnaces, anvils, hoppers, dispensers/droppers, enchanting tables, brewing stands, beacons, note blocks, jukeboxes) while preserving Shift+block placement. Includes JUnit 5 tests (`InteractionPriorityTest`).
  - **Height Overlay Fixes, Multi-Mode Support, Auto-Learning & `/hybedwars height` (`Restylers -> Height Overlay`):** Resets 1.8.9 OpenGL state around overlay rendering, builds queued chunks nearest-first with immediate `3×3` player-chunk generation and unbuilt-chunk dirty hints, culls against opaque neighbors instead of air only, fixes `Debug Mode` to work without a Hypixel map name, and syncs `HeightLimitHUD` with `HeightLimitRenderer`. Adds a `Blocks` filter dropdown (`BedWars Blocks`, `Wool Only`, `All Solid Blocks`) and `Auto-Learn Height Limits` switch (default on). Expands detection via `ScoreboardLocationParser` and `LocationPackets` to match all `BEDWARS_*` modes (Dream, Duels, Rush Duels, Hypixel Practice sub-modes) plus `bedwarspractice.club`, initializes persistent local storage (`config/hybedwars_height_limits.json`) via `FabricLoader.getInstance().configDir`, learns height limits from server chat/actionbar rejections paired with recent `ItemBlock` placements (with anti-spoofing, downward-limit exclusion, and manual-override protection), and adds `/hybedwars height <y|here|clear|list>`. Includes JUnit 5 tests (`HeightLimitTest`).

### SneakFixes
- **Repository:** https://github.com/24Client/SneakFixes
- **Upstream:** Standalone mod (build template scaffolded from [Polyfrost/PolyTime](https://github.com/Polyfrost/PolyTime))
- **Version / Head:** `1.0.0` (`8f033c4`)
- **Branch:** [`main`](https://github.com/24Client/SneakFixes/tree/main)
- **Prompt Spec:** [PROMPT.md](https://github.com/24Client/SneakFixes/blob/main/PROMPT.md)
- **Custom Features:**
  - **Short-Block Sneaking Fix (MC-2334):** Replaces the hardcoded `-1.0D` downward sneak probe offset in `Entity.move` across all three horizontal loops with `-this.stepHeight` (`-0.6F` for players) so sneaking on chests, enchanting tables, and soul sand no longer drops off whilst stepping down `0.5`-block slabs and stairs still works normally.
  - **Stair/Slab Step-Down Fix (MC-2404):** Backports Mojang's 20w27a `isAboveGround()` logic into `Entity.move` (`this instanceof PlayerEntity`, `!abilities.flying`, `isSneaking()`, `dy <= 0.0`, and `onGround || (fallDistance < stepHeight && !world.getCollisions(...).isEmpty())`), keeping ledge protection active during the brief airborne ticks when stepping down onto lower slabs and stairs.
  - **Anti-Cheat Safety Controls:** Includes OneConfig toggles for `Enable Sneak Fixes`, `Singleplayer Only (Anti-Cheat Safety)`, `Disable on Hypixel` (default on, backed by OneConfig's `HypixelUtils.isHypixel()` + `.hypixel.net` join fallback), and an interactive `Excluded Servers` `@TextList` (case-insensitive, subdomain-aware, optional `:port` matching). Includes Mixin audit (`MixinTest`) and unit tests (`SneakFixesLogicTest`).

### SoundRange
- **Repository:** https://github.com/24Client/SoundRange
- **Upstream:** Standalone mod (build template scaffolded from [Polyfrost/PolyTime](https://github.com/Polyfrost/PolyTime))
- **Version / Head:** `1.4.1` (`32028a4`)
- **Branch:** [`main`](https://github.com/24Client/SoundRange/tree/main)
- **Prompt Spec:** [PROMPT.md](https://github.com/24Client/SoundRange/blob/main/PROMPT.md)
- **Custom Features:**
  - **Psychoacoustic Distance Model (`SoundRangeEngine`):** Uses perceptual inverse-distance decay `(ref / d)^p` (`ref = 4.5` blocks for footsteps/local actions so close range stays 100% full and crisp, smooth fade-out tail near max range) across 4 active tiers (`Loud & Map-Wide` 220b default, `Combat & Projectiles` 72b, `Footsteps` 44b, `Local Actions` 44b), keeping UI, music, jingles, pickup pops, XP orbs, villagers, and self-sounds untouched vanilla, plus a configurable `Distant Pearl Floor` (`15%` default).
  - **Air-Absorption LPF, OpenAL EFX Outdoor Reverb & Logarithmic Occlusion (`SoundRangeOpenAL`, `SoundOcclusion`, SoundFix Mixins):** Combines warm log-Hz `AL_FILTER_LOWPASS` air absorption with loudness makeup compensation, a shared open-air `AL_EFFECT_REVERB` auxiliary bus (`55 ms` late pre-delay, dark `0.25` HF decay ratio — `0%` wet up close, scaling smoothly with distance for subconscious Direct-to-Reverberant depth perception), and logarithmic solid-block wall/floor occlusion (`ln(1 + 1.15 * rawOcclusion)`) while preserving full 3D HRTF spatialization.
  - **3-Mode Output Switching, RACE Crosstalk Cancellation, Calibration UI, Cycle Hotkey & Minimal HUD (`AudioOutputMode`, `RaceCrosstalkFilter`, `RaceOutputBridge`, `BinauralTestSound`, `BinauralCalibrationScreen`, `SoundFixCompat`, `AudioModeHud`):** Switches between `Headphones` (OpenAL Soft binaural HRTF), `Speakers` (directional stereo 3D panning without HRTF comb-filtering), and `Binaural Speakers (Experimental)` (renders the full HRTF + EFX stereo mix via OpenAL Soft `ALC_SOFT_loopback`, applies an allocation-free RACE recursive crosstalk cancellation filter with 4-point cubic fractional delay `50–400 µs` compensated for LPF group delay, strength `0.30–0.85`, band-limited `180 Hz–4.8 kHz` feedback path, and smooth soft limiter, then streams to the hardware stereo device via `ALC_EXT_thread_local_context`) via config or the `Cycle Output Mode` keybind while keeping all other SoundRange features active. Includes an interactive `Calibrate Binaural Speakers` screen with 4 desk presets (`Soundbar`, `Compact`, `Standard`, `Wide`), pure single-channel `Ear-Null` isolation pulses, a `360° Orbit` HRTF + RACE test with a live head radar, and instant zero-reload `A/B Compare (XTC ON / OFF)` bypass, plus a minimal OneConfig `TextHud` (`Audio Mode`) with customizable per-mode text fields supporting UTF-8/emoji.
  - **Remote Player Footsteps, Blocks, Combat & Distant Explosions (`RemoteFootstepTracker`, `RemoteActionTracker`, `DistantExplosionTracker`):** Synthesizes material-accurate footsteps, sprint-jump landings, block placements/breaks, PvP hits, projectile launches (including a 1-tick deferred `Fireball Throw Sound` at all distances when servers like Hypixel omit `mob.ghast.fireball`), and beyond-64b explosions using client-visible entity/block/particle packets with strict server-sound deduplication and anti-noise guards.
  - **Procedural 3D Projectile Flight Audio & Physics Doppler (`ProjectileSynth`, `ProjectileAcoustics`, `ProjectileAudioManager`):** Synthesizes seamless 44.1 kHz mono PCM OpenAL flight loops for arrows, fireballs (paired with a live synchronized `fire.ogg` + flame roar overlay source), ender pearls (paired with a live synchronized `portal.ogg` + Ender chorus overlay source), falling primed TNT, and thrown items (eggs, snowballs, splash potions) with frame-rate interpolated HRTF positioning, classical acoustic Doppler shift ($c = 343\text{ m/s}$), balanced base gains (default `40%` volume, `48`b range), a live `Projectile Overlay Volume` slider (`0%–1000%`, default `100%`) with gentler distance LPF and air-layer ducking, plus full distance LPF, reverb, and occlusion. Includes Mixin audit (`MixinTest`) and unit tests (`SoundRangeEngineTest`).

### SoundRangeTester
- **Repository:** https://github.com/24Client/SoundRangeTester
- **Upstream:** Standalone mod (build template scaffolded from [Polyfrost/PolyTime](https://github.com/Polyfrost/PolyTime))
- **Version / Head:** `1.0.0` (`29f5584`)
- **Branch:** [`main`](https://github.com/24Client/SoundRangeTester/tree/main)
- **Prompt Spec:** [PROMPT.md](https://github.com/24Client/SoundRangeTester/blob/main/PROMPT.md)
- **Custom Features:**
  - **Singleplayer Sky Testing Arena (`ArenaBuilder`, `FakeNpc`, `SoundRangeTesterSession`):** Strictly singleplayer-only (`server.isSingleplayer()`) sky platform at `Y = 180` with a `195`-block distance-marked wool bridge, toggleable solid Base Wall, solid Above (`+6`) and Below (`-6`) walkways, and infinite-health tab-listed virtual `RemoteClientPlayerEntity` actors honoring exact vanilla 16-block sound and 64-block explosion packet radii.
  - **11 BedWars/PvP Scenarios, Chest GUI, Hotbar Kit & Commands (`TesterItems`, `TesterCommands`):** Includes Walking/Sprinting/Jumping, Placing & Breaking Wool/Wood/Endstone, NPC vs NPC PvP, TNT Priming & Explosion, Fireball Launch & Impact, Map-Wide Ender Pearl, Bow Duel, BedWars Consumables/Utility, Live Wool Bridge Rush, Bed Defense Break & Dragon Growl, and Projectile Flybys & Sky-Drop TNT — controlled via an 8-slot hotbar right-click kit, 54-slot Chest GUI, live ActionBar HUD, and `/soundrangetest` (aliases `/srt`, `/soundtest`, `/soundrangetester`), `/next`, and `/setdistance <blocks>`. Includes Mixin audit (`MixinTest`) and unit tests (`TesterLogicTest`).

### ModernCommands
- **Repository:** https://github.com/24Client/ModernCommands
- **Upstream:** Standalone mod (build template scaffolded from [Polyfrost/PolyTime](https://github.com/Polyfrost/PolyTime))
- **Version / Head:** `1.0.2` (`542c6d3`)
- **Branch:** [`main`](https://github.com/24Client/ModernCommands/tree/main)
- **Prompt Spec:** [PROMPT.md](https://github.com/24Client/ModernCommands/blob/main/PROMPT.md)
- **Custom Features:**
  - **Modern Suggestion Popup (`ChatScreen` & `CommandBlockScreen`):** Backports Minecraft 1.13+'s floating suggestion box (12px rows, dotted white top/bottom scroll indicators, yellow/gray highlighting, hover tooltips, inline `#808080` ghost suffix, `Tab`/`Shift+Tab` cycling, `Up`/`Down`, `Escape` dismiss-first with stale server-response suppression and an optional `Escape Closes Immediately` toggle, mouse hover/click/scroll) with full Chatting compatibility (renders above tabs/buttons, scales with Chat GUI Scale, suppresses when chat input loses focus).
  - **Real-Time Brigadier Syntax Highlighting & Usage Hints:** Exact Mojang color scheme (gray literals, 5-color cycling arguments `Aqua`/`Yellow`/`Green`/`Light Purple`/`Gold`, red errors) with smart expected-argument usage and error popups, full 1.8.9 vanilla Brigadier schemas, OneConfig client Brigadier integration, and per-lobby `/` server discovery (re-probed across proxy switches via `PlayerRespawnS2CPacket`) plus session-learned sent commands.
  - **Hypixel Proxy Command Schemas & Non-Strict Multiplayer Mode:** Automatically provides Brigadier schemas for Hypixel BungeeCord proxy commands omitted by backend Spigot `TabComplete("/")` responses (`/party`/`/p`, `/friend`/`/f`, `/guild`/`/g`, `/msg`/`/w`/`/r`, `/chat`/`/pc`/`/gc`/`/ac`, `/lobby`/`/l`, `/play`, `/duel`, `/warp`, `/ignore`, `/report`/`/wdr`, `/rejoin`, etc.), and avoids falsely highlighting unadvertised multiplayer commands red while keeping strict unknown-command errors in singleplayer.
  - **Mid-Command Player Name Completion:** Suggests and tab-completes matching online players (filtering out formatting-code and v2-UUID tab NPCs) both in regular chat messages and inside command arguments even when the server returns no completions.
  - **F3+F4 Game Mode Switcher (`GameModeSwitcherScreen`):** Backports Minecraft 1.16+'s centered `125×75` F3+F4 overlay (4 `26×26` slots with gold selection highlight, built-in vanilla-style texture + resource-pack override support, Creative/Survival/Adventure/Spectator item icons, `[ F4 ] Next` hint, previous game mode memory, `F4` cycling, mouse hover hysteresis, `Escape` cancel, `F3`-release confirmation via `/gamemode <mode>`, singleplayer cheat permission check, and PolyPlus F3-on-release compatibility). Includes Mixin audit (`MixinTest`) and 18 JUnit tests (`ModernCommandsEngineTest`, `GameModeSwitcherLogicTest`).

### PolyCompose
- **Repository:** https://github.com/24Client/PolyCompose
- **Upstream:** https://github.com/Polyfrost/PolyCompose
- **Base Version / Commit:** `3.3.0` (`f0d66a6`)
- **Branch / Head:** [`feat/emoji-hud-fixes`](https://github.com/24Client/PolyCompose/tree/feat/emoji-hud-fixes) (`b12011f`)
- **Prompt Spec:** [PROMPT.md](https://github.com/24Client/PolyCompose/blob/feat/emoji-hud-fixes/PROMPT.md)
- **Custom Features:**
  - **Text HUD Emoji Width & Sequential Spacing (`McGlyphs`, `McFontQueue`, `PolyTessellator`):** Skips ignorable codepoints (`U+FE0F`, `U+200D`, tags), matches multi-codepoint emoji sequences (flags, ZWJ, keycaps, `U+FE0F` selectors), and resolves fallback advances via `EmojiFace` instead of `unifont`'s `.notdef` width so HUD backgrounds, HUD editor bounding boxes, and back-to-back emojis align and space accurately while leaving plain BMP symbols without `U+FE0F` untouched.
  - **Tinted Emoji Shadows & Outlines (`PolyGlyphPage`, `PolyTessellator`, `PolyText`, `TextNode`, Optional OneConfig Mixins):** Extracts color-glyph alpha masks into tintable silhouette and outline atlas entries so drop shadows and full-shadow outlines recolor emojis to the exact shadow/chroma/outline color across Minecraft font, Poppins/TTF font, and Compose text (with optional `@Pseudo` compat mixins for OneConfig's `PoppinsTextNode` and `RunTextNode`, and RGBA alpha-byte support in `mcInk`).
  - **Inline Minecraft Item Icons in HUD Text (`InlineItems`, `McItemGlyphs`):** Expands smart `:id:` shorthand (`:apple:`, `:barrier:`, `:wool/14:`, `:apple!:`, matching only registered items so normal HUD colons like `"FPS: 144"` and `"12:34:56"` stay untouched) and explicit `[item:...]` syntax (`[item:apple]`, `[item:wool:14]`, `[item:apple:noshadow]`, plus common 1.8.9 metadata aliases like `:red_wool:` and `:enchanted_golden_apple:`) inside HUD text nodes without affecting editable text fields. Captures 2D items and 3D blocks through Minecraft's `ItemRenderer` into a cached `64×64` offscreen target (refreshing on resource-pack reloads) with full HUD measurement, spacing, drop shadow, chroma, full-shadow outline, and optional per-icon no-shadow support. Includes JUnit 5 tests (`McGlyphsTest`, `PolyGlyphPageTest`, `InlineItemsTest`).

### OneConfigFixes
- **Repository:** https://github.com/24Client/OneConfigFixes
- **Upstream:** Standalone mod (build template scaffolded from [Polyfrost/PolyTime](https://github.com/Polyfrost/PolyTime))
- **Version / Head:** `1.2.0` (`b016483`)
- **Branch:** [`main`](https://github.com/24Client/OneConfigFixes/tree/main)
- **Prompt Spec:** [PROMPT.md](https://github.com/24Client/OneConfigFixes/blob/main/PROMPT.md)
- **Custom Features:**
  - **Spurious Config Watcher Reload Fix (`Mixin_FileBackend`):** Seeds `FileBackend.knownContent` with SHA-256 hashes of existing regular files inside `addWatcher()` (while holding the monitor before `isExternalChange` can run) and on `load0()`, stopping metadata-only filesystem events (such as OneDrive attribute syncs) from triggering false reloads and firing option callbacks (e.g. EvergreenHUD global style overwrites and HyBedWars sound previews).
  - **Read-Only Profile Deletion Fix (`Mixin_ConfigManagerCompanion`):** Clears the Windows DOS `readonly` attribute recursively (`NOFOLLOW_LINKS`) at the start of `ConfigManager.deleteDirectory()` so deleting OneDrive-synced OneConfig profiles succeeds without `AccessDeniedException`.
  - **Locked Root "Default" Profile Removal (`Mixin_ConfigManagerCompanion`, `ProfileSelectionLogic`):** Hides the un-renameable, un-deletable root `""` ("Default") profile from `ConfigManager.profiles()`, migrates off `""` on startup (creating an editable `profiles/Default` profile on fresh installs), blocks deleting the last remaining named profile, and switches directly to another named profile (preferring favorites) instead of `""` when deleting the active profile. Includes 6 JUnit 5 tests (`ProfileSelectionLogicTest`).
  - **Recently Viewed Mod Sort Order (`OneConfigFixesClient`, `RecentlyViewedLogic`, `RecentlyViewedModStore`, `Mixin_ModCardGrouping`, `Mixin_ModOrder`, `Mixin_ShellNavigation`, `Mixin_ModsScreen`, `Mixin_CommandPalette`):** Registers a `Recently viewed` mod list sort mode via OneConfig's public `ModSortModes.register(ModSortMode)` API, persists viewed mod IDs (deduplicated, capped at 512) in `mod-recently-viewed`, records opens across Mods, Search, Command Palette, HUD editor, and third-party `onOpen` mods, preserves group headers and pinned favorites, and folds a Compose-observable revision into `ModOrder.getRevision()` for immediate grid updates. Includes JUnit 5 tests (`RecentlyViewedLogicTest`).

### EvergreenHUD
- **Repository:** https://github.com/24Client/EvergreenHUD
- **Upstream:** https://github.com/Polyfrost/EvergreenHUD
- **Base Version / Commit:** `3.10.7` (`b01bb88`)
- **Branch / Head:** [`feat/keystrokes-sprint-crouch-row`](https://github.com/24Client/EvergreenHUD/tree/feat/keystrokes-sprint-crouch-row) (`e60cc6c`)
- **Prompt Spec:** [PROMPT.md](https://github.com/24Client/EvergreenHUD/blob/feat/keystrokes-sprint-crouch-row/PROMPT.md)
- **Custom Features:**
  - **Side-by-Side Keystrokes Sprint & Sneak Row (`KeystrokesHud`):** Keeps **Sprint** or **Sneak** full-width when only one is enabled, and automatically pairs them side-by-side at half-width (`clickW` / `clickW2`, matching the Mouse `LMB`/`RMB` row) whenever both are enabled, honoring their relative drag order in **Rows** for left/right placement.
  - **Clean Modifier Labels, `Sprint & Sneak Labels` Toggle & Fit-to-Key Scaling (`KeystrokesHud`):** Strips `Left`/`Right` prefixes on full-width modifier keys (`Control`, `Shift`, `Alt`), abbreviates modifiers on compact/half-width keys (`CTRL`, `SHFT`, `ALT`, `CAPS`, `TAB`, `META`, `SPC`) while keeping custom keybinds intact, adds a `Sprint & Sneak Labels` toggle (using Mojang's official `Sprint` / `Sneak` names), and auto-scales overflowing labels so narrower keys never clip. Includes JUnit 5 tests (`KeystrokesLayoutTest`).
<!-- MODS:END -->
