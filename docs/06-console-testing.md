# Console testing

Only the console measures speed. Console sessions are the scarcest resource, so each one has to count.

## Hands-off A/B kit (Manhunt)

A folder to copy to the SD card root, with:
- `game-a.nro` and `game-b.nro` (the two builds);
- a test settings file: the normal settings, the perf report every 2 s, the pad script and the auto exit;
- the normal settings kept aside, to go back to playing;
- a step-by-step `README.txt` written for someone non-technical.

A session opens a, waits for it to return to the menu by itself, opens b, waits again, and brings back both logs. Then, on the PC, `tools/ab_compare.py log-a.txt log-b.txt`.

### One log per build with a single settings file

The log path accepts `{nro}`, replaced by the running NRO's file name:
```
MANHUNT_LOG_FILE=sdmc:/switch/game/log-{nro}.txt
```
The name comes from `argv[0]`. Both builds write separate logs with the same settings.

### What to compare

`ab_compare.py` uses only heavy-scene samples (in Manhunt, over 20,000 vertices per frame) and prints the medians of FPS, game-thread CPU, graphics CPU, audio CPU, GL time per draw and the share of slow frames. Compare the draws per frame too: more draws means a heavier scene, and then the comparison does not hold.

One pair of runs is noisy (the script drifts and scenes change a little). Run a, b, a, b before trusting a difference under ~5 %. Same mode, same charger, same clocks.

## A/B within one session (LEGO)

When a change can be switched during play, one build is enough:
- `LSWTCS_ABSTATES=<state1>,<state2>,...`: the port cycles the states on a fixed period and marks in the log which state each sample belongs to;
- include two identical states (null control). Their difference is the session's noise (guide 01).

## One session, many answers (RTCW)

A session that stands still at a fixed scene and changes one thing at a time answers several questions in one trip:
- states with a label on every log line (a setting the script changes); **8 s each is enough** at a steady frame rate, so two maps with 7-12 states fit in 3-7 minutes. A 17-minute session was too long;
- **the clocks in the log** at start, after every change and every few seconds (guide 07): the first thing to read in every session;
- **a reference state set explicitly** before the others: every setting at its known value, not whatever the saved settings hold;
- **a cause control:** when a fix rests on a cause, one state turns the cause back on (the old CPU boost brought the old 30 FPS back): that proves it in the same session;
- **null control:** the reference state again at the end;
- what changes between states happens under a label of its own, so no state gets a second of the one before; changes that must settle (clocks) wait a second and a half;
- settings that need a video restart go through the port's own restart command, which sets the Switch's resolution first: one restart in and one out;
- test-only settings are not saved in the player's config, and clocks set for a test go back on exit, so the game is the same after the test;
- a scripted stretch of play, and free play after it: standing still is lighter than play;
- the session is checked in the emulator first in its short form (guide 05).

**Script what the session must answer; manual steps are a bonus.** In four RTCW sessions in a row the manual part (quick save, docking, HOME, the menus) left little or no trace in the log: steps were skipped, and the log cannot show which menu someone used. What the session must answer goes in the script, with a screenshot per state and the log lines that prove it ran; ask for the screenshots folder by name along with the log.

## Staging the session (LEGO)

`stage_run.py <label>` (generic version: `tools/stage_console.py`) prepares the card and refuses silly mistakes:
- refuses a build whose NACP version does not end with the label, or whose NRO is older than its ELF;
- keeps the ELF aside (to read crash stacks later) and refuses to overwrite a different ELF with the same label;
- checks each copy's SHA-256 and writes a manifest that another script checks on the card;
- writes the test request listing only the files that changed since last time.

## Measuring without FPS

FPS mixes CPU, GPU and scene. Metrics that helped more:
- **CPU per game-function call** (LEGO): stable across sessions (~3 %) and sensitive to generated-code changes.
- **Frames binned by load** (LEGO): compares frame times only between frames with a similar draw count, with a confidence interval.
- **Sampling profiler behind a switch** (LEGO, `LSWTCS_HWPROF=2`; Manhunt, `MANHUNT_CALL_PROFILE`; RTCW, `RTC_PROFILE=2`): shows where the time goes before any change. RTCW's (generic version `tools/sampling_profiler.c`, report `tools/profile_report.py`) adds three things:
  - the call chain follows the frame pointers: build your code with `-fno-omit-frame-pointer`, and since code without them (Mesa, libnx) leaves x29 alone, a sample deep in the driver still names the game function that called it. LEGO's stack scan could only say what was *probably* calling;
  - x29 then points at the frame of the last function that has one, so the frame chain alone skips the driver's own calls and the return into that function. Those are in the stack below the last frame record, which is scanned first, each word checked: the BL before it must go into the function of the frame found before it (a BLR is kept once a later checked call leads into it). Unchecked, the scan put old return addresses left in the driver's locals into the chain: cgame's system call dispatcher inside a libnx wait, in most samples of an RTCW profile;
  - a sample at an SVC is a wait, and the report names the game function that waited and the system call it waited in;
  - each sample carries the frame phase and the A/B label, so one profile covers every state of a session. Loads get a label of their own (RTCW: `LD` from the load's start to its end), and `profile_report.py --label LD` shows only them: that is how the metadata requests of guide 12 were found.
- **Per-thread CPU in the periodic report** (Manhunt, `[perf]` every 2 s): game, graphics, audio and APU apart. Busy per core and every thread of the process: guide 11.
- **Wall and CPU time per part of the frame** (RTCW): the difference is waiting (guide 01).

## More from LOTR

### Stage the whole settings file, under the name the port reads
Three console sessions in a row answered no A/B question: the request asked for lines added to the settings file, then to copy a test file the port never reads. Stage the test settings as the file the port reads (the plain one beside it under another name), and check the logged settings first when the logs come back.

### Cost each diagnostic before a performance session
A check of every indexed draw, left on in a console profile, cost ~23 ms of a 76-106 ms frame in every state; the relative A/B survived, the absolute frame rate did not. A diagnostic left on for months (10.5 MB per capture frame) crashed a session on a nearly full heap. Turn each diagnostic off once its question is answered.

### A/B of phases whose lines carry no frame number
When the phase lines (A / B, 60 s each) carry no frame serial, bin the other lines by their position in the log between phase lines; then check the phases are matched on what drives the metric (loads, area, draws) before reading it. Leave out the minutes holding a capture and the minute after: a capture writes hundreds of MB and falls in whichever phase is on.

### Boot A/B over launches
A boot is one sample, and LEGO Star Wars' boot stall varied 20× between launches with the same reads. A counter file on the card makes odd launches one way and even the other; the launch that converts a cache is left out. Compare with a Welch interval over several launches.

### A "new player" mode
A switch that points every cache at an empty folder of its own, leaving the real caches untouched (a second value keeps that folder for a warm second run), gives the first-session experience on demand, on the console and in the emulator.

### A cache format change: cold and warm, on and off, then over the old format
Count entries written, read back and compiled again in each case; test the branch that migrates from the old format from an empty starting state (move the new file away first): one migration never ran on the console because the emulator's pack was already full.

### Card traffic census at libnx's own calls
`-Wl,--wrap=fsFileRead,fsFileWrite,fsFsCreateFile,fsFsRenameFile,fsFsDeleteFile,fsFsOpenFile,fsFileFlush` catches every card access from any library (newlib, Mesa, the guest's file layer, logs). Report per thread and minute; enable it after the settings file is read (a setting cached in a hook is otherwise read on the first file call, which is the read of the settings file itself).

### A system service that stops answering
When GPU submits hang: report every channel's last fence while a submit is stuck; a zero-timeout query that blocks too means the service, not the GPU. Then line up the port's own resource use per minute (card writes, memory, submits) beside the stuck minutes.

### Glitches that last one frame
A capture taken after a one-frame glitch cannot show it. Keep a short history of recent frames (their draw lists) in memory and dump it on demand.
