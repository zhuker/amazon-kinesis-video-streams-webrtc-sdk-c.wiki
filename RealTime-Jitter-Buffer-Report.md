# Jitter Buffer Comparison Report

Default JitterBuffer vs RealTimeJitterBuffer at 5000ms and 32ms max latency.

Each test runs two sample sets: **girH264** (large IDR frames, ~7 packets/frame) and **h264SampleFrames** (smaller frames, ~2-4 packets/frame). 1000 frames per test unless noted.

**Column definitions:**
- **Rcvd**: frames delivered via `onFrameReadyFn`
- **Dropped**: frames dropped via `onFrameDroppedFn`
- **Flush**: frames delivered only during buffer teardown (would be stuck during live playback)
- **Silent**: frames silently lost — all packets arrived after `tailTimestamp - frameTimestamp > maxLatency`
- **Avg Delay**: average time between frame creation and delivery (ms)
- **Intact/PDrop/PDlvr/FDrop**: frame analysis based on packet loss pattern (intact / partial-dropped / partial-delivered / fully-dropped)

## Perfect Delivery (50 frames, no loss, no reorder)

| Sample | Config | Rcvd | Dropped | Flush | Silent | Avg Delay | Intact | PDrop | PDlvr | FDrop |
|--------|--------|------|---------|-------|--------|-----------|--------|-------|-------|-------|
| girH264 | Default 5s | 50 | 0 | 0 | 0 | 0.7ms | 50 | 0 | 0 | 0 |
| girH264 | Default 32ms | 50 | 0 | 0 | 0 | 0.7ms | 50 | 0 | 0 | 0 |
| girH264 | RT 5s | 50 | 0 | 0 | 0 | 0.7ms | 50 | 0 | 0 | 0 |
| girH264 | RT 32ms | 50 | 0 | 0 | 0 | 0.7ms | 50 | 0 | 0 | 0 |
| h264 | Default 5s | 50 | 0 | 0 | 0 | 0.7ms | 50 | 0 | 0 | 0 |
| h264 | Default 32ms | 50 | 0 | 0 | 0 | 0.7ms | 50 | 0 | 0 | 0 |
| h264 | RT 5s | 50 | 0 | 0 | 0 | 0.7ms | 50 | 0 | 0 | 0 |
| h264 | RT 32ms | 50 | 0 | 0 | 0 | 0.7ms | 50 | 0 | 0 | 0 |

## Packet Reordering (reorder distance=5, no loss)

| Sample | Config | Rcvd | Dropped | Flush | Silent | Avg Delay | Intact | PDrop | PDlvr | FDrop |
|--------|--------|------|---------|-------|--------|-----------|--------|-------|-------|-------|
| girH264 | Default 5s | 1000 | 0 | 0 | 0 | 9.8ms | 1000 | 0 | 0 | 0 |
| girH264 | Default 32ms | 729 | 277 | 0 | 4 | 50.6ms | 1000 | 0 | 0 | 0 |
| girH264 | RT 5s | 1000 | 0 | 0 | 0 | 9.6ms | 1000 | 0 | 0 | 0 |
| girH264 | **RT 32ms** | **732** | **264** | **0** | **4** | **8.9ms** | 1000 | 0 | 0 | 0 |
| h264 | Default 5s | 1000 | 0 | 0 | 0 | 27.7ms | 1000 | 0 | 0 | 0 |
| h264 | Default 32ms | 714 | 146 | 0 | 154 | 440.9ms | 1000 | 0 | 0 | 0 |
| h264 | RT 5s | 1000 | 0 | 0 | 0 | 15.2ms | 1000 | 0 | 0 | 0 |
| h264 | **RT 32ms** | **735** | **111** | **0** | **154** | **6.8ms** | 1000 | 0 | 0 | 0 |

## 1% Packet Loss

| Sample | Config | Rcvd | Dropped | Flush | Silent | Avg Delay | Intact | PDrop | PDlvr | FDrop |
|--------|--------|------|---------|-------|--------|-----------|--------|-------|-------|-------|
| girH264 | Default 5s | 945 | 55 | 139 | 0 | 4242.7ms | 938 | 45 | 17 | 0 |
| girH264 | Default 32ms | 938 | 55 | 0 | 0 | 115.4ms | 938 | 45 | 17 | 0 |
| girH264 | RT 5s | 945 | 55 | 139 | 0 | 4064.2ms | 938 | 45 | 17 | 0 |
| girH264 | **RT 32ms** | **945** | **55** | **0** | **0** | **1.8ms** | 938 | 45 | 17 | 0 |
| h264 | Default 5s | 983 | 16 | 52 | 0 | 3708.8ms | 977 | 4 | 18 | 1 |
| h264 | Default 32ms | 981 | 16 | 0 | 0 | 16.9ms | 977 | 4 | 18 | 1 |
| h264 | RT 5s | 983 | 16 | 52 | 0 | 2358.0ms | 977 | 4 | 18 | 1 |
| h264 | **RT 32ms** | **983** | **16** | **0** | **0** | **0.6ms** | 977 | 4 | 18 | 1 |

## 5% Packet Loss

| Sample | Config | Rcvd | Dropped | Flush | Silent | Avg Delay | Intact | PDrop | PDlvr | FDrop |
|--------|--------|------|---------|-------|--------|-----------|--------|-------|-------|-------|
| girH264 | Default 5s | 745 | 255 | 109 | 0 | 4583.9ms | 697 | 214 | 89 | 0 |
| girH264 | Default 32ms | 710 | 255 | 0 | 0 | 638.5ms | 697 | 214 | 89 | 0 |
| girH264 | RT 5s | 745 | 255 | 109 | 0 | 4570.7ms | 697 | 214 | 89 | 0 |
| girH264 | **RT 32ms** | **745** | **255** | **0** | **0** | **8.5ms** | 697 | 214 | 89 | 0 |
| h264 | Default 5s | 906 | 78 | 135 | 0 | 4454.3ms | 870 | 41 | 73 | 16 |
| h264 | Default 32ms | 889 | 78 | 1 | 0 | 330.3ms | 870 | 41 | 73 | 16 |
| h264 | RT 5s | 905 | 79 | 134 | 0 | 4230.5ms | 870 | 41 | 73 | 16 |
| h264 | **RT 32ms** | **905** | **79** | **0** | **0** | **2.7ms** | 870 | 41 | 73 | 16 |

## Combined 2% Loss + Reorder distance=3

| Sample | Config | Rcvd | Dropped | Flush | Silent | Avg Delay | Intact | PDrop | PDlvr | FDrop |
|--------|--------|------|---------|-------|--------|-----------|--------|-------|-------|-------|
| girH264 | Default 5s | 880 | 120 | 126 | 0 | 4452.4ms | 854 | 105 | 41 | 0 |
| girH264 | Default 32ms | 714 | 270 | 0 | 0 | 236.7ms | 854 | 105 | 41 | 0 |
| girH264 | RT 5s | 880 | 120 | 126 | 0 | 4398.1ms | 854 | 105 | 41 | 0 |
| girH264 | **RT 32ms** | **732** | **268** | **0** | **0** | **8.9ms** | 854 | 105 | 41 | 0 |
| h264 | Default 5s | 956 | 40 | 134 | 0 | 4110.2ms | 938 | 27 | 31 | 4 |
| h264 | Default 32ms | 765 | 171 | 0 | 71 | 417.1ms | 938 | 27 | 31 | 4 |
| h264 | RT 5s | 956 | 40 | 117 | 0 | 3538.0ms | 938 | 27 | 31 | 4 |
| h264 | **RT 32ms** | **789** | **136** | **0** | **71** | **5.9ms** | 938 | 27 | 31 | 4 |

## Burst Loss — 3 bursts of 5 packets

| Sample | Config | Rcvd | Dropped | Flush | Silent | Avg Delay | Intact | PDrop | PDlvr | FDrop |
|--------|--------|------|---------|-------|--------|-----------|--------|-------|-------|-------|
| girH264 | Default 5s | 997 | 3 | 0 | 0 | 1337.9ms | 995 | 1 | 4 | 0 |
| girH264 | Default 32ms | 997 | 3 | 0 | 0 | 0.1ms | 995 | 1 | 4 | 0 |
| girH264 | RT 5s | 997 | 3 | 0 | 0 | 1147.6ms | 995 | 1 | 4 | 0 |
| girH264 | **RT 32ms** | **997** | **3** | **0** | **0** | **0.1ms** | 995 | 1 | 4 | 0 |
| h264 | Default 5s | 996 | 1 | 0 | 0 | 1725.2ms | 994 | 1 | 2 | 3 |
| h264 | Default 32ms | 995 | 1 | 0 | 0 | 26.0ms | 994 | 1 | 2 | 3 |
| h264 | RT 5s | 996 | 1 | 0 | 0 | 378.7ms | 994 | 1 | 2 | 3 |
| h264 | **RT 32ms** | **996** | **1** | **0** | **0** | **0.1ms** | 994 | 1 | 2 | 3 |

## Periodic Loss — every 10th packet

| Sample | Config | Rcvd | Dropped | Flush | Silent | Avg Delay | Intact | PDrop | PDlvr | FDrop |
|--------|--------|------|---------|-------|--------|-----------|--------|-------|-------|-------|
| girH264 | Default 5s | 415 | 585 | 62 | 0 | 4638.7ms | 318 | 470 | 212 | 0 |
| girH264 | Default 32ms | 318 | 585 | 0 | 0 | 1612.8ms | 318 | 470 | 212 | 0 |
| girH264 | RT 5s | 415 | 585 | 62 | 0 | 4634.9ms | 318 | 470 | 212 | 0 |
| girH264 | **RT 32ms** | **415** | **585** | **0** | **0** | **19.5ms** | 318 | 470 | 212 | 0 |
| h264 | Default 5s | 813 | 152 | 116 | 0 | 4576.6ms | 738 | 85 | 142 | 35 |
| h264 | Default 32ms | 756 | 152 | 0 | 0 | 1004.2ms | 738 | 85 | 142 | 35 |
| h264 | RT 5s | 813 | 152 | 116 | 0 | 4272.9ms | 738 | 85 | 142 | 35 |
| h264 | **RT 32ms** | **813** | **152** | **0** | **0** | **5.3ms** | 738 | 85 | 142 | 35 |

## Gilbert-Elliott Bursty Loss (p=0.05, r=0.3)

| Sample | Config | Rcvd | Dropped | Flush | Silent | Avg Delay | Intact | PDrop | PDlvr | FDrop |
|--------|--------|------|---------|-------|--------|-----------|--------|-------|-------|-------|
| girH264 | Default 5s | 734 | 249 | 111 | 0 | 4586.6ms | 627 | 139 | 217 | 17 |
| girH264 | Default 32ms | 700 | 249 | 0 | 0 | 653.5ms | 627 | 139 | 217 | 17 |
| girH264 | RT 5s | 734 | 249 | 111 | 0 | 4571.7ms | 627 | 139 | 217 | 17 |
| girH264 | **RT 32ms** | **734** | **249** | **0** | **0** | **8.9ms** | 627 | 139 | 217 | 17 |
| h264 | Default 5s | 820 | 81 | 120 | 0 | 4510.2ms | 773 | 32 | 96 | 99 |
| h264 | Default 32ms | 806 | 81 | 0 | 0 | 297.6ms | 773 | 32 | 96 | 99 |
| h264 | RT 5s | 820 | 81 | 120 | 0 | 4262.8ms | 773 | 32 | 96 | 99 |
| h264 | **RT 32ms** | **820** | **81** | **0** | **0** | **4.8ms** | 773 | 32 | 96 | 99 |

## Single Drop in First Frame (girH264 only)

| Config | Rcvd | Dropped | Flush | Silent | Avg Delay | Intact | PDrop | PDlvr | FDrop |
|--------|------|---------|-------|--------|-----------|--------|-------|-------|-------|
| Default 5s | 999 | 1 | 0 | 0 | 445.4ms | 999 | 1 | 0 | 0 |
| Default 32ms | 999 | 1 | 0 | 0 | 0.0ms | 999 | 1 | 0 | 0 |
| RT 5s | 999 | 1 | 0 | 0 | 382.5ms | 999 | 1 | 0 | 0 |
| **RT 32ms** | **999** | **1** | **0** | **0** | **0.0ms** | 999 | 1 | 0 | 0 |

## Summary: Worst-Case Avg Delay

| Scenario | Default 5s | Default 32ms | RT 5s | RT 32ms |
|----------|-----------|-------------|-------|---------|
| Periodic (girH264) | 4639ms | 1613ms | 4635ms | **19.5ms** |
| 5% loss (girH264) | 4584ms | 639ms | 4571ms | **8.5ms** |
| G-E bursty (girH264) | 4587ms | 654ms | 4572ms | **8.9ms** |
| Combined (girH264) | 4452ms | 237ms | 4398ms | **8.9ms** |
| 1% loss (girH264) | 4243ms | 115ms | 4064ms | **1.8ms** |
| Burst (h264) | 1725ms | 26ms | 379ms | **0.1ms** |

## Summary: Frames Received at 32ms

| Scenario | Default 32ms | RT 32ms | RT advantage |
|----------|-------------|---------|-------------|
| Periodic (girH264) | 318 | **415** | **+97 (+30%)** |
| G-E bursty (girH264) | 700 | **734** | **+34 (+5%)** |
| 5% loss (girH264) | 710 | **745** | **+35 (+5%)** |
| Periodic (h264) | 756 | **813** | **+57 (+8%)** |
| Combined (h264) | 765 | **789** | **+24 (+3%)** |
| 1% loss (girH264) | 938 | **945** | **+7 (+1%)** |

**RT 32ms never receives fewer frames than Default 32ms.**
