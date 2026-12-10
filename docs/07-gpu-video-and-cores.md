# GPU, video and cores

Almost all of this comes from LEGO, which uses OpenGL on Mesa/nouveau. Manhunt also uses Mesa/nouveau, but there the CPU was the limit (a 2.5× faster GPU changed nothing). RTCW (iortcw's GL1 renderer on devkitPro's Mesa 20.1) added the CPU boost trap below, what OpenGL calls cost on that Mesa, and how to time the GPU, at the end.

## Handheld GPU clock (LEGO, RTCW)

A homebrew starts with the GPU at 307.2 MHz in handheld mode. The official configuration `0x92220008`, through `apmSetPerformanceConfiguration`, gives a 460.8 MHz GPU and 1331.2 MHz memory. It is not an overclock: it is a profile the system itself uses.
- In LEGO, handheld was GPU-limited, and this clock became the default.
- The call returns before the clock changes.
- The IDs mean nothing on their own: `0x92220007` is another combination (memory at 1600 MHz). Not every one is open to an application: `0x00020002` (CPU 1224 MHz) was refused (`0x494`) in RTCW.
- It costs battery and heat. The release notes say so.
- An id Tech 3 GL1 renderer (RTCW) needed none of it: 1280×720 at 60 FPS with the GPU at 307.2 MHz, 5-7 ms of GPU a frame. Measure before raising clocks.

**Read the clocks the system really runs, from the first session.** `clkrst` (`PcvModuleId_GPU`, `PcvModuleId_CpuBus`, `PcvModuleId_EMC`, `clkrstGetClockRate`) at start, after every change and every few seconds. A configuration's readback says what was asked, not what runs. For tests, `clkrstSetClockRate` sets a clock straight (it worked from an application); put it back on exit.

**Pitfall (RTCW): the CPU boost for loading takes the GPU down to 76.8 MHz.** `appletSetCpuBoostMode(ApmCpuBoostMode_FastLoad)` is a configuration of its own (`0x9222000A` in handheld: CPU 1785 MHz, GPU 76.8 MHz, memory 1331.2) and wins over any other while it is on: `apmSetPerformanceConfiguration` is accepted and reads back, and the clocks do not move.
- Left on after the start, it held RTCW at 30 FPS: the GPU took 27.6 ms a frame at 1280×720. Every GPU change tried meanwhile (a faster configuration, lower resolutions, waits before the swap) measured that clock, not the game.
- Turn it on only while loading, and over the whole load: the CPU clock is the whole CPU's, so it also speeds the system's file service (guide 12).

## Fourth core (LEGO)

A homebrew normally gets 3 cores. Launched from a title whose NPDM allows core 3, the port puts background work there: audio and XMA.
- **Run 112, docked:** heavy frames ~12.5 % faster than run 102 at matched load (90 % interval: +2.8 to +23.1). The nvc0 translation reuse came in at the same time, so the gain is not the core's alone. The likely reason: XMA left core 2, which it shared with Mesa's worker.
- **What did not work:** moving the GPU walker to core 3. Frames ended later, because core 3 has system threads ahead of it and every IB moved the thread between cores 0 and 3.
- The emulator has no core 3, so this path can only be tested on the console.
- **Launched the usual way, core 3 is refused (RTCW).** The process core mask is 0x7, and `threadCreate` with core 3 fails with 0xe201, on the console and in Ryubing alike. Log the mask and a probe's result at start before planning for it; cores 1 and 2 are usually the free ones (guide 11).

## Shader caches (LEGO)

- **Mesa's disk cache** enabled and on the card. (An earlier version of this page credited it with worker time falling from 259 s to 41.6 s; those numbers are the nvc0 translations' below, measured with Mesa's cache already on.)
- **nvc0 translations on the card** (log116): Mesa's cache stores only the first part of the compile (GLSL). nouveau's back end (nv50_ir) ran again every session: ~80 % of a program's cost, ~95 ms on the Switch. Now each translation is appended to a file on the card, and the next session loads it before its first translation. Precautions:
  - pointers zeroed in each record, and each fixup's function stored as a number;
  - a checksum per record; a cut record is dropped;
  - the first 8 loaded translations are redone and compared. On any difference, everything is dropped and the file starts over;
  - the file depends on the Mesa version and codegen settings, not on the port's build;
  - a switch turns it off.
  - **Measured on the console (run 119, two sessions in a row; run 118 as the reference):** the second session loaded 1,348 translations (5 MB in 981 ms), checked 57 against a fresh compile with 0 differences, and built each program in 28 ms of worker time instead of 170-240 ms (compile worker time 259 s → 41.6 s). The whole saved list (~1,450 programs) was ready 36 s after boot; frames held for programs fell from 855 ms to 99 ms, the longest frame from 1,874 ms to 597 ms. The writing session paid for it (352 s of worker time against 259 s), because the first version flushed after every record; writing through a 256 KB buffer fixed that (a record cut by closing from HOME is dropped and redone next session).
- **Shader translations (guest shader → GLSL) on the card, keyed to the translator** (log122): the first version took the NRO's build ID as the file's identity, so every rebuild of anything started it over and the next session translated every shader again (a 2.1 s frame in run 120). Now the build hashes the files that decide a translation (the translator's sources, the GPU emulation headers, the SPIR-V Cross and glslang headers, the patch and the compile options) into a generated header, and the file survives builds that do not touch them. The first 8 saved translations per session are still redone and compared. Emulator: a rebuild that changed only the kernel loaded 152 of 153 translations, 8 checked the same. On the console (run 121) it started over once, as expected, when the identity changed format. Pitfall: a host test that compiles the cache code needs the build's generated folder on its include path.
- **A cache-free session on the console, without deleting anything:** `MESA_GLSL_CACHE_DISABLE=true` plus the port's switches.

## ZCULL: exact, no gain (LEGO)

ZCULL was off in Mesa's nvc0 (under `#if 0`). It was turned on, with a pixel comparison (`[ZCULLCHECK]`). Result in run 62: **exact, no gain**. Every draw that writes depth in this game has a real alpha test, and ZCULL cannot learn depth from draws that may discard pixels. Before trying it, check how many depth draws do not discard.

## Video through FFmpeg instead of the recompiled decoder (LEGO)

The game's recompiled WMV3 decoder ran at ~1/3 of real time on the console: sound and picture drifted apart, and the end looked hung. The replacement:
- FFmpeg's WMV3 decoder, fed through the game's own data callbacks, with the Y/U/V planes written where the game expects them;
- on the console (runs 123-126): 13-16 ms per frame, good picture;
- a switch goes back to the game's decoder.

**How it hooks in.** Only the codec is replaced; the game's player keeps its threads, audio, timing and textures. Four functions of the decoder are overridden (strong `PPC_FUNC` definitions, reached because their callers live in other generated files; see the pitfall below):
- *stream header*: a new stream starts here. Take the handle from the argument, not from the codec object, which still held the previous stream's handle on the second play. The header bytes are the data-callback calls made inside this function (LEGO: a 5-byte WMV3 sequence header).
- *data callback*: passed through, and appended to the header while a header read is active. Its arguments give pointer, size and a "more" flag; a distinct return code marks the last piece.
- *decode*: pulls one frame through the callback, decodes it with FFmpeg and marks one picture ready. The codec comes from the header (`00 00 01 0F` → VC-1, otherwise WMV3); width and height from the game's handle.
- *picture out*: copies the planes (I420 or YV12) only if a picture is ready, otherwise returns the game's "no picture" code. Writing a picture when none was waiting corrupted the game's queue.

Build and wiring:
- FFmpeg's own `configure` with `--disable-everything --enable-decoder=wmv3,vc1` makes the config; the aarch64 NEON files are listed by hand. `thread_count = 1`: the decode runs on the game's video thread.
- The bridge is a small C file in a static library. The runtime's weak references alone did not pull it into the link; a strong reference from the platform code did.
- Per-stream state lives in a shared pointer: the first version freed it while the old player's threads could still reach it.
- Every guest pointer the hooks touch goes through the runtime's address folding: a buffer can lie in another view of physical memory.
- The game's own decoder still allocates and frees its buffers around the hooks; logging reservations with both decoders gave the same sequence (guide 11), so the hook leaks nothing.

Bugs that came along, and that apply to any player:
- VMX128 registers that nothing in the recompiled code initialises (the runtime now gives them the right values);
- tearing (next section);
- black screen at the end: the scheduler gave the turn to a thread that had already exited (guide 11).

**Pitfall: overrides and same-file callers.** A strong definition replaces the generated weak one only for calls from other files: callers in the same generated file call a local alias and bypass it. Check where the callers live before choosing the function to hook.

## Tearing in movies with an asynchronous GPU replay (LEGO)

The player rotates three Y/U/V texture sets and rewrites one after D3D's fence says the GPU is done with it. In LEGO the fence completes when the PM4 walker has read the commands, but the render thread replays them later, sometimes frames behind, so it sampled a set the player had already rewritten.
- **Fix:** while a movie plays, a fence wait also waits (off the guest turn, at most 50 ms) until the render thread has read the textures of the published frames: a count of frames published at the swap against a count of frames whose textures the renderer has read.
- **How strict, measured on the console:**

| Variant | Tearing | 61 s trailer took | Time in fence waits | Waits at the 50 ms cap |
|---|---|---|---|---|
| No wait (run 123) | yes | 68 s | 0 | 0 |
| Copy the textures at each interrupt (run 124) | not judged | ~300 s (~6 fps) | | |
| Wait for every published frame (run 125) | gone | 102 s (~18 fps) | 3.1 s every 5 s | ~35 every 5 s |
| Allow 1 frame of lag (run 126, the default) | gone | 73.5 s | 1.3 s every 5 s | 19 in the whole movie |

- Waiting for every frame stalls: the render thread waits for the game's next swap while the game waits in the fence, until the cap. With three rotating sets, one frame of lag still keeps the renderer off the set being rewritten.
- **The emulator pointed the wrong way:** there the strict wait almost doubled the frames shown. Only the console showed its cost.
- Keep counters in the log (`[MOVIEFENCE]`: waits, the renderer's lag, time waited, cap hits) and the lag as a setting.

## Resolve hand-over instead of a copy (LEGO)

The 360 renders into EDRAM and "resolves" (copies) the result into a texture. In LEGO's renderer each resolve was a GPU copy: 4.7 ms of 29.3 ms of GPU time in heavy handheld frames (run 120).
- **Change:** when a colour resolve copies a whole render target, from its origin into the origin of a destination as wide as the target, and the target is cleared right after, the target's storage is handed to the destination instead of copied; the target takes the destination's old storage, so the two alternate.
- The render targets were 2,048 rows tall, so the destination samples through a view that sees only its rows: a Mesa edit adds a sampling height per texture object, used as the texture header's height. No shader changes.
- **Measured on the console (run 121, A/B every 6 s in one session, 75 heavy frames per state):** GPU per heavy frame, median, 26.70 → 25.38 ms (−5 %); resolves 4.79 → 3.15 ms; FPS at 1,300+ draws 32.8 → 34.1. No picture fault seen on the console; on by default since.
- Judge the picture on the console: the emulator returned noise for resolved textures and looked dark with the change on.

## One tile instead of three (LEGO)

The game drew its world three times per frame because of the 360's EDRAM. The engine's layout function had a plain path; forcing that path, without changing MSAA or resolution, was one of the two largest CPU steps of the port. In another 360 game, look for what EDRAM makes the engine repeat.

## GL calls that wait for the GPU on the Switch's Mesa (RTCW)

Found with the sampling profiler (guide 06), which names the waits; Mesa 20.1 from devkitPro (nouveau, nvc0).

| Call | What it does here | Seen |
|---|---|---|
| `glFinish`, `glClientWaitSync` with a timeout | Waits by **spinning** in `nouveau_fence_wait`: the wait counts as CPU time (guide 01) | Console: 26 ms of CPU per frame in the back end |
| `glReadPixels` of one depth value (Quake III's flare test, every flare, every frame) | Waits for the GPU to finish everything sent so far: CPU and GPU take turns | Emulator, profiler: 22-30 % of the back end |
| The same read into a pixel buffer object | Still waits: Mesa reads depth as float through the CPU (`st_MapRenderbuffer`) | Emulator, profiler |
| An occlusion query's result (`GL_QUERY_RESULT`), even two frames later | Waits for the newest query, not that one: nvc0 keeps queries in one buffer | Emulator, profiler |
| `GL_QUERY_RESULT_AVAILABLE` | Never says yes without a wait elsewhere | Emulator |
| An occlusion query written by the GPU into a buffer of its own (`GL_ARB_query_buffer_object`), one buffer per frame of a ring of 3, read two frames later | **No wait**: the buffer's last GPU write was two frames ago | Emulator: back-end waits 30 % → 7.5 %, every result used, in-game screenshots the same as the engine's test |
| The same kind of buffer (timestamps) read with `glGetBufferSubData` right after the swap, one frame after the GPU wrote it | Waits in `nouveau_fence_wait` for that frame | Emulator: back-end CPU 2 → 5 ms per frame. Read just before the buffer is reused, in a ring of 6: no wait, back end 2 ms |

**A flare test without a read** (Quake III's lens flares): draw one invisible point where the flare is, a little nearer the eye than the engine's own depth tolerance (24 units in RTCW), inside an occlusion query, and read the result through the query buffer two frames later (33 ms: the flare fades anyway). Behind a switch, with the engine's read as the other choice.

**Pitfall that came with it:** the engine's flare test also cleared a "finished" flag (`glState.finishCalled = qfalse`), which made the swap call `glFinish`. The new path skipped the read but still cleared the flag, so every frame with a flare ended in a spinning `glFinish`. When replacing a sync path, check what else it set.

## GPU time by part of the frame (RTCW)

- A `GL_TIME_ELAPSED` query around each whole frame, read a few frames later, gives the GPU time per frame. Only one such query can be open, so parts of the frame use `glQueryCounter(GL_TIMESTAMP)` pairs instead, e.g. around each 3D scene (the rest of the frame is 2D: HUD, menus).
- **A timeline:** a timestamp at the frame's start and end and at each change of the kind of surface (sky, opaque, alpha-tested, blended, fog, 2D), written by the GPU into a buffer per frame (`GL_ARB_query_buffer_object`) and read just before the buffer is reused (the table above: read sooner, it waits). It gives the time per kind of surface and the GPU's idle gap between frames.
- **On the console the GPU's clock runs at 0.614 of real time** (Mesa 20.1, nvc0): frames 33.3 ms apart were 20.48 apart on it (a frame's span plus the gap to the next), and 16.7 ms frames 10.24, with the GPU at 76.8 and at 460.8 MHz alike. So `GL_TIME_ELAPSED` and timestamps read 1.6 times short. Calibrate: over many frames the GPU starts frames exactly as often as the CPU does, so the two clocks' frame periods give the ratio.
- **A cross-check without the timer:** wait for the GPU right before the swap (a fence) and time the wait. It is how long the GPU still had after the CPU sent the whole frame; it showed the timer's 1.6 before the calibration did.
- Works on the console. In Ryubing the values are tiny or 0, and the ratio is meaningless.
- With the GPU logged once a second, a session can switch one renderer feature off at a time and read its GPU cost (guide 06).

## Render resolution and the screen (RTCW)

- **Lower resolution cuts the GPU time less than the pixels:** at 90 %, 80 % and 75 % of 1280×720 (81 %, 64 % and 56 % of the pixels), RTCW's GPU time fell 15 %, 29 % and 36 % (measured with the GPU at 76.8 MHz). A setting, applied at the next video restart. Fix the clocks first: there it was not needed at all.
- **The frame chain:** devkitPro's Mesa (`switch-mesa`, EGL platform patch) gives the window 3 buffers. When the GPU is the limit, `eglSwapInterval(0)` and waits before the swap change nothing.
- **Where the frame waits:** the wait for a free window buffer comes at the next frame's first draw (`st_framebuffer_validate` → `nwindowDequeueBuffer`), so a timer per part of the frame puts it in the renderer, not in the swap.

## Handheld CPU and memory clocks (LOTR)

LOTR in handheld is limited by the CPU chain, not only the GPU.
- **CPU 1785 MHz in handheld** (the docked clock), set through `clkrst` (`pcv` before firmware 8.0), as sys-clk does: +27.5 % frames/s in the open world against 1224 MHz (17.1 → 21.8 at ~5,930 draws, console); ~+30 % in the release's measures. A thermal guard drops it to 1020 MHz for the rest of the launch if the SoC passes 70 °C. It is an overclock for handheld: battery and heat; the release says so, and a switch turns it off.
- **Memory 1600 MHz in handheld** (`apmSetPerformanceConfiguration(0x92220007)`): +5.1 % frames/s (console).
- After a CPU gain, check whether the GPU became the ceiling: at full resolution the 1785 MHz clock gave +11.3 % only, because the GPU took over.

## Threads over cores (LOTR)

Measured in-session on the console, handheld:

| Change | Result |
|---|---|
| Guest threads that do not touch the turn's state run beside the turn, not inside it | **+72.1 %** frames/s |
| Free (non-guest) threads spread over cores 0-2 | **+30.8 %** |
| The XAudio thread on core 3 | render thread's replay 40.5 → 33.0 ms |
| Main and render threads allowed on core 3 too | **−1.7 %** (a loss: system work sits there) |
| The ring's command walk moved off the turn, to core 3 | **−33 %** (the game waits for the walk anyway; the turn idled half the time, and core moves cost) |

Core 3 helps work that nothing waits for, and hurts work on the critical chain.

## Saved programs at boot: a cap (LOTR)

Preparing every saved GL program at boot (~3,200 in a long-played cache) holds memory for programs most sessions never draw. A cap of 600 at boot freed ~150 MB of host memory with fewer compile hitches in play and no refused program (console). A switch builds them all.

## SD card writes while the GPU works (LOTR)

In handheld, many small file writes on the SD card stalled GPU submits: the GPU idle, and even a zero-timeout fence query blocked for seconds, so the whole GPU service stopped answering. Appends to one open file barely did.
- **Change:** each cache (Mesa's GLSL entries through `-Wl,--wrap=disk_cache_put,--wrap=disk_cache_get`; the port's saved programs) is one append-only file: zlib level 1, a CRC per record, 256 KB appends every 15 s and on focus loss, a torn tail cut at open.
- **Measured (console, handheld, in-session A/B, a new player's first session):** stuck submits 0.59 against 4.29 s a minute. The saved programs read in about 3 s at boot instead of about 90 s.
- **The port's own debug log is not free:** ~1 MB a minute in ~1 KB writes kept the card busy 16-35 s a minute. Batch it, and leave it off in releases.
- **The same change in LEGO Star Wars** (console, handheld, runs 134-136): stuck submits 0 s in 6 pack phases against 0-2.6 s in 5 file phases. A boot with a full cache queued its saved programs in 2.1 s against 48.1 s, and a new shader cost ~7 ms of card time against ~220 ms. The first launch moved 4,414 existing files into the packs once, in the background (about a minute of writes, 0.74 s of stuck submits); the old files stay, so going back is a switch. Batched log writes there: ~0.4 against ~5.5 s of card time a minute.
- How the cause was shown: guide 06, "Provoke the suspect on purpose" and "Card traffic census".

## A read buffer for the nvc0 translation file (LOTR, then LEGO Star Wars)

Mesa reads the file of nouveau back-end translations kept on the card (`lsw_nvc0.bin`, 10-15 MB) through stdio, with newlib's 1 KB buffer: thousands of small reads through the card's file system at boot.
- **Change:** `-Wl,--wrap=fopen`, and for that file only, opened for reading, `setvbuf(f, nullptr, _IOFBF, 256 << 10)`. Mesa is not rebuilt.
- **Measured in LEGO Star Wars (console, 15 launches without against 2 with):** 0.18-0.22 against 0.040-0.043 ms per KB; 14.4 MB loaded in about 0.6 s. Any cache file read in small pieces at boot is worth the same check.

## Cuts that measured nothing (LEGO Star Wars)

What is left of a heavy handheld frame there is pixel shading (a bench there: a trivial pixel shader removes as much GPU time as no pixels at all), plus clears and copies that cost the same however they are issued. Two exact cuts tried against that, each as an A/B letter (run 137, 36 visits of 1300+ draws):
- **The float constants of the two costliest full-screen post passes written into the shader as literals** (exact bits through `uintBitsToFloat`, so the compiler folds them; every draw used the variant): 2.11 against 2.06 ms and 1.53 against 1.52 ms. Those passes wait on texture reads and memory, not arithmetic.
- **The 1:1 present blit with `GL_NEAREST` instead of `GL_LINEAR`:** 1.12 ms either way.
- Frames/s +0.3 and +0.6 %, inside ±2.5 %. Before folding constants into a shader, check that its time goes to arithmetic (a bench with textures unbound tells).

## Internal resolution in handheld (LOTR)

When the handheld frame is limited by pixels, draw the 3D scene smaller and scale it up.
- 3/4 a side: +3.8 to +7.6 % frames/s, and every guest thread's ns per call −4.1 % (less GPU contention).
- 5/8 against 3/4: **+7.5 %** frames/s (90 % interval +1.4 to +13.5), the median frame unchanged, the gain in the slow frames. Default in LOTR's release; the HUD is scaled with the scene.
- **Pitfall:** one rounding function for every guest edge (viewport, scissor, resolve rectangles, copies). The first version mapped the viewport as floats and the rest by nearest: passes drew 157 of 158 rows at 7/8, and a black band reached the bottom of the picture at 7/8 and 5/8. The emulator check ran only at 3/4, where every edge maps exactly. Check the picture at each scale's edges.

## Price each pass before cutting (LOTR)

- Price a cut from its own GPU stamps averaged over many frames, not by analogy: four dead depth clears were priced at ~1.1 ms a frame from other clears; their own passes cost 0.1 ms.
- Know what a stamp holds: a stamp covers everything since the previous one.
- **On this GPU a full-target clear costs about as much as a draw over it** (memory-bound; no compression on this Mesa path): turning clear rectangles into `glClearBuffer` gave nothing back.
- Read the plan's own counters before building a cut against what a capture shows: the capture listed the G-buffer twice, and the plan already drew it once.
- What priced cuts gave in LOTR, handheld: no sun shadows +12-16 %, no water-reflection render +6 %, G-buffer tile copies handed over as one per target −1.39 ms of GPU.

## A `glGet` on the frame's path drains Mesa's glthread (LOTR)

Under Mesa's glthread a `glGet*` cannot be queued: the calling thread waits until the worker has run everything before it. A helper that read the viewport, scissor and depth range back at every clear quad (~12 a frame) made 65 % of the render thread's waits `_mesa_glthread_finish` under `_mesa_marshal_GetIntegerv`. Reading the port's own shadow of those states instead cut the render thread's replay by 14 ms (console; 65,536 clear quads checked equal in the emulator). Grep the replay for `glGet` and `glIs*` calls; count `_mesa_glthread_finish` per GL call in the emulator to find the rest.

## Xenos details the GL replay must emulate (LOTR)

Each of these showed as a wrong picture or a hang, not as an error:
- **Resolve exponent bias.** `RB_COPY_DEST_INFO` bits 16-21 scale every colour resolve by 2^bias (Xenia's `resolve.xesli`). LOTR copies its 7e3 HDR scene with +11 into a 16-bit target and reads it back expecting the scale; without it the picture was wrong.
- **3D textures.** A cutscene composite grades the picture through a 64×32×16 volume LUT. The texture decoder refused 3D fetches and bound a dummy, so cutscenes came out black except the subtitles. Volumes now decode (Xenia's `Tiled3D`) into `GL_TEXTURE_3D`. Found by diffing the pixel shaders of a black frame against a good one; the black cutscenes had first been taken for video.
- **A resolve never writes a block-compressed format.** A DXT1 fetch sized at 4 bytes a pixel spanned 16 MB, a resolve fell on one of its rows, and the texture became a black resolved target (black rocks). Block-compressed fetches no longer take resolved data.
- **`IM_LOAD` copies the shader when the command processor reaches it.** The walk kept a vertex shader's address and read its bytes at each draw; the game re-patches the slot (vertex-fetch strides) as soon as the fence after the `IM_LOAD` passes, while later draws still run the copy. Draws across that boundary ran another stream's stride (stretched triangles in 200 of 6,032 frames; 0 of 6,000 with the copy taken at the walk). Emulate a packet that copies as a copy.
- **Occlusion queries.** D3D polls the 32-byte sample-count record until the GPU overwrites its end marker 0xFFFFFEED; `EVENT_WRITE_ZPD` must write it (as Xenia does), or the polling thread spins.
- **A fence polled from memory.** The ring was walked only from hooked D3D waits; `GetData` reads the fence memory itself, so 3 kicked dwords holding the query's fence were never walked and the thread spun forever. When a poll answers "not ready" and the ring holds unwalked work, walk it and ask again.
- **Memexport copies.** The game moves resources inside its GPU heap with a memexport vertex shader (64 bytes a point). A replay with no memexport dropped the draw, the moved buffers kept stale bytes, and 91-99 % of the level's indexed draws read past their vertex buffers. Running that copy on the CPU when the walk records it took the over-reads to 0-2 %. A census of over-reads (indices × stride against the fetch size, one frame in 300) turned "garbled scene" into a number first.
