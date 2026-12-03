# RDNA2-proton-cherrypick, with two fixes for a 20 GB RDNA 3 card

This is a fork of [PRBC/RDNA2-proton-cherrypick](https://codeberg.org/PRBC/RDNA2-proton-cherrypick)
with two changes on top, both behind switches that are off by default, and a
settings profile for a 20 GB card. Everything else is upstream, described below.

Tested on: RX 7900 XT 20 GB, Ryzen 7 5800X3D, 32 GB RAM, Linux (Hyprland),
Proton Experimental, 2560x1440. In a street scene about 28-31 fps with the scene at full size,
33-40 fps with the profile's render scale of 0.67.

| Change | What it fixes | Measured |
|---|---|---|
| `VICTORY_TEXTURE_KEEP=line` | Buildings turning black after a few minutes when the texture room is set below 80 % (needed to keep VRAM free for the desktop): idle textures were never let go, so the room stayed full | Same spot, same exe: 296 → 0 "no room", VRAM 16.3 → 13.7 GB, frame time unchanged |
| `VICTORY_THIN_ORDER=<hashes>` | Vegetation dropping to its farthest detail for one frame | On another line of this code base: 0 dropouts in 15,557 frames, about +1.5 ms a frame. Here: dropout confirmed without it, rate with it not measured yet |
| `config/profile-20gb.conf` | VRAM filling up until the memory guard or the compositor gives up; "controller disconnected" with analog keyboards | Full 430 s runs with about 6.7 GB of VRAM free |

### Branches and testing

**The first start after an update takes a while.** Before the game opens, `play` builds every
pipeline it knows (about 90,000; 8-9 minutes on a 5800X3D). Later starts are quick, until an update
changes the shader translation or the driver again. Let it finish; if it is stopped, the next `play`
picks up where it was. `VICTORY_WARM=0` skips it, but then pipelines are made when they are first
drawn: missing geometry and stutter at first.

- **`main`**: the tested state, as described here.
- **`testing`**: changes that are not confirmed yet, for anyone who wants to try them early.
  Right now: the flicker fix switched on in the profile.
  Also on testing, off by default, to try while driving (they target the long frames there;
  not measured on this fork yet, reports welcome):
  `VICTORY_VRAM_TEX_NO_FP=1` (a texture in VRAM is not re-read from the card every frame),
  `VICTORY_SWEEP_NO_SETTLE=1` (the idle sweep does not run the GPU empty every 1.5 s),
  `VICTORY_UPLOAD_AHEAD=0` (texture uploads ahead off). Ported from zocram4cc/victory-linux-perf. Get it with
  `git clone -b testing https://github.com/kroeeee-eeee/RDNA-proton-line`
  (or `git checkout testing` in an existing clone; run `./build.sh` again after switching).

Reports help a lot, from either branch: open an issue with the **Test report** template
(GPU, CPU, settings, fps, black surfaces, flicker, crashes).

### Reproduce this setup

What it was measured with:

- Steam's **Proton - Experimental**, `experimental-11.0-20261112`, unpatched
  (`env.sh` found it by itself; no GE-Proton needed here)
- Mesa and vkd3d-proton as `setup.sh` builds them
- Series X profile (the default), 2560x1440 output (the default), ray tracing off

```sh
git clone https://github.com/kroeeee-eeee/RDNA-proton-line
cd RDNA-proton-line
./setup.sh
echo 'GAME=/path/to/your/dump' > run.conf
cat config/profile-20gb.conf >> run.conf
./run.sh shaders
./run.sh play
```

- `run.sh` starts `game_scarlett_master.exe` in your dump. If your main exe has
  another name, put a symlink by that name next to it (or a folder of symlinks
  to the dump, and point `GAME` there).
- The fork patches spots in the game's code, so your dump has to be the same
  game version the fork was made for.
- The memory values are for 20 GB of VRAM; on a 16 GB card start lower
  (e.g. room 60 / cap 70) and watch VRAM in the HUD.
- For your usual key layout instead of the fork's PC controls: `./run.sh play KBM=0`.
- The first `play` after setting up or updating builds every known pipeline before the game
  opens (about 90,000; 8-9 minutes on a 5800X3D); later starts are quick. Let it finish: stopped,
  the next `play` resumes it. Built pipelines count only for the same shader translation, driver
  and card, so an update that changes the translation builds them all again. `VICTORY_WARM=0`
  opens the game at once and makes each pipeline when it is first drawn (missing geometry and
  stutter at first). `./run.sh warm` builds only the pipelines earlier runs drew with, which `play`
  then skips; it does not replace the full step. `./run.sh shaders` translates the dump's shaders,
  a step of its own before that.
- The profile renders the scene at 0.67 of the output (33-40 fps here, barely visible);
  set `VICTORY_RENDER_SCALE=1.0` for the full-size scene. The flicker fix is an optional line in it.

Numbers are from single runs on one PC. The original README follows.

---

[VIctory-xmem](https://github.com/lobomfz/VIctory-xmem) made to run on an
RDNA 2 card (RX 6000) under Proton, with fixes and features gathered from the
other VIctory forks. Every change is a small commit with its origin named in
the message, and the original author kept.

No game files in here. Bring your own dump.

## What is different from VIctory-xmem

- **RDNA 2 support went upstream.** xmem before `baf0468` did not get into
  the game on an RX 6700 XT. The two fixes from this fork were merged in
  [lobomfz/VIctory-xmem#17](https://github.com/lobomfz/VIctory-xmem/pull/17),
  and lobomfz made both better, so this fork now uses his version:
  - `victory warm` records each pipeline the driver refuses by name and
    skips it after two refused runs, until the driver or translator changes.
  - A stand-in descriptor is always made again, on every card, instead of
    copied out of the shader-visible heap. The first version of this fix
    was worked out with zocram4cc in
    [Coasting PR #1](https://codeberg.org/erry/coasting/pulls/1).
- **Five upstream defaults are off here,** because on the RX 6700 XT they
  cost frames, crashed or broke the picture:
  - `VICTORY_LOW_MEMORY` cost about 5 fps (20.4 → 15.8).
  - `VICTORY_NULL_BUFFER_ZEROS` and `VICTORY_NULL_ROOTS` lost the device in
    8 of 9 runs, against none in 5 with them off.
  - `VICTORY_BVH_HARDWARE` (the ray-tracing node test by the card's own
    instruction) stays off: on, it measured no faster here. Ray tracing
    still runs, with the node test in code. Its start-up probe runs in a
    process of its own: on the title's device it left RDNA 2's scene black.
  - `VICTORY_PAGES_SEEN` (from [#40](https://github.com/lobomfz/VIctory-xmem/pull/40))
    cost about 3 fps (21.2 → 18.0 on Series X): about a third of the pages
    it moved to VRAM came back down when the CPU touched them.
  - Set any of them to `1` to turn it back on.
- **About 100 fixes ported** from Coasting, Vertex, legendary, BigCheese,
  VIctory-NVIDIA, dfm, kcdev and klbf-lab. They cover fences, descriptor
  records, slot reuse, copies and readbacks, physical pages, tiles, texture
  sweeps, pipeline workers and HLE calls.
- **New features, all optional:**
  - FSR 3 frame generation in the runtime
  - the F1 settings menu
  - any output size and aspect ratio
  - at 1080p, the HUD and menus at their console size, on a 3840x2160
    interface plane over the scene (`VICTORY_UI_PLANE=0`: off)
  - native keyboard and mouse with the in-game F4 Controls menu
  - frame pacing, a per-frame CSV and a debug HUD

## How it runs here

| | |
|---|---|
| CPU / GPU / RAM | Ryzen 5 5600, RX 6700 XT 12 GB, 31 GB |
| System | CachyOS, kernel 7.3 |
| Runtime | Proton-CachyOS 11.0 (slr), Mesa 26.3.1 with xmem's RADV patch |
| Output | 1920×1080 |

Series X at 1920×1080, frame generation off. Each figure is the mean
of the game's frame-rate samples from 20 to 55 s after the world loads,
all on 2026-11-30.

| Build | FPS | Runs |
|---|---|---|
| **This fork, ray tracing on** (run.sh default, `322722ad`) | **21.2** | 2 |
| **This fork, ray tracing off** | **24.7** | 1 |
| With #40's seen pages on (`VICTORY_PAGES_SEEN=1`, `52c14e6c`) | 18.0 | 3 |
| Before #40 (`d8f8706e`) | 20.7 | 2 |

- **Ray tracing off:** `VICTORY_BVH_BUILDER=0 VICTORY_BVH_IN_PLACE=0`.
- The same build moves 1–2 fps from run to run with the scene; the runs
  above drew 6.5k to 8.4k draws per frame.

No run lost the device. The GPU was 86–92 % busy with the seen pages off.
On a 12 GB card, keep other GPU programs closed.

### Earlier runs

Series X at 1080p (the game's scale), mean of two runs, before lobomfz's
hardware ray tracing (`90338ca`), the face fix (#29) and #17's merge.

| Build | FPS |
|---|---|
| VIctory-xmem `109cdb5`, before #17 | does not reach the game |
| RDNA 2 fixes only (#17 as first sent) | 19.9 |
| This fork, ray tracing on | 20.6 |
| This fork, ray tracing off | 22.4 |
| This fork, ray tracing on + CP | 20.9 |
| This fork, ray tracing off + CP | 23.0 |

- **CP:** `VICTORY_CP_SHARE_ROOTS=1 VICTORY_CP_JOIN_SUBMITS=1`, with vkd3d's
  device generated commands off
  (`VKD3D_DISABLE_EXTENSIONS=VK_EXT_device_generated_commands`), as Coasting
  runs. In this fork they change less than the run-to-run spread.
- **Stock:** pipeline preparation stops with 29 pipelines the driver refuses
  ("rerun play to resume"), so the game never opens.

## Run

```sh
./setup.sh
echo 'GAME=/path/to/your/dump' > run.conf
./run.sh shaders
./run.sh play
```

`setup.sh` fetches and builds Mesa, vkd3d-proton, a wineserver for your Wine,
the Windows SDK and VIctory itself, and names any tool it misses. `env.sh`
picks Proton-CachyOS, GE-Proton or Proton Experimental if one is installed.
Set `PROTON=/path` in `run.conf` to choose one yourself, or
`USE_SYSTEM_WINE=1` to use the system Wine.

The Windows SDK comes under Microsoft's license: `setup.sh` (its `sdk` step)
shows it and asks you to accept it. `XWIN_ACCEPT_LICENSE=1 ./setup.sh`
accepts it without asking, for when you have read it already.

The first `play` prepares every pipeline from your dump before the game opens:
several minutes and about 6 GiB of cache. If you interrupt it, run `play` again
and it resumes. With `VICTORY_WARM=0` the game opens at once
instead and each pipeline is made the first time it is drawn: missing
geometry and stutter at first, less each run as the cache fills.
Saves, caches, logs and your keys stay in `local/`.

### Launcher options

Put these after the mode or in `run.conf`. The ones marked *env* are read
before `run.conf`, so they go in front of the command:
`FFX_FG=1 ./run.sh play`.

| Option | Effect |
|---|---|
| `NATIVE=1` | 1920×1080 output, render scale 1.0 (the scene at native 1080p) |
| `CONSOLE=series-s` | Series S profile |
| `VICTORY_OUTPUT=2560x1440` | Output size: 1280x720, 1664x936, 1920x1080, 2560x1440 or 3840x2160. 2560x1440 by default; with FSR 4, 3840x2160 unless set |
| `VICTORY_FULLSCREEN=1` | Borderless full screen |
| `VICTORY_PILLARBOX=1` | With `VICTORY_FULLSCREEN=1`, black bars on a screen that is not 16:9 (ultrawide); uses a little more VRAM |
| `VICTORY_BVH_BUILDER=0` | No ray tracing: about +0.5 to +1.8 fps |
| `VICTORY_BVH_HARDWARE=1` | Ray tracing with the card's own node test; works on RDNA 2, about as fast as the default here |
| `VICTORY_PAGES=0` | Title memory stays where it starts, RAM or card |
| `VICTORY_EARLY_DEPTH=0` | The early depth test only for the cell-window prepass, as before |
| `VICTORY_MESH_ONE_DIM=0`, `VICTORY_WAIT_MASK=0`, `VICTORY_THIN_URGENT=0` | Turn off the indirect mesh, masked wait and list-order fixes |
| `VICTORY_THIN_ORDER=55679a0547649d0b,89d08e561897d4e5,f8f50ab85e7b10bb` | Off by default. The tree programs' dispatches are translated in the order the title made them among all lists: no vegetation at its farthest level of detail for one frame; about 1.5 ms a frame on the line it comes from |
| `VICTORY_TEXTURE_KEEP=line` | Off by default. Idle texture copies are let go by the room line instead of fixed 80/86/92 %: needed when `VICTORY_TEXTURE_ROOM_PERCENT` is below 80, else the room stays full and buildings turn black |
| `VICTORY_NOROOM_NON_TEXTURES=1` | Off by default. On a full card, a slot of the title's tables that by now holds a buffer's or constant buffer's view leaves the texture queue instead of being held back as a texture without room; fewer texture passes stop at their bound of 1,024 refused slots |
| `VICTORY_FG_FENCE_WAIT=1` | Frame generation's threads wait on fences instead of spinning |
| `VICTORY_UI_PLANE=0` | At 1080p, the HUD drawn for 1080 lines (twice as large) instead of on its 4K plane |
| `KBM=0` | The stand-in pad instead of native keyboard and mouse |
| `INPUT=legendary` / `INPUT=coasting` | Earlier input modes, kept for comparison |
| `LEAVE_OUT=1` / `all` | Skip decal defrag and heat haze (`all`: water lighting too); about +1.5 fps |
| `FFX_FG=1` *(env)* | FSR 3 frame generation in the runtime; DLLs in `deps/ffx` or `FFX_DIR` |
| `FG=1` *(env)* | Lets the lsfg-vk layer run (it needs its own profile for `victory.exe`) |
| `EARLY_EXTRA=1` *(env)* | Also start BigCheese's early pipeline list at creation |
| `VICTORY_CARD_PULL=0` | The CPU reads title memory on the card itself (about 100 MB/s) instead of by the card's copies |
| `VICTORY_STAGING_REST_MS=<ms>` | 5000 by default: how long a staging piece of textures given back rests before it is used again. While streaming, 5 s of rest kept 2.5-3.3 GB of staging blocks in GTT of which 70-370 MB were in use; a piece comes back only after the lists that name it were reset |
| `VICTORY_STAGING_MOST_MB=<MB>` | Off by default (no most). Over it, resting staging pieces given back at least 250 ms ago are used again before a new block is made: a bound on the GTT the rest keeps while streaming (a protection for the desktop on long fast drives) |
| `VICTORY_VRAM_TEX_NO_FP=1` | Off by default. A texture picked by index whose memory has no write watch (title memory on the card) is not looked at again every frame once a look finds it unchanged: it goes on to the later looks (12, 40, 120, 400 frames), so its 48 KiB fingerprint is no longer read from the card each frame. From zocram4cc/victory-linux-perf 76f17095b |
| `VICTORY_SWEEP_NO_SETTLE=1` | Off by default. With the present sent ahead, the sweep of idle host objects (every 1.5 s) runs with flights in the air instead of first waiting until the card has run everything sent (which runs the card empty, a long frame each time). From zocram4cc/victory-linux-perf 116d1f8a6 |
| `VICTORY_UPLOAD_AHEAD=0` | On by default. `0`: first uploads of textures picked by index go into the lists instead of a copy queue of their own, so no list waits for that queue's copy (more preparing on the CPU). The switch as lobomfz/VIctory-xmem ca97da241 had it; see zocram4cc/victory-linux-perf 6e3f997ec |
| `VICTORY_FSR_4K=performance` | FSR 4 (quality, balanced or performance) to `VICTORY_OUTPUT`, 4K unless set, after `./setup.sh fsr4` |
| `VICTORY_FIDELITYFX_FRAMEGEN=1` | AMD frame generation (FSR 3.1) on top of `VICTORY_FSR_4K`. An interface the title presents on a plane of its own stays sharp; otherwise it is interpolated with the scene |
| `VICTORY_LOD_SCALE=0.35` | How far detailed models reach: 1.0 (the title's) is 1,000 m, 0.1 is 145 m. 0.05 to 1.0; fewer draws, more pop-in |
| `VICTORY_SMALL_CULL=2.5` | Small objects go sooner the higher it is (the title's 1.0; 0.25 to 16) |
| `VICTORY_VEHICLE_LOD_BIAS=0.5` | Simpler distant vehicles the higher it is (the title's 0.0; -2 to 4) |
| `VICTORY_SKIP_BINK=1` | Skip the title's movies that play once (logos, intro); `all` skips the looping menu backgrounds too (they stay dark). Off by default |
| `VICTORY_WARM=0` | Open the game without preparing pipelines first; they are made at first use |
| `VICTORY_PLACED_COPIED=1` | A GPU copy into a texture also goes into the views the title placed over it before (baked prints, tattoos, make-up). Off by default |
| `VICTORY_KEEP_GPU_WRITTEN=1` | Preserve individual GPU-written mips through deferred title uploads. Enabled by `VICTORY_PLACED_COPIED=1` unless explicitly set to `0` |
| `MUTE=1` | No sound |
| `KEEP_FREE=<MiB>` | RAM kept free for the system (default 8192) |
| `LSFGVK_PROFILE=<profile>` | [lsfg-vk](https://lsfg-vk.dev) 2.x frame generation with that profile of its `conf.toml` (`LSFG_PROCESS=<entry>` for lsfg-vk 1.0). Off by default |

### In the game

| Key | What |
|---|---|
| F1 | Settings menu: aspect ratio, HUD size. Saved in `local/victory-settings.txt` |
| F4 | Controls menu: rebind keys. Saved in `local/native-keys.txt` |
| F7 | Pause FSR 3 frame generation (with `FFX_FG=1`) |
| Click / Left Alt | Take the mouse / give it back |

### Runtime switches added here

They are all off unless noted. Put them in `run.conf` or after the mode.

| Switch | Effect |
|---|---|
| `VICTORY_FPS=<n>` | Pace light frames to *n* fps |
| `VICTORY_OUTPUT_SIZE`, `VICTORY_ASPECT`, `VICTORY_HUD_LINES` | Any output size and aspect on Series X |
| `VICTORY_LOD_BIAS=<levels>` | Extra texture LOD bias for upscaled output |
| `VICTORY_FIDELITYFX_HOST=1` | The PC upscaler serves the title's own FidelityFX profile |
| `VICTORY_SKIP_MOVIES=open\|end\|fast` | Skip the Bink movies |
| `VICTORY_MOUSE_SENSITIVITY=<x>` | Mouse speed |
| `VICTORY_FRAMETIME_DUMP=<file>` | CSV row per frame-rate summary |
| `VICTORY_DEBUG_HUD=1` | Desktop HUD with the frame figures |
| `VICTORY_DSTORAGE_CACHE_MB=<MB>` | Keep decoded DirectStorage results |
| `VICTORY_DSTORAGE_LIBDEFLATE=1` | Off by default. DirectStorage zlib streams are inflated by libdeflate (C, MIT; Rust bindings libdeflater, Apache-2.0; pinned 1.26.1) in one call instead of by zlib-rs. Same bytes (11,332 of 11,332 real streams); one thread inflates 882 instead of 688 MB/s. Fixed 30-s flight 30 m over the city, two series (6 runs against 9, 5 against 5): frame 24.8 instead of 28.1-28.3 ms (-12 %), 1% low 11.1-11.4 instead of 9.9-10.1 fps, 0.1% low 8.5-8.6 instead of 7.7-8.0 fps |
| `VICTORY_WIDE_COPY=1`, `VICTORY_WIDE_WORKERS=<n>`, `VICTORY_WIDE_CHUNK=<n>` | How large copies and refreshes spread over threads |
| `VICTORY_SEND_SPARE_MB=<n>` | Spare send-buffer room |
| `VICTORY_SHRINK_KEPT=1` | Give back room only a burst needed |
| `VICTORY_LIST_RESETS_MOST=<n>` | Host lists reset *n* times (8 when the PC's shared GPU memory is over 80 %) are let go instead of pooled; for AMD's Windows driver |
| `VICTORY_HOST_EARLY=1` | Make the host GPU before the title starts |
| `VICTORY_HOIST_LOADS=1` | Hoist loop-invariant loads in shaders that write no memory |
| `VICTORY_BIND_FILTER=1` | Skip root arguments the host list already holds |
| `VICTORY_CP_SHARE_ROOTS=1`, `VICTORY_CP_JOIN_SUBMITS=1` | Share identical root signatures; send a joined submission in one call (vkd3d only) |
| `VICTORY_RT_MISS=1` | Skip the ray-tracing skinning passes while ray tracing is off, for testing |
| `VICTORY_SCC_EXACT=1`, `VICTORY_D16_BITS=1`, `VICTORY_E5_ALPHA_ONE=1` | Shader accuracy fixes, for testing |
| `VICTORY_LAUNCH_GUARD=0` | Send zero-group launches to the driver (guard on by default) |
| `VICTORY_PIPELINE_WATCH=0` | Do not replace pipeline workers that end (watch on by default under Wine) |
| `VICTORY_TITLE_WATCHDOG=1` | Keep the title's own hang handler (it stores to address 0) |
| `VICTORY_MENU=0` | Leave the F1 menu out |
| `VICTORY_QUAD_GUARD=1` | Guard pixel quad reads for glass that flashes colored blocks. Changes the shader cache key |
| `VICTORY_POOL_MOVE=1` | Recreate active textures outside pool blocks being emptied. `VICTORY_POOL_MOVE_MB` caps the work per second (128 MiB by default) |
| `VICTORY_LATE_MOST=<n>` | Host lists in flight before a submission waits for them (256; 64 to 1024). `run.sh` sets 512 |
| `VICTORY_TITLE_VRAM_MB=<MB>` | The title's room in VRAM (by default the CPU-visible VRAM minus 12 GiB, at least 1 GiB: 1 GiB on a 12 GB card). `run.sh` sets 4096: 18.4 → 21.0 fps with 512 lists on Series X |
| `VICTORY_KEEP_GPU_WRITTEN=0` | Uploads may land over texture levels the GPU copied into: the old confetti on faces, tattoos and shirts ([#47](https://github.com/lobomfz/VIctory-xmem/pull/47); on by default) |
| `VICTORY_CODE_TABLE_END=1`, `VICTORY_BVH_CLUSTER=1` | Smaller constant tables in some compute shaders (dfm); ray-tracing nodes read once, in the lanes that test them (ReVIctory). No gain measured here. Changes the shader cache key |

With `VICTORY_PAGES_SEEN=1`, the page mover also moves GPU-read pages the
CPU has never touched to VRAM, after hot pages. It replaces the old
`VICTORY_PHYS_SPLIT_MB` option and is off here (see above).

The page mover defaults to a 400 ms interval and a 32 MiB cap per pass
(`VICTORY_PAGE_PASS_MS`, `VICTORY_PAGE_MOVE_MB`). The texture pool uses
`VICTORY_TEXTURE_ROOM_CAP_PERCENT` (92) and `VICTORY_TEXTURE_ROOM_PERCENT` (86).
`VICTORY_VRAM_BUDGET_MB` overrides the driver budget. Raising it above the
reported budget requires protecting the title's memory with `dmem.low`.

Starting `victory.exe` without the script? Put switches in the `[env]` table
of `victory.toml` (see `victory.example.toml`).

With `VICTORY_NATIVE_GRAPHICS=1`, native 0x1c8 pipelines cache variants by
bound target formats, depth, sample count and topology. The NGG translator
accepts fixed, directly drawn procedural triangles with a three-vertex,
one-primitive allocation and literal connectivity (0, 1, 2).

To compare raw SRV load reuse across branches, use `VICTORY_SHADER_OPT=63`
for the default passes and `VICTORY_SHADER_OPT=319` (63 + 256; 191 upstream, where the bit is 128) to add the experimental
pass. The shader cache keys include this setting. Compare the same capture
with warm pipelines and check both the resulting image and GPU frame time.

### Compare an Xbox frame with a Victory recording

The diagnostics build can compare the images in a completed `VICTORY_RECORD`
capture with SDR PNGs from the console. Match the game build, scene, camera,
output dimensions, SDR color space and frame order before comparing. For one
present, pass one opaque 8-bit RGB PNG. For a sequence captured with
`VICTORY_RECORD_FRAMES=N`, pass a directory containing `frame-1.png` through
`frame-N.png`, one Xbox reference per recorded present.

```sh
victory replay compare-xbox capture-1 xbox-frames --out comparison
```

Open `comparison/index.html` to see the Xbox reference, recorded Victory
image and difference mask for each present. By default any RGB difference
counts. `--threshold 3` highlights a pixel when any channel differs by more
than three 8-bit values. The report directory must be new.

The replay traces up to six regional peak differences per frame. Click an
image for coordinates, or select exact output pixels on a new run with
`--pixel 640,360 --pixel 900,500`. The table shows the last observed change
at each probe. The command log records list and command indices, pipeline
names where available, and raw texel values before and after each change.
These probes observe the presented texture. A final copy can lead back to an
intermediate texture through the ordinary `replay --pixel` tool. Writes of
identical values have no observable change. Each traced present reports
whether its replay reproduced the recorded RGB image. Image comparison also
works when GPU replay is unavailable. The comparison uses the capture and
reference PNGs independently of a game installation.

## Patches

`patches/` holds what changes in Mesa, vkd3d-proton and Wine
(`<name>.<submodule>.patch`: in a submodule of it). Edit under
`deps/<name>`, rebuild with `./setup.sh <name>`, save with
`tools/patch.sh <name>`.

Rebuild Mesa with `./setup.sh mesa` to pick up RADV page-pool budget
accounting and NIR descriptor-heap image coherency. Running `./setup.sh vkd3d`
also updates the DLLs in an existing Wine prefix.

## Credits

Ports from lobomfz/VIctory-xmem:

- [#44](https://github.com/lobomfz/VIctory-xmem/pull/44) by k-qno1: page
  migration, RADV budget accounting and tighter texture allocation.
- [#26](https://github.com/lobomfz/VIctory-xmem/pull/26) by R0dbar: FidelityFX
  scale validation, build and setup fixes, and shader cache repair.
- [#27](https://github.com/lobomfz/VIctory-xmem/pull/27),
  [#34](https://github.com/lobomfz/VIctory-xmem/pull/34) and
  [#35](https://github.com/lobomfz/VIctory-xmem/pull/35) by SemmerSky:
  checkout paths with spaces, `MUTE=1` as a launch argument and vkd3d
  installation into the prefix.
- [#28](https://github.com/lobomfz/VIctory-xmem/pull/28) by ramc1312
  and [#31](https://github.com/lobomfz/VIctory-xmem/pull/31) by LOCKhart07:
  optional quad guard and texture pool compaction.
- [#40](https://github.com/lobomfz/VIctory-xmem/pull/40) by grykom and
  lobomfz: page residency for GPU-read pages the CPU has never touched.
- [#38](https://github.com/lobomfz/VIctory-xmem/pull/38) by HeroOfOlympus and
  [#43](https://github.com/lobomfz/VIctory-xmem/pull/43) by auz466: BVH64
  addressing, hardware RT synchronization and Mesa image coherency.
- [#3](https://github.com/lobomfz/VIctory-xmem/pull/3) by tbarnavon:
  optional host command list recycling limit.


Base: [VIctory-xmem](https://github.com/lobomfz/VIctory-xmem) by lobomfz
(with its contributors, such as Tom1tk's face fix in #29), on
[VIctory](https://github.com/Marvisak/VIctory) by Marvisak and contributors.

Commits here keep their authors: PedroRBC, zocram4cc, EatCodeSleep2, avt0m4t
and AscilCH. The work ported from other forks is credited in each commit
message, with the commit it came from:

- [Coasting](https://codeberg.org/erry/coasting): erry and zocram4cc.
  Descriptor records, the stand-in fix, frame pacing, the FidelityFX host
  profile and the original input.
- [Vertex](https://github.com/proneonn/Vertex) by proneonn: native keyboard
  and mouse, the F4 Controls menu, and many GPU fixes (several carried from
  AnyXboxX pull requests).
- [legendary](https://github.com/maakiopus/Legendary) by maakiopus: the F1 menu,
  output size, the debug HUD and frametime CSV, movie skip, audio DSP, the
  pipeline worker watch, and options from Beqren, edsuuu and foxhound.
- [Dolores](https://git.gtahub.st/Trex/Dolores) by Trex: the settings menu and
  aspect ratio work legendary took.
- [VIctory-BigCheese](https://github.com/computermakemegta6/VIctory-BigCheese):
  FSR 3 frame generation, the early pipeline list, pipeline worker fixes.
- [VIctory-NVIDIA](https://github.com/asdaasdsaddf/VIctory-NVIDIA) (vnv):
  texture, barrier, draw and shadow fixes.
- [dfm](https://github.com/dfmbrollins/victory-linux-nvidia): fence, HLE,
  physical page and memcmp fixes.
- [kcdev1/victory-linux-native](https://github.com/kcdev1/victory-linux-native):
  the launch guard and exact SCC.
- [Vice-Tay](https://github.com/TaynanGT/Vice-Tay): the 4K interface plane at
  1080p, by Maksim Gorbunov, after avatarmanz/VIctory-7900XTX#295.
- [ReVIctory](https://github.com/ReTerryDavis/ReVIctory) by zeex64: indirect mesh
  records run as one-dimensional (no more black shore), masked memory waits,
  submitted lists translated first, early depth wherever asked, DirectStorage
  ordering and wake-ups, GDK header fixes.
- [VKtory](https://github.com/vktory6/VKtory): the XMA pump past empty decode
  steps.
- [Valhalla-xmem](https://github.com/Skrills68/Valhalla-xmem): frame
  generation's threads waiting on fences (`VICTORY_FG_FENCE_WAIT=1`).
- [victory-linux-perf](https://github.com/zocram4cc/victory-linux-perf) by
  zocram4cc and AscilCH: 16 MiB helper stacks, g16 gradients, reference-counted
  APU heap blocks.
- [klbf-lab](https://github.com/PastiiJay/klbf-lab) by PastiiJay: loop
  hoisting, the bind filter, the DirectStorage cache (from kroeeee-eeee).
- [hle-d3d12-amd](https://github.com/LibsMQG/hle-d3d12-amd) (libs),
  [HotScarlett](https://git.ctag-cf.com/hotdaduska/hotscarlett) and jobby's
  Steam Deck harness, for smaller pieces.
- Fixes those forks carried from
  [avatarmanz](https://github.com/avatarmanz/VIctory-7900XTX),
  [fxceless](https://github.com/fxceless/victory-fork),
  [DexNom](https://github.com/DexNom/VIctory) and Pierrot1398.

And everyone VIctory-xmem credits:
[avatarmanz](https://github.com/avatarmanz/VIctory-7900XTX),
[fxceless](https://github.com/fxceless/victory-fork),
[DexNom](https://github.com/DexNom/VIctory),
[Belobug](https://github.com/Belobug/VIctory-Belobug-AMD),
[FQY55kai](https://github.com/FQY55kai/ZJOU-VICTORY),
[myokex](https://github.com/myokex/victory-amd),
[triippywhale](https://github.com/triippywhale/VIctory-7900XTX),
[trustno1-coder](https://github.com/trustno1-coder/VIctory-NVIDIA),
[PastiiJay](https://github.com/PastiiJay/klbf-lab), Geckomacabre and
cxy0072019-sketch.

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).

Third-party code built in from source: [libdeflate](https://github.com/ebiggers/libdeflate)
(MIT, Copyright 2016 Eric Biggers, 2024 Google LLC) through the crates `libdeflate-sys` and
`libdeflater` (Apache-2.0), pinned to 1.26.1 in `Cargo.lock`, used by `VICTORY_DSTORAGE_LIBDEFLATE`.
Cargo compiles its C files with `clang-cl` against the Windows SDK of `setup.sh sdk`, which the build
uses already: no extra step.
