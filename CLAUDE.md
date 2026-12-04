# fax

The picture sent as a Group 3 fax (ITU-T T.4) over a noisy line, as an FFGL **effect**
for Resolume Arena/Avenue. C++/GLSL, CMake MODULE → universal `.bundle` (macOS) +
Windows `.dll`. MIT. v0.1.0 released 2026-09-25 (github.com/stoatworks-labs/fax); v0.1.1 next
(Arena presets, one page an instant, the clock switch, GL state, premultiplied scan, no shell at
load). On macOS v0.1.1 has only been driven in Arena 7.29 through REST; v0.1.0 passed Arena on
win-lab 9/9 (software rendering); v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.

Read `AGENTS.md` before changing the tables, the coder, the decoder, the line or the page
timing.

## Commands (CMake)
- Configure: `cmake -B build -DCMAKE_BUILD_TYPE=Release`
- Fast dev build: add `-DCMAKE_OSX_ARCHITECTURES=arm64`
- Universal (what ships): `cmake -B build-universal -DCMAKE_BUILD_TYPE=Release`
- Build: `cmake --build build --parallel`
- Install into Arena: `cmake --install build` — **not run from a session**, it writes
  into `~/Documents/Resolume Arena/Extra Effects`
- Render a frame offline: `./build/fxtest --out /tmp/f.png --size 1920x1080`
- Set anything by name: `--set "Mode=0" --set "Halftone=0" --set "Line Noise=0.6"`
  (0..1 for sliders and booleans, the element index for options: Fit 0 Frame, 1 A4 Crop,
  2 A4 Letterbox; Resolution 0 Standard, 1 Fine, 2 Superfine; Coding 0 MH, 1 MR; Baud
  0 2400 … 3 14400; Mode 0 Page, 1 Live; Concealment 0 Off, 1 Repeat Line; Paper 0
  Thermal, 1 Plain)
- List parameters, kinds, defaults and ranges: `./build/fxtest --list`
- Other sources: `--source white`, `--source black`
- The exact GLSL the plugin compiles: `./build/fxtest --dump-shaders DIR`
- Footage through the real plugin — **`--pipe`**, raw RGBA frames in, raw RGBA frames
  out, with `--size WxH`, `--fps N` and an optional `--script` of `frame Parameter Name
  value` cues; sliders ramp between cues, options, booleans, integers and events STEP; a
  cue naming no parameter is refused with exit 2, a partial frame at the end of stdin ends
  the stream cleanly, a failed render (`--fail-render-at N`) or a closed stdout exits 1
  (SIGPIPE is ignored, so `| head -c 1` gives 1, not 141):
  `ffmpeg … -f rawvideo -pix_fmt rgba - | ./build/fxtest --pipe --size 1920x1080 [--script cues.txt] | ffmpeg …`

## Verify
- Everything: `tools/verify.sh` (fresh universal build, glslc, the table cross-check,
  every check at 320x180 AND 1280x720 AND on the software renderer — 12 a raster from
  v0.1.1, with instant, clock and glstate — the Go decoder, the demo, construct, repeat,
  `--pipe`, two sweeps, the bench, the bundle, oxbow, the Arena presets; ~6 min on a
  shared machine; ends "all checks passed")
- The codes are T.4's (no GL): `./build/fxtest --tables`; against two independent
  transcriptions: `python3 tools/check_tables.py`
- Names ≤ 16 characters and unique: `./build/fxtest --names`
- Lossless, MH and MR: `./build/fxtest --roundtrip`
- The scan and the print, recomputed in double: `./build/fxtest --scan --print`
- One MH error stays in its line; one MR error stays above the next 1-D line:
  `./build/fxtest --streak --wedge`
- Repeat Line shows the line above: `./build/fxtest --conceal`
- Bits / baud, floored at 10 ms; blank beats busy: `./build/fxtest --timing`
- A resize mid-page changes nothing: `./build/fxtest --resize`
- Three draws of an instant are one (one page coded, the same errors, the same picture;
  Page mode before the vote too): `./build/fxtest --instant`
- A host in milliseconds (or seconds), its unit voted on: the Page-mode page survives the
  switch, the Live header reads the host's time: `./build/fxtest --clock`. It and
  `--instant`'s Page case declare no unit and inject the vote's wall clock with
  `SetWallClockForTest`
- The host's GL state comes back as it was and none of it reaches the passes, every draw
  and InitGL: `./build/fxtest --glstate`
- The first constructor under 1 ms, no log folder until InitGL, the log made through a
  quoted folder: `./build/fxtest --construct` (alone or first; uses `FAX_LOG_DIR`, a
  fresh quoted folder if unset). verify.sh runs it twice, quoted and plain
- `--repeat N` draws every frame N times at one SetTime, as Resolume does, under any
  check; verify.sh compares 40 frames drawn once and thrice byte for byte and runs
  `--clock --repeat 3`
- The checks can fail: `./build/fxtest --negative` (12, nine before v0.1.1); one
  perturbation verbosely: `./build/fxtest --perturb BITS --streak` (bits in `Codec.h`;
  512 scans the input as straight alpha, 1024 counts every draw and takes the unit's
  switch across the two clocks). `--glstate` and `--construct` have no bit: v0.1.0's
  code is their negative
- Every check takes `--size WxH`; CI runs v0.1.0's at 320x180 (`ci.yml`; its `--negative`
  includes the new bits, but it never runs `--instant`, `--clock`, `--glstate`,
  `--construct`, the repeat step or the Arena presets step). `FXTEST_RENDERER=software`
  runs on Apple's software renderer (CI's), which is not repeatable at the last bit.
- An independent decoder: `./build/fxtest --export DIR && (cd tools/gocheck &&
  GOFLAGS=-mod=mod GOPROXY=off GOSUMDB=off go run . DIR)`
- No dead controls: `python3 tools/sweep.py` (`--size WxH`, `--jobs N`)
- Render cost and the CPU half's share: `./build/fxtest --bench` (from v0.1.1 with a
  "3 draws/instant" row; the CPU columns average over the instants that coded a page)
- What a host sees: `~/Projects/resolume/oxbow/build/oxbow probe build-universal/Fax.bundle`
- The Arena presets are current: verify.sh's "Arena presets" step runs the kit's
  `arena_presets.py build . --check` (kit path overridable with `ARENA_PRESETS_KIT`;
  skipped loudly without the backend checkout)

## Arena presets
- SW Fax (`presets/arena/Video Effects/SW Fax/`) has six, all Arena-only (there is no
  Preset control): Clean Office Fax, Thermal Streaks, Bad Line Repeated, Crackling Line,
  Page Arriving, Bold Fine Print. Each sets all eleven look controls. Ledger `FX01`
  (`arena_presets_embed(fax_core … FX01)`).
- **`presets/arena.json` is hand-written.** Edit it, then
  `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build <worktree>`
  for `presets/arena/**.xml`, compiled in by `cmake/ArenaPresets.cmake`. Commit both:
  the build only embeds the XML. Choices are by option NAME, looked up in
  `presets/arena-schema.json`.
- `keep`: Fit, Mix, Opacity (Arena's). The About block is never carried.
- Never Superfine with Halftone in Live mode in a preset: ~31 ms of CPU a frame.
- `presets/arena-schema.json` is `arena_presets.py harvest <worktree>` against a
  running Arena; redo it when a control changes. `check` and `shots` need Arena
  restarted on the new build.
- `source/ArenaPresets.{h,cpp}` and `cmake/ArenaPresets.cmake` are vendored by the
  kit's `sync.sh`; edit the master. The constructor calls `installBundled`, which
  writes only inside Arena/Avenue, once per process, and never deletes: keep preset
  names stable once shipped.

## Notes
- **The coder, the line and the decoder run on the CPU**, from a read-back of the scan
  pass: 216 bytes a line, packed eight pels a byte, pel 8i + b in bit b. The same layout
  is uploaded for the print pass, so nothing is repacked.
- **The decoder finds every EOL first** and decodes each line from the stretch between
  two. That is the resynchronisation: a bit error runs to the end of its line and no
  further (MH), or down to the next one-dimensional line (MR).
- **The tables are typed by hand from T.4** (`source/T4.h`) and checked, never generated.
- **Defaults are Live + Halftone**: Resolume's demo clips are dark, and a plain threshold
  prints them solid. A halftone page is ~2.2 million bits — two and a half minutes at
  14400 in Page mode — so Page mode wants Halftone off.
- **Paper is opaque**: alpha 1 wherever the effect is fully in; a transparent source
  scans as blank paper.
- **The input is premultiplied**: the scan's luma over white is luma( rgb ) + 1 − a
  (v0.1.0 read straight alpha and fringed soft key edges). Every harness source must be
  premultiplied too; the card's alpha hole has a soft edge between 0.62 and 0.70 of the
  width.
- **Repeat draws:** Resolume draws every instant 2+ times at one SetTime. `Fax::repeatDraw`:
  a step under `kRepeatSeconds` (0.0005; raw units until the unit is known) moves nothing,
  not the page, the clock or the vote's baseline, for up to `kMaxRepeats` (8) in a row;
  more is a stopped clock. Only a Fit, Resolution or Mode change starts a page on a repeat.
  Live mode coded a page per draw before v0.1.1.
- **The frame the unit is settled on steps by the host's own frame**, and the rest
  (`switchShift`) moves the page in flight, never across the two clocks: their difference
  is the host's origin, which is anything. Before the vote the clock is the wall since the
  first draw, so the first page's header reads 00:00:00.
- **`HostGLState` (`GLState.h`, two units)** wraps InitGL and ProcessOpenGL: the host's
  state saved on entry and restored on every return; blend, depth, scissor and cull off,
  no pixel buffer bound, row lengths 0 for the passes. A host's pixel buffer used to fail
  every draw, and its blend put every byte off.
- **Never call `diag::init` from the constructor**: InitGL calls it (mkdir(2), never a
  shell). The constructor is quick, but inside Arena/Avenue it calls `installBundled`,
  which writes the presets once per process, and whose logger calls `diag::init` itself;
  so it is not "no disk".
- **Nothing absolute crosses into GLSL.** The page's clock is double seconds relative to
  the page's start.
- **The page memory is on the CPU** and a resize never reallocates it; `--resize` checks.
- **`Perturb` bits are test hooks**, always 0 in the plugin.
- Options are mapped by index in `Controls.cpp`; an option's range reads back 0..1.
- Override `SetTextParameter` to return FF_SUCCESS for the About block, or no host can
  instantiate the plugin at all.
- `fax_core` is an OBJECT library, not STATIC — the plugin registers itself from a
  file-scope constructor nothing references by name.
- `FFGLScopedFBOBinding.h` is not in the umbrella header; include it by hand.
- macOS build must be universal. Verify with `lipo`, never the build log.
- FFGL id is `FX01`, display name `SW Fax`.

## Browser demo
- `demo/` is served at https://fax-demo.stoatworks-labs.com/ by this repo's Worker, through
  a proxied AAAA `100::` DNS record + a route (the zone is out of custom domains; deleting
  the record takes the page dark with green deploys). A push to main deploys it
  (`deploy.yml`); by hand: `cf-run npx wrangler deploy`. Verify by content:
  `curl -s 'https://fax-demo.stoatworks-labs.com/?cb=1' | grep -o '<title>[^<]*'`
- The shaders in `demo/plugin.js` are spliced from `source/Shaders.cpp` by
  `python3 demo/tools/splice_shaders.py` and checked by `demo/tools/check_shaders.py`.
- `demo/fax.js` is a hand PORT of the CPU half; `demo/tools/check_port.sh build/fxtest`
  compares it with the C++ source on 12 pages. The frame sequence in `plugin.js` only a
  reader checks. Change a codec, line, header, layout or controls file: change fax.js too.
  v0.1.1's repeat guard and clock switch are not ported (the page declares seconds and
  draws once; a paused redraw codes a new page), and the page says so.
- `demo/vendor/` is the shared kit: never edit it; re-run
  `stoatworks-backend/resolume-demo/sync.sh fax`.

## Not done yet
- **In Resolume on macOS, only driven through REST**: v0.1.1 loaded in Arena 7.29, all
  six presets listed and recalled exactly (`arena_presets.py check`) and drawn as stills
  (`shots`), never checked moving. The v0.1.1 fixes are proven by the harness, not in
  Arena. Everything numeric is measured offline, plus an `oxbow` load. On Windows,
  v0.1.0 in Arena 7.27.1 on llvmpipe: gate 9/9, six controls inconclusive (Live mode's
  per-frame noise), `plugin-bench/arena/expect/fax.json`. v0.1.1 on Windows:
  Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.
- No OpenFX port, no Preset control (the six presets are Arena-only). The user guide is
  `docs/USER-GUIDE.md` (the site page and both PDFs are generated from it by the
  website's `build_guides.py fax`).

## Diagnostics

`source/Diag.{h,cpp}` — log file only, no crash handler (this runs inside Resolume).
From v0.1.1 InitGL opens it and makes the folder with mkdir(2), never a shell; the
constructor does not, except that inside Arena/Avenue the preset installer's logger
opens it for its one line. `FAX_LOG_DIR` overrides the folder (the harness uses it).

    ~/Library/Logs/fax/fax.YYYY-MM-DD.log        (macOS)
    %LOCALAPPDATA%\fax\logs\fax.YYYY-MM-DD.log   (Windows)
