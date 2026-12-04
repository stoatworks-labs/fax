# Fax user guide

Fax sends your picture as a Group 3 fax down a noisy telephone line, as an FFGL effect for
[Resolume](https://resolume.com) Arena and Avenue. It scans each frame to black and white the way a
fax machine did, codes it with a proper ITU-T T.4 coder, sends the bits down a line that flips some
of them, and decodes them at the other end.

None of the fax artefacts are drawn over the clip. The streaks, the repeated lines, the squashed
standard-resolution page and the page that creeps in line by line are what the code does when it
goes wrong, the same as it did on the machine in the corner of every office.

![The test card as a received fax on warm-grey thermal paper: a header line with the time, "FROM: SW FAX" and a page number; the sky and the colour patches rendered as ordered-dither halftone; a resolution wedge of black bars; a dark disc; and here and there a line repeated from the one above, where the receiver concealed a bit error](hero.png)

*The repo's test card through the plugin at its defaults, rendered by the offline harness rather
than captured from Resolume.*

> **Before you rely on this:** this is **v0.1.1**, and still early days. The fax is
> measured rather than taken on trust, by a harness that drives the real plugin class and reads
> each claim back, at two rasters and on Apple's software renderer. All 204 code-table entries
> agree bit for bit with two independent transcriptions of T.4 (Go's `x/image/ccitt` and
> pdfminer.six), and every run length round-trips at exactly the standard's bits. Go's CCITT
> decoder, which shares no code with the plugin, reads the plugin's own streams back to its page
> with 0 of 100,656 bytes different. With a clean line the received page is the sent page, bit
> for bit, in MH and MR. Each of 47 single bit errors in an MH line damaged that line from the
> error on and nothing else, an MR error never ran past the next one-dimensional line, every
> Repeat Line concealment is the line above, and in Page mode all 466 lines of a page arrive
> within 2 ms of their bit count over the baud. Each instant drawn three times, as Resolume draws
> it for its preview, its output and its thumbnails, gives the same page and the same picture as
> drawn once. Twelve deliberate faults are shown to make those checks fail, and all 13 controls
> are shown to change the picture. On macOS, Resolume has **only driven v0.1.1 through Arena's
> REST API**: it loads in Arena 7.29, and its six presets are listed, each recalls exactly, and
> each was drawn there as a still on a test picture, never watched moving. The fleet's own test
> host, `oxbow`, has run it too. v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.
> On Windows, a build of v0.1.0 loads, registers and renders in Resolume Arena 7.27.1, with every
> control matching what the plugin declares (the fleet's Arena gate, 9 of 9 checks). That was on
> software rendering (win-lab, Mesa llvmpipe, no GPU), so it says nothing about a GPU or about
> speed. Eight controls were shown moving the picture there. Resolution, Coding, Bursts, Baud,
> Concealment and Header were inconclusive, because in Live mode every frame is a new page with
> new bit errors, so the picture never sits still long enough to measure them against. The
> harness's sweep shows all 13 changing the picture.
> Try it on a spare layer before you put it in a show.
>
> This codebase was created with AI assistance, directed and reviewed by a human author.

---

## Installing

Every download has one effect in it, **SW Fax**. Drop it into Resolume's effects folder and
restart Resolume:

```
macOS    ~/Documents/Resolume Arena/Extra Effects/
Windows  %USERPROFILE%\Documents\Resolume Arena\Extra Effects\
```

Avenue has the same layout under its own folder name. The effect then turns up in the effects
browser as **SW Fax**. From v0.1.1 it also brings six presets for Resolume's own preset menu,
with nothing more to install: see Presets in Resolume's preset menu, below.

The macOS download is a universal build (Apple silicon and Intel), as a `.dmg` or a `.zip`.
It's Developer ID-signed and notarised, so the bundle just loads. The Windows download is an
x64 installer or a `.zip`. It isn't code-signed, so the installer trips SmartScreen once:
**More info** → **Run anyway**.

---

## A fax does not send pixels

A Group 3 fax scans the page one line at a time, 1728 picture elements (pels) across 215 mm,
and each pel is black or white. It doesn't send them, though. It sends **run lengths**: how many
white pels, then how many black, then white, as variable-length codes from a table in the
standard (the Modified Huffman code, MH), and it ends every line with an EOL, eleven zeros and a
one, which no valid data ever contains.

In **MR** (Modified READ), most lines are sent as the **differences from the line above**:
where each edge moved, by a pel or two, or a run coded afresh. That's far cheaper, but a line
can only be decoded if the line above was, so every K lines one is sent plainly, as in MH, to
let an error die out.

So the plugin puts each frame through the real thing, and the look falls out of it:

- **A bit error desynchronises the rest of its line.** The receiver reads the wrong code lengths
  from the error on, so the damage runs from the error to the right edge and stops there,
  because the next line starts at the next EOL, which the receiver finds before it decodes
  anything.
- **In MR the damage runs down**, because each following line is decoded against a spoilt line
  above, until the next one-dimensional line: at most K lines, where T.4 sets K to 2 at standard
  resolution, 4 at fine and 8 at superfine. K doubles as the lines halve, so a wedge is always
  about the same height on screen, two or three lines of a 1080-line frame, and at full frame it
  reads as a thicker streak rather than a wedge.
- **Concealment.** A receiver that can tell a line is bad (a code that isn't in the table, a line
  that doesn't come to 1728 pels, anything but fill before the EOL) prints the line above in its
  place, and in MR every line after it until the next one-dimensional line, because their
  reference is spoilt. That repeated line is the familiar fax glitch.
- **Standard resolution is squashed.** 8 pels a millimetre across but only 3.85 lines a
  millimetre down, so every line is twice as tall as a pel is wide. Fine is 7.7 lines, superfine
  15.4.
- **A page takes time to send**, and white paper is cheap. In Page mode the page arrives line by
  line at the line rate, quick over blank paper and slow over detail, and never faster than the
  10 ms a scan line has to take at the least.

---

## Start here

Put SW Fax on a layer with a clip that has **a subject on transparency**, like the bundled demo
clips with the tank, the dancers, the astronaut, the rings and the metal sphere. Transparent areas
scan as blank paper, so a subject on transparency prints as a picture on a sheet. Out of the box
you get Live mode (a whole new page every frame), the 8 × 8 halftone, MR at 14400 bit/s, a little
line noise with Repeat Line concealment, warm-grey thermal paper and the header line.

Then:

1. **Line Noise → 0.75, Concealment → Off, Coding → MH.** The line now flips about one bit in a
   thousand. Each error streaks from where it landed to the right edge, and only that line. Turn
   **Halftone** off to see the streaks as clean lines on a bold picture.
2. **Concealment → Repeat Line.** The streaks become copies of the line above: vertical stretches.
3. **Resolution → Fine, then Superfine.** The lines halve, then halve again, and the halftone gets
   finer vertically. (Superfine halftone isn't real-time: see Performance.)
4. **Mode → Page, Halftone off.** Now the frame is captured and sent. It arrives from the top at
   14400 bit/s over the last page, about five seconds for a bold picture on white, and then the
   next page begins. **Baud → 2400** and the picture's lines take six times as long; the blank paper barely
   slows, because at 14400 a blank line is already held to the 10 ms minimum.
5. **Fit → A4 Letterbox**, and **Paper → Plain**, for a white A4 sheet on the desk.

**Full-frame dark clips print nearly black.** A plain threshold of 0.5 prints most of a dark clip
solid, and the halftone only helps as far as the clip has mid-tones. Lower **Threshold**, or put a
brightness or levels effect **ahead** of this one.

Every slider is declared to the host as 0 to 1. The value each position stands for is given with
each control below.

---

## The Scan group

**Fit**: **Frame**, **A4 Crop** or **A4 Letterbox**; Frame by default. How the frame lands on
the page. **Frame**: the page is the frame, 1728 pels across its width and as many lines as its
aspect gives (466 standard lines for 16:9). **A4 Crop** and **A4 Letterbox** put the frame on a
whole A4 sheet (1143 lines at standard, 2287 fine, 4574 superfine), cropped to fill it or
letterboxed inside it, and show the sheet whole, centred on a black desk.

**Resolution**: **Standard**, **Fine** or **Superfine**; Standard by default. 3.85, 7.7 or 15.4
lines a millimetre, against 8 pels a millimetre across. It also sets MR's K: 2, 4 or 8. A finer
page has more lines, so more bits, so it costs more CPU and takes longer in Page mode.

**Threshold**: 0 to 1, default 0.5. A pel is black where the BT.709 luma of the source under it,
as it would look over white paper, is below this. Resolume hands an effect its picture with the
colour already multiplied by the alpha (premultiplied), and from v0.1.1 the scan reads it that way,
so the soft, partly transparent edge of a keyed clip prints as it would over paper. Before, it
read the picture as straight alpha and those edges printed with a dark fringe. An opaque clip
prints exactly as it did.

**Halftone**: on by default. Adds an 8 × 8 ordered dither (Bayer's matrix) to the threshold, as
fax photo modes did, so tones print as patterns of dots. A halftone page is far more expensive to
code than a thresholded one (about 2.2 million bits for a standard 16:9 page against about
90,000), which matters for the CPU cost and for Page mode.

## The Line group

**Coding**: **MH** or **MR**; MR by default. MH codes every line on its own, so an error damages
one line. MR codes most lines against the line above, with a one-dimensional line every K, so an
error can run down to the next one.

**Line Noise**: 0 to 1, default 0.4. 0 is a clean line. Above 0 it's a bit error rate of
10^(−6 + 4 × value): 1 in a million at the bottom of the slider, 4 in 100,000 at the default,
1 in a thousand at 0.75 and 1 in a hundred at the top. At the default, a standard halftone page
takes about ninety errors and a thresholded one about three. The error model is stated rather
than measured from any modem: independent bit errors, drawn from a hash of the page, the line and
the bit, so a still clip in Live mode gets new errors every frame.

**Bursts**: 0 to 1, default 0. At 0 each error flips one bit. Above 0 each error event starts a
burst of up to 1 + round(63 × value) bits, each flipped with probability one half, as a line hit
drops out for a moment. The rate of events stays the bit error rate.

**Baud**: **2400**, **4800**, **9600** or **14400**; 14400 by default. The line rate. It only
acts in Page mode.

**Mode**: **Page** or **Live**; Live by default. **Live**: every instant of the composition is
a whole new page, coded, sent and decoded at once, so the picture moves and the errors change from
one frame to the next. Resolume draws each instant two or three times, for its preview, its output
and its thumbnails. From v0.1.1 the plugin codes the page once an instant and prints that page on
every draw, so the preview and the output show the same errors and the same page number, and the
header's page counter goes up once a frame. Before, every draw coded a page of its own: the
preview and the output disagreed, the counter ran two or three times fast, and the CPU cost was
paid on every draw. **Page**:
a frame is captured and sent at the baud rate, and line i appears when its EOL has arrived,
written over the last page from the top; when a page ends, the next frame is captured. A blank
standard page takes 4.66 s at 14400, a bold picture on white about five or six, and a halftone
photograph about two and a half minutes, so in Page mode turn Halftone off unless that's the
point.

For its first few frames the plugin runs on its own steady clock while it works out whether the
host counts time in seconds or milliseconds, then it switches to the host's clock. From v0.1.1 the
page in flight carries straight on across that switch. Before, it ended there, so in Page mode the
first page started again a few frames after you added the effect.

## The Receiver group

**Concealment**: **Off** or **Repeat Line**; Repeat Line by default. **Off** shows what was
decoded: the pels up to where the decoder failed, and the colour it was in at the failure on to
the right edge. **Repeat Line** prints the line above in place of a line it can tell is bad, and in
MR every line after it until the next one-dimensional line.

**Paper**: **Thermal** or **Plain**; Thermal by default. Thermal is a warm grey that never was
white, with a brown-black image; Plain is white paper and black toner. I picked the colours by
eye.

**Header**: on by default. The sending machine prints a header line into the top of the page
before it codes it (the time into the composition, `FROM: SW FAX`, `G3 T.4` and the page
number), so the header breaks on the line with everything else. No real sender or number appears.
A page sent before the plugin has worked out Resolume's clock (the first, and in Live the first
few) reads 00:00:00, the time since the effect was added.

**Mix**: 0 to 1, default 1. Blends the whole output with the source. The paper is opaque: at Mix
1 the output's alpha is 1 everywhere.

---

## Presets in Resolume's preset menu

From v0.1.1, Resolume's own preset menu, the dropdown at the top of the effect's panel, has six
presets for SW Fax. Fax has no Preset control of its own, so all six are Arena-only. Each sets all
eleven look controls: **Resolution**, **Threshold**, **Halftone**, **Coding**, **Line Noise**,
**Bursts**, **Baud**, **Mode**, **Concealment**, **Paper** and **Header** (on in every one).

- **Clean Office Fax**: the office machine on a good day. Plain paper, a clean line (Line Noise
  0), MR with Repeat Line, Halftone at threshold 0.5, Live. Every page arrives exactly as it was
  sent.
- **Thermal Streaks**: MH on thermal paper with heavy line noise (0.6, about one bit in 4,000) and
  Concealment off, so every error streaks from where it landed to the end of its line.
- **Bad Line Repeated**: heavier noise (0.7, about one bit in 1,600) in bursts (0.5, up to 33
  bits an error), MR with Repeat Line, so each bad line is filled from the one above: the
  familiar vertical stretches, lots of them.
- **Crackling Line**: full bursts (1, up to 64 bits an error) at Line Noise 0.55, MR and
  Concealment off. The errors are rarer than in Bad Line Repeated, but nothing hides them, and in
  MR each runs down to the next one-dimensional line.
- **Page Arriving**: Page mode at 9600 bit/s with Halftone off (threshold 0.45) and the default
  line noise, so a page arrives line by line from the top in about five or six seconds, and the
  next begins.
- **Bold Fine Print**: Fine resolution, a low threshold (0.35), no halftone, MH with Line Noise
  0.5 and some bursts (0.2), Concealment off, Live. A bold page at twice the lines, with the odd
  streak.

`presets/arena.json`, in the source, has the exact names and values; the Scan, Line and Receiver
sections above say what each value does. Five of the six are Live mode, and four of those use the
halftone, so they cost what the defaults cost (see Performance). None of them pairs **Superfine**
with **Halftone** in Live mode, and if you make your own, don't: that's about 31 ms of CPU a
frame, which isn't real-time.

There's nothing to install. The first time Arena or Avenue loads Fax, it writes them into
`Documents/Resolume Arena/Presets/Video Effects/SW Fax/` (Avenue's own folders in Avenue) before
Resolume reads that folder, so they're there on the first launch. Loaded anywhere but Resolume, it
writes nothing. They leave **Fit** (that's your framing: how the frame lands on the page or an A4
sheet), **Mix** and Arena's own Opacity alone. Fax only replaces a preset it wrote and you haven't
changed: edit one and yours stays, delete one and it stays gone. Delete the whole `SW Fax` folder
to get them all back, or set the environment variable `STOATWORKS_ARENA_PRESETS=off` to stop it
writing anything.

---

## How it works

1. **Scan** (GPU). For every pel of the page, the luma of the source pixels whose centres fall in
   its rectangle, over white paper (the premultiplied colour plus one minus the alpha),
   thresholded, with the dither if Halftone is on. Packed eight pels to a byte.
2. **Read-back.** 216 bytes a line, about 100 KB for a standard 16:9 page.
3. **The sending machine** (CPU). The header printed in, then T.4: MH, or MR with K from the
   resolution, fill up to the 10 ms minimum line time, EOLs, the MR tag bit, and RTC at the end.
4. **The line.** Each bit flipped where a hash of (page, line, bit) falls under the error rate.
5. **The receiving machine** (CPU). Every EOL found first, each line decoded from the stretch
   between two, bad lines flagged, concealed or shown as decoded. An error that happens to forge
   an EOL splits its line, and one that breaks an EOL merges two, so the page below moves by a
   line, as it did on paper.
6. **Print** (GPU). Each output pixel covers some pels of the received page; it's mixed from
   paper and ink by the exact area the black pels cover.

The code tables were typed in from the Recommendation by hand and are checked three ways: bit for
bit against two independent transcriptions (Go's `golang.org/x/image/ccitt` and pdfminer.six),
against the standard's code lengths, and by decoding the plugin's own MH and T.6 streams with Go's
CCITT decoder, which shares no code with the plugin. K is from T.4 (07/2003) §4.2.1.1.

---

## Performance

Measured by the offline harness on an M4 Max, best of three runs of 60 frames, `glFinish` both
sides, on a machine shared with other work. The CPU half (read-back, sending machine, line,
receiving machine) runs **on the render thread**:

| | 1280 × 720 | 1920 × 1080 | 3840 × 2160 |
| --- | --- | --- | --- |
| Defaults (Live, halftone) | 10.4 ms | 9.2 ms | 10.7 ms |
| Defaults, each frame drawn three times, as Resolume draws it (v0.1.1) | 8.3 ms | 8.5 ms | 9.4 ms |
| Live, Halftone off | 0.7 ms | 0.8 ms | 1.8 ms |
| Page, Halftone off, between pages | 0.03 ms | 0.04 ms | 0.06 ms |
| Live, superfine halftone | 32.2 ms | 31.9 ms | 32.7 ms |

At the defaults the fax costs about **9–10 ms a frame**, more than half of a 60 fps frame, and
nearly all of it is the coder and the decoder working through 2.2 million bits a page. That's
the price of coding a halftone page every frame; I kept the defaults because Resolume's clips
need the halftone to show their tones. **If the composition is busy, turn Halftone off**
(under 1 ms), or use Page mode, which pays the coding cost once a page. **Superfine halftone in
Live mode isn't real-time**: about 32 ms a frame, around 31 fps at best, so don't pair Superfine
with Halftone in Live mode. Page mode pays one CPU spike of the Live figure at the start of each
page.

Resolume draws each frame two or three times, for its preview, its output and its thumbnails.
Up to v0.1.0, Live mode coded a new page on every one of those draws, so inside Resolume it cost
two or three times the figure above: drawn three times, 24.7, 25.7 and 34.7 ms a frame at 720p,
1080p and 4K. From v0.1.1 it codes one page a frame and the other draws print that page, so
three draws cost about what one does (the second row, measured on the same day as those v0.1.0
figures; the other rows are v0.1.0's, and v0.1.1 measures the same). I still haven't timed
anything inside Resolume, or on Windows.

---

## If it looks wrong

**The picture is nearly all black.** The clip is dark and full-frame. Lower Threshold, or put a
brightness or levels effect ahead of this one.

**There are streaks to the right edge.** That's the line noise with Concealment off. Lower Line
Noise, or set Concealment to Repeat Line.

**Lines are repeated.** That's Repeat Line concealing bad lines. Lower Line Noise, or set it to 0
for a clean line.

**The picture is frozen, or updates from the top down slowly.** Mode is Page. Choose Live, or turn
Halftone off so a page takes seconds rather than minutes.

**The frame rate dropped.** Halftone at Superfine in Live mode isn't real-time; at the defaults
the CPU half is 9–10 ms a frame. Turn Halftone off or choose Standard.

**The picture is a narrow sheet in the middle of black.** Fit is A4 Letterbox or A4 Crop. Frame
uses the whole frame.

**The top of the picture is covered by text.** That's the header line. Turn Header off.

**The header's time reads 00:00:00.** That's the first page (in Live, the first few) after you
added the effect, sent before the plugin had worked out Resolume's clock. The pages after it read
the composition's time.

**The preview and the output show different errors, or the page number jumps by two or three.**
From v0.1.1 they shouldn't: Resolume draws each frame again for the preview, the output and a
thumbnail, and each draw used to code a page of its own. If you still see it, it's a bug worth
reporting, with the host and version.

**In Page mode the first page starts again a few frames in.** Fixed in v0.1.1: that was the
moment the plugin switched onto Resolume's clock.

**A keyed clip has a dark fringe round its edges.** Fixed in v0.1.1, which reads Resolume's
premultiplied picture as it is, so a soft edge fades into the paper as it would over a white
sheet.

**Resolume stalls for a moment when you add the effect.** From v0.1.1 it shouldn't: creating the
effect used to start a shell command to make the log folder, a few milliseconds' work, and now
takes microseconds. The very first time Arena or Avenue loads it, it also writes its presets.

**SW Fax isn't in the effects browser.** Check the folder under Installing, and that Resolume was
restarted.

**The effect does nothing at all.** A shader that won't compile looks just like that, and
the actual message is in the log:

```
macOS    ~/Library/Logs/fax/fax.YYYY-MM-DD.log
Windows  %LOCALAPPDATA%\fax\logs\fax.YYYY-MM-DD.log
```

From v0.1.1 the folder is made without starting a shell, so on macOS a quote in your home folder's
name no longer stops the log being written.

Before v0.1.1 the plugin also left some of Resolume's drawing state changed after it drew, and
blending, a scissor or a bound pixel buffer left on by the host could spoil the page or stop it
drawing at all. From v0.1.1 it sets its own state for its passes and gives Resolume's back
afterwards.

---

## Known limits

- **In Resolume, only driven through Arena's REST API.** On macOS, v0.1.1 loads in Arena 7.29 and
  its six presets are listed, recalled exactly and drawn as stills on a test picture; nobody has
  watched it moving in Arena's window. The v0.1.1 fixes are proven by the harness, not in
  Resolume. How the CPU half behaves inside a busy composition, and what the host's clock does
  over hours, are untested. v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.
- **The CPU half runs on the render thread.** At the defaults it's 9–10 ms a frame; superfine
  halftone in Live mode isn't real-time.
- **No Error Correction Mode.** Real Group 3 machines since the 1990s retransmit bad frames (T.30
  Annex A) and never streak. This is the fax of the 1980s.
- **The error model and the paper colours are stated, not measured**: independent bit errors or
  bursts from a hash rather than a recorded modem, and paper picked by eye. The minimum line time
  is fixed at 10 ms, one of T.30's values.
- **MR's wedge is about two or three lines of a 1080-line frame at every resolution**, because K
  doubles as the lines halve. The harness measures it; at full frame it's hard to tell from a
  streak.
- **Unarrived lines show the previous page** in Page mode, so a new page overwrites the last from
  the top, where a real receiver feeds new paper.
- **On a Mac I've only run it on Apple silicon** (an M4 Max, and CI's macOS runner), although
  the macOS build has an Intel slice in it.
- **No Preset control**: the six presets are only in Resolume's own menu. No OpenFX version.
- **There's a browser demo** at [fax-demo.stoatworks-labs.com](https://fax-demo.stoatworks-labs.com).
  It's a port to a web page rather than the plugin: the shaders run in WebGL2, and the coder, the
  line and the decoder are rewritten in JavaScript. Nothing checks that port on the page itself;
  in the repository, `demo/tools/check_port.sh` compares it bit for bit with the plugin's own C++
  on twelve test pages. The page is slower than the plugin and lists what it doesn't
  reproduce, v0.1.1's handling of repeated draws among them: while it's paused, moving a control
  codes a new page.

---

## About

The last group, **About**, has the plugin's name, version, licence and maker, and buttons that
open this user guide ([stoatworks-labs.com/software/fax/guide/](https://stoatworks-labs.com/software/fax/guide/)),
the project page, the source on GitHub and the support page in your browser.

## Reporting something

If something's broken or just odd, open an issue at
[github.com/stoatworks-labs/fax/issues](https://github.com/stoatworks-labs/fax/issues). A
screenshot, the Scan and Line settings, and the composition's resolution and frame rate are
usually enough. If the effect did nothing, attach the log.
