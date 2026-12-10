# Runtime: guest memory and threads

From LEGO (XenonRecomp). The runtime there gives the game a 4 GB guest window in which a guest address is the memory itself: one 512 MB block is mapped at guest 0x80000000, and the 360's other views of physical memory (0xA0000000, 0xC0000000, ...) fold onto it (`address & 0x9FFFFFFF` for addresses with the top bit set). Most of what follows comes from that model, and applies to any runtime built the same way.

## Write the memory map down, in the code (LEGO)

Four bugs in a row came from not knowing who owned an address range. LEGO's map, as it ended up:

| Guest range | Owner |
|---|---|
| 0x82000000 + image size | the executable image |
| just below 0x83600000 | the main thread's stack (`r1 = 0x835FFFF0` at start, growing down) |
| 0x84000000-0x88000000 | the virtual heap (`NtAllocateVirtualMemory`), a bump allocator |
| from 0x88000000 | the physical allocator (`MmAllocatePhysicalMemoryEx`): first the main thread's PCR, then a 370 MB block the game asks for at boot (a constant in the image) |
| 0xA0000000-0xA2000000 | more physical blocks (the same memory as 0x80000000-0x82000000) |

What went wrong, each found from a crash:
- **The virtual heap ran into the physical blocks.** The bump allocator had 64 MB before 0x88000000 and never reused a range. Each new instance of the title movie's player reserved fresh heaps, so the second one put its picture buffer over the main thread's PCR, and a later read of `[[r13 + 256] + 332]` (the current thread) faulted at 0x11111xxx: the PCR page was full of 0x11 bytes (most likely picture data: near-black luma). Found with a probe in the getter's override that printed the PCR words (see guide 05 for how the fault was located).
- **The physical allocator's ceiling overlapped the virtual heap.** It handed out up to 0xA8000000, and 0xA4000000-0xA8000000 is the same memory as 0x84000000-0x88000000. Latent until the heap grew.
- **A range taken as free held the main stack.** Space after the image looked unused; zeroing a 6.6 MB block there wiped the stack, and the next player failed at once (console run 127).
- **Released pages kept their old bytes.** `NtFreeVirtualMemory` was a no-op. The player decommits its heap pages when a movie ends and commits them again for the next play, expecting zeros; it found old list nodes and pictures, and crashed in its file-block list. Zeroing decommitted and released ranges fixed the replay through the same player (emulator, then console run 125).

What to do:
- Keep the table above as a comment next to the allocators, and update it when anything moves.
- At every boundary, **refuse instead of overwriting**: a reservation that does not fit returns `STATUS_NO_MEMORY`. In LEGO that turned a crash into a failure the game survives (console run 128: the movie's second player failed, the screen stayed black, a button press went on to the game).
- Zero decommitted and released pages, as the console does.
- Watch aliases: every view of physical memory folds onto the same bytes, so a range is free only if it is free in every view.

## A reservation costs real memory here, not on the console (LEGO)

On the 360, `MEM_RESERVE` is address space; memory is spent only by `MEM_COMMIT`. In a runtime where address equals memory, every reserved byte is real. LEGO's growable heap reserves segments (2, 4, 8, then 16 or 32 MB when a new movie player starts), decommits their pages when they are free, and never releases the segments. That is free on the console and was the leak here (about 30 MB per new player).
- Before blaming your own hooks, log every reservation and release with the caller's `lr` and compare with the game's original path switched back on. In LEGO the sequence was the same with FFmpeg and with the game's decoder, so the leak was the game's, not the hook's.
- Lazy reservations (address space now, memory on commit) need a range outside the 512 MB and memory mapped on commit. Tried in LEGO (log135-136, behind switches, off by default): it hit the console's mapping limit (next section) and, mapped up front, froze the emulator when a second player started. **Not solved.**
- Reusing released ranges looked risky: with reuse, 2 of 10 new-player runs corrupted the game's heap; without it, 0 of 10. The samples were mixed with the stack bug above, so this is a caution, **not a proven cause**. The safe default kept the plain bump allocator.

## The console limits run-time memory mappings (LEGO)

Mapping heap memory into the guest window (`svcCreateCodeMemory` + `svcControlCodeMemory(CodeMapOperation_MapOwner)`) works at boot for every range. At run time, on the console, the fifth extra 1 MB mapping failed with **rc 0xCE01** (kernel module, description 103, out of a resource) after four had worked (console run 127). The emulator runs never needed more than four such chunks, so whether Ryubing has the same limit is not known; it did map one 64 MB range at run time.
- Plan every mapping at boot, or map one large range on first use (the single 64 MB mapping: **UNVERIFIED on the console**).
- Do not take a pass in the emulator as proof for kernel resource limits (handles, mappings, memory blocks): test the worst case on the console.

## Cooperative scheduler: an exited thread must never come back (LEGO)

LEGO runs guest threads one at a time under a turn (a GIL with explicit hand-offs). The title movie ended on a black screen in about 1 run in 5: `KeResumeThread` (or `ResumeThread`) put the player's demux thread back in the rotation after it had exited, and the turn waited for it forever.
- Mark a thread as gone when it leaves, and refuse to add a gone id again (log the refusal: `[SCHED] slot N ... not added again`).
- A watchdog thread that notices the turn not moving while others wait, prints who holds it and hands the turn on, found this in the emulator and is cheap to keep (`[SCHEDWATCH]`, behind a switch). Both pieces, against a minimal scheduler: `tools/sched_watchdog.cpp`.
- Confirmed on the console in run 124: the refusal lines printed and the game went back to the title.

## Finding where a guest thread spends time without a profiler (LEGO)

A host thread that polls a guest thread's context (its `lr` and frame chain) every 20-500 µs is cheap and showed the main thread's trail before a crash, but it missed events that happen within microseconds: a probe inside the code path (an override of a function called from another file) catches them. When the game stalls, a GDB dump of every thread's stack (guide 05) shows which guest thread holds the turn.

## Which cores and threads are busy (RTCW)

Two measures, both in `tools/core_usage.c`:
- **Busy per core.** The kernel gives a core's idle time (`svcGetInfo` `InfoType_IdleTickCount`) only to a thread running on that core. A small thread pinned to each of cores 0-2, at a high priority, wakes once a second and reads it.
- **Every thread of the process.** `-Wl,--wrap=threadCreate` sees every thread anyone creates (SDL, Mesa, newlib's pthreads), with the creating calls from the frame pointer chain; its CPU share comes from `InfoType_ThreadTickCount`. In the emulator this listed SDL's audio thread and showed Mesa had none.

What it showed on the console (RTCW, iortcw's single-threaded engine): the main thread, allowed on any core, did everything and moved between cores 0 and 1; core 2 sat idle. In a scene where frames waited for the GPU, the cores were 15-33 % busy: no CPU work would have helped there. Read busy shares with the CPU clock beside them (guide 07): the same work is about 1.75 times busier at 1020 MHz than at 1785. A second thread (the renderer's back end, as Quake III's SMP mode did) has two free cores to use when the CPU is the limit (**UNVERIFIED**: untried). Core 3 is not one of them when launched the usual way: the process core mask is 0x7 (guide 07). For loads, the other candidate is a reader thread on core 1 that reads the next pk3 blocks while core 0 inflates and parses (**UNVERIFIED**: untried; in RTCW the reads were ~4 s of a 10-13.5 s load at ~19 MB/s).

## Every guest thread needs its own TLS block and its own id (LOTR)

Two fields of a thread's PCR/KTHREAD that a runtime can leave at zero without any crash nearby:
- **TLS block (PCR+0).** LOTR reads its current-thread descriptor as `[[r13]+4]`. With PCR+0 = 0, every thread shared guest word 0x00000004: the only job-executor thread posted jobs for itself and polled for their result forever (a load that never finished). Fix: a per-thread TLS block sized from the XEX's TLS header (optional header 0x20104), its address at PCR+0. Found by diffing the console's job log against the emulator's at the same point, then print hooks on the executor.
- **Thread id (KTHREAD+0x14C, read by `GetCurrentThreadId` as `[[r13+256]+0x14C]`).** The runtime zero-filled each PCR and never wrote an id. XAudio's `DestroyVoice` does nothing when the caller's id is in XAudio's list of its own threads; with every id 0, every caller matched, no voice was ever freed and the sound heap filled in every run (then the game's allocator returned 0 and the game crashed). One id per thread, also returned by `ExCreateThread`: XMA contexts 208 created / 192 released (before: 137 / 0); on the console, no out-of-memory line in 687 s. The same zero id fed D3D's device-owner test and the C runtime's per-thread data.
- **How the id bug was found:** a census of the game allocator's live blocks by caller, then the allocator chain, then call counts per layer (the sound objects *were* destroyed, so the leak sat below them), then a static read of `DestroyVoice`. A string of runs went to a wrong reading first: a hook below `DestroyVoice`'s early exit counted no destroys, read as "the game never destroys a voice". Count the layer above before blaming the one below.

## A wait with no timeout is infinite (LOTR)

A cooperative scheduler bounds waits so the turn moves (16 ms in LEGO's runtime). That is safe only when the caller loops on the result. XAudio's render-driver callback waits for its next frame with a NULL timeout and submits only when the wait succeeds; each early STATUS_TIMEOUT cost the audio worker one of its 8 credits, and after 8 the sound stopped for good (about 4 minutes into a session). Fix: no limit at that call site, and a credit given back when a callback submits nothing (two switches). Emulator: sound to the end, with waits up to 153 ms. When a guest wait with a NULL timeout returns early, read the caller first.

## The game sizes its heaps from `MmQueryStatistics` (LOTR)

LOTR sizes its heaps from what `MmQueryStatistics` reports (a real 360 gives ~190-200 MB available). The runtime's answer was 144 MB: 24.7 MB free at start, 4.4 MB after the intro, then the game's allocator returned 0 and a null buffer was used as a pointer (crashes at guest 0x00100000 in three emulator runs and one console session). Fix: more physical memory below the image (176 MB, the game's minimum free stays above 32 MB). Before guessing sizes, ask the game's own heap queries and log the free space at each load.

## Folders and file times through the kernel's file API (LOTR)

The guest C runtime's `FindFirstFile` opens the folder with `NtOpenFile` (options 0x4021: a directory) and lists it with `NtQueryDirectoryFile`, reached through the import table. LEGO Star Wars never needed either (it reads its save dates with `NtQueryInformationFile`); LOTR's Load Game screen does, and showed every save as "1/1/0 0:00" because `NtOpenFile` could not open a folder and `NtQueryDirectoryFile` was a stub answering "no more files".
- **Fix:** `NtOpenFile` opens a folder under a mounted content root; `NtQueryDirectoryFile` lists it, one `X_FILE_DIRECTORY_INFORMATION` a call (big-endian: four times at +8/+16/+24/+32, end of file +40, allocation +48, attributes +56, name length +60, name +64), honouring the mask (an `ANSI_STRING`) and RestartScan, answering STATUS_NO_SUCH_FILE when nothing matches, STATUS_NO_MORE_FILES at the end and STATUS_BUFFER_OVERFLOW when the entry does not fit. Unknown handles keep the old answer.
- **File times:** the runtime keeps each save file's write time beside it (an 8-byte little-endian FILETIME in a side file, written on create and truncate) and answers every time query from it.
- **Time zone:** the guest's `GetTimeZoneInformation` reads `ExGetXConfigSetting(3, 1..7)`; answer from the Switch's own zone, or every date shows in UTC.
- **Check:** emulator, the Load Game screen reached through the pause menu: the folder opened, `GAME1` listed with its write date, the zone settings read, the date converted. **The picture on the console: UNVERIFIED.**
- **Finding it:** search the image for the date's format string (`%d/%d/%d %d:%.2d`), follow the record it prints back to the function that fills it, and from there to the kernel call that fails.

## One save container per port (LOTR)

A runtime copied from another port carries that port's save-data application ID. LOTR's builds used LEGO Star Wars' ID, so both games opened the same save container and each listed the other's saves. Fix: LOTR's own ID, and a migration at the first launch: mount the old container (never creating it), copy only this game's packages (recognised by name), commit, delete nothing if any copy failed, then remove the moved packages from the old container and commit that. Console: 2 packages, 9 files moved, both commits 0x0, the other game's slot list clean again. Give a new port its own ID before its first public build.

## Multi-stream XMA: follow each stream's own packets (LOTR)

Two or three XMA contexts can share one input buffer, each following its own packets by the packet header's skip count. After a frame split across packets 60 and 63, packet 63 had no frame start (offset 0x7FFF), and Xenia's `GetNextPacketReadOffset` went on to the next *sequential* packet (64, the other stream's). That context gave the buffer up, the other stopped with a full output buffer, and the game, which refills only when both are done, deadlocked: music stopped, the cutscene clock (driven by the sound) stopped, the game never left the cutscene. Fix: follow skip count + 1 in that scan. Emulator: both contexts walk to the end of the file together.
- Pitfall met on the way: per-context "valid bit rose / fell" counts sampled every ~4 ms looked like unequal progress (321 / 574 / 623); the decoder's own totals around each work call were equal. Count at the decoder, not by sampling a flag.
