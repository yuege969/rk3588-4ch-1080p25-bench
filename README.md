# RK3588 · 4 × 1080p25 RTSP → YOLOv8n (RKNN) · 2 h run, raw data

One 2-hour benchmark run on a Rockchip RK3588 board (4 GB RAM, no swap):
4 RTSP 1080p25 streams hardware-decoded, one YOLOv8n detector (RKNN) per stream at 5 fps,
MJPEG preview at 10 fps, webhook alerts.

`data/` is the harness output; host names, LAN addresses and home paths were replaced with
placeholders (see *Sanitized*). **Every measured value is unchanged.**

## Hardware / software

| | |
|---|---|
| Board | ATK-DLRK3588 (RK3588), 4 GB LPDDR4, 32 GB eMMC, **no swap** |
| Kernel | Linux 6.1.141, aarch64, glibc 2.36 |
| Runtime | Python 3.11.2, RKNNLite 2.3.2 |
| Model | YOLOv8n, RKNN, sha256 `c6586965…726e1` |
| Streams | 4 × RTSP 1080p25 — ch1/ch2 H.264, ch3/ch4 H.265 — 58 s clip looped |
| Pipeline | hardware decode (GStreamer / MPP) → NV12 → RGB → RKNN (5 fps per stream) → rule + webhook → MJPEG preview (10 fps) |
| NPU placement | explicit per-core: ch1→core0, ch2→core1, ch3→core2, ch4→core0 |
| Run | 600 s warm-up + 6600 s steady, 1 s sampling (7200 rows), commit `4d4bf9c`, config sha256 `a0361afb…` |
| Alerts | 401 webhooks sent, cooldown 60 s, timeout 2 s |

## Measured (steady window 6602.9 s)

| metric | ch1 | ch2 | ch3 | ch4 |
|---|---|---|---|---|
| frames decoded | 165,002 | 165,002 | 165,002 | 165,002 |
| decode fps | 24.9894 | 24.9894 | 24.9894 | 24.9894 |
| detect fps (target 5) | 4.9971 | 4.9980 | 4.9980 | 4.9981 |
| preview fps (target 10) | 9.9693 | 9.9691 | 9.9674 | 9.9691 |
| P99 detect latency, ms | 169.2 | 170.3 | 150.0 | 143.6 |
| P99 preview latency, ms | 64.9 | 65.6 | 65.5 | 67.5 |
| max alert latency, ms | 1151.6 | 183.2 | 192.5 | 1142.8 |

System (whole run): CPU 49.9 % avg / 56.9 % max · NPU 9.6 % mean (core0 14.4 / core1 7.2 / core2 7.2) ·
max temperature 30.5 °C · process VmHWM 595.9 MB · `workers_died=false`, `early_exit=false`.
Queue drops: 6 postprocess drops on ch1 (6 of 33,001 = 0.018 %), 0 on ch2–ch4;
`detect_rate_dropped` (132,001 per stream) is the deliberate 5 fps limiter, not a drop.

Memory: MemUsed 1125.55 → 1204.90 MB over 6600 s → **+7.05 %**;
process RSS 512.12 → 580.15 MB (+13.28 %); malloc arena 369.59 → 397.57 MB.

### About the 24.989 fps number

165,002 frames / 6602.893 s = 24.9894 fps. The harness counts frames only up to elapsed
7200.0 s, while `steady_window_s` also includes the 2.893 s teardown — over the actual
counting span (6600 s) that is 165,000 frames = **25.000 fps**. Both views can be recomputed
from `data/summary.json` and `data/metrics.csv`; nothing was adjusted.

## Memory drift is NOT closed

+7.05 % over 2 h is above the <5 % threshold I had set for this board. A follow-up experiment
(two 30-minute runs on the same board, same config) located the growth: the harness itself
accumulates two Python containers — the `samples` list (8,678 B per 1-s CSV row → +4.98 MiB/10 min)
and 40 latency windows (+1.15 MiB/10 min) = +6.12 MiB/10 min → ~72.8 MiB over 2 h, vs 68–79 MiB
observed. `MALLOC_ARENA_MAX=2` lowered the baseline by 137 MiB without changing the slope.
So: bounded-by-run-length accumulation, not a leak — but the code was not changed, so the item
stays open. That experiment is not part of this repo.

## What is NOT in this repo

- application code (not published) — so **you can audit the numbers but cannot re-run them yourself**
- the `.rknn` model file and the video clips (`config/fixture-manifest.json` records the source:
  CC BY-SA 4.0, *Shibuya Crossing* by Basile Morin, Wikimedia Commons — give attribution if reused)
- the 8-channel 20-minute pilot (exists; not included)
- anything about customers, pricing, or quotes

## Files

| path | what |
|---|---|
| `data/metrics.csv` | 1 row/s × 7200 rows, 74 columns: per-stream cumulative counters, latencies, system USE + malloc/arena |
| `data/summary.json` | per-stream aggregates (fps, latency percentile, drops) + USE |
| `data/manifest.json` | run metadata: board, kernel, runtime, model/fixture hashes, config sha256, command, placement |
| `data/telemetry.json`, `stdout.log`, `stderr.log`, `board-dmesg-after-run3.txt` | raw harness output |
| `config/g1-4ch-per-core.json` | exact config used (LAN addresses / paths replaced) |
| `config/fixture-manifest.json` | per-channel clip sha256 / size / codec / fps |

## Sanitized

board user home (`/home/<user>`) → `/home/board`, build-host home → `/home/build`,
LAN address (`192.168.x.x`) → `10.0.0.1`, board `hostname` → `<board-hostname>`.
Device model `ATK-DLRK3588 Board` kept (it is the hardware model). Nothing else was edited.

## License

Data and documentation: **CC BY 4.0** (see `LICENSE`) — use with attribution to `yuege969`.
The source video is CC BY-SA 4.0 (Basile Morin / Wikimedia Commons).
