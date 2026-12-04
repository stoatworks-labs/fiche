# fiche

Browsing a microfiche reader, for Resolume Arena/Avenue, as one FFGL effect:
`SW Fiche` (`MF01`). The clip is printed in a grid of frames on a card, and an
operator browses it through a reader's lens: a hand that obeys Fitts's law on a
carriage with some give in it, a zoom that does not hold focus, a card that is not
flat, and a focus knob turned by someone with a reaction time. C++/GLSL, CMake
MODULE → a universal `.bundle` (macOS) + Windows `.dll`. MIT. Bundle id
`com.stoatworks.ffgl.fiche`.

Read `AGENTS.md` before touching the hand (`Hand.{h,cpp}`), the reader's geometry
(`Reader.{h,cpp}`), the screen pass (`kScreenFragment`), the mips or the parameter
table (`Controls.cpp`).

## Commands (CMake)
- Configure: `cmake -B build -DCMAKE_BUILD_TYPE=Release`
- Fast dev build: add `-DCMAKE_OSX_ARCHITECTURES=arm64`
- Build: `cmake --build build`
- Install to Resolume: `cmake --install build` (into `~/Documents/Resolume Arena/Extra Effects`)
- Render the harness's card: `./build/mftest --out /tmp/fiche.png --size 1920x1080 --frames 120`
- A frame of a real clip: `ffmpeg -ss 2 -i clip.mov -frames:v 1 -s 1920x1080 -f rawvideo -pix_fmt rgba /tmp/c.rgba && ./build/mftest --clip /tmp/c.rgba --size 1920x1080 --out /tmp/f.png`
- List parameters: `./build/mftest --list`
- Set anything by name: `./build/mftest --set "Film=Diazo Blue" --set "Title=THE TIMES 1987"`
  (an option by its element's name or index, the Title as text; anything else that
  is not wholly a number is refused, exit 2)
- The hand, frame by frame: `./build/mftest --trace --frames 600` (every segment
  it plans, and the carriage, magnification and knob each frame)
- A clip through the effect: `ffmpeg -i in.mov -vf fps=60 -f rawvideo -pix_fmt rgba -s WxH - | ./build/mftest --pipe --size WxH --script cues.txt | ffmpeg -f rawvideo -pix_fmt rgba -s WxH -r 60 -i - out.mp4`
  (Resolume's demo clips are 30 fps; the harness clocks every frame at 1/60 s.)
- The card as video: `./build/mftest --film 600 --moving --script cues.txt | ffmpeg …`
  A cue line is `frame  Parameter Name  value` (`#` starts a comment), in the units
  of `--set`. Held before the first key and after the last; a standard control is
  LINEAR between keys, and an option or integer STEPS. An unknown name or a value
  that is not a number exits 2 before any frame; a partial frame at EOF ends the
  stream with exit 0; a reader that hangs up ends `--pipe`/`--film` with exit 1
  (SIGPIPE is ignored).
- The Arena gate's expectation, drafted from the declaration: `./build/mftest --expect`

## Verify
- Everything: `tools/verify.sh` (reserved words, no trig in the GLSL, nothing
  WebGL2 lacks, glslc, a fresh universal build, lipo/plist/codesign/oxbow
  probe+selftest, every check at 1280x720 and 320x180, the same on Apple's software
  renderer at 320x180 (not `--instant`, `--clock`, `--construct`), "Constructor",
  "Repeat draws", the offline set, the `--pipe` contract, the negative controls,
  the mutants, the sweep, the Arena presets, the bench)
- **The picture**: `--identity`, `--mips`, `--dark`, `--magnify`, `--stock`, `--screen`.
- **The lens**: `--defocus` (a point's disc and its light), `--field` (the bow, read
  out of the picture), `--shutter` (a smear's centre and length).
- **The endless page**: `--endless` (no header or glass; the picture across a tile's
  seam; the periodic bow); its hand is in `--operator-law`.
- **The hand**: `--track` (the picture is where the carriage is), `--carriage` (the
  grip against RK4), `--hunt` (the plan's reversals and the picture's blur), `--sync`;
  no GL: `--fitts`, `--operator-law`.
- **The camera and the machinery**: `--filmed`, `--resize`, `--state`; no GL:
  `--cues`, `--names`.
- **The host's habits (Arena 7.29)**, from v0.2.1: `--instant` (each instant drawn
  three times = drawn once, to the bit, for Auto, a swept Manual hand and Filmed; a
  control moved on a stopped clock redraws at once), `--clock` (Resolume's undeclared
  ms clock from 88,113,550 and a seconds one, once and thrice an instant: the hand
  steps one host frame on every instant, the hand-over to the host's clock included,
  and never on a repeat), `--glstate` (a dirtied host, a pending GL error and a bound
  unpack buffer included: InitGL, frames and DeInitGL hand every item back, no frame
  fails, the picture a default-state host's; 1e-5 on the software renderer),
  `--construct` (the process's FIRST constructor under 1 ms, no folder made; InitGL
  opens the log, under a path with a quote and a space unless `FICHE_LOG_DIR` is set:
  run it as its own process).
- `--repeat N` (any mode) draws every instant N times at one SetTime, as Resolume
  does; every picture check also passes at 3. verify.sh's "Repeat draws" step: 120
  frames of Auto and of a swept Manual hand at 320x180, `--film` once against
  `--repeat 3`, `cmp`. Its "Constructor" step runs `--construct` alone with
  `FICHE_LOG_DIR` at a fresh plain path.
- One raster only: add `--size WxH`. The software renderer:
  `MFTEST_RENDERER=software ./build/mftest --defocus --size 320x180`. One check per
  run: the last check flag given wins.
- **The checks can fail**: `--negative` (28 wrong models; three from v0.2.1, the
  `Fiche::ClockHook` bits), `tools/mutate.sh` (13 one-character mutants of the GLSL
  and the C++).
- What CI runs: `--offline` and `tools/glslc.sh`.
- No dead controls: `python3 tools/sweep.py` (34 parameters); `--bare` lists the
  ones that only act with another control set.
- Cost: `--bench` (720p/1080p/4K, GPU time by GL_TIME_ELAPSED).
- `MFTEST_DEBUG=1` makes `--magnify`, `--track` and `--fitts` say where they looked.
- The Arena presets are current: verify.sh's "Arena presets" step runs the kit's
  `arena_presets.py build . --check` (path overridable with `ARENA_PRESETS_KIT`;
  skipped loudly without the backend checkout).
- The demo's shaders and wasm are still the plugin's: `python3 demo/tools/check_shaders.py`.

## Arena presets
- SW Fiche (`presets/arena/Video Effects/SW Fiche/`) has six, all Arena-only (there
  is no Preset control): Library Rush, Archive Negative, Diazo Blue, Careful Reader,
  Crash-Zoom Search, Endless Page. Ledger `MF01`
  (`arena_presets_embed(fiche_core … MF01)`).
- **`presets/arena.json` is hand-written.** Edit it, then
  `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build <worktree>`
  for `presets/arena/**.xml`, compiled in by `cmake/ArenaPresets.cmake`. Commit both:
  the build only embeds the XML. Choices are by option NAME, looked up in
  `presets/arena-schema.json`.
- `keep`: Position X, Position Y, Focus, Seed, Columns, Rows, Content, Interval, Mix,
  Opacity. Each preset's `leave` names what else it doesn't touch; anything neither
  set nor left is written at its default (Gutter in all six). Every preset that sets
  operator controls also sets Operator Auto. Title, Jump and the About block are never
  carried.
- `presets/arena-schema.json` is `arena_presets.py harvest <worktree>` against a
  running Arena; redo it when a control changes. `check` and `shots` need Arena
  restarted on the new build.
- `source/ArenaPresets.{h,cpp}` and `cmake/ArenaPresets.cmake` are vendored by the
  kit's `sync.sh`; edit the master. The constructor calls `installBundled`, which
  writes only inside Arena/Avenue, once per process, and never deletes: keep preset
  names stable once shipped. The demo links `demo/wasm/arena_presets_stub.cpp` instead.

## Notes
- **Millimetres throughout.** The card is 148 mm wide, the screen 300 mm; the
  carriage P is the card point at the screen's centre; `f = P + ( s.x, −s.y ) / M`.
  Card y runs DOWN, screen y UP; GL textures are bottom-up, so a frame's `v` (down)
  is `1 − t`.
- **The endless page** (`Layout` Endless) is ONE TILE of the grid, repeated: the
  `Card`'s width and height are the tile's, a page point is `reader::Wrap`ped onto it
  (`onTile` in the GLSL), and everything on the tile is periodic with it. The carriage
  is unbounded on the CPU (double) and handed to the GPU less whole tiles. Anything
  new drawn on the card must be periodic with the tile too, or the page gets a seam.
- **The clip is held in linear light.** The copy pass converts; the store keeps
  sRGB code in RGBA8 and its mips average in linear. A test clip meant to be read
  back must be linear in LIGHT, not in code (see AGENTS.md).
- **Mips by hand, by area.** Never glGenerateMipmap (its filter is the driver's)
  and never a plain 2 x 2 box (it drops odd rows). BASE = MAX = the level below
  while writing the next.
- **Box coverage from the distances to each edge**, `min( fp/2, hi − p ) +
  min( fp/2, p − lo )`, never `min − max` of positions: `--dark`.
- **Nothing absolute crosses into GLSL**: the CPU reduces the host's clock to dt;
  the shader gets 17 states of the last exposure.
- **No sin/cos/atan in the GLSL** (verify.sh greps): the aperture's directions come
  from the CPU as a uniform array.
- **The taps are a Hammersley set**, n a power of two (bit reversal needs one).
  The defocus check depends on `Σ ( a + 0.5 ) / n = n / 2`; keep the radius
  `sqrt( ( a + 0.5 ) / n )`.
- **The hand is deterministic per seed**: every draw is a PCG hash of ( seed, draw
  count ), taken in a fixed order whether or not it is used (planDwell draws twice
  even when synced).
- Every host parameter is 0..1 except the integers (Columns, Rows, Seed), the Title
  (text) and Jump (an event, which counts a press, never a release). An option
  reads back 0..1 whatever its count: map by element index.
- Negative-control hooks: `shaders::Hook` (the `Hooks` uniform, 0 shipped),
  `hand::HandHook`, and the plugin's `SetShowHandForTest`,
  `SetShutterScaleForTest`, `SetResizeKeepsStoreForTest`,
  `SetCueAtFrameStartForTest`, and from v0.2.1 `SetClockHooksForTest`
  (`kClockHookNoRepeatGuard`, `kClockHookStepAcrossSwitch`,
  `kClockHookRepeatIgnoresControls`). `SetWallClockForTest` paces the clock the unit
  vote runs on, for `--clock`. `SetPrefilterForTest( false )` is not a wrong model:
  it lets the defocus and shutter checks measure the taps' geometry bare.
- **A repeat of the instant moves nothing** (`repeatDraw`: under 0.0005 s of host
  time, up to 8 in a row), unless the hand's inputs changed since the last counted
  draw: then it is drawn at dt 0. Keep `hand::Settings::operator==` complete when a
  field is added.
- **Never call `diag::init` from the constructor** (InitGL does, under its
  `HostGLState`); `FICHE_LOG_DIR` must be set before the first InitGL. Clear GL
  errors the host left pending before allocating (`drainGLErrors`).
- Apple's software renderer is not bit-reproducible between two plugin instances in
  one process (1.8e-7, a different place each run): cross-instance picture
  comparisons there need a tolerance (1e-5).
- Reserved words (`packed`, `smooth`, `half`, `noise1..4` …) must not be
  identifiers. No `M_PI`, no `far`/`near`.
- `fiche_core` is an OBJECT library: the registration is a file-scope constructor
  nothing references.
- **Generated, do not edit:** `source/StoatworksAbout*.h` (stoatworks-backend's
  `scripts/sync-about.py`), `ATTRIBUTIONS.md` (`scripts/sync-attributions.py`), the
  README's attributions block, and `docs/USER-GUIDE.pdf` (the website's
  `build_guides.py fiche`, from `docs/USER-GUIDE.md`, the only copy anyone edits).

## Browser demo
- `demo/` is https://fiche-demo.stoatworks-labs.com (Cloudflare Worker `fiche-demo`, a
  ROUTE on a proxied AAAA 100:: record -- the zone's custom domains are full; deleting
  the record takes the page dark with a green deploy). `deploy.yml` redeploys it on a
  push to main; by hand: `cf-run npx wrangler deploy`.
- It runs the plugin's C++ as WebAssembly, COMMITTED (`demo/fiche-core.{js,wasm}`):
  after changing anything in `source/`, rerun `demo/tools/build-wasm.sh` (needs
  emscripten, `em++`); verify.sh fails until you do (`demo/wasm/inputs.sha256`).
- `demo/shaders.js` is GENERATED, pieces and `ASSEMBLY` order both: after changing
  `source/Shaders.cpp` run `python3 demo/tools/check_shaders.py --write`.
- `demo/wasm/glue.cpp` is the host; `demo/wasm/gl_shim.cpp` is what WebGL2 needs
  translated (see AGENTS.md). `demo/vendor/` is the shared kit: never edit it,
  re-vendor with `stoatworks-backend/resolume-demo/sync.sh`.

## Not done yet
- In Resolume on macOS only driven through its REST API (Arena 7.29, v0.2.1: loads,
  six presets listed, recalled exactly and drawn as stills; never watched moving). On
  Windows only the fleet's Arena gate (9/9 on Arena 7.27.1, llvmpipe, 2026-10-09,
  v0.1.0); v0.2.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.
- No OpenFX port.

## Diagnostics

`source/Diag.{h,cpp}` — log file only, no crash handler (this runs inside Resolume).
Opened by InitGL (folder by mkdir(2)), or inside Resolume by the preset installer's
first line; never by the constructor. `FICHE_LOG_DIR` overrides the folder.

    ~/Library/Logs/fiche/fiche.YYYY-MM-DD.log
    %LOCALAPPDATA%\fiche\logs\fiche.YYYY-MM-DD.log
