# fiche

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. Its behaviour is measured rather
> than asserted, by an offline harness that drives the plugin's own class in a headless GL
> context, with 28 negative controls and 13 one-character mutants that prove the checks can
> fail. In Resolume on macOS it's only been driven through Arena's REST API: v0.2.1 loads in
> Arena 7.29, and its six presets are listed, recalled exactly and drawn there as stills on a
> test picture, never watched moving. On Windows, a build of v0.1.0 loads, registers and
> renders in Resolume Arena 7.27.1 with all 39 host controls as declared, on software
> rendering; v0.2.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none. The full rundown is under [Status](#status).

Your clip on a microfiche card, browsed on a reader by somebody in a hurry, as an FFGL
effect for [Resolume](https://resolume.com) Arena and Avenue. Whip pans, crash zooms and a
focus knob that hunts before it settles: everything that made the library reading room
such a joy.

The [project page](https://stoatworks-labs.com/software/fiche/) has the downloads, the [user guide](https://stoatworks-labs.com/software/fiche/guide/) and the video.

![A crash zoom out to the top right corner of a microfiche card: the eye-readable header CARD 1 OF 1, a grid of frames each holding the clip, the clear glass of the reader beyond the card's edge, and the whole picture still smeared and soft from the zoom](docs/hero.png)

<sub>One frame, rendered by `mftest` (the offline harness) rather than captured from
Resolume. It's Resolume's bundled `IntoTheGlow_02` on the defaults, thirteen and a half
seconds in: the operator has zoomed out to travel to another frame, and the card's
corner, its header and the glass of the carrier beyond it are going past, smeared
by the move and soft from a zoom that doesn't hold focus.</sub>

<!-- downloads:start -->

## Download

**[v0.2.0](https://github.com/stoatworks-labs/fiche/releases/tag/v0.2.0)** — prebuilt for macOS and Windows. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`fiche-0.2.0-macos-universal.dmg`](https://github.com/stoatworks-labs/fiche/releases/download/v0.2.0/fiche-0.2.0-macos-universal.dmg) | 278 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`fiche-macos-universal.zip`](https://github.com/stoatworks-labs/fiche/releases/latest/download/fiche-macos-universal.zip) | 234 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`fiche-0.2.0-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/fiche/releases/download/v0.2.0/fiche-0.2.0-windows-x86_64-setup.exe) | 243 KB |
| x64 · .zip archive | [`fiche-windows-x86_64.zip`](https://github.com/stoatworks-labs/fiche/releases/latest/download/fiche-windows-x86_64.zip) | 135 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/fiche/releases](https://github.com/stoatworks-labs/fiche/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## The one idea

**A microfiche reader magnifies a hand.**

The screen shows about a centimetre of film at 24×, so every movement of the hand on
the carriage, every flick of the zoom and every turn of the focus knob shows up on the
screen twenty-four times over. A comfortable 50 mm a second for the hand is a metre a
second across the screen.

So the plugin is both the hand and the reader:

- **the hand** makes aimed movements that obey Fitts's law, follow a minimum-jerk
  profile, land a little short with a scatter in proportion to how far they went, and
  get corrected when they miss. It zooms out to travel and back in to read, and it
  hunts for focus, turning the knob past sharp, noticing a reaction time later and
  turning back slower;
- **the carriage** is a mass on the hand's grip, so a fast pan stopped hard overshoots
  and settles, against end stops at the card's edges;
- **the reader** is a projection lens of magnification M and f-number N whose blur
  circle is geometric optics, a zoom that doesn't hold focus, a card that isn't flat
  between its glass plates, a lamp, and a rear-projection screen with a hotspot and a
  grain of its own;
- **the film** is the clip printed in a grid of frames on silver, diazo or vesicular
  stock, with dust and scratches in its emulsion and a title in the header.

## What falls out

None of this is painted on. It's all the hand or the reader doing what they do:

- **Whip pans.** Magnification turns an ordinary hand movement into a smear across
  the screen. It's integrated over the exposure, so the faster the pan, the longer the
  smear.
- **Overshoot and correction.** A long move lands short or long by a few percent of
  itself, which at 24× is a good chunk of a frame, so the operator sees it and corrects
  with a second, smaller move. A carriage with play bounces when it stops.
- **Crash zooms.** To go a long way, the operator zooms out until the target's on
  screen, pans there (a wide view needs less precision, so the pan's quicker and
  rougher) and crashes back in. The zoom isn't parfocal, so the wide view is soft, and
  the magnification it lands on isn't quite the one it left.
- **The hunt.** On arrival the picture's soft, because the card is bowed and every
  frame sits at a slightly different height. The knob goes past sharp, back, past again
  by less, and stops. A higher magnification has a shallower depth of focus and hunts
  for longer, and a poor operator starts off the wrong way.
- **Soft corners.** The bow varies across the screen, so a picture that's sharp in the
  middle is never quite sharp at the edges.
- **The card itself.** Zoomed out, you get the grid of frames, the gutters, the header
  with its title, and beyond the card's edge nothing but the reader's bright glass.
  Dust and scratches ride with the card; the screen's grain and its hotspot stay put.
- **Or an endless page.** With `Layout` on Endless the header, the margins and the
  glass go. The grid of frames repeats for ever in every direction, the carriage has
  no end stops, and the operator goes to the nearest copy of each view, so it reads
  on to the right and down for as long as the clip plays. The bow, the dust and the
  filmed frames repeat with the tile, so the page has no seam, and a scratch runs its
  whole length, as it would on a roll of film.

With `Operator` on Manual, the hand is yours: `Position X/Y`, `Zoom` and `Focus`, still
going through the carriage's grip, the lens's blur and the screen.

[![Fiche — browsing a microfiche reader, for Resolume](docs/video-thumb.png)](https://www.youtube.com/watch?v=nHf3HR3aDns)

*[Watch it](https://www.youtube.com/watch?v=nHf3HR3aDns) (65 seconds): the defaults' operator
skimming and searching a card at 24×, the zoom pulled right out to the whole card, searching with
every long move a crash zoom, a poor focuser hunting on a badly bowed card at f/2, a loose
carriage bouncing under a fast hand, diazo blue and vesicular film, the step-and-repeat camera
filling a blank card in reading order, and a close-up at 40× with dust and scratches under a warm
lamp. It's all the plugin's own output. An FFGL plugin doesn't have a window to film, so the
footage comes from this repo's offline harness (`mftest --pipe`, driven by a cue sheet) rather
than a screen recording, and the clips are Resolume's bundled demo media.*

## Controls

| Group | |
| --- | --- |
| **Operator** | Operator (Auto, Manual), Browse (Reading, Skimming, Searching, Mixed), Dwell (0.1–10 s between acts), Sync (Free, Beat, 2 Beats, Bar — acts start on the host's beat), Hand Speed (Fitts's slope, 0.25 to 0.03 s/bit), Accuracy (the landing scatter, 25% to 1% of the distance), Crash Zoom (how often a long move zooms out to travel), Focus Skill (reaction time, how much each pass slows, the first turn's direction), Carriage Play (rigid, or a grip from 40 Hz down to 3 Hz), Jump (end the dwell now). |
| **View** | Zoom (2×–75×; in Auto, the magnification the operator reads at), Position X, Position Y, Focus (Manual: the hand, and the defocus at the screen's centre, ±1 mm). |
| **Fiche** | Layout (Card: the A6 card with its header, margins and the reader's glass beyond; Endless: the grid repeated for ever, no header and no edges), Columns, Rows (1–16 each), Gutter (0–3 mm), Content (Live: every frame the clip as it plays; Filmed: a step-and-repeat camera films the clip into the frames, one per Interval), Interval (0.05–10 s), Film (Ideal, Silver, Silver Negative, Diazo Blue, Diazo Black, Vesicular, Colour), Flatness (the card's bow, 0–0.5 mm), Dust, Scratches, Title (the header's text). |
| **Reader** | Aperture (f/2–f/16), Parfocal (how far the zoom throws the focus, 0–1 mm per doubling), Shutter (the exposure, as a share of the frame), Hotspot (the projection's cos⁴ falloff), Lamp (2000–6504 K), Screen Grain, Room Light. |
| **Output** | Seed, Mix. |

The defaults are somebody in a library reading room going through a card in a hurry:
a 14 × 7 card of the clip on silver film, read at 24× through an f/2.8 lens whose
zoom doesn't hold focus, the card bowed 0.3 mm between plates that don't close any
more, a carriage with some give in it, and an operator who skims and searches, zooms
out to travel more often than not, and isn't good at focusing.

## Presets in Resolume's preset menu

From v0.2.1, Resolume's own preset menu (the dropdown at the top of the effect's panel)
has six presets for SW Fiche. Fiche has no Preset control, so all six are Arena-only:

- **Library Rush**: somebody skimming fast and loose. Skimming, a 0.3 s dwell, a quick,
  inaccurate hand, a crash zoom on most long moves, a poor focuser, a loose carriage and a
  longer Shutter, so the smear runs further.
- **Archive Negative**: a worn card read in order under a warm lamp. Silver Negative film
  bowed 0.45 mm, heavy dust and scratches, a 3000 K lamp, a strong hotspot, more screen
  grain and room light, and a slower, steadier operator than the defaults'.
- **Diazo Blue**: the film look only. Diazo Blue stock on a flatter, cleaner card (a
  0.15 mm bow, a little dust and scratching) under a cold, white lamp (6504 K), with a
  gentle hotspot. It leaves the operator, Zoom and the lens as they are.
- **Careful Reader**: reads in order, on the bar, at 30×. A slow, accurate hand, no crash
  zooms, a good focuser, a tight carriage, the lens stopped down to f/5.6 on a nearly
  parfocal zoom, and a short Shutter.
- **Crash-Zoom Search**: hunts across the card on the beat at 40×. Searching, a 0.2 s
  dwell, a fast, inaccurate hand, a crash zoom on every long move, a very poor focuser, the
  loosest carriage, wide open at f/2 on a zoom that throws focus as far as it goes, and the
  whole frame's Shutter.
- **Endless Page**: the defaults' operator on the endless page, at 16×. It switches Layout
  to Endless, so applying it to a card starts the operator again on a new page.

`presets/arena.json` has the exact names and values; the
[user guide](docs/USER-GUIDE.md) says what each control does.

There's nothing to install: the first time Arena or Avenue loads Fiche, it writes them
into `Documents/Resolume Arena/Presets/Video Effects/SW Fiche/` (Avenue's own folders in
Avenue) before Resolume reads that folder. Loaded anywhere but Resolume, it writes
nothing. No preset touches the framing (Position X, Position Y, Focus), the card
(Columns, Rows, Content, Interval, Seed), the Title, Mix or Arena's Opacity. Only Careful
Reader, Crash-Zoom Search and Endless Page set Zoom, and only Endless Page sets Layout.
Every preset but Diazo Blue sets Operator to Auto, which the operator's controls need, so
applying one in Manual hands the carriage back to the operator. Anything else a preset
doesn't give a value goes back to its default. Fiche only replaces a preset it wrote and
you haven't changed: edit one and yours stays, delete one and it stays gone. Delete the
`SW Fiche` folder to get them all back, or set `STOATWORKS_ARENA_PRESETS=off` to stop it
writing anything.

## Status

**v0.2.1, and still early days.** v0.2.0 came out on 11 October 2026 with `Layout` (the
endless page); v0.1.0, released on 9 October, didn't have it. v0.2.1 adds the presets
above, and:

- **Every view shows the same frame.** Resolume draws each moment two or three times, for
  its preview, its output and its thumbnails, and Fiche took every draw as a step of the
  reader. The later draws had no time in them, so no exposure to smear across: the motion
  smear vanished from most views, and a Manual carriage lost its give. A repeat now moves
  nothing, and a control moved while the clock is stopped still redraws at once.
- **No jump a few frames after loading.** For its first few frames Fiche runs on its own
  clock while it works out whether the host counts in seconds or milliseconds. The frame
  it moved onto Resolume's clock leapt the operator a quarter of a second; it now steps by
  one of the host's frames.
- **It hands Resolume's drawing state back as it found it**, on load, on every frame and
  on unload. A GL error Resolume left pending, or a pixel-upload buffer it left bound, no
  longer stops it drawing.
- **Loading no longer runs a shell command.** Creating the effect ran one to make the log
  folder, 3.1 ms; it now takes microseconds (inside Resolume the first one also writes the
  presets above). The log is made with its first line, and works under a home folder with
  an apostrophe in its name.
- **Content Filmed costs less** on frames where the camera exposes nothing. The picture is
  the same.

**macOS, v0.2.1 in Resolume Arena 7.29**: Resolume has only driven it through its REST
API. It loads, and every one of the six presets is listed under SW Fiche and recalls
exactly the values `presets/arena.json` asks for, read back through the API. Each was
drawn there as a still on a test picture; none was watched moving, so the operator, and
the fixes above, are proven by the harness, not in Resolume.

### Measured offline, on macOS

`tools/verify.sh` passes on this Mac (Apple Silicon, macOS 26) against a fresh
universal Release build. It runs every check at two rasters, 1280×720 and 320×180,
and again on Apple's software renderer at 320×180, apart from `--instant`, `--clock` and
`--construct`, which are about the host rather than the driver and run on the GPU only.
Here's what it shows:

| check | result |
| --- | --- |
| `--identity` | Manual, one frame filling the screen, an Ideal film under a white lamp: worst \|out − clip\| **0.000314** (bound one half-float ULP, 0.000489), **0 of 2,764,800 bytes** differ at 720p |
| `--mips` | every texel of the clip's mip chain is the area average of its share of the level below, to **0.000487** (a half-float ULP), 10 levels at 720p |
| `--dark` | a black clip on clear film is **exactly 0** on every card pixel at 4×, 24× and 75× |
| `--magnify` | every frame and card edge lands where M × card mm × pixels per mm puts it, about the screen's centre, to **0.0001 px** at 3×, 6× and 11× |
| `--defocus` | a point δ out of focus is a disc of radius M²\|δ\| / (2N(M + 1)) on the screen, by its second moment, within **0.77%** at worst across 8 cases (12×–60×, f/2–f/2.8, ±0.4–1 mm, both rasters; bound 1%); it carries **0.996–1.0002** of the point's light |
| `--field` | on a bowed card, 18 points each come sharpest where the model's bow puts them: within **0.0003 mm** at 720p (bound 0.005), 0.0086 mm at 320 px (bound 0.03) |
| `--track` | 600 frames of an Auto operator (pans, corrections, crash zooms, the carriage up to 560 mm/s): the screen's centre, read off a coordinate clip, is the model's carriage to **0.018 mm** of card in every one of 587 frames (bound a half-float ULP per store and one for the filter), and not the hand, which the grip lags by up to 7 mm |
| `--carriage` | a hand step through a 3 Hz, ζ 0.2 grip: the model's carriage within **1.7e-11 mm** of an independent RK4 integration; overshoot **0.5245**, the textbook exp(−πζ/√(1−ζ²)) × the one-frame spread **0.5245**; the picture within 0.011 mm |
| `--shutter` | a constant-speed carriage smears an edge centred **exactly** on its mid-exposure position (0.000 px) and as long as the exposure's travel (24.03 px for 24, 48.00 for 48) |
| `--hunt` | reversals at δa + vτ past focus **exactly**, each pass **0.413** of the last's speed (the gain), stopped inside δa; the picture's blur against the knob's over 71 frames: worst **0.97%** (bound 2%) |
| `--stock` | all seven films' prints within **0.0005** of T = dense + (base − dense) f across a ramp; gutters at the unexposed density; the glass clear |
| `--screen` | the falloff within **5.5e-7** of cos⁴; the grain **identical** at two carriage positions; the dust the same picture 17 px over after the card moved 17 px, to 0.0008 |
| `--filmed` | after 20 and 70 frames at a 0.0731 s interval, **12 of 12** frames hold the clip frame the camera exposed into them, in reading order |
| `--sync` | at 117 BPM, 17 acts each starting within **5e-8 s** of a beat |
| `--endless` | the endless page's bow periodic with its tile to **2e-16 mm**; a black clip zoomed out at a tile's corner lights **0** pixels (no title, no glass; the card at the same zoom lights 482,490); across a tile's left/right seam, the picture with the carriage at the edge and the picture half a screen inside agree to **0.00023** (bound 0.0015: four float32 ULPs of the tile over a pixel), top/bottom to 0.00009 — the grid, the dust, the scratches and a 0.5 mm bow alike |
| `--fitts` | 1,590 pans over 900 s: durations a + b log2(D/W + 1) exactly; peak speed within **0.19%** of minimum jerk's 1.875 D/T; landing scatter **0.067 D** along (k 0.07) and **0.028 D** across (0.4 k), the same for short and long pans; **1,589 of 1,589** followed by a correction exactly when they missed |
| `--operator-law` | 1,500 s in each Browse mode: the carriage on the card and the lens in range throughout; Reading **1,910 of 1,910** steps to the next view; Searching's jumps uniform (chi-square 38.5 on 46 degrees of freedom); on the endless page **1,777 of 1,777** moves (Reading) and **1,371 of 1,371** (Mixed) go to the nearest copy of their view, the carriage running on **110** tiles from the first; a seed browses identically twice |
| `--resize`, `--state` | a new raster is a fresh card (**0 bytes** differ); the host's GL state comes back |
| `--instant` | from v0.2.1: every instant drawn three times, as Resolume draws it, is **to the bit** the instant drawn once, for the defaults' operator over 90 instants and for a Manual hand swept through a loose carriage at Shutter 1 and a filmed card over 60 each, at both rasters (v0.2.0: 89 of 90, 59 of 60 and 59 of 60 instants differed at 720p); paused, with Position X moved before each of 12 redraws, every redraw follows the control at once |
| `--clock` | from v0.2.1: Resolume's undeclared millisecond clock (from 88,113,550) and a seconds one, each drawn once and three times an instant: the unit settles at the 4th instant, the operator steps one host frame (to 1e-6 s) on every new instant, the frame it moves onto the host's clock included, and **not at all** on a repeat (v0.2.0: that frame was 0.233 s out, and the 8 repeats drawn before the unit settled each moved it) |
| `--glstate` | from v0.2.1: a host with its own GL state bound (program, vertex array, buffers, a pixel-upload buffer, framebuffers, textures on eight units, odd pixel-store settings, blend, depth, culling, scissor, colour mask, clear colour, and in one case a GL error left pending) gets every item back from InitGL, three frames and DeInitGL, live and filmed; no frame fails, and the picture is a default-state host's (exactly on the GPU, to 1e-5 on the software renderer). v0.2.0's InitGL leaked the vertex array, the array buffer, the unpack alignment and unit 3, and with a pixel-upload buffer bound or an error left pending, 3 of 3 frames failed |
| `--construct` | from v0.2.1: the first constructor in a process takes **12–18 µs** (bound 1 ms) and makes no folder; the log opens in InitGL, under a path with a quote and a space in it (v0.2.0: 3,132 µs, and no log under a quoted path) |
| repeat draws | from v0.2.1: 120 frames of the defaults' operator, and of a Manual hand swept through a loose carriage, drawn three times an instant are **byte-identical** to the same frames drawn once (v0.2.0: 1,166,442 and 11,055,360 of 27,648,000 bytes differed) |
| Arena presets | from v0.2.1: the preset XML compiled in is what `presets/arena.json` says (the preset kit's `build . --check`) |
| `--negative` | **28** deliberately wrong models, **28** caught |
| mutation | **13** one-character mutants of the shipped GLSL and C++, **13** caught |
| `tools/sweep.py` | all **34** controls measurably change the picture |
| shaders | all 6 compile through `glslc`, not merely through Apple's driver |
| the bundle | universal (`x86_64 arm64`), exports `plugMain`, ad-hoc signs; `oxbow` reports `SW Fiche` / `MF01` / `effect` and renders 120 frames through `plugMain` |

Render cost is GPU time by `GL_TIME_ELAPSED`, the median of 120 frames after a warm-up,
on a GPU shared with other work, measured on v0.2.1. At the defaults, with the operator
browsing, it's **1.32 ms** at 720p, **2.57 ms** at 1080p and **9.92 ms** at 4K; with every
pixel taking all 32 taps (a millimetre out of focus and panning), **1.58**, **3.10** and
**10.96 ms**; filming a frame every 0.05 s, **1.13**, **2.52** and **9.94 ms**. At 4K that's
more than half of a 60 fps frame. The taps scale with the pixels, and nothing trades taps
for resolution yet. These are macOS figures only.

### Not established

**In Resolume on macOS it's only been driven through Arena's REST API** (above): it
loads, and its presets list, recall and draw as stills. Everything in the table was
compiled, rendered and measured offline against the plugin's own class in a headless CGL
context, plus an `oxbow` load. I haven't tested how the 34 controls read in Arena's
inspector, the operator moving in Arena's own window, or how it feels to somebody who's
sat at an actual reader.

**Windows, in Resolume Arena 7.27.1** (win-lab, Mesa llvmpipe, no GPU, 2026-10-09): a
build of v0.1.0, from before `Layout` was added, loads from Extra Effects, registers as
`SW Fiche` / `MF01` / effect, all 39 host controls match the declaration in name, order,
type, range and default, it renders, and Arena's log stays clean. That's 9 of 9 of the
fleet gate's checks. 26 of the 32 controls it can move changed the picture (31 under a
precondition) and none read dead. The six that steer the operator over seconds (Hand
Speed, Accuracy, Crash Zoom, Focus Skill, Carriage Play and Parfocal) came out
inconclusive, because the gate compares single grabs and the Auto operator moves the
picture between them; `tools/sweep.py` proves all six on a fixed seed. Software
rendering tells you nothing about a GPU or about speed.
v0.2.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.

The laws the hand follows come from the motor-control literature (Fitts; Flash and
Hogan; Harris and Wolpert; Elliott, Helsen and Chua), but the constants are typical
ones rather than any one person's, and the hunt is a model of a person, not a
measurement of one. The film stocks' densities and dyes are typical too, not off a
datasheet. An actual reader's zoom covers about 2:1; this lens's 2×–75× is a stretch
on purpose, so a crash zoom can reach the whole card. There's a
[user guide](docs/USER-GUIDE.md) and a [browser demo](#browser-demo), but no OpenFX port.

## Build

You'll need CMake 3.15+, a C++17 compiler and the FFGL SDK submodule.

```bash
git clone --recursive https://github.com/stoatworks-labs/fiche
cd fiche
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
cmake --install build     # into ~/Documents/Resolume Arena/Extra Effects
```

macOS builds are universal (Apple Silicon + Intel) by default; add
`-DCMAKE_OSX_ARCHITECTURES=arm64` for a faster dev build. Windows needs GLEW via vcpkg.

## Building and testing

The offline harness renders the plugin's own class headless, on a synthetic 60 fps
clock:

```bash
./build/mftest --out /tmp/fiche.png --size 1920x1080 --frames 120   # the test card
./build/mftest --list                                             # every control, kind and default
./build/mftest --trace --frames 600                               # what the hand does, frame by frame
./build/mftest --defocus                                         # each claim, measured: one check per call,
./build/mftest --field                                           #   so run them one at a time
./build/mftest --track
./build/mftest --hunt
./build/mftest --instant                                          # three draws an instant = one, to the bit
./build/mftest --clock                                            # Resolume's clock, the hand-over, repeats
./build/mftest --glstate                                          # the host's GL state handed back
./build/mftest --construct                                        # the first constructor, in its own process
./build/mftest --track --repeat 3                                 # any check, each instant drawn three times
./build/mftest --negative                                         # and the checks can fail
./build/mftest --bench                                            # 720p through 4K
python3 tools/sweep.py                                            # no control is silently dead
tools/verify.sh                                                   # all of it, on a fresh universal build
```

Every check takes `--size`, so run it at 320×180 as well as whatever raster you care
about. Footage goes through the plugin's shaders with `--pipe`, in the fleet's frame
format:

```bash
ffmpeg -i in.mov -vf fps=60 -f rawvideo -pix_fmt rgba -s 1920x1080 - \
  | ./build/mftest --pipe --size 1920x1080 --script cues.txt \
  | ffmpeg -f rawvideo -pix_fmt rgba -s 1920x1080 -r 60 -i - out.mp4
```

The presets in Resolume's menu are written by hand in `presets/arena.json`.
`arena_presets.py build .`, from the fleet's preset kit
(stoatworks-backend/resolume-presets), turns that into the XML under `presets/arena/`,
which is committed and compiled into the plugin, and `tools/verify.sh` checks it is
current.

See [`CLAUDE.md`](CLAUDE.md) for the full command reference and
[`AGENTS.md`](AGENTS.md) for the model and the traps.

## Browser demo

**<https://fiche-demo.stoatworks-labs.com/>** runs the plugin itself rather than a port:
`source/Fiche.cpp` and everything it calls (the hand, the reader, the title font, the
parameter table), with the FFGL SDK classes it uses, compiled unmodified to WebAssembly
by `demo/tools/build-wasm.sh` (emscripten) and drawing with its own GLSL in WebGL2. The
panel is read back from the plugin's own declarations. The page plays host: it sends
no beat (Sync keeps the plugin's own 120 BPM), its clock is the browser's, the clip is
generated in the page, and six GL entry points are translated for WebGL2
(`demo/wasm/gl_shim.cpp`). I compared it once with `mftest --pipe` on the same frames,
in Manual, over ten seconds of the Auto operator and on the filmed card, and it agreed
to one level in all but one pixel. `tools/verify.sh` fails if `demo/shaders.js` or any
input of the `.wasm` has drifted from `source/`. It's still a demo, not the plugin, and
the page lists everything it doesn't reproduce.

<!-- attributions:start -->
This project is built on other people's work — see [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
<!-- attributions:end -->

## Licence

MIT — see [LICENSE](LICENSE).
