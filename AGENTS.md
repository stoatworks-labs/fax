# AGENTS.md — Fax

Onboarding for whoever (or whatever) picks this up next. `CLAUDE.md` is the short
command reference; this is the *why*. Read "What is actually verified" before you tell
anybody this works.

---

## What the plugin is

The picture sent as a Group 3 fax (ITU-T T.4) over a noisy telephone line, as an FFGL 2.1
effect (`FX01`, shown as `SW Fax`) for Resolume Arena and Avenue. C++17 + GLSL 4.10,
CMake, universal macOS `.bundle` and (by CI) a Windows `.dll`. MIT; public at
`github.com/stoatworks-labs/fax`.

Built 2026-09-25 in one session from `specs/SPEC-fax.md` and the fleet's templates:
teletext for the whole read-back-then-CPU shape, the harness, `--pipe` and the negative
controls; slowscan for a page that arrives a line at a time; tinsel for `PassBuffer`,
the sweep and CI; graticule's font by way of teletext; repousse and wipe for the
software-renderer pass. Tranche five, Allan's own pick. Released as v0.1.0 on 2026-09-25:
public repo, notarised macOS and Windows builds, user guide, site page, video, reel and a
browser demo (see "The release" below).

**v0.1.1** (2026-11-29) adds six Arena-native presets (see *Arena-native presets*) and the
fixes under "Resolume's habits, found for v0.1.1" in the traps: one page an instant however
many times Resolume draws it, a clock switch that keeps the page in flight, the host's GL
state given back, premultiplied input read as premultiplied, and no shell in the
constructor. On macOS Resolume has only driven it through its REST API (the presets);
v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.

---

## The one idea

**A fax does not send pixels.** It thresholds each scan line to black and white and sends
**run lengths** as variable-length codes (MH), a line at a time, each ended by an EOL; in
MR most lines are sent as the **differences from the line above** (pass, horizontal and
vertical modes), with a one-dimensional line every K. So the clip goes through a real T.4
coder, a real noisy line and a real decoder, and the look falls out of the code:

| the mechanism | what comes out |
| --- | --- |
| a bit error makes the decoder read the wrong code lengths | **a streak** from the error to the right edge of its line — and only that line, because the next line starts at the next EOL |
| an MR line is decoded against the line above | **a wedge**: the damage runs down until the next one-dimensional line, at most K lines (2 standard, 4 fine, 8 superfine) |
| the decoder can tell a line is bad (an invalid code, a line that is not 1728 pels, anything but fill after it) | **Repeat Line**: the bad line is the line above — and in MR every 2-D line after it until the next 1-D line — the familiar vertical stretch |
| 1728 pels across 215 mm, 3.85 / 7.7 / 15.4 lines per mm | a standard fax is **squashed and doubled** vertically: 466 lines for a 16:9 frame |
| each line takes its bit count over the line rate, floored at the minimum scan-line time by fill | in Page mode **the page arrives line by line**, fast over blank paper and slow over detail: a blank standard page in 4.66 s at 14400, a halftone photo in two and a half minutes |
| an EOL is eleven zeros and a one, which valid data never holds | an error that forges one splits its line, and one that breaks one merges two: the page below moves by a line, as on paper |

### The pipeline

1. **Scan** (GPU, `Shaders.cpp`, 54 x Lines RGBA8). For each pel of the page (`Layout`
   decides how the frame lands on it), the BT.709 luma of the source pixels whose centres
   fall in its rectangle, over white paper: the input is premultiplied, so that is
   luma( rgb ) + ( 1 − a ) as it stands (v0.1.0 multiplied by alpha again, as if it were
   straight); black below `Threshold`, or below it plus an 8 x 8 Bayer offset in Halftone.
   Written packed, eight pels a channel.
2. **Read-back**: 216 bytes a line (100 KB for a standard 16:9 page).
3. **The sending machine** (CPU): the header line printed into the top of the page, then
   `codec::Encode` — MH, or MR with K from the resolution — with fill to the 10 ms
   minimum scan-line time, EOLs, tags and RTC.
4. **The line** (`Line.cpp`): every bit flips when a PCG hash of (page, line, bit) falls
   under the bit error rate; `Bursts` turns each event into a burst.
5. **The receiving machine** (`codec::Decode`): every EOL first, each line decoded from
   the stretch between two, bad lines flagged, concealed or shown as decoded.
6. **Arrival**: in Page mode, line i appears when its EOL has arrived, ( preamble +
   lines 0..i ) / baud after the page began, over the last page; in Live every instant is
   a whole new page, and a repeat draw of the instant prints the page it has.
7. **Print** (GPU): each output pixel's footprint over the page, the exact area black pels
   cover, paper, toner and desk mixed by area; alpha 1; Mix.

### The code tables are the standard's, and three things say so

`source/T4.h` was typed by hand from T.4's Tables 2, 3a, 3b and 4, as bit strings. Then:

- `tools/check_tables.py` compares all 204 codes bit for bit with **two independent
  transcriptions** on this machine (golang.org/x/image/ccitt's `table.go` and
  pdfminer.six's `ccitt.py`): 408 comparisons, 0 differ — on the first run.
- `fxtest --tables` compares every code's **length** with
  `tools/fixtures/t4-code-lengths.txt` (extracted from golang's table by
  `check_tables.py --emit-lengths`), checks each set is prefix-free (Kraft sums 255/256,
  the missing 1/256 being the `00000000` prefix where only EOL lives), that no two codes
  in a row can make eleven zeros (7 leading + 3 trailing), and round-trips every run
  0..2560 and on to 5000 of both colours, each costing exactly the fixture's bits.
- `tools/gocheck` decodes the plugin's own MH stream (T.4, EOLs, RTC) and an all-2-D T.6
  stream with **golang.org/x/image/ccitt**, a decoder that shares no code with this repo,
  and gets the plugin's page back exactly — and rejects a stream coded with VR1 written
  as VR2. That is the evidence that the 2-D mode logic is the standard's and not merely
  self-consistent.

---

## The shape of the code

| File | What it is |
| --- | --- |
| `source/T4.h` | The Recommendation's code tables, hand-transcribed as bit strings, and its constants. |
| `source/Codec.{h,cpp}` | The page (packed bits), the coder (MH, MR), the decoder (EOL segmentation, bad-line detection, concealment), the `Perturb` hooks. Compiled code arrays and 13-bit lookup tables for speed. |
| `source/Line.{h,cpp}` | Bit errors and bursts by integer hash; the page timing. |
| `source/Layout.{h,cpp}` | Fit and Resolution: the page's lines, where the source lands on it, where the sheet lands on the output. |
| `source/Header.{h,cpp}` | The sending machine's header line. |
| `source/Controls.{h,cpp}` | Option names, the noise curve, paper colours, the 10 ms floor. |
| `source/Shaders.{h,cpp}` | The scan pass and the print pass. |
| `source/Fax.{h,cpp}` | The plugin: parameters, the clock (readout's unit vote; from v0.1.1 the fleet's repeat guard, `kRepeatSeconds` 0.0005 and `kMaxRepeats` 8, and the settling frame stepped by the host's own frame with the rest handed to the page in flight), the page in flight, the two passes. `SetWallClockForTest` stands in for the steady clock the vote measures against. |
| `source/GLState.h` | From v0.1.1: `HostGLState` (teletext's, two units), in InitGL and ProcessOpenGL. Saves the host's viewport, clear colour, blend/depth/scissor/cull, program, vertex array, array buffer, pack/unpack buffers, draw and read framebuffers, pack/unpack alignment and row length, the active unit and units 0–1, and puts them back on every return; meanwhile blend, depth, scissor and cull off, no pixel buffer bound, row lengths 0. |
| `source/ArenaPresets.{h,cpp}`, `cmake/ArenaPresets.cmake` | From v0.1.1: the fleet kit's preset installer and its CMake embed, vendored (fix the master in stoatworks-backend/resolume-presets, never here). |
| `presets/arena.json`, `presets/arena/`, `presets/arena-schema.json` | From v0.1.1: the six Arena presets, written by hand; the XML the kit builds from them, committed and compiled in (`arena_presets_embed(fax_core … FX01)`); the control list harvested from a running Arena. |
| `source/Font.*`, `PassBuffer.*`, `Diag.*`, `StoatworksAbout*` | graticule's font; tinsel's buffer; the log (from v0.1.1 opened by InitGL, or inside Arena/Avenue by the preset installer's one line, the folder made with mkdir(2)); the About block (generated by `sync-about.py`). |
| `tools/fxtest/` | The offline harness: renders, measures, benchmarks, exports, pipes, dumps shaders. `--repeat N` draws every instant N times at one SetTime. |
| `tools/check_tables.py` | T4.h against two independent transcriptions; writes the length fixture. |
| `tools/gocheck/` | The independent decoder (Go, development only). |
| `tools/sweep.py`, `tools/verify.sh` | No control is silently dead; all of it. |
| `demo/` | The browser demo: `plugin.js` holds the plugin's three shader bodies verbatim (spliced by `tools/splice_shaders.py`, guarded by `tools/check_shaders.py`) and a port of the frame sequence; `fax.js` is a hand PORT of the CPU half; `vendor/` is the shared kit from `stoatworks-backend/resolume-demo` (never edit it, re-run `sync.sh`). Served at `fax-demo.stoatworks-labs.com` through a DNS record + route. See "The browser demo" below. |

---

## Traps

Roughly in the order they bit.

### A corrupted line can decode to itself

`--streak` first failed 39 of 47: a bit error in an all-black sky line (white 0, black
1728, black 0 — 31 bits) made the decoder fail, and "the colour it was in at the failure,
to the edge" is black, so the damaged line was identical to the clean one. That is the
physics — a black streak on a black line — so the check now asks that every error be
*felt* (its line damaged **or** flagged bad: 47 of 47), that nothing but its own line is
damaged, and that no pel before the decoder's position at the error changed. 39 of 47
are visibly damaged.

### Concealment hides damage in a solid area, and moves it

`--wedge` first required the damage to start on the error's line. With Repeat Line a bad
1-D line in the black sky is concealed with the black line above (no change), its 2-D
followers are concealed too — and the first of them that was *not* black in the clean
page is the only line that differs, three lines below the error. The claim is
containment, `damage ⊆ [line, next 1-D line)`, and that is what is checked; the height
histogram is reported beside it.

### A negative control that passes because the card is too simple

"Conceal with the line two above" passed `--conceal` on the card: its solid areas make a
line equal the one two above as often as the one above. `--conceal` now runs in Halftone,
where the Bayer pattern makes neighbouring lines differ, and the control fails (1 of 113
concealed lines still equal to the line above).

### A line you cannot see arrive

`--timing` watches lines replace the old page. On a black old page the busy card's black
sky lines were invisible. The old page is now one Live frame of dithered mid grey — a
Bayer pattern on every line — and the check asserts that no test line equals it.

### EOL forgeries

A 1 between two runs of zeros that total ten becomes eleven zeros and a one when flipped:
a forged EOL, which splits the line and moves the page below down. It is real fax
behaviour, but it is not the streak claim, so `--streak` and `--wedge` leave such flips out
and count them (1 of 48, 9 of 32 — the short 2-D lines of blank areas are mostly fill and
EOL).

### The CPU half was 20 ms a frame

A standard halftone page is 2.2 million bits. With a trie decoder, codes appended from
strings a character at a time, `std::upper_bound` per 2-D code and two `std::vector`
allocations per line, coding took 8.7 ms and decoding 10.8 ms. Now: precompiled bit arrays,
changing-element indices that only move forward, the stream packed eight bytes at a time
with one multiply, EOLs found with `clz`, codes read from 13-bit lookup tables. See the
bench below.

### Eleven thousand renders on the software renderer

`--timing` steps a 2 ms clock through four pages. On Apple's software renderer that took
minutes; the steps now draw into a one-pixel host viewport, because the timing is read
off the receiver's page and not the picture (the print is `--print`'s job).

### Resolume's clips are dark, and a threshold prints them black

Through `--pipe` on six bundled clips, Threshold 0.5 printed most of every frame solid;
0.3 was little better. The defaults are Halftone on, which renders the clips' tones, and
Live mode (see the decision below). Transparent regions of DXV clips scan as blank paper.

### Resolume's habits, found for v0.1.1

Each was a real defect, and each has a check that fails on v0.1.0's code. The old-against-new
runs are in the code commit's message.

**Live mode coded a page per draw.** Resolume draws each instant two or three times at one
SetTime (its preview, its output, its thumbnails). In Live, `newPage` was true on every call,
so every draw scanned and read back again, drew a new set of bit errors (the line's hash is
seeded by the page number) and printed a new page number in the header: the preview and the
output showed different errors, the header's counter ran two or three times fast, and the
~9 ms CPU half ran two or three times an instant (24.7 / 25.7 / 34.7 ms an instant at three
draws, 720p / 1080p / 4K, against 8.3 / 8.5 / 9.4 now). **`Fax::repeatDraw` is the fleet's
repeat guard**: a draw whose host time moved by less than `kRepeatSeconds` (0.0005, in raw
units until the unit is known: a repeat is exactly 0 in either) prints the page it has and
moves nothing, not the page, not the clock, not the vote's baseline, for up to `kMaxRepeats`
(8) in a row; more is a stopped host clock and every draw counts again. Only a Fit,
Resolution or Mode change starts a page on a repeat, because the old page cannot be printed
in the new shape. On the old code `--instant` saw the received page and the picture differ at
all 40 instants, and in Page mode before the vote 3 of 12 instants' draws disagreed about the
lines arrived, because the wall clock the plugin runs on until then moves between draws.

**The unit switch must move the page in flight.** Until the vote settles (four agreeing
frames) the clock runs on the wall from the first draw; on the settling frame it jumped to
the host's time, and the difference between the two is the host's origin, which is anything
(an hour, for Resolume once a show has run). A Page-mode page in flight ended at once, or
read as a scrub when the host was behind the wall, and a new page started about four frames
after load. **On the settling frame the clock steps by the host's own frame**, the step the
vote has just measured (a nominal 1/60 s if that is over `kMaxFrameSeconds`, 0.5 s), and the
rest, `switchShift`, moves `pageStart`, so the page keeps its own schedule. `--clock` saw 2
pages and 26 of 30 frames off schedule on both hosts an hour in; now 1 and 0. A host whose
clock starts at 0 never shows it, which is why nothing in v0.1.0 did.

**The header of the first page reads wall time.** The header's time is the clock at the
page's start, and before the vote that is the wall since the first draw, so the first
Page-mode page (and the first few Live pages) read 00:00:00. That is correct (the plugin does
not know the host's time yet), so `--clock` compares headers with the host's time only from
frame 6, after the unit has settled.

**The harness's declared clock never met the vote.** `fxtest` declares seconds through
`SetClockScaleForTest`, so no v0.1.0 check ran the vote, the switch or Resolume's
milliseconds. `--clock` and `--instant`'s Page case declare nothing, send ( origin + t ) x
1000 (or x 1), and drive the plugin's steady clock in lockstep through `SetWallClockForTest`:
the harness renders far faster than real time, so against the real wall the vote would never
agree on a unit.

**Harness sources must be premultiplied.** An effect's input is premultiplied, and the scan
read it as straight alpha (luma × a + 1 − a), so a soft key edge, whose colour is already
multiplied by its alpha, printed darker than it would over paper: a grey or black fringe.
No v0.1.0 check saw it because the card's alpha hole was a hard edge with full colour left
under alpha 0, which is straight-alpha data and not what Resolume hands an effect. The card's
hole is now premultiplied (colour × a, 0 where the clip is not), opaque to 0.62 of the width
and transparent from 0.70 with a soft edge between; `--scan` recomputes luma( rgb ) + 1 − a
and found 12,350 wrong pels under the edge on the old shader (A4 Letterbox, Fine, halftone,
320 x 180). Any source added to the harness must be premultiplied too, or it tests an input
no host sends. Opaque input is byte-identical to v0.1.0.

**The host's GL state reached the passes, and the passes' state reached the host.** A draw
left pack and unpack alignment at 1 (a host reading or uploading rows that are not a
multiple of four bytes gets them sheared from then on), units 0–1, the program and the vertex
array cleared to 0 by `ffglex::Scoped*`, the active unit moved, the host's framebuffer bound
as the read framebuffer too, and, after a new scan buffer's clear, a clear colour of
transparent black: 10 items changed by a draw, and InitGL's quad left the vertex array and
array buffer unbound. The other way, a host's blend added the packed page bits into whatever
the buffer held and its scissor cut the print, so every byte was off; and a bound pixel pack
or unpack buffer turned the read-back's pointer and the page upload into offsets into the
host's buffer, which failed every draw. **`HostGLState` (`GLState.h`) wraps InitGL and
ProcessOpenGL**: it saves all of it on entry, sets what the passes assume and puts the host's
back on every return, the early failures included. `--glstate` dirties everything in four
groups (what a host keeps bound; what would change a pass; pixel buffers and row lengths; all
at once) before each draw, then runs InitGL with all of it dirty. There is no Perturb bit for
it: v0.1.0's code is its negative.

**The constructor took 3.8 ms.** It called `diag::init`, which ran `std::system( "mkdir -p
'…'" )`, and a quote in the path ended the shell's quoting, so no folder and nothing logged.
Arena 7.29 deinitialises one instance on another thread while it constructs the next, and the
SDK's prototype can be deleted mid-instantiateGL behind a slow constructor. **Never call
`diag::init` from the constructor**: InitGL calls it, and it makes the folder with mkdir(2).
`--construct` must time the process's FIRST `Fax`, so `main()` runs it before anything else,
and verify.sh runs it in a process of its own twice, once with a quote in the log folder's
name and once without: 10–26 µs now, against a 1 ms bound. Inside Arena or Avenue the
constructor also calls `installBundled` (the presets), which touches the disk once per
process; its logger, `presetLog`, calls `diag::init` itself so the line is not lost. So the
constructor is quick, but never describe it as touching no disk.

### Inherited from the fleet, and all still true here

`ScopedFBOBinding` does not restore the viewport (from v0.1.1 `HostGLState` captures the
host's before anything of ours changes it; it is the print's viewport and goes back on every
return); every `ffglex::Scoped*` clears to 0 on exit, so the scan buffer is
ensured before anything binds; `FFGLFBO::Release()` leaks the colour texture
(`PassBuffer::Destroy()`); `SetTextParameter` must return `FF_SUCCESS` for the About block;
the core is an **OBJECT** library; `FFGLScopedFBOBinding.h` is not in the umbrella header;
an option's range reads back 0..1; the host clock's unit is voted on and the harness
declares its own, except under `--clock` and `--instant`'s Page case, which leave it to the
vote (above); Resolume's clock overflows a float, so the page's clock
is double seconds relative to its start; the page memory is on the CPU and a resize never
touches it (photofinish's trap, checked by `--resize`); `nm | grep -q` fails under
pipefail; reserved GLSL words (`packed`, `sample`, `input`, `output`, `filter`, `common`,
`active`, `half`, `layout`, `flat`, `patch`) — none used; no `M_PI`, no `far`/`near`.

---

## Would this hold on another rasteriser, at another raster?

One line per check. Every check ran at 320 x 180 and 1280 x 720, and at 320 x 180 on
Apple's software renderer (`FXTEST_RENDERER=software`), in `verify.sh`; v0.1.1's
`--construct` and repeat step run once each, at 320 x 180.

| check | what it measures | tolerance and where it comes from | raster / rasteriser dependence |
| --- | --- | --- | --- |
| `--tables` | code lengths, prefix-freedom, zero runs, every run's round trip | **exact**: strings and integers | none: no GL |
| `--roundtrip` | the received page against the sent page; a 28-page corpus | **exact bits** | the raster only chooses which page the card scans to; the corpus has no GL |
| `--scan` | every pel of the scanned page against the same scan in double, over white as luma( rgb ) + 1 − a; from v0.1.1 two of the six cases key the card's right third out behind a premultiplied soft edge (0.62 to 0.70 of the width) and must have pels under it | **exact** per pel, leaving out pels whose luma is within **1e-4** of the threshold (float32 sums of ≤ 64 terms err by ~4e-6; unorm8 → float by less) or whose rectangle edge or centre is within **1e-3 px** of a pixel-centre boundary (float32 positions err by ≤ 2.3e-4 px at 4K); at least 90% must be compared. Left out: 0.4% at 320 x 180, 3.8% at 1280 x 720 | holds at any raster; the margins only remove pels |
| `--print` | every output pixel against the page's pel coverage in double; alpha | **one 8-bit step** per channel (a rounding tie; the float32 coverage sums err by ~1e-5 of a pixel); alpha **exactly 255**. Worst measured: 1 step | none beyond the tie; identical on the software renderer |
| `--streak` | which page lines differ from the clean page; the first damaged pel; pixels outside the damaged rows | lines and pels **exact**; pixels **one 8-bit step**, because the software renderer is not repeatable at the last bit (repousse) | the page is raster-independent; "rows touching a damaged line" are computed in double from the page's placement |
| `--wedge` | the same, for K = 2, 4, 8, off and Repeat Line | as `--streak` | as `--streak` |
| `--conceal` | concealed lines against the line above | **exact bits** | none: the page |
| `--timing` | each line's arrival, bracketed by a 2 ms synthetic clock, against ( the stream through its EOL ) / baud from the harness's own EOL parse; bits per line against the floor | **one clock step, 2 ms** (a fifth of the 10 ms floor) + 1e-9 s of double arithmetic; bits **exact integers** | none: read off the receiver's page; the steps draw one pixel |
| `--resize` | pages, arrived lines and the page bytes against an unresized run | **exact** | resizes to 1.5W+1 x 0.75H+1, another aspect |
| `--instant` | v0.1.1. Live at the defaults, 40 instants of the moving card drawn once and drawn three times: pages coded, the received page and the picture at every instant. Page mode on a millisecond host before its unit settles, the wall 4 ms on at each draw, over blank paper, 12 instants: the lines arrived at each draw | pages **exact** (40 either way); the received page **exact bytes**; the picture **one 8-bit step** a pixel (the software renderer); lines arrived **exact**, all draws of an instant equal, at least 2 instants before the unit settles | the page is raster-independent; the picture is compared at the raster given |
| `--clock` | v0.1.1. Three hosts, the unit undeclared and the steady clock injected in lockstep: milliseconds and seconds from an hour in, milliseconds from 0. Page mode, thresholded at 14400: the pages started in 30 frames and the lines arrived on each frame against the page's own schedule at k / 60 s. Live: the header band of each page from frame 6 against the header printed with the host's time | unit **exactly** 1 / the host's; **one** page; arrivals equal to the schedule's at k / 60 ± 1 µs (a line arriving within 1 µs is a tie); header band **exact bytes** | none: read off the receiver's page and the scanned header band |
| `--glstate` | v0.1.1. Four groups of host state left dirty before each of 4 draws (Live, halftone, MR, noise 0.4, header, the soft-keyed card): every item read back after each draw, and the picture against a clean context's; then InitGL with all of it dirty | **exact**: every item as the host set it, 0 bytes different, no frame failed | the picture is compared at the raster given, against the same renderer; state restoration is API, not raster |
| `--construct` | v0.1.1. 50 constructions in a fresh process: the first one's time, any log folder made; after InitGL, the log in `FAX_LOG_DIR` saying the plugin loaded | first **under 1 ms** (a shell's fork and exec is milliseconds; building the parameter table is microseconds); **no** folder before InitGL | none; must be the process's first `Fax`, so `main()` runs it first |
| repeat step | v0.1.1, in `verify.sh`: 40 frames at the defaults drawn three times each against drawn once, frame 39 against 40 as the control; then `--clock --repeat 3` | **byte for byte** (PNG `cmp`); frames 39 and 40 must differ | 320 x 180 |
| sweep | any subpixel differs | ≥ 1 | 320 x 180 and 480 x 270 |

Deliberately NOT relied on: bit-identical renders between two instances (only one step is
allowed between a clean and a damaged render); `pow` anywhere; exact float cancellation.
What might still differ on another GPU: the scan's float luma on a pel within 1e-4 of the
threshold may land the other side, so a real clip's page may differ by a pel here and
there between GPUs — no check asserts a specific clip's bits, only structure and the
recomputation with its stated margins. The codec is integer and agrees bit for bit given
the same page.

### The negative controls

`fxtest --negative` runs twelve (nine before v0.1.1), and `--perturb BITS` runs any check
verbosely against one. Each perturbs the *plugin's* model through a `codec::Perturb` bit the
shipped plugin carries at zero, never the harness's expectation. Plus one in `verify.sh` for
the Go decoder. `--glstate` and `--construct` have no Perturb bit: v0.1.0's code is their
negative (10 items changed by a draw, every draw failed under a host's pixel buffer; a
3,843 µs constructor and no log under a quoted folder).

| perturbation | what fails, at 320 x 180 |
| --- | --- |
| white 5 and white 8 exchanged in the table | `--tables`: the lengths differ from the fixture (round trip alone would pass: a swapped table is still consistent) |
| VR1 written as VR2 | `--roundtrip`: corpus pages decode wrong; and `gocheck` rejects the exported G4 stream |
| BT.601 luma weights in the scan shader | `--scan`: pels differ from the BT.709 recomputation |
| the nearest pel instead of the coverage in the print shader | `--print`: pixels off by up to half the ink-to-paper range |
| a decoder that counts pels and never resynchronises on EOL | `--streak`: errors damage every line after them |
| MR with no one-dimensional refresh | `--wedge`: damage runs past the next 1-D line |
| concealment with the line two above | `--conceal`: concealed lines unlike the line above |
| no fill (no minimum scan-line time) | `--timing`: lines under the floor |
| every line the page's mean duration | `--timing`: arrivals outside their brackets |
| the input read as straight alpha in the scan shader (v0.1.1, `kPerturbScanStraight`, 512) | `--scan`: 12,350 wrong pels under the soft edge in the A4 Letterbox, Fine, halftone case (the other soft-key case, Frame, Fine, threshold 0.3, passes under it) |
| every draw counts, and the unit's switch is a jump across the two clocks (v0.1.1, `kPerturbClockPerDraw`, 1024) | `--instant`: 120 pages for 40 instants, the received page and the picture different at all 40; in Page mode 3 of 12 instants' draws disagree |
| the same bit | `--clock`: 2 pages and 26 of 30 frames off the page's schedule on both hosts an hour in (from 0 it passes, as v0.1.0's checks did) |

### The mutation

One character of the shipped GLSL, on a clean committed tree (1210cd6): in the print
pass, `row += min( cu1, float( i + 1 ) )` became `float( i + 2 )` — each black pel's
coverage over-counted by up to one pel. Caught by **`--print`** at both rasters (23,692
of 57,600 pixels off by more than a step at 320 x 180, worst 72; 371,067 of 921,600 at
1280 x 720). Correctly not caught by `--roundtrip`, `--scan`, `--conceal`, `--timing` and
`--resize` (none reads a pixel) or by `--streak` and `--wedge` (which compare the mutated
print with itself). Reverted with `git checkout source/Shaders.cpp` and a `touch`; the
rebuilt `--print` passes.

---

## The release (2026-09-25)

Traps the release found, in order:

- **No `vcpkg.json`.** The first Windows CI run failed at configure (FindGLEW found
  nothing): the manifest that makes vcpkg install GLEW was never written. Teletext's, renamed.
- **`__builtin_clzll` is not MSVC.** The second failed on C3861 in `Codec.cpp`'s EOL scan.
  `LeadingZeros()` uses `_BitScanReverse64` under `_MSC_VER`. The build session's checklist
  (reserved GLSL words, `M_PI`, `far`/`near`, `<cmath>`) had no line for compiler builtins.
- **Superfine K = 8 confirmed** from the text of T.4 (07/2003), 4.2.1.1 and the note to
  Table 2 (see Decisions).
- **MR's wedge cannot be filmed at full frame.** K doubles as the lines halve, so the
  wedge is always ~2.3 lines of a 1080-line frame; the video shows streaks, concealment,
  resolution (cropped 3x on the still astronaut), Page mode, A4 and paper, and says nothing
  about the wedge it cannot show.
- **The CPU cost stands at the defaults.** 9–10 ms a frame at 1080p for a halftone page
  every frame; Halftone off is under 1 ms. The halftone default was kept because the clips
  need it to show their tones, and the guide, README, site and video say the cost and the
  way out plainly.
- **The Arena gate cannot measure six controls** in Live mode (per-frame noise, above).

## Decisions taken without asking

- **The coder and decoder run on the CPU**, from a read-back, as spec'd. MH and MR are
  serial run-length codes whose claims (the tables, losslessness, where an error goes) are
  integer claims; a GPU form was optional and not attempted.
- **`Fit`** is Frame (the page is the frame, 1728 pels across its width — the default),
  A4 Crop and A4 Letterbox (an A4 sheet, 1143 / 2287 / 4574 lines, shown whole on a black
  desk). The spec's "letterbox or crop" is read as how the frame lands on an A4 sheet.
- **The page's shape is fixed at its start.** A resize or an aspect change mid-page
  changes where the sheet is drawn, never the page; the next page takes the new aspect.
- **Mode Live is the default.** Page mode holds a frame for the whole page — 4.7 s blank,
  about 6 s for a thresholded frame, two and a half minutes for a halftone one at 14400 —
  which is the transmission look but reads as a frozen clip. Page is one click away;
  Halftone off makes it quick.
- **Halftone on by default**, Threshold 0.5: Resolume's bundled clips are dark (above).
- **Line Noise** is 0 (clean) or 10^(-6 + 4v): 1e-6 to 1e-2. The default 0.4 is 4e-5,
  about ninety errors on a standard halftone page and three on a thresholded one. Stated,
  not measured from any modem.
- **Bursts**: each error event flips its first bit and each of the next 1 + round(63 v)
  − 1 bits with probability one half. The event rate stays the bit error rate.
- **The minimum scan-line time is 10 ms**, one of T.30's values, as a constant.
- **Unarrived lines show the previous page** (blank paper for the first page and after a
  shape change), so a new page overwrites the last one from the top — continuous for a
  show, where a real receiver would feed new paper.
- **Concealment Off shows what was decoded**: the pels up to the failure and the colour at
  the failure to the right edge. **Repeat Line** repeats the line above and, in MR, every
  2-D line after it until a 1-D line, as the reference is spoilt.
- **Lost or split lines move the page**, as on paper; the page is cut or padded with blank
  paper at the bottom. Only noise causes it; no check depends on it.
- **The header** is printed by the *sender* into the page before coding, so it breaks on
  the line with the rest: time (composition time at the page's start, not the wall clock),
  `FROM: SW FAX`, `G3 T.4`, the page number. No real sender or number.
- **Output alpha is 1** wherever the effect is fully in: paper is opaque. Mix blends the
  whole RGBA with the source. A transparent source scans as blank paper. From v0.1.1 the
  input is taken as premultiplied, which is what Resolume hands an effect: the scan's
  luma over white is luma( rgb ) + 1 − a. v0.1.0 read it as straight alpha (an open
  question then), which darkened partly transparent edges into a fringe; opaque input is
  unchanged.
- **Only a Fit, Resolution or Mode change starts a page on a repeat draw** (v0.1.1). A
  repeat otherwise prints the page it has; a page of another shape cannot be printed from
  it.
- **Thermal paper** is a warm grey (0.86, 0.85, 0.80) with brown-black (0.20, 0.17, 0.16);
  plain paper (0.96, 0.96, 0.95) with toner (0.06, 0.06, 0.07). Chosen by eye.
- **Superfine K = 8** is read from the text of T.4 (07/2003), fetched from itu.int at
  release (2026-09-25): 4.2.1.1 sets the maximum K by vertical resolution — standard 2,
  200 lines/25.4 mm 4, 400 lines/25.4 mm 8 — and the note to Table 2 (2.x) treats 7.7 and
  15.4 lines/mm as equivalent to 200 and 400. So 4 at fine and 8 at superfine are the
  standard's by that equivalence; the build session had recalled 8 without the text.
  `--wedge` measures whatever `layout::K` returns.
- **No OpenFX port and no presets** (not required for 0.1.0). v0.1.1 adds six
  Arena-native presets in Resolume's own menu, but still no Preset control and no OpenFX
  port (see *Arena-native presets*). `StoatworksAbout.h` and
  `ATTRIBUTIONS.md` are generated by the backend's `sync-about.py` and
  `sync-attributions.py` since registration.

---

## What is actually verified, and what is assumed

### Verified by measurement, on an M4 Max running macOS 26.4 (2026-09-25)

Every number is `tools/verify.sh` on this machine against a fresh universal Release build.

- **Tables.** 204 codes agree bit for bit with two independent transcriptions; 217 code
  lengths (the extended make-ups counted for both colours) equal the fixture; prefix-free,
  Kraft sums 0.996094 / 0.996094 / 0.984375; 7 leading and 3 trailing zeros at most;
  5,820 runs round-trip at exactly the standard's bits.
- **Independent decoder.** golang.org/x/image/ccitt decodes the plugin's MH and T.6 streams
  of the card, thresholded and halftone, to the page with 0 of 100,656 bytes different, and
  rejects the VR1-as-VR2 stream.
- **Round trip.** 28 corpus pages (all nine 2-D modes used) and eight plugin pages (MH/MR
  x standard/fine x threshold/halftone, header on; 76,281 to 4,448,921 bits) lossless.
- **Scan.** 0 wrong pels of 0.8–3.9 million compared per case, six cases (all three fits,
  all three resolutions, thresholds 0.3/0.5/0.7, halftone, a transparent third).
- **Print.** 0 pixels off by more than one step in four cases at each raster, worst 1;
  every pixel alpha 255 over a source with a transparent third.
- **Streak.** 47 errors (1 left out as an EOL forgery): 47 contained in their own line, 47
  with no pel damaged before the error, 47 felt, 39 visibly damaged; 0 pixels moved outside
  the damaged rows.
- **Wedge.** K = 2, 4, 8, off and Repeat Line: 23 errors each, all contained before the
  next 1-D line; with concealment off the tallest is exactly K (2, 4, 8) and an error in a 1-D line
  ran exactly K lines in 12 of 16 (K = 2) and 10 of 16 (K = 4 and 8), the rest shorter or
  invisible; 0 pixels outside.
- **Conceal.** MH 113 (112 at 1280 x 720) and MR 161 concealed lines, every one equal to
  the line above; with Off every bad line unlike the line above.
- **Timing.** Blank and busy pages, MH at 14400 and MR at 9600: all 466 arrivals inside
  their 2 ms brackets; every blank line exactly the floor (144 / 96 bits); no line under
  it; 49 / 58 busy lines above it; blank 4.662 s against busy 5.604 / 5.586 s (320 x 180;
  6.772 / 6.818 s at 1280 x 720, where the card scans busier).
- **Resize.** 120 frames with a resize to another aspect at frame 40: the page identical
  to an unresized run on every frame.
- **Negative controls.** All nine fail their check, at both rasters and on the software
  renderer (twelve from v0.1.1, below).
- **Mutation.** Caught by `--print` at both rasters.
- **Software renderer.** Every check passes at 320 x 180.
- **No dead controls**, all 13, at 320 x 180 and 480 x 270.
- **Every shader compiles** through `glslc`, as the plugin assembles it.
- **`--pipe`**: 2.5 frames in, 2 out; unknown cue exit 2; a failed render exit 1 with one
  frame out; a closed stdout exit 1; Paper steps between cues.
- **The bundle** is universal (`x86_64 arm64`), exports `_plugMain`, carries
  `com.stoatworks.ffgl.fax`, ad-hoc signs; `oxbow` reports `SW Fax` / `FX01` / `effect`
  and renders 120 frames through `plugMain`.
- **Render cost** (`fxtest --bench`, best of three runs of 60 frames, `glFinish` both
  sides, on a shared machine):

| mode | raster | ms/frame | % of a 60 fps frame | CPU a page: read-back / sender / line / receiver (ms) |
| --- | --- | --- | --- | --- |
| defaults (Live, halftone: ~2.2 million bits a page, every frame) | 1280x720 | 10.42 | 62.5% | 1.43 / 3.00 / 1.50 / 4.36 |
| | 1920x1080 | 9.15 | 54.9% | 1.52 / 2.42 / 1.35 / 3.81 |
| | 3840x2160 | 10.66 | 64.0% | 3.15 / 2.35 / 1.35 / 3.76 |
| defaults, three draws an instant (v0.1.1's bench row; 2026-11-29, v0.1.0 → v0.1.1) | 1280x720 | 24.74 → 8.33 | 148% → 50.0% | v0.1.1: 0.78 / 2.42 / 1.36 / 3.73 |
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

At the defaults the CPU half is almost all of the frame: about 9 ms at 1080p, the
sender and the receiver each ~2.5–4 ms, the line (a hash per bit) ~1.4 ms. Superfine
halftone in Live mode is **not real-time** (about 31 fps). Page mode costs the print pass
between pages and one CPU spike of the Live figure per page.

The three-draw row is v0.1.1's: each instant drawn three times at one SetTime, as
Resolume draws it, ms per instant. Both versions were run the same day (v0.1.0 over 30
frames, v0.1.1 in a verify.sh run over 60; the table is in the code commit's message); the
old code coded 90 pages in 30 instants. From v0.1.1 the bench averages the CPU columns over the instants that coded
a page, not over the pages counted (`benchAt`'s `sampled`). The rest of the table is
v0.1.0's; v0.1.1's single-draw rows match within the shared machine's noise (the final
verify.sh run read 8.35 / 8.79 / 11.93 ms for the defaults, the 4K figure with a slow
read-back).

### Added for v0.1.1 (2026-11-29, same machine, macOS 26.4.1)

`tools/verify.sh` green ("all checks passed"), the oxbow step and the Arena presets step
included, against a fresh universal build. The old-against-new figures are v0.1.0's code
under the new harness, from the code commit's message.

- **Instant.** Live at the defaults, 40 instants drawn once and three times: 40 pages coded
  either way, the received page and the picture equal at every instant (v0.1.0: 120 pages,
  different at all 40). Page mode on a millisecond host before the vote, the wall 4 ms on per
  draw: all draws of each of 12 instants show the same lines arrived (v0.1.0: 3 disagreed).
- **Clock.** Three hosts, the unit undeclared: the unit right on each; one Page-mode page
  across the switch, on its schedule on all 30 frames (v0.1.0: 2 pages, 26 frames off, on
  both hosts an hour in); 0 of 24 Live headers off the host's time.
- **GL state.** All four groups, every draw and InitGL: 0 items changed, 0 bytes different
  from a clean context, 0 frames failed, at both rasters and on the software renderer
  (v0.1.0: 10 items changed by a draw, every byte off under the host's blend, every draw
  failed under a pixel buffer, 2 items changed by InitGL).
- **Scan, soft key.** 130,566 and 321,732 pels under the edge at 320 x 180, 0 wrong (v0.1.0:
  12,350 in the second).
- **Construct.** The first constructor 10–26 µs across runs (14–15 µs in the final
  verify.sh), no log folder; the log made by InitGL through a quoted folder and a plain one
  (v0.1.0: 3,843 µs, and nothing logged under the quote).
- **Repeat.** 40 frames drawn three times each byte-identical to drawn once; `--clock
  --repeat 3` passes.
- **Negative controls.** All twelve fail their check, at both rasters and on the software
  renderer.
- **Arena presets.** verify.sh's "Arena presets" step: the compiled-in XML is what
  `presets/arena.json` says.
- **In Arena 7.29 on macOS**, through its REST API: the plugin loaded, all six presets are
  listed and each recalls exactly (`arena_presets.py check`), and each was drawn there as a
  still on a test picture (`arena_presets.py shots`). None was checked moving.
- **Heap churn** per page is negligible. The read-back stalls 0.4–2.8 ms a page waiting on
  the scan; that is inherent unless a frame of latency is accepted (see Open questions).

### Assumed, or not done

- **In Resolume, only driven through REST, and through the Windows gate's still.** On
  macOS, v0.1.1's presets were checked in Arena 7.29 (above); the repeat guard, the switch,
  `HostGLState`, the premultiplied scan and the quick constructor are proven by the harness
  against what Arena does, not watched in Arena. Everything else is offline against the
  real plugin class in a headless CGL context, plus an `oxbow` load. How the CPU half
  behaves inside a busy host, and what the host's clock does over hours, is untested.
- **CI does not run v0.1.1's checks.** `.github/workflows/ci.yml` runs v0.1.0's list at
  320 x 180; its `--negative` takes in the three new perturbations, but it never runs
  `--instant`, `--clock`, `--glstate`, `--construct`, the repeat step or the Arena presets
  step. Only `tools/verify.sh` does.
- v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.
- **Windows, v0.1.0: Arena 7.27.1 on win-lab (Mesa llvmpipe, no GPU), 2026-09-25.** The DLL CI built
  from d0a3923 loads, registers as `SW Fax` / `FX01` / effect, all 19 host controls match
  the declaration, it renders and the log is clean: the fleet gate's 9 of 9, one run.
  Controls: 8 live (Opacity, Fit, Threshold, Halftone, Line Noise, Mode, Paper, Mix), 6
  inconclusive (Resolution, Coding, Bursts, Baud, Concealment, Header) because Live mode
  codes a new page with new bit errors every frame, a noise floor of 17.8 levels that the
  gate's still carrier cannot get under. The sweep carries those six.
- **Footage has only been seen through `--pipe`**: every Shop74 clip at the defaults and
  with Halftone off, and the project video's beats at 1080p.
- The error model and the paper colours are stated, not measured.
- **Superfine halftone in Live mode is not real-time** (see the bench): ~31 ms of CPU a
  frame.

---

## The browser demo

`demo/` (2026-09-25) runs the scan and print passes as the plugin's own GLSL, copied
unedited, and the CPU half as a **JavaScript port that only a reader checks on the page**:
`demo/fax.js` translates T4.h, Codec.cpp, Line.cpp, Header.cpp, Font.cpp, Layout.cpp and
Controls.cpp; `demo/plugin.js` translates the frame sequence of `Fax::ProcessOpenGL` and
`Fax::startPage`. What checks what:

- `demo/tools/check_shaders.py` (in `verify.sh`): the three shader bodies and the version
  line are the plugin's, character for character.
- `demo/tools/check_port.sh` (in `verify.sh`, skipped without node): builds
  `demo/tools/refchain.cpp` against the plugin's source files unchanged, calls them in
  `startPage`'s order, and compares `fax.js` with them on 12 pages (the exported card,
  thresholded and halftone, and a synthetic page; MH and MR; all three resolutions; all
  four bauds; noise, bursts, both concealments; header on and off) — the headed page, the
  coded stream bit for bit, the line records, the corrupted stream and flip count, every
  arrival time as a double, the decoded page and its bad / shown flags — plus T4.h's
  strings, the fixture's 204 lengths, Font.cpp's 96 glyphs, 63 layouts, the header text and
  the conversions. First run: identical, except that `Math.pow` and `std::pow` differ by
  one ulp at 2 of the 101 Line Noise values tried; the check allows that ulp and requires
  the integer cutoff the line uses to be identical (it is). Two mutations of `fax.js`
  (concealing from two lines up; VR1 coded as VR2) both fail it.
- Not checked by anything: `refchain.cpp`'s copy of `startPage`'s order, and the frame
  sequence, clock and arrival bookkeeping in `plugin.js`.
- **v0.1.1's clock changes are not ported.** `Fax::repeatDraw` and the step onto the
  host's clock are not in `plugin.js`: the page declares seconds, so the vote and the
  switch never arise, and it draws each instant once, so a redraw while paused (a
  control moved) codes a new page with new errors, as the plugin does once the host's
  clock has stopped for more than eight draws. The re-spliced shaders carry v0.1.1's
  premultiplied scan, so the page's old gap line about straight alpha is gone, replaced
  by one saying the repeat guard is not ported. Nor are the Arena presets (they are
  Resolume's menu, not a control).

The page is slower than the plugin (the CPU half runs in JS on the main thread; the
status line shows its cost) and lowers nothing to keep up. Its input is the kit's generated
clips or the visitor's own image or video. Every gap is listed on the page.

## Open questions

- **Should the CPU half run on a worker thread**, one frame behind, so a superfine halftone
  page does not stall the render thread? The read-back's stall (0.4–2.8 ms a page, measured
  for v0.1.1) is inherent unless that frame of latency is accepted; heap churn is
  negligible, so there is nothing to win there.
- **Page mode's default look**: should a new page feed new paper (blank below the print
  line), as a real receiver does, rather than overwrite the last page?
- **Should Resolution change K**, or should K be its own control (a real terminal
  negotiates it)?
- **Error Correction Mode (T.30 Annex A)**: real G3 machines since the 1990s retransmit
  bad frames and never show a streak. Out of scope, but it is why modern faxes look clean.
- **A contrast control** like a real machine's Light / Normal / Dark, instead of the raw
  threshold.

---

## Arena-native presets (v0.1.1)

Six presets in Resolume's own preset menu, written by the fleet kit
(`~/Projects/infrastructure/stoatworks-backend/resolume-presets/`): Clean Office Fax
(plain paper, Line Noise 0, MR with Repeat Line, halftone, Live), Thermal Streaks (MH on
thermal, Line Noise 0.6, concealment off, so errors streak to the end of the line), Bad
Line Repeated (0.7 with Bursts 0.5, MR, Repeat Line, so bad lines are filled from the one
above), Crackling Line (Bursts 1 at 0.55, MR, concealment off), Page Arriving (Page mode at
9600, Halftone off, threshold 0.45: a page in about 5–6 s) and Bold Fine Print (Fine,
threshold 0.35, no halftone, MH, 0.5 with Bursts 0.2, concealment off). Every one sets all
eleven look controls (Resolution, Threshold, Halftone, Coding, Line Noise, Bursts, Baud,
Mode, Concealment, Paper, Header). Ledger keyed `FX01`.

- **There is no Preset control, so every preset is Arena-only and `presets/arena.json` is
  written by hand.** Edit it, then run
  `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build <worktree>`,
  which writes `presets/arena/**.xml`. `cmake/ArenaPresets.cmake`
  (`arena_presets_embed(fax_core … FX01)`) compiles that in, so commit both: the build
  needs nothing but CMake. verify.sh's "Arena presets" step runs the kit's
  `build . --check` and fails if the XML is stale; it is skipped loudly when the kit is
  missing (`ARENA_PRESETS_KIT` overrides the path).
- **Choices are written by option NAME** ("MR", "Repeat Line", "9600"), looked up in
  `presets/arena-schema.json`'s stored values, never by position.
- **`keep` (no preset touches them):** Fit (framing: how the frame lands on the page or an
  A4 sheet), Mix and Arena's Opacity. The About block is text and buttons: never carried.
- **Never pair Superfine with Halftone in Live mode** in a preset: about 31 ms of CPU a
  frame, not real-time. None of the six does; five are Live, and the four with Halftone
  cost what the defaults cost.
- **Against a running Arena:** `arena_presets.py harvest <worktree>` re-reads the control
  list into `presets/arena-schema.json` (redo it when a control changes); `check` and
  `shots` need Arena restarted on the new build, because it reads the preset folder once,
  at startup.
- **The install:** the constructor calls `installBundled` once per process, only inside
  Arena or Avenue. It replaces only a preset it wrote and the user hasn't edited, and never
  deletes one, so a renamed or dropped preset stays on users' disks: keep the names stable.
  `STOATWORKS_ARENA_PRESETS=off` stops it. `source/ArenaPresets.{h,cpp}` and
  `cmake/ArenaPresets.cmake` are vendored by the kit's `sync.sh`: fix the master, never
  here.
- In Arena 7.29 on macOS all six were listed, recalled exactly and drawn as stills on a
  test picture, never watched moving.

---

## Siblings

- **teletext** — the plugin shape (GPU pass, read-back, CPU codec, upload, render), the
  harness, `--pipe`, the negative-control pattern.
- **slowscan** — a picture sent a line at a time over a channel.
- **slope** — 1-bit, scan order.
- **tinsel** — `PassBuffer`, `sweep.py`, CI, and the fleet's trap list.
- **repousse**, **wipe** — the software-renderer switch and why it exists.
- **graticule** — the 5x7 font.
- **oxbow** — `oxbow probe` and `oxbow selftest` are what load this bundle as a host.
