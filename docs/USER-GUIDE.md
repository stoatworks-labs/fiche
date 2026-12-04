# Fiche user guide

Fiche is an FFGL effect for [Resolume](https://resolume.com) Arena and Avenue that prints your
clip in a grid of frames on a microfiche card, puts the card in a reader and sits a person at it to
browse, with a hand on the carriage, a zoom lever and a focus knob.

Nothing's keyframed or drawn on. The whip pans, the overshoot and the correction, the crash zooms
that lose focus and the hunt for it afterwards are all just what that hand does, seen through a
lens that magnifies everything it does twenty-four times. If you've ever been sent down to the
library basement to find something on fiche, you'll recognise the operator.

![A crash zoom out to the top right corner of a microfiche card: the eye-readable header CARD 1 OF 1, a grid of frames each holding the clip, the clear glass of the reader beyond the card's edge, and the whole picture still smeared and soft from the zoom](hero.png)

*Resolume's bundled IntoTheGlow_02 through the plugin on its defaults, rendered by the offline
harness rather than captured from Resolume. Thirteen and a half seconds in, the operator has
zoomed out to travel to another frame: the card's corner, its header and the glass beyond its
edge are going past, smeared by the move and soft from a zoom that doesn't hold focus.*

> **Before you rely on this:** this is **v0.2.1**, and it's still early days. The reader and the
> hand are measured rather than asserted, by a harness that drives the plugin's own class: a
> perfect reader showing one frame gives back the clip; a point out of focus becomes a uniform
> disc of the radius geometric optics gives, to under 1%, and keeps its light; the card's bow,
> read back out of the picture, is the model's to 0.0003 mm; the picture is where the hand model
> puts the carriage, frame by frame, through pans, corrections and crash zooms; every pan's
> duration is Fitts's law and its profile minimum jerk; and the hunt turns where a reaction time
> puts it, with the picture's blur following the knob. All 34 controls measurably change the
> picture.
> On macOS, Resolume has only driven v0.2.1 through Arena's REST API: it loads in Arena 7.29, and
> its six presets are listed, each recalls exactly, and each was drawn there as a still on a test
> picture, never watched moving. The fleet's own test host, `oxbow`, has run it for 120 frames.
> On Windows, a build of v0.1.0 loads, registers and renders in Resolume Arena 7.27.1, with every
> control matching what the plugin declares. That was on software rendering, so it says nothing
> about a GPU. The six controls that steer the operator over seconds (Hand Speed, Accuracy, Crash
> Zoom, Focus Skill, Carriage Play, Parfocal) couldn't be shown moving there, because the operator
> moves the picture between the test's grabs. v0.2.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.
> **Layout** (the endless page) came in v0.2.0. It's measured offline like everything else, but
> the Windows run above was of v0.1.0, before Layout existed, so the only Resolume to have shown
> it is Arena 7.29 on macOS, as a still (the Endless Page preset).
> Try it on a spare layer before you put it in a show.
>
> This codebase was created with AI assistance, directed and reviewed by a human author.

---

## Installing

Every download carries one effect, **SW Fiche**. Drop it into Resolume's effects folder and
restart Resolume:

```
macOS    ~/Documents/Resolume Arena/Extra Effects/
Windows  %USERPROFILE%\Documents\Resolume Arena\Extra Effects\
```

Avenue uses the same layout under its own folder name. The effect then shows up in the effects
browser as **SW Fiche**.

The macOS download is a universal build (Apple silicon and Intel), as a `.dmg` or a `.zip`. It's
**Developer ID-signed and notarised**, so the bundle just loads. The Windows download is an x64
installer or a `.zip`. It isn't code-signed, so the installer trips SmartScreen once:
**More info** → **Run anyway**.

---

## A reader magnifies a hand

A microfiche is a card of film about the size of a postcard, holding a grid of tiny pages. A
reader projects a centimetre or so of it onto a screen, magnified twenty-odd times. To browse it,
you slide the card around on a carriage under the lens, zoom out to find your place, zoom back
in, and turn a knob until the page is sharp.

Everything you do with your hands turns up on the screen multiplied by the magnification. A
comfortable 50 mm a second on the carriage is more than a metre a second across the screen.
That's where the look comes from, so Fiche models the hand and the reader, and the picture is
the light through both:

| what you see | what causes it | group |
| --- | --- | --- |
| whip pans: the picture tearing past in a smear | an ordinary hand movement, magnified, during the exposure | Operator, Reader |
| landing short, then a small correction | aimed movements miss in proportion to how far they went | Operator |
| a bounce when a fast pan stops | the carriage is a mass on the hand's grip | Operator |
| crash zooms that land soft | zooming out to travel, on a zoom that does not hold focus | Operator, Reader |
| the hunt: past sharp, back, past again by less | a hand turning a knob, with a reaction time | Operator |
| soft corners, and every frame at its own focus | the card is not flat between its glass plates | Fiche |
| the grid, the gutters, the header, the glass beyond | the card itself, zoomed out | Fiche |
| dust and scratches that move with the picture | they are in the film | Fiche |
| a brighter middle, a grainy screen | the projection and the rear-projection screen | Reader |

It never looks the same on two different clips, because it's a person browsing *your* picture.

---

## Start here

Put SW Fiche on a layer with something in it and leave every control where it is. The defaults
are somebody in a library reading room going through a card in a hurry: the clip printed fourteen
frames across and seven down on silver film, read at 24× through an f/2.8 lens whose zoom doesn't
hold focus, the card bowed 0.3 mm between plates that don't close any more, a carriage with some
give in it, and an operator who skims and searches, zooms out to travel more often than not, and
isn't good at focusing.

Then, in this order:

1. **Operator** to **Manual**, and **Zoom** right down. That's the whole card: the grid of
   frames, the header with its title, and beyond the edge of the card the reader's bright glass.
   Bring **Zoom** back up, and move **Position X** and **Position Y**: the hand is now yours, but
   it still goes through the carriage, so a fast move bounces. **Focus** turns the knob.
2. **Operator** back to **Auto**. **Browse** on **Reading** goes through the frames in order, one
   view at a time; **Searching** jumps anywhere on the card. **Dwell** is how long the operator
   looks at each one before moving on.
3. **Crash Zoom** to 1: every long move zooms out first. At 0 the operator pans the whole way at
   reading magnification, which is a much longer whip.
4. **Focus Skill** to 0, then to 1. A poor operator starts the wrong way, reacts late and
   overshoots far; a good one turns straight to sharp. **Flatness** to 0 and **Parfocal** to 0
   take away the reasons to hunt at all.
5. **Film** to **Diazo Blue**, **Silver Negative** and **Vesicular**: the duplicating films a
   library actually had. **Lamp** down warms the whole screen.
6. **Sync** to **Beat**. Every act (a pan, a zoom out, a jump) now starts on a beat of the
   host's clock. **Jump** ends the current dwell at once; map it to a pad.
7. **Layout** to **Endless**. The header, the margins and the glass go, and the grid of frames
   runs on for ever in every direction: the operator never meets an edge, and reading carries on
   to the right and down for as long as the clip plays.

**The magnification is the multiplier.** **Zoom** sets how closely the operator reads. Raise it
and every movement gets faster on screen, the depth of focus gets shallower and the hunt gets
longer; lower it and everything calms down. It's the first control to reach for.

---

## Time comes from the host

The hand runs on the host's clock. Every movement, every dwell and every reaction time is in
seconds of the composition rather than frames, so the look is the same at 30 and 60 fps. A stall
or a jump on the transport moves the hand on by a quarter of a second at most.

For the first few frames after it loads, the plugin runs on its own steady clock while it works
out whether the host counts time in seconds or milliseconds, then it switches to the host's. From
v0.2.1 that switch moves the operator on by exactly one of the host's frames. Before, four or five
frames after you added the effect, the operator leapt a quarter of a second in one frame, smeared
across it.

Resolume draws each frame more than once, for its preview, its output and its thumbnails, at the
same moment. From v0.2.1 only the first draw of a moment moves the operator; the others show the
same picture, smear and all. Before, each draw was a step of its own, and the later ones had no
time in them, so no exposure to smear across: the motion smear was missing from most views, and a
Manual carriage snapped onto Position X and Y with none of its give. While the host's clock is
stopped, a redraw keeps the frame it stopped on, and a control you move still redraws at once,
with no time passing (so without a smear).

Everything random is seeded: where the operator goes next, how far each landing misses, which way
the first turn of the knob goes, the card's bow, the dust and the scratches. The same **Seed**
with the same controls browses the card the same way every time, from the moment the effect is
loaded.

**Sync** takes the host's beat. Resolume tells every effect where it is in the bar, and an act
starts exactly on the beat, placed inside the frame the beat fell in. A host that sends no beat
gets a steady 120 BPM of the plugin's own, so Sync is never dead.

---

## The Operator group

These act only while **Operator** is on **Auto**, except Carriage Play, which acts on your hand
in Manual too.

**Operator** — **Auto** browses the card by itself. **Manual** hands the carriage, the zoom and
the knob to the View group.

**Browse** — what the operator goes to next. **Reading**: the next view in reading order. A frame
wider or taller than the screen at the reading magnification is read in screen-sized views, left
to right, top to bottom. **Skimming**: a few views on, usually one or two. **Searching**: any
other view on the card, every one equally likely. **Mixed** (the default): all three, mostly
skimming and searching. On an endless page every view is there once per tile, and the operator
goes to the copy nearest it: reading runs on past the end of a row instead of going back, and a
search never travels more than half a tile.

**Dwell** — how long the operator looks at a view, on average, before the next act: 0.1 s to
10 s. The actual dwell varies around it, sometimes much shorter, sometimes longer.

**Sync** — **Free**, or start each act on the host's **Beat**, every **2 Beats** or once a
**Bar**. The dwell then lasts until the first such beat at least 0.15 s after the view settled.

**Hand Speed** — how quickly the hand moves. Every pan lasts 0.08 s plus a time that grows with
the logarithm of the distance over the target's size (Fitts's law); this sets that slope, from a
slow, careful hand to a very quick one.

**Accuracy** — how close a pan lands. A movement lands a little short on average and scatters
around that by a share of the distance it went: from 25% at the left of the slider to 1% at the
right. A landing that misses the target is corrected by a second, smaller movement after a
reaction time, up to four times.

**Crash Zoom** — how often a long move zooms out first. Any move longer than one and a half frames
zooms out (with this probability) far enough to see where it's going, pans there (quicker and
rougher, since a wide view needs less precision) and zooms back in. The zoom isn't quite exact
on the way back, and it isn't parfocal, so the arrival is soft.

**Focus Skill** — the person at the knob. Higher skill means a shorter reaction time (0.22 s down
to 0.12 s), a slower second pass so it settles sooner, and a first turn that goes the right way
more often (50% of the time at 0, 95% at 1). The knob starts fast in proportion to how far out of
focus the view arrived.

**Carriage Play** — how loosely the carriage follows the hand. 0 is rigid: the picture goes
exactly where the hand does. Above that the carriage is a mass on a spring, from a stiff 40 Hz to
a loose 3 Hz and less and less damped, so a fast pan stopped hard overshoots and settles. The
carriage has end stops at the card's edges; an endless page has none.

**Jump** — ends the current dwell now: the next act starts this frame.

---

## The View group

**Zoom** — the magnification, 2× to 75× (24× by default). In **Auto** it's the magnification the
operator reads at; the crash zooms go out from it and come back to it. In **Manual** it's the
lens.

**Position X**, **Position Y** — Manual only: the point on the card under the centre of the
screen, from one edge of the card to the other. The carriage follows through its grip. On an
endless page they run across one tile of the page, the one nearest the carriage when you took
over, so switching to Manual doesn't send it back to where it started.

**Focus** — Manual only: the knob, as the defocus at the centre of the screen, ±1 mm of the
card's height. The middle (0) is sharp at the centre; the bowed card still leaves the rest of the
screen a little out.

---

## The Fiche group

**Layout** — **Card** (the default): an A6 card, with the header and its title across the top,
clear margins round the grid, and the reader's bright glass beyond its edges. **Endless**: the
grid of frames with no header and no margins, repeated for ever in every direction, so the page
has no edges at all and the carriage no end stops. The frames keep the size they have on the
card. One tile of the page (Columns × Rows frames) repeats, and everything on it repeats with
it: the bow, the dust and, with Content Filmed, the frames the camera has filled, so there's no
seam anywhere.

**Columns**, **Rows** — the grid of frames, 1 to 16 each (14 × 7 by default, after the
computer-output layout). The card is 148 mm wide, A6, and its height follows the grid. Each frame
has the clip's aspect. On an endless page they are the tile that repeats.

**Gutter** — the space between frames, 0 to 3 mm of card.

**Content** — **Live**: every frame on the card is the clip as it plays. **Filmed**: a
step-and-repeat camera films the clip into the frames one at a time, every **Interval**, in
reading order, and goes round again; frames it hasn't reached yet are blank film. Filmed starts
blank, so a fresh instance shows one frame of picture until the camera has been round.

**Interval** — Filmed only: the time between the camera's exposures, 0.05 s to 10 s.

**Film** — the stock the card is printed on. **Ideal**: a perfect, colourless print. **Silver**:
black-and-white silver halide, the master's film. **Silver Negative**: the same, light for dark,
so clear gutters and a black picture of a white page. **Diazo Blue** and **Diazo Black**: the dye
duplicates libraries handed out, a blue-violet dye or a near-neutral one on a clear base.
**Vesicular**: a tan film whose image scatters light out of the lens rather than absorbing it, so
its blacks are soft. **Colour**: a colour print on a slightly warm base.
Unexposed film (the gutters and margins, and frames not yet filmed) is dark on a positive card
and clear on a negative one.

**Flatness** — how far the card bows between the reader's glass plates, up to 0.5 mm. Every frame
then comes to focus at its own height, and no view is quite sharp corner to corner. At 0 the card
is flat.

**Dust** — specks of dust in the emulsion, up to 150 per square centimetre. They're on the film,
so they move, magnify and blur with the picture.

**Scratches** — clear scratches through the emulsion along the card, the way it slides into the
reader. On an endless page a scratch runs the page's whole length, as on a roll of film.

**Title** — the eye-readable header across the top of the card, up to 40 characters in a dot-matrix
face: capitals, digits and a little punctuation (`- . , : / # ( ) ' & + ! ? =`). Lower case is
shown as capitals; anything else is a space. Visible whenever the header is in view. Card only:
an endless page has no header.

---

## The Reader group

**Aperture** — the lens's f-number, f/2 to f/16. A wider aperture (smaller number) gives a
shallower depth of focus, bigger blur and a longer hunt.

**Parfocal** — how far a change of zoom throws the focus: 0 is a perfect parfocal zoom, 1 throws
it 1 mm for every doubling of magnification. Acts through the operator's zooms, so it does nothing
in Manual, where Focus is measured from best focus.

**Shutter** — how much of each frame the picture is integrated over, as a share of the frame: 0 is
a sharp instant, 1 the whole frame. A fast pan smears in proportion. Only visible while something
is moving.

**Hotspot** — how much brighter the middle of the screen is than its edges: the projection's
falloff. 0 is an even screen.

**Lamp** — the lamp's colour temperature, 2000 K (a dim, orange bulb) to 6504 K (white).

**Screen Grain** — the rear-projection screen's own grain. It's on the screen, so it stays put
while the card moves under it.

**Room Light** — light from the room washing out the screen, lifting the blacks.

---

## The Output group

**Seed** — what the operator does and where, the card's bow, the dust and the scratches. The same
seed browses the same way every time.

**Mix** — the reader over the clip. A screen is opaque, so the output's alpha goes to 1 as Mix goes
up.

---

## Presets in Resolume's preset menu

From v0.2.1, Resolume's own preset menu, the dropdown at the top of the effect's panel, has six
presets for SW Fiche. Fiche has no Preset control of its own, so all six are Arena-only:

- **Library Rush**: somebody skimming fast and loose. **Browse** on Skimming, a 0.3 s **Dwell**,
  a quick, inaccurate hand, a crash zoom on most long moves, a poor focuser, a loose carriage
  (about 6 Hz) and **Shutter** at 0.8, so every pan smears further. The film and the rest of the
  reader go back to the defaults.
- **Archive Negative**: a worn card read in order under a warm lamp. **Silver Negative** film
  bowed 0.45 mm, heavy dust and scratches, a 3000 K **Lamp**, a strong hotspot, more screen grain
  and room light. The operator reads (**Reading**), dwells 1.5 s, moves a slower hand, crash-zooms
  less and focuses better than the defaults' one.
- **Diazo Blue**: the film look only. **Diazo Blue** stock on a flatter, cleaner card (a 0.15 mm
  bow, a little dust and scratching) under a cold, white lamp (6504 K), with a gentle hotspot,
  light grain and little room light. It leaves the operator, **Zoom** and the lens (**Aperture**,
  **Parfocal**, **Shutter**) as they are, so it goes on top of any of the others.
- **Careful Reader**: reads in order on the bar (**Sync** on Bar) at 30×, with a 2 s dwell. A
  slow, accurate hand, no crash zooms, a good focuser, a tight carriage, the lens stopped down to
  f/5.6 on a nearly parfocal zoom, and a short Shutter.
- **Crash-Zoom Search**: hunts across the card on the beat at 40×. **Searching**, **Sync** on
  Beat, a 0.2 s dwell, a fast, inaccurate hand, a crash zoom on every long move, a very poor
  focuser, the loosest carriage, wide open at f/2 on a zoom that throws focus as far as it goes,
  and the whole frame's Shutter. The hunt is long.
- **Endless Page**: the defaults' operator on the endless page, at 16×. It switches **Layout**
  to Endless, so applying it to a card starts the operator again on a new page.

`presets/arena.json`, in the source, has the exact names and values; the groups above say what
each value does.

There's nothing to install. The first time Arena or Avenue loads Fiche, it writes them into
`Documents/Resolume Arena/Presets/Video Effects/SW Fiche/` (Avenue's own folders in Avenue)
before Resolume reads that folder, so they're there on the first launch. Loaded anywhere but
Resolume, it writes nothing.

They leave the framing (**Position X**, **Position Y**, **Focus**), the card (**Columns**,
**Rows**, **Content**, **Interval**, **Seed**), the **Title**, **Mix** and Arena's own Opacity
alone. Only Careful Reader, Crash-Zoom Search and Endless Page set **Zoom**; the other three keep
yours. Only Endless Page sets **Layout**. Every preset but Diazo Blue sets **Operator** to Auto,
which the operator's controls need, so applying one in Manual hands the carriage back to the
operator. Anything else a preset doesn't give a value goes back to its default: **Gutter**, for
one, goes back to 0.8 mm in all six, and a change to the card's layout or gutter starts the
operator again, as it does when you move those controls by hand.

Fiche only replaces a preset it wrote and you haven't changed: edit one and yours stays, delete
one and it stays gone. Delete the whole `SW Fiche` folder to get them all back, or set the
environment variable `STOATWORKS_ARENA_PRESETS=off` to stop it writing anything.

---

## How it works

Every frame:

1. **The hand.** On the CPU, the operator is advanced by the host's frame time in millisecond
   steps: its plan of pans, zooms and turns of the knob, the carriage on its grip, and a quarter of
   a second of history. It moves on once a moment, however many times Resolume draws it.
2. **The clip.** The clip is copied in linear light (so every average after it adds light, as a
   lens does) and a mip chain is built by area averaging. With Content Filmed, only on the frames
   the camera exposes.
3. **The camera** (Filmed only). When the Interval comes round, the clip is exposed into the next
   frame of a stored card.
4. **The screen.** For every pixel, the reader is integrated over the exposure: 17 snapshots of
   the carriage, the magnification and the knob across the Shutter. Each pixel takes 1 to 32 taps,
   spread evenly across both the exposure's time and the lens's aperture, each tap through the
   card (the frame it lands on, the clip at a footprint the size of the tap spacing, the film's
   print, the dust and scratches, or the glass off the card), and then the lamp, the falloff, the
   screen's grain and the room.

A pixel at rest and in focus takes one tap; one moving fast or far out of focus takes up to 32.
With Ideal film, a white lamp, no falloff, grain, room light, dust or scratches, and one frame
filling the screen in focus, the reader gives the clip back.

---

## Performance

Measured on v0.2.1 by the offline harness on a Mac (Apple silicon), GPU time per frame, median of
120 frames after a warm-up, on a GPU shared with other work:

| | defaults, browsing | every pixel at 32 taps | filming every 0.05 s |
| --- | --- | --- | --- |
| 1280×720 | 1.32 ms | 1.58 ms | 1.13 ms |
| 1920×1080 | 2.57 ms | 3.10 ms | 2.52 ms |
| 3840×2160 | 9.92 ms | 10.96 ms | 9.94 ms |

At 1080p that's about 15% of a 60 fps frame. **At 4K it's more than half**: the taps scale with
the pixels, and nothing trades taps for resolution yet. Filmed keeps the card in up to 256 MB of
video memory, so each stored frame is smaller than the clip on a big grid at 4K. From v0.2.1 a
filmed card skips copying the clip on the frames where the camera exposes nothing (the screen
then reads only the card), so those frames cost less and look the same.

Nothing was timed inside Resolume, and nothing was timed on Windows.

---

## If it looks wrong

**It just sits there.** The operator is dwelling: Dwell may be long, or Sync may be waiting for a
bar. Press Jump. In Manual nothing moves unless you move it.

**Everything is soft, all the time.** Aperture wide open at a high Zoom gives a very thin depth of
focus, and Flatness at its top bows the card past what one view can hold. Stop down, flatten the
card or lower Zoom.

**It never hunts.** Flatness and Parfocal are both at 0, so every arrival is already sharp. Or Focus
Skill is at 1 and Zoom is low, where the depth of focus is deep enough to forgive most arrivals.

**Position X, Position Y or Focus do nothing.** They're Manual's. In Auto the operator has the
carriage and the knob.

**Shutter does nothing.** Nothing is moving: a still carriage looks the same however long the
exposure.

**Rows or Title seem to do nothing.** At reading magnification you see one frame, not the grid
or the header. Zoom out. On an endless page there's no header, so Title does nothing at all.

**The picture is orange or dark.** Lamp is low, or the film is a dense stock. Lamp at its top is
white.

**One frame of picture on a blank card.** Content is on Filmed: the camera fills a frame every
Interval. Shorten Interval, or switch to Live.

**The preview and the output don't match, or only one of them has the smear.** From v0.2.1 they
should match. Resolume draws the same moment again for the preview, the output and a thumbnail,
and each of those used to be a step of its own. If you still see it, it's a bug worth reporting,
with the host and version.

**A preset changed something you'd set.** A preset sets every control it doesn't leave alone,
to its own value or else to the default, Gutter included. See Presets in Resolume's preset menu
for what each one leaves.

**Resolume stalls for a moment when you add the effect.** From v0.2.1 it shouldn't: creating the
effect used to run a shell command, a few milliseconds' work, and now takes microseconds.

**The effect does nothing at all.** That's what a shader that won't compile looks like. Before
v0.2.1, a GL error Resolume left pending, or a pixel-upload buffer it left bound, could do the
same; from v0.2.1 neither stops it drawing. The actual error is in the log:

```
macOS    ~/Library/Logs/fiche/fiche.YYYY-MM-DD.log
Windows  %LOCALAPPDATA%\fiche\logs\fiche.YYYY-MM-DD.log
```

It records the GL vendor and version at load, and which shader failed if one did. Inside Resolume
it also records what the first instance did with the presets. From v0.2.1 the folder and the file
are made with the first line logged rather than when the effect is created, and on macOS an
apostrophe in your home folder's name no longer stops the log being written.

---

## Known limits

- **In Resolume on macOS it's only been driven through Arena's REST API**: v0.2.1 loads in
  Arena 7.29 and its presets are listed, recalled and drawn there as stills, but nobody has
  watched the operator move there, and how 34 controls in five groups read in the inspector is
  untested. On Windows the only host run is the fleet's automated gate in Arena 7.27.1, on
  software rendering, of v0.1.0. v0.2.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.
- **The laws are real; the person isn't.** Fitts's law, minimum-jerk movement, scatter in
  proportion to distance and corrective submovements come from the motor-control literature, but
  the constants are typical ones rather than any one person's, and the hunt's rule is a model of a
  person, not a measurement of one.
- **The lens is a stretch.** An actual reader's zoom covers about 2:1; this one runs 2× to 75× so
  a crash zoom can reach the whole card.
- **The films are typical**, not a datasheet's densities and dyes. Silver grain at high
  magnification and diazo's speckle aren't modelled.
- **The frames are the clip's shape** rather than an actual microfiche's portrait pages, because
  a widescreen clip letterboxed in a portrait page would waste the screen.
- **The endless page repeats one tile**, Columns × Rows frames: the bow, the dust and any filmed
  frames come round again every tile, which is always about 141 mm across (the card's grid and
  one more gutter) and as tall as its rows.
- **4K costs more than half a 60 fps frame** (see Performance).
- **No Preset control.** The six presets are in Resolume's own menu (see Presets in Resolume's
  preset menu), so another FFGL host doesn't get them. No audio input (Resolume can drive any
  control from audio, and Sync takes the beat), and no OpenFX version.
- **There's a browser demo** at [fiche-demo.stoatworks-labs.com](https://fiche-demo.stoatworks-labs.com).
  It runs the plugin itself rather than a port, compiled to WebAssembly and drawing with its own
  shaders in WebGL2. The page plays host: it sends no beat (Sync keeps the plugin's own 120 BPM),
  its clock is the browser's, and six GL calls are translated for WebGL2. The page lists
  everything it doesn't reproduce.

---

## About

The last group, **About**, has the plugin's name, version, licence and maker, and buttons that
open this user guide, the project page, the source on GitHub and the support page in your
browser.

## Reporting something

If something's wrong, shout at
[github.com/stoatworks-labs/fiche/issues](https://github.com/stoatworks-labs/fiche/issues).
A screenshot, the Seed and the controls you changed, and the composition's resolution and frame
rate are usually enough.
