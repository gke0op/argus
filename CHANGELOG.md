# Changelog

All notable changes to Argus are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Fixed

- Argus follows display changes. It read the screen's size once, at launch, so after a display
  was connected or removed, or the resolution changed, the theme kept the old size (drawn too
  large, its centre moved up and right) and the popover opened off the new screen, so the eye
  seemed to do nothing ([#11](https://github.com/gke0op/argus/issues/11)). Within a second of a
  change, every Space's window now takes the new screen's size, and the popover opens under the
  menu bar of the screen whose eye was clicked.
- The themes folder button opens Finder in front. It used to run `open themes`, whose window
  could come up behind the app in front; it now opens the folder in Argus itself, and says so
  in the popover when it can't.

## [0.1.9] - 2026-11-22

### Added

- Linux (experimental): `argus-linux`, one static binary in pure Zig (no libc, no X libraries)
  that draws a theme as the X11 desktop background and follows screen resizes. Zig themes run as
  they are; Metal themes run once ported to the CPU (`themes/cpu/`, so far Tutorial Tides).
  Tested on Ubuntu (arm64 natively, x86_64 emulated). The release has prebuilt binaries of
  Cygnus A for x86_64 (needs AVX2) and arm64; `make linux THEME=...` builds any other theme.
- On Linux, a theme runs caged: in its own process with no X connection, under a seccomp-bpf
  allowlist and Landlock (no files, no network). A theme that hangs is given up on after 5 s,
  and a crash is reported with its signal.
- Reservoir Field: a real echo state network as a wallpaper. One 1024-neuron reservoir runs 64
  instances at once, each driven by a Mackey-Glass series at a different delay; you see the
  neurons' activity. On x86 CPUs with AMX it steps on the tile unit, elsewhere on SIMD.
- The website, <https://gke0op.github.io/argus/>: the shipped themes live in the browser
  (Metal themes on WebGPU, Zig themes as WebAssembly), and ARGUS-BENCH in the page, with Zig
  0.17.0 compiling a theme in the browser. A `.metal` theme is translated to WGSL automatically
  (`tools/msl2wgsl.zig`), so a dropped or linked `.metal` runs there too. `make show` runs the
  harness and opens the theme live in the browser; `make share` prints the link.

### Fixed

- A theme that fails to load says why. Every early exit on the load path (a read error, no theme
  marker, a failed compile or `dlopen`, missing exports) now prints one line with the path and
  the reason, where it used to skip the theme silently.
- No more frosted band across the top of a theme. On macOS 26 the menu bar is clear, and when
  the system desktop picture is bright behind it, macOS lays a frosted legibility band over the
  top of the screen, above Argus, blurring the live theme. macOS decides this from the desktop
  picture, not from what Argus shows, so while Argus runs each theme Space's desktop picture is
  now a still of its theme (the Mission Control stills, now on by default). macOS then judges the
  theme itself, and the Spaces bar in Mission Control shows it too. Your own picture comes back
  when a Space goes back to macOS Default and when Argus quits: on every Space at once when they
  all had the same picture, otherwise on the Space you're on, and on the others the next time
  Argus visits them. `mission_control_stills=0` in `.argus_settings.conf` turns it off.
  Measurement instances (`--offscreen`) never touch desktop pictures.

## [0.1.8] - 2026-10-20

### Changed

- Off-screen Spaces no longer draw. Argus used to keep the themed Spaces either side of the one
  you're on warm at 10 FPS ("Smooth swipes"), about a fifth of its GPU time. It now notices a
  swipe from its first moment (the window server lists the arriving Space's window as on screen
  0.4–1.5 s before the switch completes) and draws only the Spaces a swipe can bring in, while it
  lasts. A Space coming back into view continues from its last frame instead of jumping. The
  Smooth swipes switch is gone; an old `smooth_swipes` line in `.argus_settings.conf` is ignored.
  Only windows that have just come on screen count as a swipe starting, so another display's
  current Space (always on screen) never keeps neighbours drawing, a swipe on another display
  doesn't draw this one's neighbours, and Mission Control draws them for at most 2 s.

### Added

- Roulette Chrome: a single-zero casino wheel seen from above, spun every half minute; the ball's
  path, its bounces and the winning pocket come out of the physics, nothing is scripted.
- Aventurine Horoscope, a living horoscope: the planets in the zodiac for today's real date,
  with retrogrades, aspects, the Moon's phase and countdowns to the next sign changes and
  stations. Every 5 minutes it previews the next 30 days. The first theme on the real date.
- Phosphor Terminal, a dashboard theme: this Mac's CPU (per core), GPU, memory, network,
  busiest processes, battery, disk and thermal state on a green-phosphor terminal, in the DEC
  VT320's dot font (VT323, SIL OFL 1.1). It is the first theme on the live stats feed.
- Live system stats for Metal themes. A theme that declares `// @argus stats` receives
  `constant ArgusStats& s [[buffer(1)]]` (documented in the prelude and the Metal theme skill):
  CPU load total and per core with P/E core counts, memory used, compressed and wired, swap,
  memory pressure, GPU utilisation, battery, network rates, startup-volume space, thermal state,
  uptime, the five busiest processes, and a sample number for keeping histories. Argus samples
  about once a second on a low-priority thread, only while a stats theme's Space is on screen
  (about 0.15% of one core), with public calls that need no permission; themes without the
  directive cost nothing. The harness feeds fixed synthetic stats so renders stay the same on
  every Mac; `make harness STATS=live` reads the real ones. `--perf-log` shows the sampler's
  CPU time per sample.
- Metal themes get the real date and time: `ArgusFrame` gains `days_j2000` (whole days since
  J2000.0, 2000-01-01 12:00 UTC), `day_frac` (the fraction of that day, [0, 1), computed in f64
  and good to ~5 ms) and `utc_offset_s` (the local time zone's offset, daylight saving
  included), appended so existing themes are unchanged. They come from the system clock once
  per frame, whatever the speed setting, pauses or the `f.time` wrap do, so a theme can show
  the sky, a clock or sunrise as they are now. Prelude helpers `argus_days_j2000` (one float,
  lossy) and `argus_utc_seconds`. The harness pins the date to 2026-10-20T12:00:00Z and takes
  `--date YYYY-MM-DDTHH:MM:SSZ` (`make harness DATE=...`, `DATE=` for `tools/theme_sheet.sh`).
- GPU measurement tools: `tools/gpu_meter.py` (GPU power, clock states and per-process GPU time,
  no sudo), `tools/gpu_experiment.py`, `tools/swipe_probe.py`, and each GPU Space's GPU ms per
  frame in `--perf-log`. The investigation is in `docs/notes/gpu-busy-investigation.md`.

### Fixed

- A quasar Space could fall back to drawing its whole image on the CPU, for good and without a
  word: about a core at 120 FPS. A Space whose GPU presenter can't be made now shows black and
  retries every 5 s, logs why (once a minute per kind), and only a theme with no GPU build ever
  draws on the CPU.
- Swiping into a full-screen app left the swipe's arriving Spaces drawing, unseen, until you came
  back to a desktop Space.
- Roulette Chrome above 1920x1200 and Phosphor Terminal's glyph lookups read past their state
  textures (neither showed at the size the app draws).
- `docs/INSTALL.md`: the manual install moves the folder out of Downloads before the first open,
  so macOS doesn't ask about Downloads access.

## [0.1.7] - 2026-10-18

### Fixed

- A Zig theme that never returns from `init`, `step` or `draw` no longer freezes Argus: its
  safety check is killed after 10 seconds, the theme is refused with a note in the menu, and the
  Space keeps the theme it had (on live reload, the last version that passed). The check now
  always runs in Argus's own executable, never inside the app, so a renamed `Argus.app` is
  protected too.

## [0.1.6] - 2026-10-18

### Fixed

- When macOS reported no Desktop Spaces at launch (it can, right after login), Argus never ran
  its setup: the saved themes didn't load, and the next Space sync saved every Space as macOS
  Default, losing the layout. Setup now runs on the first sync that finds Spaces.

## [0.1.5] - 2026-10-17

### Added

- The download carries `AGENTS.md` and `CLAUDE.md`: a map of the installed folder for coding
  agents (where the guides are, how to change a theme, the creator's note), so an agent opened
  in the Argus folder finds them on its own.

## [0.1.4] - 2026-10-17

### Added

- One-command install: `curl -fsSL https://raw.githubusercontent.com/gke0op/argus/main/install.sh | sh`
  downloads the latest release, checks its SHA-256 and installs it to `~/Applications/Argus`;
  run it again to update.
- `AGENTS.md`, the repository map for coding agents, and a two-mode ARGUS-BENCH (zero-shot and
  agentic) whose skeleton passes the harness as it stands.
- An app icon: Cygnus A, nearly edge-on, in the macOS icon shape (`make icon` rebuilds it from
  `docs/media/cygnus-a.png`).
- Opening `Argus.app` while it is already running shows its popover (centred under the menu
  bar when the eye is hidden behind the notch) and resumes a paused Argus, instead of doing
  nothing. A second copy that starts anyway (`open -n`, another folder) hands over to the
  running one and exits.
- `NOTE.md`, a short note from the creator, ships in the download.

### Fixed

- An Argus started paused froze Cygnus A half-traced, the lower half black. A paused Space now
  keeps drawing until its quasar's trace is done.
- Loading Cygnus A briefly took ~1.2 GB: while its trace filled the GPU, frames queued up, each
  holding a native-size HDR drawable. A quasar Space now keeps one frame on the GPU at a time
  and, while tracing, draws only when new rows are done; the peak is the steady ~300 MB.
- Cygnus A cost ~10% CPU on the GPU path, almost all of it building a turbulence table only the
  CPU draw uses. GPU builds skip it: ~2% CPU.

### Changed

- Cygnus A keeps its fine inner-disk texture: the anti-moiré filter from 0.1.3 now ramps in with
  radius, so it works only on the outer disk, where the fringes were.

## [0.1.3] - 2026-10-16

### Fixed

- At 60 and 120 fps, themes that count frames ran their frame-based logic early or skipped
  steps; Lizard Island's reef never finished building. `ArgusFrame.frame` is now the 30 Hz
  simulation tick at every frame rate, so every theme behaves exactly as at 30 fps.
- Cygnus A's outer disk could shimmer with moiré fringes at 120 fps: sheared turbulence is now
  filtered across each pixel's footprint. Mean brightness is unchanged.

### Changed

- The popover stays open while you drag a theme in from Finder after its themes button opens
  Finder ("drop mode"); it still closes on Esc, the eye, or a click elsewhere.
- Security reports go through GitHub's private vulnerability reporting; acknowledgement within
  7 days.

## [0.1.2] - 2026-10-16

### Added

- `Lizard_Island` (Metal) returns to the lineup: a diver's drift over the Lizard Island lagoon,
  Great Barrier Reef, at real scale, with seagrass and animals from field sources. Seven
  themes now ship.
- A frame-rate setting in Settings: 30 (default), 60, or 120 fps on displays that support it,
  saved as `fps=` in `.argus_settings.conf`. Motion is the same at every rate; frames follow
  the display's refresh. Higher rates cost proportionally more GPU and battery.
- `make harness THEME=… FPS=60|120` reports a theme's paced GPU cost at that rate.

## [0.1.1] - 2026-10-16

### Added

- `Ebru_Studio` (Metal): Turkish paper marbling. Liquid metal and indigo ink in a thickened bath,
  worked by a random hand (a Stokes flow with a lasting wake), under a glass studio ceiling.
- Eject a theme from the menu: double-click a Spaces-strip thumbnail, or tap it with two
  fingers, and that Space goes back to the macOS default.
- `--offscreen`: runs the engine in off-screen windows, with no menu-bar item and no desktop
  pictures, so a build's memory and GPU use can be measured next to a running Argus.

### Changed

- The lineup is six themes: `Cygnus_A`, `Night_Tide`, `Orion_Nebula`, `Ebru_Studio`,
  `Tutorial_Tides` and `Tutorial_Reef`. Cygnus A is the only quasar.
- Less GPU memory for black-hole Spaces: Spaces showing the same theme at the same size share
  one traced image, kept 30 s after its last use so a reload doesn't retrace; GPU Spaces not
  drawn for 2 s release their spare drawables while the last frame stays on screen; menu
  previews of GPU Spaces are 480x300. The rendered image is unchanged.
- Theme skills v2: a definition of done, `.claude/skills/THEME_CRAFT.md` (workflow, critique
  checklist, honest-header template), a contact sheet (`tools/theme_sheet.sh`: several moments
  and seeds, a 1:1 crop) and `make harness SEED=N` for Metal themes.

### Fixed

- Memory that a theme reload or a Space reorder never gave back. A replaced GPU layer kept its
  drawables mapped (2 x 23 MB per native HDR layer); a Space now keeps one layer across theme
  changes and a removed one is drained first. A Space that wasn't drawn never collected its
  finished black-hole trace (a 12 MB buffer and its command buffers). Loading a theme committed
  a 9 MB CPU canvas even on GPU-drawn Spaces (62 MB in all on the measured setup).
- Metal themes' `f.time` was a float32 sum of frame times: on a Space left running it began to
  race after about 6 days and froze after about 12. The clock is now kept in f64 and handed to
  kernels wrapped at `ARGUS_TIME_PERIOD` (14,400 s), accurate to about 1 ms.

### Removed

- From the release (all remain in the git history): `J0834`, `PG1426`, `Gargantua`,
  `Lizard_Island`, `Coral_Reef`, `Gemini_Aquarium`, `Gemini_Wormhole`, `Argon_Black_Hole`,
  `Echo`, `Fable_Chimera`, `Claude_Textus`, `Textus_Puteus` and `Claude_Descensus`.

## [0.1.0] - 2026-10-16

First public release, as source and as a download (ad-hoc signed, not notarized). Built with Zig 0.17.0 for macOS on Apple Silicon.

### Engine

- One live theme per Desktop Space. Themes are single `.zig` (CPU) or `.metal` (GPU) files,
  compiled when they are dropped on a Space and hot-reloaded when they change on disk.
- Zig themes are built into a `.dylib` and checked in a separate watchdog process at 320x200
  before they are loaded (crash, NaN/Inf, allocations after init, stride canaries).
- Verified theme libraries are cached per user in `~/Library/Caches/io.github.gke0op.argus`
  (mode 0700; an entry is used only if you own it and no one else can write it), never in `/tmp`.
- The release download ships every Zig theme precompiled inside `Argus.app`, so it runs without
  Zig; a theme you edit or add is compiled at run time and needs Zig 0.17.0.
- Metal themes run entirely on the GPU: `argus_draw`, optional `argus_init`/`argus_step` with a
  persistent state texture, `@argus state`/`@argus steps` directives, and `@argus data` raw
  texel files next to the theme (rejected if their size doesn't match).
- Kerr-disk themes are traced on the GPU at the window's native resolution, with HDR10 output
  where the display supports it; the CPU path remains as the reference and fallback.
- Renders only the Spaces you can see, pauses over full-screen apps, the lock screen and a
  sleeping display, and keeps visible Spaces live in Mission Control. Paced at 30 FPS.
- Stopping and relaunching never leaves two copies running.

### Menu bar

- A Space-aware eye glyph replaces the text menu item; it closes while Argus is paused.
- Spaces strip with seven thumbnail slots that scroll sideways beyond seven; drop a theme or a
  picture on any Space.
- Settings in the same popover: step a Space's theme (or back to the macOS default), speed,
  smooth swipes, live reload and open at login, with a preview of the selected Space.
- Optional stills of each theme Space for the Mission Control Spaces bar (off by default, and
  hidden from Settings in this release).

### Themes

- **Quasar family**, one engine generated from `tools/quasar_template.zig` by
  `tools/gen_quasars.py`: `Cygnus_A` (the flagship), `J0834` (F2MS J0834+3506) and `PG1426`
  (PG 1426+015). Exact Kerr null geodesics; a computed general-relativistic thin disk with gas
  and radiation pressure, electron scattering and Kramers opacity; colour-corrected,
  limb-darkened emission through CIE 1931; MRI-like turbulence statistics; shearing hot spots;
  supersampled photon rings. The colour correction follows hotter gas in turbulence and spots.
- `Gargantua`: the same gravity with a disk chosen for the Interstellar look.
- `Night_Tide` (Metal): bioluminescent surf on a moonless night.
- `Orion_Nebula` (Metal): the Orion Nebula from VLT/MUSE line maps and a fitted 3D
  photoionisation model, with its baking tool in `tools/orion_bake/`.
- `Lizard_Island` (Zig and Metal): a Great Barrier Reef lagoon at metre scale, from field
  sources.
- `Coral_Reef` (Zig and Metal), `Gemini_Aquarium` (Zig and Metal), `Gemini_Wormhole`
  (Zig and Metal), `Argon_Black_Hole`, `Echo` (the reference CPU theme), `Fable_Chimera`,
  `Claude_Textus`, `Textus_Puteus`, `Claude_Descensus`.
- Tutorials: `Tutorial_Tides.metal` (stateless) and `Tutorial_Reef.metal` (GPU state).

### Verification

- `make harness`: headless gates for Zig and Metal themes, with the live cost paced at 30 FPS.
- `make test`, `make claims` (equatorial light paths against an independent reference),
  `make gpu-bench`, and `make ledger`, which writes one JSON record per checked physics claim
  (`docs/cygnus_a_ledger.json`).
- Full-contour shadow test against Bardeen's critical curve on the CPU and the GPU; a near-axis
  error it found is fixed.
- `docs/QUASAR_MODEL.md`: the physical model behind the quasars, with its checks, choices
  and open questions.

### Tools and docs

- `BENCHMARK.md` (ARGUS-BENCH), the Zig theme SDK, the Metal prelude, agent skills for writing
  Zig and Metal themes, an Apple GPU architecture guide, GPU probe kernels (`make gpu-probes`,
  `make gpu-arch`) and a MetalFX upscaling demo (`make metalfx-demo`).

[Unreleased]: https://github.com/gke0op/argus/compare/v0.1.9...HEAD
[0.1.9]: https://github.com/gke0op/argus/compare/v0.1.8...v0.1.9
[0.1.8]: https://github.com/gke0op/argus/compare/v0.1.7...v0.1.8
[0.1.7]: https://github.com/gke0op/argus/compare/v0.1.6...v0.1.7
[0.1.6]: https://github.com/gke0op/argus/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/gke0op/argus/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/gke0op/argus/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/gke0op/argus/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/gke0op/argus/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/gke0op/argus/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/gke0op/argus/releases/tag/v0.1.0
