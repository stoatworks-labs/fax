# fax

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. The fax is measured rather than taken
> on trust: an offline harness drives the real plugin class in a headless GL context and reads
> each claim back, from the code tables agreeing bit for bit with two independent
> transcriptions of ITU-T T.4 (one of them Go's `x/image/ccitt`) to every line in Page mode
> arriving within 2 ms of when the baud rate says it should, with twelve negative controls to
> show each check can fail. In Resolume on macOS it's **only been driven through Arena's REST
> API**: v0.1.1 loads in Arena 7.29, and its six presets are listed, recalled exactly and drawn
> there as stills on a test picture, never watched moving. The other host it has met on macOS
> is [oxbow](https://github.com/stoatworks-labs/oxbow), which is a proper FFGL host but isn't
> Resolume. On Windows v0.1.0 loads and renders in Arena 7.27.1, on software rendering; v0.1.1
> on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none. The full list is under [Status](#status).

Your clip sent as a Group 3 fax down a noisy telephone line, as an FFGL effect for
[Resolume](https://resolume.com) Arena and Avenue. It's a proper T.4 coder, a line that flips
bits and a decoder at the other end, so the glitches are the ones a real fax makes.

![The test card as a received fax on warm-grey thermal paper: a header line with the time, "FROM: SW FAX" and a page number; the sky and the colour patches rendered as ordered-dither halftone; a resolution wedge of black bars; a dark disc; and here and there a line repeated from the one above, where the receiver concealed a bit error](docs/hero.png)

<sub>One frame, rendered by `fxtest`, the offline harness, rather than captured from Resolume.
It's the test card at the defaults.</sub>

[![Fax — the clip sent as a Group 3 fax over a noisy line, for Resolume](docs/video-thumb.png)](https://www.youtube.com/watch?v=w-YRqZRX3HI)

*[Watch it](https://www.youtube.com/watch?v=w-YRqZRX3HI) (58 seconds):
the dancers halftoned at the defaults, bit-error streaks on the tank with concealment off and
then Repeat Line, Standard, Fine and Superfine on the astronaut (cropped three times up), Page
mode sending a sphere line by line at 14400 bit/s, A4 Letterbox and plain paper, and the skulls
with the header off and Mix down to the clip. It's all the plugin's own output. An FFGL plugin
doesn't have a window to film, so the footage comes from this repo's offline harness
(`fxtest --pipe`, driven by a cue sheet) rather than a screen, and the clips are Resolume's
bundled demo media.*

<!-- downloads:start -->

## Download

**[v0.1.1](https://github.com/stoatworks-labs/fax/releases/tag/v0.1.1)** — prebuilt for macOS and Windows. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`fax-0.1.1-macos-universal.dmg`](https://github.com/stoatworks-labs/fax/releases/download/v0.1.1/fax-0.1.1-macos-universal.dmg) | 299 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`fax-macos-universal.zip`](https://github.com/stoatworks-labs/fax/releases/latest/download/fax-macos-universal.zip) | 249 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`fax-0.1.1-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/fax/releases/download/v0.1.1/fax-0.1.1-windows-x86_64-setup.exe) | 278 KB |
| x64 · .zip archive | [`fax-windows-x86_64.zip`](https://github.com/stoatworks-labs/fax/releases/latest/download/fax-windows-x86_64.zip) | 152 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/fax/releases](https://github.com/stoatworks-labs/fax/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## The one idea

A Group 3 fax (ITU-T T.4) doesn't send pixels. It thresholds each scan line to black and
white (1728 pels across 215 mm) and sends **run lengths** as variable-length codes,
the Modified Huffman code, one line at a time, each line finished with an EOL. In MR, most
lines are sent as **differences from the line above**, with a plain one-dimensional line
every K lines so an error can't run on forever.

This plugin pushes the clip through an actual T.4 coder, a noisy line and a decoder,
and the fax look comes out of the code rather than being drawn on:

- **A bit error desynchronises the rest of its line.** The decoder reads the wrong code
  lengths until the line's EOL, so you get a streak from the error to the right edge, and
  nothing on the next line.
- **In MR the error runs downwards**, because every following line is decoded against a
  spoilt reference, until the next one-dimensional line: a wedge at most K lines tall
  (2 at standard resolution, 4 at fine, 8 at superfine).
- **Concealment.** A decoder that finds a bad line (an invalid code, a line that isn't
  1728 pels, anything but fill before the EOL) repeats the line above, and in MR every
  line after it until the next one-dimensional line. That vertical stretch is the
  familiar fax glitch.
- **Resolution.** 3.85 lines per millimetre at standard against 8 pels across, so a standard
  fax comes out squashed and gets doubled vertically: a 16:9 frame is 466 lines.
- **Transmission time.** White runs are cheap. In Page mode the page arrives line by line
  at the line rate: a blank page in 4.7 s at 14400 bit/s, a thresholded frame in about
  six, a halftone photograph in two and a half minutes. It's quicker over blank paper, and
  never faster than the 10 ms minimum a scan line may take. Every bit as slow as you remember.
- **The header** is printed by the *sending* machine into the top of the page before it's
  coded, so it gets mangled on the way like everything else.

### What is drawn, and what is not

The code tables in `source/T4.h` were typed in from the Recommendation by hand (about as
much fun as it sounds) and are checked three ways: against two independent transcriptions,
against the standard's code lengths, and by decoding the plugin's streams with a decoder that
shares no code with it. The receiver finds every EOL first and decodes each line from the
stretch between two, which is what keeps an error to its own line. The print pass draws the
received page by the exact area black pels cover in each output pixel, on warm-grey thermal
paper or white plain paper. Paper is opaque, so the output's alpha is 1.

### The honest limit

Error Correction Mode (the retransmission real fax machines have used since the 1990s, and
the reason a modern fax never streaks) isn't modelled; this is the Group 3 fax of the
1980s. The error model (independent bit errors, optional bursts) is stated rather than
measured from a modem, and the minimum scan-line time is fixed at 10 ms.

## Controls

| Group | |
| --- | --- |
| **Scan** | Fit (Frame, A4 Crop, A4 Letterbox), Resolution (Standard 3.85, Fine 7.7, Superfine 15.4 lines/mm), Threshold, Halftone (an 8 x 8 ordered dither, as fax photo modes did). |
| **Line** | Coding (MH, MR), Line Noise (0 clean; above it a bit error rate from 1e-6 to 1e-2), Bursts (each error a burst of up to 64 bits), Baud (2400, 4800, 9600, 14400), Mode (Page: a page captured and sent at the line rate; Live: a whole new page every instant of the composition, the same page however many times Resolume draws that instant). |
| **Receiver** | Concealment (Off, Repeat Line), Paper (Thermal, Plain), Header, Mix. |

The defaults are the frame as the page, standard resolution, Halftone at threshold 0.5,
MR at 14400 bit/s with Line Noise 0.4 (a bit error rate of 4e-5), Live, Repeat Line,
thermal paper and the header. Resolume's bundled clips are dark, and a plain threshold
prints most of them solid black; the halftone shows their tones. For the page arriving
line by line, choose Page, and turn Halftone off unless you fancy waiting two and a half
minutes a page.

## Presets in Resolume's preset menu

From v0.1.1, Resolume's own preset menu (the dropdown at the top of the effect's panel)
has six presets for SW Fax. Fax has no Preset control, so all six are Arena-only. Each
sets all eleven look controls: Resolution, Threshold, Halftone, Coding, Line Noise,
Bursts, Baud, Mode, Concealment, Paper and Header (on in all six).

- **Clean Office Fax**: plain paper and a clean line (Line Noise 0), MR with Repeat Line,
  Halftone, Live. The page arrives exactly as it was sent.
- **Thermal Streaks**: MH on thermal paper, heavy line noise (0.6, about one bit in 4,000)
  and no concealment, so each error streaks to the end of its line.
- **Bad Line Repeated**: heavier noise (0.7) in bursts (0.5), MR with Repeat Line, so bad
  lines are filled from the one above: the vertical stretches.
- **Crackling Line**: full bursts (up to 64 bits an error) at Line Noise 0.55, MR, no
  concealment, so whole stretches of the page break up.
- **Page Arriving**: Page mode at 9600 bit/s with Halftone off (Threshold 0.45), so a
  page arrives line by line in about five or six seconds.
- **Bold Fine Print**: Fine resolution, a low threshold (0.35), no halftone, MH with some
  bursts (0.2) and no concealment: a bold, finer page with the odd streak.

`presets/arena.json` has the exact names and values; the
[user guide](docs/USER-GUIDE.md) says what each control does. None of them pairs
Superfine with Halftone in Live mode, which costs about 31 ms of CPU a frame and isn't
real-time.

There's nothing to install: the first time Arena or Avenue loads Fax, it writes them into
`Documents/Resolume Arena/Presets/Video Effects/SW Fax/` (Avenue's own folders in
Avenue) before Resolume reads that folder. Loaded anywhere but Resolume, it writes
nothing. No preset touches Fit (that's your framing: how the frame lands on the page or an
A4 sheet), Mix or Arena's Opacity. Fax only replaces a preset it wrote and you haven't
changed: edit one and yours stays, delete one and it stays gone. Delete the `SW Fax`
folder to get them all back, or set `STOATWORKS_ARENA_PRESETS=off` to stop it writing
anything.

## Status

**v0.1.1, and still early days.** v0.1.0, on 25 September 2026, was the first release: a
universal macOS bundle and a Windows x64 DLL, with a
[user guide](https://stoatworks-labs.com/software/fax/guide/) and a
[browser demo](https://fax-demo.stoatworks-labs.com/). v0.1.1 adds the presets above,
and:

- **The preview and the output show the same fax**: the same line errors and the same
  page number, and the header's page counter no longer races ahead. Resolume draws each
  instant two or three times (its preview, its output, its thumbnails), and Live mode used
  to code a whole new page on every draw. It now codes one page an instant, so inside
  Resolume Live mode costs about a third of what it did: at three draws an instant,
  24.7 / 25.7 / 34.7 ms a frame became 8.3 / 8.5 / 9.4 ms at 720p / 1080p / 4K.
- **In Page mode the first page no longer restarts** a few frames after you add the
  effect, the moment the plugin works out the unit of Resolume's clock.
- **Keyed clips print as they would over white paper.** Soft, partly transparent edges
  used to print with a dark fringe, because the scan read Resolume's premultiplied input as
  straight alpha. Opaque clips print byte for byte as they did in v0.1.0.
- **It no longer changes Resolume's drawing state**, and blending, a scissor, a depth test,
  culling or a bound pixel buffer left on by the host can no longer spoil the page.
- **Loading the effect no longer starts a shell** (3.8 ms), and a quote in your home
  folder's path no longer stops the log being written.

**macOS, v0.1.1 in Resolume Arena 7.29**: Resolume has only driven it through its REST
API. It loads, and every one of the six presets is listed under SW Fax and recalls
exactly the values `presets/arena.json` asks for, read back through the API. Each was
drawn there as a still on a test picture; none was watched moving, so the fixes above are
proven by the harness, not in Resolume. Still no OpenFX port.

### Measured offline, on macOS

`tools/verify.sh` passes on this Mac (M4 Max, macOS 26.4.1) against a fresh universal
Release build. It runs every picture check at **two rasters**, 320×180 and 1280×720, and
again at 320×180 on Apple's software renderer (what CI has). Here's what it shows, in
numbers:

| check | result |
| --- | --- |
| `--tables` | **204** codes (Tables 2, 3a, 3b, 4) agree bit for bit with golang.org/x/image and pdfminer.six (408 comparisons, 0 differ); **217** code lengths equal the fixture; every set prefix-free; at most 7 leading and 3 trailing zeros, so no EOL in valid data; **5,820** runs (0–2560, and to 5000 by 7s, both colours) round-trip at exactly the standard's bits |
| `gocheck` | golang.org/x/image/ccitt decodes the plugin's MH (T.4) and 2-D (T.6) streams of the card, thresholded and halftone, to the plugin's page: **0** of 100,656 bytes differ; it rejects a stream coded with VR1 written as VR2 |
| `--roundtrip` | 28 corpus pages using all nine 2-D modes and 8 pages through the plugin (MH/MR, standard/fine, threshold/halftone, header on, up to 4.4 million bits) decode to the sent page **bit for bit** |
| `--scan` | **0** wrong pels of 0.8–3.9 million per case against the scan recomputed in double, six cases across the three fits and three resolutions, halftone, and, from v0.1.1, two with the card's right third keyed out behind a soft edge, premultiplied as Resolume hands it: 130,566 and 321,732 pels under the edge at 320×180, **0** wrong (v0.1.0's straight-alpha scan got 12,350 of them wrong) |
| `--print` | **0** of 57,600 / 921,600 pixels off the page's pel coverage by more than one 8-bit step, four cases; alpha **255** everywhere over a partly transparent source |
| `--streak` | 47 single-bit errors in MH lines: **47** damaged no line but their own, none before the error; all felt (39 visibly, the rest a streak in the line's own colour); **0** pixels moved outside the damaged rows |
| `--wedge` | 23 errors at each of K = **2, 4, 8**, with concealment off and Repeat Line: all contained before the next one-dimensional line; with concealment off the tallest wedge is exactly K |
| `--conceal` | MH 113 and MR 161 concealed lines on a noisy halftone page, **every one** equal to the line above bit for bit |
| `--timing` | blank and busy pages, MH at 14400 and MR at 9600: all **466** line arrivals within 2 ms of ( bits through the line's EOL ) / baud; every blank line exactly the 10 ms floor; the blank page 4.66 s against 5.6 s busy |
| `--resize` | a resize to another aspect mid-page: the page identical to an unresized run on **every** frame |
| `--instant` | from v0.1.1: 40 instants at the defaults, drawn once and drawn three times: **40** pages coded either way, and the received page and the picture the same at **every** instant (v0.1.0: 120 pages, different at all 40); Page mode on a host in milliseconds before its unit is settled, the wall clock 4 ms on at each draw: all three draws of each of 12 instants show the same lines arrived (v0.1.0: 3 disagreed) |
| `--clock` | from v0.1.1: three hosts, the unit left to the plugin's vote (milliseconds an hour in, as Resolume; seconds an hour in; milliseconds from 0): the unit right, **one** Page-mode page across the switch onto the host's clock, on its own schedule on all 30 frames (v0.1.0: 2 pages and 26 frames off, on both hosts an hour in), and every Live header reading the host's time |
| `--glstate` | from v0.1.1: blending, a depth test, a scissor, culling, a program, a vertex array, textures on four units, pixel pack and unpack buffers, odd alignments and row lengths, a clear colour and a read framebuffer all left set before each draw: **every** item handed back by each draw and by InitGL, and **0** bytes of the picture different from a clean context's (v0.1.0: 10 items changed by a draw, every byte off under the host's blend, every draw failed under a pixel buffer) |
| construct | from v0.1.1: 50 constructions, the first **10–26 µs** against a 1 ms bound (v0.1.0: 3,843 µs, a shell), no log folder made; after InitGL the log is there and says the plugin loaded, in a folder with a quote in its name too (v0.1.0 never logged there) |
| repeat | from v0.1.1: 40 frames at the defaults drawn three times each are **byte-identical** to drawn once (and frame 39 differs from 40, so the comparison can see); `--clock` passes with every frame drawn three times |
| `--negative` | twelve perturbed models — a swapped table entry, a wrong vertical mode, BT.601 luma, the input read as straight alpha, nearest-pel printing, no EOL resync, no MR refresh, the wrong line concealed, no fill, a flat line time, every draw counted, the clock's switch taken across the two clocks — each **fails** its check (nine before v0.1.1) |
| Arena presets | from v0.1.1: the preset XML compiled in is what `presets/arena.json` says (the preset kit's `build . --check`) |
| mutation | one character of the shipped GLSL (a pel's coverage over-counted by one) was caught by `--print` at both rasters, then reverted |
| `tools/sweep.py` | all **13** controls measurably change the picture, at 320×180 and 480×270 |
| shaders | all 3, as the plugin assembles them, compile through `glslc` |
| `--pipe` | 2.5 frames in, exactly 2 out; an unknown cue refused (exit 2); a failed render and a closed stdout exit 1, not SIGPIPE; options step between cues |
| the bundle | universal (`x86_64 arm64`), exports `plugMain`, ad-hoc signs; `oxbow` reports `SW Fax` / `FX01` / `effect` and renders 120 frames through `plugMain` |

Render cost (`fxtest --bench`, best of three runs of 60 frames, `glFinish` both sides, on
a CPU and GPU shared with other builds), with the CPU half (read-back, the sending
machine, the line and the receiver) separately per page:

| mode | raster | ms/frame | % of a 60 fps frame | CPU a page: read-back / sender / line / receiver (ms) |
| --- | --- | --- | --- | --- |
| defaults (Live, halftone: ~2.2 million bits a page, every frame) | 1280x720 | 10.42 | 62.5% | 1.43 / 3.00 / 1.50 / 4.36 |
| | 1920x1080 | 9.15 | 54.9% | 1.52 / 2.42 / 1.35 / 3.81 |
| | 3840x2160 | 10.66 | 64.0% | 3.15 / 2.35 / 1.35 / 3.76 |
| defaults, each instant drawn three times as Resolume draws it (2026-11-29: v0.1.0 → v0.1.1) | 1280x720 | 24.74 → 8.33 | 148% → 50.0% | v0.1.1: 0.78 / 2.42 / 1.36 / 3.73 |
| | 1920x1080 | 25.71 → 8.49 | 154% → 51.0% | 0.95 / 2.39 / 1.36 / 3.74 |
| | 3840x2160 | 34.70 → 9.36 | 208% → 56.2% | 1.80 / 2.38 / 1.37 / 3.75 |
| Live, threshold (~90,000 bits a page) | 1280x720 | 0.73 | 4.4% | 0.30 / 0.16 / 0.06 / 0.18 |
| | 1920x1080 | 0.83 | 5.0% | 0.39 / 0.16 / 0.06 / 0.19 |
| | 3840x2160 | 1.76 | 10.6% | 1.32 / 0.17 / 0.06 / 0.18 |
| Page, threshold (between pages: the print pass alone) | 1280x720 | 0.03 | 0.2% | once a page, as Live threshold |
| | 1920x1080 | 0.04 | 0.2% | |
| | 3840x2160 | 0.06 | 0.4% | |
| Live, superfine halftone (~9 million bits a page) | 1280x720 | 32.17 | 193% | 1.03 / 11.57 / 5.56 / 13.88 |
| | 1920x1080 | 31.91 | 191% | 1.20 / 11.47 / 5.51 / 13.61 |
| | 3840x2160 | 32.66 | 196% | 1.86 / 11.30 / 5.54 / 13.83 |

At the defaults the CPU half is nearly all of the frame: about 9 ms at 1080p, with the
sender and the receiver each ~2.5–4 ms and the line (a hash per bit) ~1.4 ms. Superfine
halftone in Live mode is **not real-time** (about 31 fps). Page mode costs the print pass
between pages, plus one CPU spike of the Live figure per page.

Resolume draws each instant two or three times. Until v0.1.1 every draw in Live mode
coded a page, so three draws cost three times one; now only the first does, and the
others print the page it made. The three-draw rows are both versions measured on the same
day (v0.1.0 over 30 frames, v0.1.1 over 60), and the CPU columns average over the instants
that coded a page. The other rows are v0.1.0's, from 25 September; v0.1.1 measures the
same within this shared machine's noise.

### Not established

**In Resolume on macOS it's only been driven through Arena's REST API** (above): it
loads, and its presets list, recall exactly and draw as stills. Everything in the table
was compiled, rendered and measured offline against the real plugin class in a headless
CGL context, plus a load in `oxbow`. Nobody has watched it moving in Arena's own window,
so the repeat fix, the clock switch and the soft key edges are proven by the harness
against what Arena does, not seen in Arena.
v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none. Before that, a build of v0.1.0 loaded, registered and
rendered in Resolume Arena 7.27.1
on software rendering (win-lab, Mesa llvmpipe, no GPU, 2026-09-25), with all 19 host
controls matching the declaration and Arena's log clean: 9 of the fleet Arena gate's 9
checks, in one run. Eight controls were shown moving the picture there. Resolution,
Coding, Bursts, Baud, Concealment and Header were inconclusive, because Live mode codes a
new page with new bit errors every frame and the picture never sits still (noise floor
17.8 levels); the sweep above shows all 13 changing it. Software rendering says nothing
about a GPU or about speed.
I haven't tested how the CPU half (on the render thread) behaves inside a busy
composition, or what the host's clock does over hours.

The look has been seen on the synthetic test card and, through the harness's `--pipe`,
on every bundled Shop74 clip and in the project video: clips on transparency print as
pictures on paper, and full-frame dark clips print nearly solid. MR's wedge is at most K
lines, and K doubles as the lines halve, so on screen it's two or three lines of a
1080-line frame at any resolution: the harness measures it, but a viewer just sees a thick
streak. A superfine halftone page every frame isn't real-time. The
[browser demo](https://fax-demo.stoatworks-labs.com/) runs the plugin's own shaders, but
its CPU half (the coder, the line and the decoder) is a hand port to JavaScript: nothing
checks it on the page, and `demo/tools/check_port.sh` compares it bit for bit with the
plugin's own C++ on twelve test pages (see Browser demo).

## Browser demo

[fax-demo.stoatworks-labs.com](https://fax-demo.stoatworks-labs.com/) runs the plugin's
own scan and print shaders in WebGL2, with all 13 controls, on generated clips or your own
image. The CPU half (header, T.4 coder, noisy line, decoder, page timing) is a JavaScript
**port** in `demo/fax.js`. Nobody checks it on the page but a reader, and
`demo/tools/check_port.sh` (in `verify.sh`) compares it bit for bit with the plugin's C++
source on twelve test pages. It's slower than the plugin; the page says so, and lists
every other difference. One of them is new in v0.1.1: the page doesn't port the repeat
guard, so while it's paused, moving a control redraws and codes a new page with new
errors, where Resolume's repeated draws of an instant all show the same one.

## Build

You'll need CMake 3.15+, a C++17 compiler and the FFGL SDK submodule.

```bash
git clone --recursive https://github.com/stoatworks-labs/fax
cd fax
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
cmake --install build     # into ~/Documents/Resolume Arena/Extra Effects
```

macOS builds are universal (Apple Silicon + Intel) by default; add
`-DCMAKE_OSX_ARCHITECTURES=arm64` for a quicker dev build. Windows needs GLEW via vcpkg.

## Building and testing

The offline harness renders the real plugin class headlessly, on a synthetic clock:

```bash
./build/fxtest --out /tmp/frame.png --size 1920x1080   # the test card
./build/fxtest --list                                  # every control, kind and default
./build/fxtest --tables                                # the codes are T.4's (no GL)
python3 tools/check_tables.py                          # ... against two other transcriptions
./build/fxtest --roundtrip --scan --print              # lossless; the scan; the print
./build/fxtest --streak --wedge --conceal              # where an error goes, and what hides it
./build/fxtest --timing --resize                       # the page arrives at the line's rate
./build/fxtest --instant --clock --glstate             # Resolume's repeat draws, its clock, its GL state
./build/fxtest --construct                             # a constructor takes microseconds (alone or first)
./build/fxtest --clock --repeat 3                      # any check with every frame drawn three times
./build/fxtest --negative                              # and the checks can fail
./build/fxtest --bench                                 # 720p through 4K, and the CPU half
python3 tools/sweep.py                                 # no control is silently dead
tools/verify.sh                                        # all of it, on a fresh universal build
```

Every check takes `--size`, so run it at 320×180 as well as the raster you care about, and
with `FXTEST_RENDERER=software` for CI's renderer. CI (`.github/workflows/ci.yml`) still
runs only v0.1.0's checks at 320×180: its `--negative` now includes the three new
perturbations, but it doesn't run `--instant`, `--clock`, `--glstate`, the construct or
repeat steps or the Arena presets step, so run `tools/verify.sh` before a release.
Footage goes through the real plugin with `--pipe`, in the fleet's frame format:

```bash
ffmpeg -i in.mov -f rawvideo -pix_fmt rgba - \
  | ./build/fxtest --pipe --size 1920x1080 --script cues.txt \
  | ffmpeg -f rawvideo -pix_fmt rgba -s 1920x1080 -i - out.mov
```

No OpenFX port in 0.1.0 or 0.1.1. There's a [browser demo](https://fax-demo.stoatworks-labs.com/),
and these are its own checks:

```bash
python3 demo/tools/check_shaders.py        # its shaders are the plugin's, character for character
demo/tools/check_port.sh build/fxtest      # its JS port agrees with the C++ source on 12 pages
```

The presets in Resolume's menu are written by hand in `presets/arena.json`.
`arena_presets.py build .`, from the fleet's preset kit
(stoatworks-backend/resolume-presets), turns that into the XML under `presets/arena/`,
which is committed and compiled into the plugin, and `tools/verify.sh` checks it is
current.

See [`CLAUDE.md`](CLAUDE.md) for the full command reference and [`AGENTS.md`](AGENTS.md)
for the model and the traps.

<!-- attributions:start -->
This project is built on other people's work — see [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
<!-- attributions:end -->

## Licence

MIT — see [LICENSE](LICENSE).
