# RX 6700 XT findings: `game.exe` device removal

Scope: title `D:\kyoto-dump-gta\game.exe` (title ID 7952987A) on this machine, launched with `scripts\play.ps1`.

## Summary

- The host device was removed (`0x887A0005`, then `0x887A0007`) during the first world load, about 60–90 s after start, whenever submissions were sent ahead (`VICTORY_LATE_WAIT` > 0, which `VICTORY_RELAY` turns on).
- **Cause, from a GPU ETW trace:** the video memory manager runs out of room in a **2 GB aperture segment** (system memory the card maps; segment 2 to `D3DKMTQueryStatistics`, 3 in ETW). It holds the driver's command buffers (1 MB + 64 KB per D3D12 command list, growing with what a list records), our upload scratch chunks and our `D3D12_HEAP_TYPE_CUSTOM` write-back buffers. The next allocation that can only live there cannot be made resident (`ReserveResource` → `0xC0000001`, 46 tries), and the kernel scheduler marks our device as faulted (`VidSchMarkDeviceAsError`, reason 12). No GPU hang, no page fault, no timed-out packet.
- With send-ahead the host lists climbed from ~830 to ~1,150–1,250 at the world load: `land()` held the newest 64 flights of finished lists (up to 716 lists), and up to 240 title lists were in flight. With every submission waited for (`VICTORY_RELAY=0`) the count stays at 674 and the segment never fills.
- **Fixed** (commits `f173347`, `018d372`, `e3c0703`, `63a773e`): finished lists go back to the pool at once; preludes are shared from a pool instead of one per host list for life (101 made instead of ~950); and while the segment is above 80% every flight lands as it is sent and idle lists are trimmed. With the 10–12 GB card-buffer limits at 1 MiB / 1024 MiB (from PR #225 by @Zayfway, with its cap lowered for this card), default `play.ps1` settings get through the world load at **8.8–12.6 fps (~100 ms/frame) in the world, no device removal**, against 2.8 fps with `VICTORY_RELAY=0`. The back-off no longer fires.

## Hardware and system

- AMD Radeon RX 6700 XT, vendor 0x1002, device 0x73df, 12243 MB VRAM. Driver 32.0.21045.29003 (2026-11-17).
- Card memory budget 11475 MB at start, cut by the system to ~10400 MB at the world load in every run.
- Time zone GMT (UTC+0): Windows event times and Victory's `Z` times are the same clock.
- TDR registry values unset (TdrDelay default, 2 s). `HwSchMode` unset (system default).
- System log: unexpected shutdown 09:55:21 and unclean reboot 10:33:46 (Event 41, 6008). No BugCheck (1001), no WHEA, no display TDR (4101) in the last two days. Every device removal (11:49 onward) came after that reboot. Not linked to the removals.

## Runs

All runs were 150 s maximum, using this fork's `target\diag\victory.exe` (built 13:46Z from `c9c932c`) unless noted. Logs are in `target\run-*.log` (gitignored).

| Settings (`-More`) | Budget cut at | Removed at | Gap | Result |
|---|---|---|---|---|
| `VICTORY_RELAY=0` | 14:02:47 | — | — | Survives; 2.8 fps; 10.2 of 10.5 GB in use at the end |
| `VICTORY_RELAY=0`, `VICTORY_D3D12_DEBUG=1` | 13:48:46 | — | — | Survives; ~2 fps |
| defaults (relay 2), `VICTORY_D3D12_DEBUG=1` (7900XTX build) | 11:54:45 | 11:54:49 | 4.5 s | Removed |
| `VICTORY_RELAY=1` (7900XTX build) | — | 11:53:34 | — | Removed |
| `VICTORY_RELAY_COPY=0` | 13:51:26 | 13:51:30 | 3.3 s | Removed |
| `VICTORY_TEXTURE_SWEEP=0` | 13:53:06 | 13:53:09 | 3.0 s | Removed |
| `VICTORY_DISPLAY_MODE=1920x1080` | 13:55:04 | 13:55:07 | 2.5 s | Removed; memory use unchanged |
| `VICTORY_LATE_WAIT_LISTS=16` | 13:56:25 | 13:56:27 | 2.6 s | Removed |
| `VICTORY_CARD_AWAKE=0` | 13:59:45 | 13:59:49 | 3.3 s | Removed |
| `VICTORY_RELAY=0`, `VICTORY_LATE_WAIT=3` | 13:58:07 | 13:58:09 | 2.7 s | Removed |
| `VICTORY_RELAY=0`, `VICTORY_LATE_WAIT=1` | 14:01:12 | 14:01:26 | 14.0 s | Removed; 5 submissions (62 lists) in flight |
| defaults + experimental "settle every flight while card memory moves" patch (reverted) | 14:10:40 | 14:10:44 | 3.2 s | Removed; the patch was active the last 13 s, every flight waited for as soon as it was sent |
| code defaults, no `play.ps1` switches (only `VICTORY_D3D12_DRED=light`) | 14:14:10 | 14:14:24 | 14.0 s | Removed; 2 submissions in flight |

Ruled out as the trigger: the relay thread, its copy-queue fetch (`VICTORY_RELAY_COPY`), the texture host-copy sweep, the keep-awake compute queue (`VICTORY_CARD_AWAKE`), the number of lists in flight, the reported display size, the rest of `play.ps1`'s switches, and our work being queued on the card while memory moves (the patch run).

### Other fork: `codec-d--cool_fox` (`f4b48ad`, pareto-residency)

Release build (`cargo build --release --locked -p victory`), `Play-VIctory.cmd`'s settings (Series S, its switches) pointed at `game.exe` (the launcher only accepts `game_scarlett_master.exe`), `VICTORY_LOG=info`. Its 32 GB residency work does not avoid the failure:

| Settings | Budget cut at | Removed at | Result |
|---|---|---|---|
| launcher defaults (relay 2) | 14:18:02 (then back and forth) | 14:18:29 | Removed; 12 submissions (126 lists) in flight, nothing of ours running |
| launcher defaults + `VICTORY_RELAY=0` | 14:19:41 | — | Survives 150 s; 3.0–3.4 fps in the world (~70 ms preparing, ~120 ms on the GPU, ~118 ms copying back a frame) |

### PR #225 (card-buffer limits for 10–12 GB cards), applied uncommitted to `shadow.rs`

| Build / settings | Card buffer limits (log) | Result |
|---|---|---|
| before the fix, `play.ps1` defaults | min 64 KiB, max 1536 MiB | Removed 7 s after the budget cut; 1,173 host lists alive |
| with the holding back-off | min 64 KiB, max 1536 MiB | Survives 180 s; **1.2 fps** (796 ms a frame on the GPU): the card's memory 11,679 MB in use against a 10,097 MB budget |
| with the holding back-off | min 16 MiB, max 512 MiB (the overrides, as before the PR) | Survives 180 s; **4.7 fps** (127 ms on the GPU), 10,077 MB in use against 9,997 MB |

On this card the PR's cap hurts: the system cuts the budget to ~10.0–10.4 GB at the world load, and 1,536 MiB of card buffers put the card 1.6 GB over it, so the video memory manager pages and the card slows five-fold. Its tier is kept with a 1,024 MiB cap and a 1 MiB minimum (see below).

### Card-buffer limits on this card (prelude pool build, default `play.ps1` settings otherwise)

| Limits | Snapshots a frame | Preparing | fps in the world | Card memory in use / budget at the end |
|---|---|---|---|---|
| 16 MiB / 512 MiB (before) | 67.5 ms | ~125–140 ms | 5.5–7.4 | 10,347 / 10,085 MB |
| 1 MiB / 512 MiB | 67.8 ms | 111–148 ms | 5.6–7.0 | 10,339 / 10,146 MB |
| 1 MiB / 1024 MiB | 2.7–4.0 ms | 28–75 ms | **8.8–12.6** | 11,081 / 10,084 MB |
| 64 KiB / 1536 MiB (PR #225 as it was) | — | — | 1.2 (796 ms on the card) | 11,679 / 10,097 MB |

The minimum does not matter here (512 MiB is filled by the big copies either way); the cap does. A copy is made up to 97% of the budget at the moment, and the copies come in a burst right before the system cuts the budget, so the card ends over the cut budget by about the copies' bytes; at 1 GB that still holds steady (18–72 ms a frame on the card), at 1.5 GB it pages. Making copies only up to 88% of the budget changed nothing (the burst comes while the card is far below it), so that was not kept.

## GPU ETW trace (`wpr -start GPU -filemode`, default settings)

Trace start 14:24:29.459 UTC. Budget cut at +80.71 s, removal logged at +84.73 s. Exported +79.5..+85.0 s with `xperf -a dumper`.

- `VidSchMarkDeviceAsError` on our device: +84.7253 s (System, reason 12), +84.7257 s (victory.exe, user mode, reason 6), +84.7435 s (reason 14).
- Right before the first: 46 `ReserveResource` calls for allocation `0xffffd78a1e84f1a0` in segment 3, all `0xC0000001`, inside a paging-queue packet.
- That allocation: 1 MB, flags `0xA001`, write-segment mask 4 (segment 3 only), made by victory.exe 4.5 ms earlier. Stack: `Host::submit` → `HostList` prelude (`OnceLock::get_or_init`) → `Host::make_prelude` → `ID3D12Device::CreateCommandList` → `amdxc64.dll` (symbolized with `dbghelp` against `target\diag\victory.pdb`).
- Segment 3 resident bytes: 1,253 MB at +79.5 s, 1,651 MB at +82.5 s, 2,038 MB at +84.5 s (max seen 2,046 MB). Segment 2 (card memory) ~9.9 GB, segment 5 ~5.3 GB.
- Segment-3-only allocations made in those 5.5 s (1,829 MB in all):

| Count | Size | Flags | Made by |
|---|---|---|---|
| 899 | 1 MB | `0xA001` | `Host::new_list` (command list) |
| 900 | 64 KB | `0x20100015` | `Host::new_list` (command list) |
| 151 + 13 | 4 MB, 8 MB | `0x2005` | `Host::shared_buffer` (`CUSTOM`, write-back, L0) from `shadow::loose` |
| 184 + 15 | 256 KB, 4 MB | `0x2001` | `Host::upload_buffer` from `HostList::scratch_at` |
| 1 | 32 MB | `0x2005` | `Host::shared_buffer` from `Host::relay_land` |

- No `DmaPacket` with a faulting address, no `QueuePacket` stop with `bTimeouted`.

Host lists alive (memory line): relay 0 holds 674. Every send-ahead run: ~830 before the world load, 1,127–1,198 at the removal, including the run where every flight was settled as soon as it was sent. Preludes are few (239 for 1,127 lists), so the 1 MB allocations are the lists themselves, made again and again.

## Fix progress

Where the host lists are (a temporary log at each 25th new host list, default settings, run `run-lists-diag`): before the fix, idle 0, in flight 0–32 title lists, queued submissions 12–34, and **landed but not given back up to 716**. `land()` kept the newest `bury_lag()` (64) entries of the landed line, and an entry is a whole flight of lists. The rest (about 650) are the title's own lists, one host list each, as with relay 0.

| Build / settings | Budget cut at | Removed at | Lists alive at the end | fps in the world |
|---|---|---|---|---|
| before, `VICTORY_BURY_LAG=8` | 14:50:45 | 14:51:29 | 1,256 (180 title lists in flight) | 0.6–30 |
| landed lists given back at once (`land()` → `list::recycle_landed`, what they held kept through `retire`) | 14:54:49 | 14:55:15 | 1,235 (224 in flight) | 3.7–30 |
| + back-off on a full aperture segment (`host/segments.rs`, `018d372`) | 15:00:25 | 15:01:13 | 1,208 (239 in flight) | 6.7–30 |
| + back-off on every send, all flights land while tight, idle pool trimmed to 64, on at 80% / off at 70% (`e3c0703`) | 15:18:59 | — (180 s) | 1,052 | **4.5–4.7 steady** (with PR #225 card limits: 1.2) |
| + preludes from a pool (taken at submission, given back at the list's reset; 128 kept idle, 16 while tight) | 15:46:55 | — (180 s) | 1,218; **101 preludes** made (was ~950) | **5.5–7.4** (~145 ms/frame: ~125 ms preparing, the card waited for ~0); the back-off never fired |

Segments as the graphics kernel reports them on this PC (`D3DKMTQueryStatistics`, logged at the start):

| id | aperture | limit | resident at start |
|---|---|---|---|
| 0 | no | 241 MB | 75 MB |
| 1 | no | 12,001 MB | 1,510 MB |
| 2 | yes | **2,048 MB** | 20 MB |
| 3 | yes | 30,610 MB | 0 MB |
| 4 | yes | unlimited | 90 MB |

Segment 2 (ETW's segment 3) is the one that fills. With `018d372` the back-off first fired at 1,911 MB (93%): it looked at the segment only when the idle pool was empty, and the in-flight count kept growing. With the back-off on every send it fires at ~1,650 MB, trimming the idle pool frees ~250–300 MB (1,650 → 1,350–1,430 MB), and the segment stayed under 1,700 MB.

## What every failing run shows

- Memory ramp at the world load: card memory in use goes from ~3 GB to ~9.2 GB, and shared system memory from ~1.7 GB to ~7 GB, in about 10 s. Then the system cuts the budget by ~1 GB. The surviving relay-0 run goes through the same ramp and cut.
- Breadcrumbs empty. The removal report says nothing of ours was executing ("between submissions" or "preparing a submission"), except the late-1 run ("waiting for the card", 5 submissions in flight).
- Debug layer (`VICTORY_D3D12_DEBUG=1`, failing run): `DXGI_ERROR_DEVICE_RESET`: "the hardware took an unreasonable amount of time to execute a command on a different Device Context... The current Device Context was NOT executing commands when the hang occurred", plus "Kernel memory failure. There might be a memory leak" (id 834). The closed-command-list error (id 547) appears only in the same millisecond as the removal: it is a consequence (the prelude list could not be reset on the removed device).

## Hypothesis status

Confirmed by the trace: segment-3 exhaustion (above). Two earlier hypotheses were wrong:

- A paging timeout because our work is queued on the card: a patch that waited for every flight as soon as it was sent, whenever card memory moved, still lost the device 3.2 s after the budget cut (reverted).
- The relay, the sweep, the keep-awake queue, lists in flight: ruled out by the runs above.

The debug layer's "different Device Context" / TDR text was misleading; its "Kernel memory failure" (id 834) was the real signal.

Why only on this machine: segment 3's 2 GB cap. [INFERENCE] The driver sizes it from system RAM (32 GB here); the 7900 XTX reference machine has 64 GB. Not measured there.

## Debug-layer errors present in the surviving run too

These are real bugs but not the trigger (they appear with relay 0, which survives):

- id 646: `SetComputeRootDescriptorTable`: UAV descriptors placed in a range declared SRV (145 times in 150 s).
- id 538: `SetComputeRootShaderResourceView` on a buffer in `COPY_DEST` (promoted from COMMON): resource `title buffer 0xdb790df00+0x17ebf00 on the card` (222 times; only with relay 0).
- id 971: a pipeline library load for a name that is not stored (2 times).

## 1080p output and the 7900 XTX fork's renderer patches

`VICTORY_OUTPUT=1920x1080` (the title renders 1080p in the Series X profile), default settings otherwise:

| Run | World samples (fps, `scripts\fps-milestones.ps1`) | Card memory in use / budget |
|---|---|---|
| `run-out1080` | 10.0 5.7 10.4 10.7 11.0 8.9 15.1 13.8 15.0 16.2 12.9 11.6 14.5 14.6 13.2 13.7 13.1 13.3 12.5 9.9 8.3 | 8,967 / 10,191 MB |
| `run-out1080-b` | 10.5 5.5 9.0 6.9 4.3 12.7 16.0 16.3 16.4 16.6 16.3 15.7 6.5 13.6 14.7 14.0 14.4 13.7 12.7 13.4 12.4 | 9,315 / 10,175 MB |

The card is under its budget and about 57–67% busy; the frame (62–80 ms) is set by preparing on the submitting thread (~60 ms: refreshes 24, waiting for the heaps' records 13, title bytes under flights 9, card copies 7, the write watch 6). Range 15 met; steady 10 not (81% and 76% of samples).

The renderer patches (off by default), each alone at 1080p, 150 s:

| Switch | Result |
|---|---|
| all five together | the title stopped on an access violation in its own code (read of 0x2c at image+0x164a298) before the world |
| `VICTORY_PORT_GUARD=1` | **the title stops on its own `int3`** (0x80000003 at image+0x1e6c29f) before the world: the one that breaks the five |
| `VICTORY_PORT_CBV=1` | runs, 1–3 fps in the world |
| `VICTORY_PORT_CONSTANTS=1` | runs, 0.4–16 fps over 50 s of world: no clear change |
| `VICTORY_PORT_DESCRIPTORS=1` | runs, 7–16 fps over 55 s: no clear change |
| `VICTORY_PORT_JOURNAL=1` | runs, 5–15.5 fps over 70 s: no clear change |

They stay off here.

## The Series S profile and its upscaler

`-Console series-s` (`play.ps1` passes `--console`) runs the steadiest, but its picture was soft, ghosted and stippled. The title's upscaler picker (`victory-loader/src/resolution.rs`) returns 6 (its own) on Series X and 7 (AMD FidelityFX) on Series S; both render at 2/3 of the output (1280x720 for 1080p). On Series S the title loads `amd_fidelityfx_upscaler_xbox.dll` from its own files (the host policy refuses a host copy); a window capture at 150 s showed a checkerboard-dithered copy of Lucia's head and shirt trailing her, and stippled walls: history that should have been rejected. The Series X runs never load it and show none of it. With `VICTORY_UPSCALER=6` (from pull request #53) the Series S profile uses the title's own upscaler: no ghost, no stipple, and no slower.

| Run | Upscaler | World samples at 10 fps or more | Range |
|---|---|---|---|
| `run-series-s` | FidelityFX | 31 of 33 (94%) | 3.3–15.6 |
| `run-series-s-b` | FidelityFX | 30 of 34 (88%) | 0.3–17.4 |
| `run-look-seriess-up6` | own | 29 of 32 (91%) | 6.0–18.0 |
| `run-seriess-up6-b` | own (`play.ps1 -Console series-s`) | 32 of 34 (94%) | 6.9–19.7 |

`play.ps1 -Console series-s` now sets `VICTORY_UPSCALER=6`; steady 10 is reached with it. Also tried, no gain: `VICTORY_SUBMIT_FRAMES=2` (the title two frames ahead of the submitting thread; 78%), and the three renderer patches that run here together (88%).

## List-translation threads (2026-11-27)

Every run from one copy of the saves (restored before each), `-Console series-s`, a street where the title makes about 52,500 list calls a frame. Upstream translates them on 8 threads of ours (`VICTORY_THIN_THREADS`); on this 8-core, 16-thread CPU they compete with the title's own threads.

| Threads | Runs | Median fps | ≥10 fps | CPU per list call | Landing thread, ms a frame | Card busy |
|---|---|---|---|---|---|---|
| 8 (upstream) | `run-base-a`, `-base-b`, `-port-a`, `-port-b` | 4.6–6.5 | 3–16% | 21–30 µs | 122–183 | 18–28% |
| 6 | `run-thin6` | 10.9 | 65% | 9.5 µs | 52 | 55% |
| 4 | `run-thin4`, `-thin4b` | 13.1, 12.9 | 74%, 98% | 5.8 µs | 42–44 | 60–63% |
| 3 | `run-thin3` | 11.9 | 97% | 4.7 µs | 32 | 58% |
| 2 | `run-thin2` | 9.8 | 26% | 3.9 µs | 28 | 47% |
| 4, the new default (a quarter of the logical cores) | `run-new-a`, `-new-b` | 13.0, 13.3 | 97%, 98% | 5.3–5.5 µs | 40–42 | 66% |

The four 8-thread runs are two of the build before the port of avatarmanz's five items (`dcdae92`) and two that were meant to be of the port but ran the earlier binary (a stray `CARGO_TARGET_DIR`). The `run-new` runs are of the port with the new default: against the earlier build at 4 threads, no change in frame rate (13.0 and 13.3 against 13.1 and 12.9).

## The screen probes' ray activation without rays (2026-11-27)

Belobug's fork leaves `CS_ScreenProbes_ActivateRays` out while the structure builder is off (VIctory-Belobug-AMD `6986a57`): there, with no rays behind it, the picture lost light, shadows and reflections. Ported behind a switch and tried here from the same save copy:

| | Runs | Median fps | ≥10 fps |
|---|---|---|---|
| runs (as before) | `run-new-a`, `-new-b` | 13.0, 13.3 | 97%, 98% |
| left out | `run-skip-a`, `-skip-b` | 13.4, 13.4 | 97%, 99% |

Captured at the same moments after the world loads (`run-shot-off`, `run-shot-skip`), left out is darker where light bounces: the house walls and the shade under its deck in the opening view, the shade under the gazebo later. Here the pass feeds the indirect light instead of spoiling it, and costs nothing measurable, so it stays in and the port was removed.

## The frosted, speckled floors indoors (2026-11-27)

Traced from the player's own frames (`play.ps1 -Trace`, F9 in the house). Ruled out before: stray hits in structures the builder did not make (`VICTORY_RAYS_MISS=1` changed nothing indoors, by the player's screenshots), one texture bound in two slots, dropped indirect work, empty buffers in the miss and screen-space passes, the buffer refreshed from stale title memory.

The cause: with no structures every reflection ray that leaves the screen misses, and the title's `CS_RayMiss` gives it the sky. Indoors a ray would have found a wall. In frame 2005 the raw reflections cover 93% of the floor in sky blue (61, 79, 103) against warm walls on screen (77, 76, 62); the denoiser averages that with the few dark screen-space hits, and the floor shows blue-white (116, 131, 149), brighter than the walls it mirrors, and speckled.

`VICTORY_REFLECT_BOUND=<multiple>` (in `crate::ambient`, after each `CS_RayMiss`, an indirect dispatch the stand-in did not follow before): what it left is held to that multiple of the light around each point, the light the diffuse stand-in already gathers from the screen, and over it the room's light at that multiple takes its place. The water's own chain runs the same program and mirrors the sky truly; bounded, the sea near the shore went dark and green (`run-refl-bound`), so the buffer the water's resolve reads is left alone. Frame rate unchanged (12.4 against 12.1 fps median, from the save copy). The player, indoors: "way better"; other artifacts remain that are not the glossy floor. `play.ps1` sets `1`.


## Texture refreshes and the heap's view pass (2026-11-27)

Branch `texture-heap-pass`. Every run from the 09:56 save copy, `-Console series-s`, about 330 s of world.

A CPU timeline of the baseline (`VICTORY_TIMELINE`, `target\tl\base.200.txt`, `base.300.txt`, six frames) puts neither on the chain the frame's present came out of: that chain is mostly the title's own threads (one running in `bink2scarlett.dll`, 11 ms a frame on average), the card, and the landing. The process ran 715–755 ms of CPU a frame (about 10 of the 16 logical cores), so what both cost counts for the contention.

**Texture refreshes** (13 ms a frame over all threads). New counters (the "textures hashed whole per frame, by why" line) show that a guarded texture's hash every eighth frame, whatever the guard saw, hashed 29–40 MB of 44 textures a frame and found **nothing** changed. The writes the guard saw (3 MB) all were changes, and the copystat line found 0.0 changes the guard did not see. `VICTORY_TEXTURE_TURN_BACKOFF=1`: a turn that finds nothing doubles that texture's interval up to 64 frames; one that finds a change brings it back to 8 (and makes it hot, as before).

| | Runs | Median fps | Frame | Submitting thread busy | Texture refreshes, all threads | Hashed / changed a frame |
|---|---|---|---|---|---|---|
| off | `run-tb-off-a`, `-off-b` | 13.2, 13.0 | 75.7, 76.9 ms | 62.3, 64.1 ms | 13.0, 12.6 ms | 38 / 3.0–3.2 MB |
| on | `run-tb-on-a`, `-on-b` | 13.5, 12.8 | 74.1, 78.0 ms | 60.3, 63.0 ms | 4.6 ms | 4 / 3.0–3.1 MB |

Two thirds of the texture work gone, the changes found the same; the frame rate within the runs' spread.

**The heap's view pass** (once a frame on a thread of its own, begun at the first list that needs it): 26,000–40,000 slots looked at, 86,000–109,000 views joined into spans, about 4,080 host copies to refresh. Its time is in making slots (`HostHeap::mirror`, 15–31 ms over all threads; finding the copies they show 4–8 ms). Draws and the pass make about 6,500 slots a frame from null and 2,300 over another view (about 20 ms of making): new views, not the same view in a new record (0 of those: a switch that kept such slots was tried and removed). The list that began the pass waited for it at its close 7–12 ms a frame, and the close is on one of the four threads that translate the title's list calls (about 300 ms of work a frame between the four, of 4 × 76). `VICTORY_HEAP_PASS_AT_SUBMIT=1`: the list waits when it is submitted instead, on the submitting thread, before its steps are looked at. The descriptors the pass makes are read when the list runs (the host's tables are volatile), and its refreshes stand where the pass began.

| | Runs | Median fps | Frame | Submitting thread busy | Refreshes | Wait for the pass | Translating threads |
|---|---|---|---|---|---|---|---|
| off | `run-hs-off-a`, `-off-b` | 13.1, 13.2 | 76.3, 75.6 ms | 65.0, 64.5 ms | 23.2, 22.3 ms | 9.8, 9.9 ms (at the close) | 300, 298 ms |
| on | `run-hs-on-a`, `-on-b` | 13.7, 13.6 | 72.7, 73.5 ms | 63.1, 62.7 ms | 20.3, 20.4 ms | 0.0 ms (at the submission) | 287, 287 ms |

By the time the submitting thread comes to the list the pass is done: nobody waits. Frame 3 ms shorter, and every measure moved the same way in both pairs; the medians of the first 45 samples are closer (13.35, 13.45 against 13.5, 13.5).

Picture: two runs from the same save copy, off and on (`run-cap-off`, `run-cap-on`, `VICTORY_CAPTURE_WORLD=1`: every 8th frame after the world's first, `target\cap\`), compared at the same frames after it. The same scene and the same look; what differs is the idle player's pose and the idle camera, which drift apart from run to run. No frame of either has more than 12% black pixels, none any magenta, and side by side (`target\cap\cmp\`) nothing is missing or broken. `play.ps1` now sets `VICTORY_HEAP_PASS_AT_SUBMIT=1`; the texture backoff stays off.

## Room kept for render targets (`VICTORY_CARD_ROOM_FOR_TARGETS_MB`, 2026-11-28)

The texture queue counts `3,072 MB − what render targets hold now` as used (`resource.rs` `targets_room_kept`), for the whole run. With the Series S profile the targets hold 1,173 MB, so 1,899 MB stay kept for targets that never come: the card stood at 7.6-7.9 GB of a 9.5-11.5 GB budget while the queue reported no room. VI-BR-PORT found the same (7e818069; 1.4 GB of targets at Series S, 720p upscaler). Same save copy, captures on in every run (every 8th world frame), `1600` against the default:

| | Runs | Median fps | Frame | Submitting thread | Textures with no host copy | Let go / made again | Passes with no room | Card most in use (least budget) |
|---|---|---|---|---|---|---|---|---|
| default | `room-off-a`, `-b`, `-c` | 12.7, 12.7, 12.1 | 79.0, 78.8, 83.0 ms | 71.9, 69.9, 74.5 ms | 12,192, 11,129, 11,840 | 9,441/81, 8,367/72, 9,117/74 | 13, 42, 17 | 7,594-7,868 MB (9,516-10,011) |
| `1600` | `room-on-a`, `-b`, `-c` | 12.9, 12.4, 12.6 | 77.5, 80.4, 79.7 ms | 70.5, 72.7, 70.6 ms | 2,818, 2,788, 2,836 | 0/0 in all | 0 in all | 7,787-8,388 MB (10,011-11,475) |

About 1 GB more title textures stay on the card (3.1-3.4 → 4.0-4.5 GB), none is let go, the card stays 1.6 GB or more under its budget, the device kept, no frame-rate change (within the run-to-run spread). The picture cannot be compared frame by frame: the title's idle camera takes another path in each run. In the world no frame is broken (magenta at most 0.06% of a frame, black frames only at the loading transition, as in every run). **Open:** in `room-on-c` the loading screen's artwork (frames 880-1136) was black, in no other of the 10 captured runs (`room-on-b` showed it); nothing in its log differs. Not settled whether that comes from the switch.

**The HUD's money display** ($407 / $2,480) shows in `room-on-b` (360 frames) and `room-off-c` (343) and not in `room-on-c`: it comes and goes between runs of one build, as in `run-pp-cap-on`. It is the title's own variation, not something pipelines from pieces or this switch change.

### The automatic rule (branch `room-auto`, from VI-BR-PORT 7e818069)

Without the switch the room kept now follows the targets: 3,072 MB in all until 300 presents after the world's first frame (the first with 500 draws or more), as before; then the targets' peak and a quarter more, at least 384 MB, grown by 256 MB each time the card's memory in use passes the budget, never more than 3,072 MB. `VICTORY_CARD_ROOM_FOR_TARGETS_MB=<n>` keeps n MB in all, as before (`3072`: the old rule exactly). A line once a minute says what is kept and why. Same save copy, one build, captures on in every run, `3072` against no switch:

| | Runs | Median fps | Frame | Submitting thread | Textures with no host copy | Let go / made again | Passes with no room | Card most in use (least budget) | Kept for targets at the end |
|---|---|---|---|---|---|---|---|---|---|
| old rule (`3072`) | `auto-off-a`, `-b` | 12.4, 12.5 | 80.9, 79.8 ms | 71.3, 70.1 ms | 16,121, 15,118 | 13,646/388, 12,570/328 | 36, 18 | 8,008, 7,819 MB (9,964) | 1,886, 1,882 MB |
| automatic | `auto-on-a`, `-b` | 12.8, 12.2 | 78.2, 82.0 ms | 71.3, 72.7 ms | 2,806, 2,766 | 0/0 in both | 0 in both | 7,788, 8,480 MB (9,967) | 392, 384 MB (targets 1,188-1,229 MB at most) |

The same as 1,600 by hand: none let go, 0.6-1.3 GB more textures on the card (3.3-3.4 → 3.9-4.6 GB), the card under its budget in every sample (the margin never grew), the device kept, the frame unchanged. Before the world the rule is the old one, and the loading screen's artwork showed in both runs; no frame broken (magenta at most 0.06%, black frames only at the loading transition).

## Where the title's threads spend a frame (`VICTORY_TITLE_TIME=1`, 2026-11-28)

Ported from VI-BR-PORT (1e78da5d, `titletime.rs`): the title's imports of the system's waits are bound to timing wrappers only with the switch, and the layer's entry points (submit, present, queue calls, list calls, write faults, settles) note their time per thread; one line with the frame-rate lines. Same save copy, two runs a side: off 13.3 and 12.9 fps (75.1, 77.3 ms), on 13.1 and 12.8 (76.6, 78.4 ms): about 1 ms, within the spread. Medians of the world's lines (`tt-on-a`, `tt-on-b`):

| Per frame | `tt-on-a` | `tt-on-b` |
|---|---|---|
| Frame | 75.9 ms | 78.0 ms |
| Our thread that prepares submissions (`victory-submit`): working | 69.3 ms | 69.3 ms |
| Same: standing at a wait (card, a value) / idle with nothing to do | 6.8 / 0.0 ms | 8.7 / 0.0 ms |
| The title's submitting thread: inside its Present call | 24.7 ms | 27.0 ms |
| Same: its own work (outside every call of ours and every wrapped wait) | 51.1 ms | 50.9 ms |
| Present to the title's first submission of the next frame | 20.8 ms | 20.3 ms |
| The title's other 30 threads: write faults on guarded memory | 110.9 ms in 700 | 105.3 ms in 692 |

What sets the frame here is our thread that prepares: never idle for want of work, 69 ms of a 76-78 ms frame, while the title's submitting thread waits about 25 ms of each frame in Present for it. The title's own work on that thread is about 51 ms: our preparing would have to come down by about 20 ms before the title's thread sets the frame [INFERENCE: the title's other threads may lengthen then]. The write faults cost the title's worker threads 0.15-0.16 ms each, about 110 ms of their time a frame; they are not on the submitting thread. The title's list calls go through thin lists and are not timed here ("recording threads 0").

## The title's write faults and the guards' lock (`VICTORY_PORT_GUARD=1`, 2026-11-28)

A write fault opens a guarded 64 KiB block: one `VirtualProtect` or a few (`watch.rs` `open_faulted`, `unguard`), microseconds. The 0.15 ms each is the guards' lock, which a fault takes alone, behind the refreshes that guard view memory under it. Renderer port #6 (`VICTORY_PORT_GUARD=1`, in the tree, off) takes it shared, with a claim per block. At 1080p Series X it once stopped the title on an `int3` before the world (above); with the Series S profile now it runs (`pg-probe`, 610 captured frames: the same scene, no broken frame). Same save copy, `VICTORY_TITLE_TIME=1` in all four runs:

| | fps | Frame | Our thread that prepares: working / standing at a wait | Refreshes on it | The title in Present | The title's own work | The title's write faults | The relay: landing / waiting for the card |
|---|---|---|---|---|---|---|---|---|
| off (`pg-off-a`, `-b`) | 13.3, 12.9 | 75.2, 77.8 ms | 67.8 / 4.6, 68.4 / 8.8 ms | 24.0, 22.0 ms | 21.8, 27.6 ms | 50.9, 50.1 ms | 110.6 ms in 686, 102.0 in 682 | 39.7 / 24.3, 43.7 / 25.0 ms |
| `VICTORY_PORT_GUARD=1` (`pg-on-a`, `-b`) | 13.0, 13.0 | 77.0, 76.8 ms | 62.1 / 12.7, 63.9 / 12.5 ms | 16.9, 16.7 ms | 28.2, 29.7 ms | 47.2, 46.4 ms | 41.2 ms in 695, 38.6 in 685 | 43.0 / 24.4, 47.4 / 23.3 ms |

With the lock shared a fault costs 0.06 ms instead of 0.15 (the same ~690 a frame), the refreshes on our thread that prepares take 5-7 ms less and the title's own work on its submitting thread 4 ms less; the frame does not move. What our thread saved it now spends standing at a wait (12.5 ms against 5-9). **Correction:** I first took that wait for the title's fence waits between queues (the card and the relay's landing); a count of what the line stands at (below) shows it stands at no fence at all: it waits for lists our threads are still translating. The switch stays off: no gain in the frame, and the shared lock is the riskier mode.

## What our thread that prepares waits for, and the list translators' locks (branch `landing-chain`, 2026-11-28)

A new line says what the line of submissions stood at whenever our thread had nothing free to go, by the oldest entry's kind. One run (`lc-probe`): at a fence value 0.00 ms a frame, at a value in memory 1.1 ms (6 times), at lists still being translated 6.2 ms (20 times). So the next wall is the four threads that translate the title's list calls (`VICTORY_THIN`, ~29,000-53,000 calls a frame, 5.8 µs each), whose cost per call grows with their number (5.8 µs at 4 threads, 9.5 at 6, 21-30 at 8: above): something they share is contended.

A CPU profile of 20 s in the street (`wpr -start CPU`, `target\prof\cpu.etl`, stacks through xperf) of those four threads: 20% of their samples in contended mutexes (`Mutex::lock_contended`), 19% waking each other (`RtlpWakeByAddress`), 13% making committed resources (read-back buffers). Of the contended waits 62% and of the wakes 46% were one lock: `resource::texture_at`, the lookup of textures the title placed in its own memory, taken alone for every placed view a draw reads, with a second global lock and a set insert for a diagnostic count of filler words on top. The read-back buffers were `texback::record`'s: each copy of a texture shaders write that the title reads (the ocean's) made a new ~1 MB committed resource on the translating thread.

The changes: `texture_at` (and the three other readers of its map) read under the lock shared, and the filler words a texture was asked with are kept in its entry (`Placed::fillers`), so the count needs no second lock; `texback` keeps the read-back buffers of copies that have landed (a `Back` is let go only with its list's deferred work, after every submission of the list has run) and takes one of the same size for the next copy, up to 64. Same save copy, two builds alternated (`target\ab\base` with the new line only, `target\ab\new` with the changes), `VICTORY_TITLE_TIME=1`:

| | fps | Frame | Our thread working / standing | Of it at lists being translated | The title in Present | Translation per call / a frame | Card busy |
|---|---|---|---|---|---|---|---|
| before (`tc-off-a`, `-b`) | 12.8, 13.2 | 78.0, 75.5 ms | 65.6 / 12.1, 65.9 / 7.3 ms | 9.9, 5.7 ms | 27.1, 24.5 ms | 5.77 µs / 308, 298 ms | 65% |
| after (`tc-on-a`, `-b`) | 13.6, 13.4 | 73.7, 74.7 ms | 66.7 / 6.1, 68.7 / 5.8 ms | 4.7, 4.5 ms | 22.1, 23.1 ms | 5.55 µs / 290, 293 ms | 67% |

About 0.5 fps and 2.5 ms a frame: the wait for translated lists halves, the title waits less in Present, the card is busier. Our thread that prepares works about as much as before and is again what the frame waits for. The device kept in all four runs.

## mimalloc as the process's allocator (branch `allocator`, 2026-11-28)

A profile of processor samples alone (20 s in the street, `target\prof\samp.etl`) had our thread that prepares submissions about 12% in the Windows process heap (`RtlAllocateHeap`, `RtlReAllocateHeap`, `RtlFreeHeap`). mimalloc 0.1.52 (MIT, C built by the platform compiler) is now the process's allocator: `crate::HEAP` without diagnostics, and inside the diagnostics build's counting wrapper (`copystat`). Address space: the title's allocations are ranges Windows picks in (under 4 GB with the 32-bit flag, else 4 GB to 1 TB, `xmem.rs` `address_range`), and its fixed addresses lie in ranges it reserved; mimalloc reserves its arenas from 2 TB up. Same save copy, two builds alternated (`target\ab\base2` = `main`, `target\ab\mi`), `VICTORY_TITLE_TIME=1`:

| | fps | Frame | Our thread working / standing | Of it at lists being translated | The title in Present | Process private (in memory) at the end |
|---|---|---|---|---|---|---|
| process heap (`mi-off-a`, `-b`) | 13.4, 12.8 | 74.5, 78.1 ms | 66.7 / 7.2, 68.8 / 9.0 ms | 5.8, 7.3 ms | 22.9, 26.5 ms | 21,780 (18,771), 21,728 (19,053) MB |
| mimalloc (`mi-on-a`, `-b`) | 13.7, 13.3 | 72.9, 75.1 ms | 62.4 / 8.2, 63.3 / 11.6 ms | 6.4, 9.5 ms | 19.9, 21.8 ms | 23,576 (20,121), 22,909 (19,612) MB |

Our thread that prepares works 4-5 ms less a frame, the frame 1.6-3 ms shorter in this pair of pairs (+0.3 to +0.5 fps), the device kept in all four runs. Part of what the thread saves goes into waiting for the list translators, which now come close behind it. The cost: about 1.2-1.8 GB more private memory (0.6-1.3 GB more of it in memory); with 32 GB the PC kept 3.0-3.3 GB free (3.6-3.7 before) and about 1 GB left to commit in both. All of victory-gpu's library tests pass with it (386).

**It does not hold for the frame.** Four more runs of the same build (`pd-off-a`, `-b`: mimalloc as it comes; `pd-on-a`, `-b`: `MIMALLOC_PURGE_DELAY=0`, freed memory given back at once):

| | fps | Frame | Our thread working / standing | Private (in memory), median | PC free |
|---|---|---|---|---|---|
| mimalloc (`pd-off-a`, `-b`) | 13.3, 12.9 | 75.3, 77.7 ms | 64.5 / 9.7, 67.4 / 11.2 ms | 22,174 (19,210), 22,501 (19,518) MB | 3.5, 4.0 GB |
| purge delay 0 (`pd-on-a`, `-b`) | 13.4, 12.6 | 74.6, 79.1 ms | 63.8 / 10.0, 66.6 / 13.4 ms | 22,270 (18,976), 22,375 (19,110) MB | 4.6, 4.4 GB |

The purge delay changes neither the frame nor the private memory (a little less of it in memory). Pooled over every run of the two builds with the title-time line (process heap: `tc-on-a`, `-b`, `ws-off-a`, `-b`, `mi-off-a`, `-b`; mimalloc: `mi-on-a`, `-b`, `pd-off-a`, `-b`), medians: frame 74.6 against 75.2 ms, fps 13.4 against 13.3; our thread that prepares works 68.7 against 63.9 ms, and stands waiting 6.6 against 10.5 ms, of it 5.2 against 8.6 ms for lists being translated; private memory 20.8 against 22.1 GB. What mimalloc saves on our thread goes into waiting for the list translators: the frame stays as it was, and the process holds about 1.4 GB more. Not merged; worth trying again once the translators are faster.

## Views kept across the recordings of a frame (branch `views-kept`, on `allocator`, 2026-11-28)

A thread that translates lists kept the views it made for one recording only (`ListViews`). Here it keeps them for the frame: a later recording takes one again if the record still names that view and `made_from` finds the same host resource, base level, levels arrived and first level shown (textures), or the same host copy and offset (buffers), looked up as `make_twinned` looks them up; else it is made again in its slot. A slot's resource reference is taken only when the slot changes. Diagnostics: one in 64 views taken is made again in two scratch slots and compared byte by byte. Same save copy, two builds alternated (`target\ab\mi` = `allocator`, `target\ab\views`), `VICTORY_TITLE_TIME=1`, captures on in all four runs:

| | fps | Frame | Our thread working / standing | Of it at lists being translated | Translation per call / a frame |
|---|---|---|---|---|---|
| mimalloc (`vk-off-a`, `-b`) | 12.4, 12.5 | 80.5, 80.3 ms | 70.9 / 8.0, 74.3 / 7.2 ms | 6.0, 5.6 ms | 5.59, 5.52 µs / 294, 299 ms |
| + views kept (`vk-on-a`, `-b`) | 12.2, 12.5 | 82.2, 79.8 ms | 70.4 / 11.3, 68.7 / 9.1 ms | 9.2, 7.3 ms | 5.67, 5.66 µs / 306, 295 ms |

No gain: about 26,000 views a frame are still made and only about 4,000 (14%) taken from an earlier recording of the frame, and the looks before taking one cost about what they save (translation per call slightly up). And the check could not vouch for what was taken: every one of 271,152 views made again to compare differed byte by byte from the one taken, though no look before taking it found anything changed. Either the driver does not make the same bytes for the same view twice (then such a check cannot work on it), or the views taken were not the ones the host makes now; nothing here tells which. No broken frame in the captures (no black frame in the world, magenta at most 0.06%). Not merged.

## Next steps

1. Frame rate: at 1080p output our thread that prepares submissions sets the frame (66-69 ms working of 74-78, the title waits ~22 ms in Present for it, above), then the list translators (4.5 ms a frame of waiting for them since their locks were fixed); at native output (~100 ms a frame) the card (~80 ms of work, ~1 GB over the cut budget). Next: what is left contended on the translators (`HostHeap::dynamic`, `retire_resource`, `HostHeap::make_listed` at 16% of their samples) and, on our thread that prepares, the refreshes (17-24 ms).
2. The card's memory runs slightly over the cut budget late in runs (10,077 / 9,997 MB); keep an eye on the GPU time if it creeps up.
3. Fix the id 646 / id 538 validation errors separately.

## Relay and late-wait semantics (from code)

- `crates/victory-gpu/src/shadow.rs:924-931`: `shadow::relay()`: `VICTORY_RELAY` unset, `1` or `2` enables relay (and not with kept snapshots); `0` disables it.
- `crates/victory-gpu/src/host.rs:2497-2511`: `late_stage()`: `VICTORY_LATE_WAIT=1/2/3` picks the stage. Unset: 3 if relay is on, else 0 (send-ahead off).
- `host.rs:2587-2590`: `relay()` = `late_stage() > 0 && shadow::relay()`. `host.rs:2598-2604`: `relay_exact()` (stage 2) unless `VICTORY_RELAY=1`.
- `host.rs:2726-2731`: `VICTORY_LATE_WAIT_LISTS` (default 256).
- `host.rs:157-183`: `vram_keep()`: the texture sweep lets host copies go above 88% of the budget (down to 85%).

## Reproduce

```powershell
# fails ~60-70 s in (world load)
powershell -NoProfile -Command "& '.\scripts\play.ps1' -Exe 'D:\kyoto-dump-gta\game.exe'"
powershell -NoProfile -Command "& '.\scripts\play.ps1' -Exe 'D:\kyoto-dump-gta\game.exe' -More @{VICTORY_RELAY='0'; VICTORY_LATE_WAIT='3'}"
# survives
powershell -NoProfile -Command "& '.\scripts\play.ps1' -Exe 'D:\kyoto-dump-gta\game.exe' -More @{VICTORY_RELAY='0'}"
```

Code defaults without `play.ps1`'s switches (PowerShell, from the repo root):

```powershell
Get-ChildItem Env:VICTORY_* | Remove-Item; $env:VICTORY_D3D12_DRED = 'light'
.\target\diag\victory.exe run 'D:\kyoto-dump-gta\game.exe' --execute
```

Read the memory lines with:

```bash
grep -E "changed the budget|ERROR" target/run-*.log
```
