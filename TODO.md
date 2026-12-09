# TODO

Living task list. Historical context for the mh_stuff work lives in `migration.md`.

## HTTP transport migration

cpprestsdk was removed because it is archived, deindexed from upstream vcpkg, and
incompatible with newer MSVC headers. The initial cpp-httplib replacement then hit
its Windows 10 minimum; the application still targets Windows 8.1.

**Current transport: libcurl's multi interface.** `HTTPClient.cpp` runs every
transfer on one I/O thread with no cap on concurrent requests; per-host dispatch
throttling, the retry policy, and request counters are unchanged. Idle connections
are shared through the multi handle's cache. Coroutines resume on a small
completion pool so slow continuations never stall the I/O loop.

The callback, checked curl options, and handle/global lifecycle add some adapter
code, but preserve the existing public `IHTTPClient` interface and call sites.
On Windows the vcpkg `curl[ssl,brotli]` dependency disables default features: HTTP/HTTPS
only, Schannel, and gzip/Brotli decoding. On Linux the binary links the distro's shared
`libcurl.so.4` (>= 8.4, checked by CMake) so TLS uses the system's OpenSSL and CA store.
The AppImage does not bundle it or its dependencies. Requests require TLS 1.2 or later
and verify certificates and hostnames.

- [x] Remove cpprestsdk from production code and dependencies.
- [x] Replace the production httplib client with libcurl; retain the worker/retry flow.
- [x] Keep the Windows 8.1 API target rather than raise it for the HTTP library.
- [x] Make cpp-httplib an optional, TLS-free loopback server fixture through the
      `http-tests` vcpkg feature, selected by `TF2BD_ENABLE_HTTP_TESTS` before `project()`.
      Only that fixture translation unit targets Windows 10 on Windows; production
      HTTP sources keep the application's API target. Windows tests check Schannel.
- [x] Build Linux Release, pass the six loopback transport test cases, and verify
      HTTPS against the public GitHub release endpoint with certificate checks enabled.
- [ ] Validate the exact Windows release build and its live API requests on Windows
      8.1 and, as a best effort, Windows 7 SP1. The API target alone cannot guarantee
      compatibility of the compiler runtime and all bundled dependencies.
- [ ] Audit MSVC/runtime compatibility before moving Windows CI to `windows-latest`.
      Keep `windows-2022` for now to avoid accidentally raising the release floor.

### Follow-on: one ImGui frontend for native and browser builds

This is a larger, separate refactor than replacing the outbound HTTP client above. The
native application would serve the browser build and expose local state/actions over HTTP;
the same `MainWindow.cpp` (and its supporting UI code) should compile in both targets.

- [ ] Define a browser-safe UI state model and action interface. `MainWindow` currently reads
      `TF2BDApplication`/`IWorldState`/`IModeratorLogic` directly and mutates `Settings`.
      Keep drawing and interaction logic shared; provide native and HTTP-backed adapters.
- [ ] Move app-only work behind that boundary: scoreboard actions, settings persistence,
      chat-line formatting, setup flow, avatars/textures, filesystem dialogs, and platform
      actions. Browser requests must be asynchronous; the app should validate and dispatch
      mutations on its update thread.
- [ ] Add a localhost HTTP server in `tf2bdapp` to serve the WASM assets, state snapshots,
      and action endpoints. Bind to loopback and protect mutating endpoints from other
      pages/processes; the existing `IHTTPClient` is outbound only.
- [ ] Add an Emscripten SDL2/WebGL build target for the shared ImGui UI, with browser-safe
      font/texture loading and no native OpenGL 4.3/Glad dependency. Test it in the intended
      in-game browser before porting the entire UI.

## Console log reading blocks the UI thread (#62, show stopper)

A Windows dump of 1.7.0.250 showed the UI thread blocked in one `ReadFile` on `console.log`
for ~30–40 s. The call chain was `ConsoleLogParser::Update()` → `Parse()` → `fread`, and
every other thread was idle. The tf2bd log shows a 44 s gap, then chat sent seconds apart
all logged in the same second. TF2 froze at the same time: either it blocks writing the same
file (`-condebug`), or RCON backs up while our main thread is stuck. The cause is a stall
below the app (antivirus scanning, a slow disk, a filter driver). Not a libcurl regression:
the code is unchanged from `custom`.

- [ ] Read `console.log`, and probably parse it, on a worker thread, and hand parsed lines
      to the UI thread through a queue. A stalled read then only delays updates.
- [ ] Make sure nothing the game waits on (RCON traffic) depends on the UI thread pumping.
- [ ] `Parse()`'s 50 ms limit is only checked between 4 KB chunks, so one slow `fread` or
      `ParseChunk` (the regex rescans a growing `m_FileLineBuf`) can run far past it.
- [ ] To confirm the trigger on the affected machine, exclude TF2's `tf/` folder from
      Defender, or watch Resource Monitor → Disk during a freeze. To catch a freeze,
      run `procdump -h -ma -n 3 -w tf2_bot_detector.exe`.

## Player-list and UI work

- [ ] Build player-list management as new UI work. The abandoned
      `PlayerListManagementWindow` stub (disabled in `DLLMain.cpp`) is reference material,
      not an implementation to finish. Add players by SteamID, edit marks/reasons, and
      remove players from the writable local list without manual JSON edits. Show entries
      from read-only lists without editing those source files.
- [ ] Add a marked-friends detail view: for a selected player, list each marked friend by
      SteamID/name, their marks, and the source list(s). The tooltip currently shows only
      counts by mark; handle private or unavailable friends data explicitly.

- [ ] Port the last legacy `ImGui::Columns` use (`MainWindow.cpp`, the two-pane
      `MainWindowSplit`) to `BeginTable(..., Resizable | BordersInnerV | SizingStretchSame)`.
      Every pane is already a child window, so it's ~15 lines. Call `EndTable()` only when
      `BeginTable()` returned true. Check cell padding, and the chat/app-log height with the
      app log on and off. This also starts saving the split position in the `.ini`.
      Not needed for the ImGui bump, since 1.93 still has `Columns`.

### Requested Feature: Log of join / leave players.

#### Joining

- [ ] add a line/linetype for `{} connected`, easy.

#### Leaving

- [ ] Remove `ServerDroppedPlayerLine` (and its `ConsoleLineType`, `WorldState` case, and the
      unused `OnPlayerDroppedFromServer` event): `Dropped %s from server (%s)` is only printed
      by the server, so clients in MM never see it.
- [ ] Detect player leaves by diffing consecutive `tf_lobby_debug` dumps (already parsed via
      `LobbyHeaderLine`/`LobbyMemberLine`). Snapshot SteamIDs when a dump completes. Reset the
      slots on each header instead of `resize()` (stale entries linger). Skip diffs across
      lobby `Created`/`Destroyed` and incomplete dumps. No leave reason is available, and
      crashed players may keep their slot for a while.

## ImGui bump (after the libcurl branch merges)

`submodules/imgui` is pinned at v1.91.0-docking (2024-07-30); upstream docking is at v1.93.1.
Issue #56 (`!!!!` chat lines wrap one character per line) is ocornut/imgui#8139, fixed in
1.92.6. Go straight to 1.93.1-docking: past 1.92.6 it's only a few more renames.

- [ ] Fix the compile breaks:
      - `ImGui::GetCurrentFontScale()` (`UI/ImGui_TF2BotDetector.cpp`) uses the removed
        `io.FontGlobalScale` / `g.FontBaseSize`.
      - `io.FontGlobalScale` → `style.FontScaleMain` in `MainWindow.cpp` (`OnImGuiInit`, the
        per-frame set) and the "Global UI Scale" slider in `SettingsWindow.cpp`.
      - `ImGuiSelectableFlags_DontClosePopups` → `ImGuiSelectableFlags_NoAutoClosePopups`
        (`MainWindow.cpp` credits popup).
      - `SetItemAllowOverlap()` → `SetNextItemAllowOverlap()` before the item
        (`MainWindow.Scoreboard.cpp`, avatar tooltip).
      - The `Combo` template in `UI/ImGui_TF2BotDetector.h` uses the old
        `bool(*)(void*, int, const char**)` getter; the new one is `const char*(*)(void*, int)`.
- [ ] Rework `MainWindow::SetupFonts()` for the 1.92 font system:
      - Drop the glyph-range builder and the `Fonts->Build()` call (with the CJK ranges,
        `Build()` would preload every glyph).
      - Use `AddFontDefaultBitmap()` to keep ProggyClean pixel-exact.
      - `PushFont(font)` → `PushFont(font, font->LegacySize)`.
      - Optional: collapse the fixed 10/13/14/20/24/26px fonts into one per family plus a size.
- [ ] Scoreboard icons use the `Image(..., tint_col)` overload, now a legacy redirect →
      `ImageWithBg`.
- [ ] Pass `ImGuiPopupFlags_MouseButtonRight` explicitly in `BeginPopupContextItemScope`
      instead of a literal `1`.
- [ ] Check after upgrading:
      - Saved table/dock layout in the `.ini` resets once (CRC32 change in 1.91.6, `###`
        hashing change in 1.92.6).
      - `Separator()` is no longer zero-height (1.92.7), so footer/status-bar sizing may
        now scroll by 1px.
      - OpenGL3 no longer auto-detects `GL_CLIP_ORIGIN` (1.93.0).

## Debugging and tests

- [ ] Make the Debug configuration and `--run-tests` path reliably build and run on supported
      platforms. The existing Catch2 tests are gated by `TF2BD_ENABLE_TESTS` and need a
      repeatable local/CI invocation.
- [ ] Add a reusable fake world/application state with representative players, teams, marks,
      friends, chat, and updates. Use it for deterministic UI development and meaningful
      tests without launching TF2 or requiring a live Steam session. The current test-only
      `DummyWorldState` throws for most operations.

## AppImage target (Linux) — WORKING

A basic AppImage builds and runs (verified locally). Turned out easy: the binary is nearly
self-contained (vcpkg deps static-linked; only `libtbb`/`libstdc++`/`libgcc_s` are private
dynamic deps; SDL2 `dlopen`s host X11/GL/wayland, which we leave to the host).

**Distribution model:** the AppImage is *just the binary*. `cfg/ fonts/ images/ licenses/ logs/
temp/ tf2_addons/` + the `.AppImage` ship together in one folder, like the Windows portable zip —
nothing packaged *inside* the read-only image. `dirname($APPIMAGE)` is the writable portable folder
for both reads and writes; no read/write split, no XDG, no separate data dir.

**Done:**
- [x] **Data-dir fix:** `Platform::GetCurrentExeDir()` (Linux) returns `path($APPIMAGE).parent_path()`
      when `$APPIMAGE` is set, else `/proc/self/exe`'s dir. Single caller (`Filesystem.cpp:73 →
      m_ExeDir`), so the search path / Steam-cwd `current_path()` chdir / `GetLocalAppDataDir` /
      `GetTempDir` all follow. (Also fixed a latent `readlink` non-null-termination bug.)
- [x] **Build script:** `packaging/linux/build-appimage.sh` — self-contained (downloads
      appimagetool, uses committed 256px `packaging/linux/tf2_bot_detector.png` so CI needs no image
      tooling), `ldd`-bundles the private libs (auto-includes `discord_game_sdk.so` if a non-static
      build links it), writes `.desktop` + `AppRun` (sets `SDL_VIDEODRIVER=x11`, no chdir), runs
      appimagetool with `APPIMAGE_EXTRACT_AND_RUN=1` (FUSE-less). Output: `dist/*.AppImage`.
- [x] **CI:** `build-linux.yml` builds the AppImage and uploads `dist/` (with resources copied
      beside the `.AppImage`) as `tf2-bot-detector_appimage_*`.

**Remaining / nice-to-have:**
            
- [ ] Test on a few distros (older glibc especially) — see if `libstdc++`/`libgcc_s` bundling is
      enough or if more compat work is needed.
- [ ] Discord on Linux: current static build excludes discord (`platform: "!static"`); when shipping
      it, confirm `discord_game_sdk.so` gets bundled (the `ldd` loop already would) and works.
- [ ] Optional ABI hardening: build in the **sniper SDK** (Steam Runtime 3.0, glibc 2.31) for a wide
      floor — guaranteed present post-TF2-x64 (TF2 requires sniper, see `TF2CommandLinePage.cpp:294`).
      Run host-side; do NOT launch TF2BD *through* sniper (TF2BD launches TF2 via sniper → nested
      pressure-vessel).
- [ ] Optional: wire the AppImage build as a CMake target too (not just CI).

## CI

- [ ] Audit the compiler/runtime Windows minimum before changing `windows-2022` to
      `windows-latest`; dropping cpprestsdk alone does not establish compatibility
      with Windows 8.1 or Windows 7 SP1 on a newer toolset.

## Carried over from migration.md (still open)

- [ ] **Finish dropping the `mh::stuff` shim.** SourceRCON no longer uses mh
      (`locked_value` → `std::mutex` done in fork commit `f0275ed`; its CMake `mh::stuff`
      link + FetchContent block are gone). The launcher and CLI targets still link the root
      `mh_vendored` / `mh::stuff` INTERFACE target; move their required includes/definitions
      to the appropriate target(s) before deleting the shim.
- [ ] **fmt 11/12** — requires bumping the vcpkg submodule + `builtin-baseline` to a 2025+ commit
      (re-resolves all ports). Then drop the `_SILENCE_STDEXT_ARR_ITERS_DEPRECATION_WARNING`
      workaround in `tf2_bot_detector_common/CMakeLists.txt`.
- [ ] **Delete the now-dead custom `fmt::formatter<mh::source_location>`** (fmt 10 provides one
      for `char`; ours is a partial spec that's dead for `char`).
- [ ] **Optional: de-`mh`-ify** — move the vendored `mh/` headers under their own namespace if
      full de-mh-ification is wanted (kept `mh::` to minimize churn).


## TF2 launch method / Steam overlay (UNDECIDED)

TF2BD's Linux auto-launch goes through the SteamLinuxRuntime `run` (sniper) container,
not the Steam client, so Steam's overlay hook (`gameoverlayrenderer.so`, injected via
`LD_PRELOAD` by the client) never gets loaded — no overlay. The "launch TF2BD from
Steam" feature (CHANGES.md: `<tf2bd exe> %command% -forward "<args>"` + auto-launch)
has the same problem: Steam's shell string runs TF2BD, and TF2 only ever comes up
afterwards as TF2BD's sniper child. The two setups also collide (they fight over the
same Steam launch options; with both configured the entry launches TF2BD and TF2 never
comes up).

- **Option 1 (leaning: cleaner long run, less code):** deprecate the launch button,
  the sniper path, and the `-forward`/`IsLaunchedFromSteam`/`ForwardedCommandLine`
  machinery. Document instead: put TF2BD's required params into TF2's Steam launch
  options, launch TF2 from Steam, run TF2BD standalone (RCON attach; static password
  via `m_RconStaticPassword`; the setup flow emits the launch-options string instead
  of launching). Overlay comes for free on both OSes. Costs: loses one-click, needs a
  migration note for feature users.
- **Option 2:** keep the sniper launch and inject the overlay ourselves: `LD_PRELOAD`
  with `$SteamDir/ubuntu12_64/gameoverlayrenderer.so` + `SteamAppId=440`, plus sniper's
  `--ld-preload=` flag (the runtime supports carrying preload modules into the
  container; `--keep-game-overlay` alone is not enough, it only stops pressure-vessel
  from *disabling* an already-preloaded overlay). Needs a live-game test to confirm the
  overlay can reach the Steam client's IPC from inside pressure-vessel.

## (Unhinged) Ideas
random bullshit, go!

- [ ] Copy [NetHook2](https://github.com/SteamRE/SteamKit/tree/master/Resources/NetHook2)'s
      implementation to get a better TF2 game state from packet data.
      Probably too much work to maintain; revisit someday. Assess VAC risk before trying it.
