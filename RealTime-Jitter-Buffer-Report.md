# Jitter Buffer Comparison Report

Default JitterBuffer vs RealTimeJitterBuffer at 5000ms and 32ms max latency.

Each test runs two sample sets: **girH264** (large IDR frames, ~7 packets/frame) and **h264SampleFrames** (smaller frames, ~2-4 packets/frame). Frame analysis columns show how many of the 1000 input frames fall into each category based on which specific packets were lost.

## Perfect Delivery (50 frames, no loss, no reorder)

| Sample | Config | Received | Dropped | Flush | Avg Delay |
|--------|--------|----------|---------|-------|-----------|
| girH264 | Default 5000ms | 50 | 0 | 0 | 0.7ms |
| girH264 | Default 32ms | 50 | 0 | 0 | 0.7ms |
| girH264 | RealTime 5000ms | 50 | 0 | 0 | 0.7ms |
| girH264 | RealTime 32ms | 50 | 0 | 0 | 0.7ms |
| h264 | Default 5000ms | 50 | 0 | 0 | 0.7ms |
| h264 | Default 32ms | 50 | 0 | 0 | 0.7ms |
| h264 | RealTime 5000ms | 50 | 0 | 0 | 0.7ms |
| h264 | RealTime 32ms | 50 | 0 | 0 | 0.7ms |

## Packet Reordering (1000 frames, reorder distance=5, no loss)

Frame analysis: 1000 intact, 0 partial, 0 lost, 0 fully dropped.

| Sample | Config | Received | Dropped | Flush | Avg Delay |
|--------|--------|----------|---------|-------|-----------|
| girH264 | Default 5000ms | 1000 | 0 | 0 | 9.8ms |
| girH264 | Default 32ms | 729 | 277 | 0 | 50.6ms |
| girH264 | RealTime 5000ms | 999 | 4 | 0 | 1529.3ms |
| girH264 | **RealTime 32ms** | **732** | **277** | **0** | **9.2ms** |
| h264 | Default 5000ms | 1000 | 0 | 0 | 27.7ms |
| h264 | Default 32ms | 714 | 146 | 0 | 440.9ms |
| h264 | RealTime 5000ms | 993 | 8 | 142 | 1879.8ms |
| h264 | **RealTime 32ms** | **735** | **147** | **0** | **8.0ms** |

## 1% Packet Loss (1000 frames)

Frame analysis girH264: 938 intact, 45 partial-dropped, 17 partial-delivered, 0 fully dropped.
Frame analysis h264: 977 intact, 4 partial-dropped, 18 partial-delivered, 1 fully dropped.

| Sample | Config | Received | Dropped | Flush | Avg Delay |
|--------|--------|----------|---------|-------|-----------|
| girH264 | Default 5000ms | 945 | 55 | 139 | 4242.7ms |
| girH264 | Default 32ms | 938 | 55 | 0 | 115.4ms |
| girH264 | RealTime 5000ms | 945 | 55 | 139 | 4064.2ms |
| girH264 | **RealTime 32ms** | **945** | **55** | **0** | **1.8ms** |
| h264 | Default 5000ms | 983 | 16 | 52 | 3708.8ms |
| h264 | Default 32ms | 981 | 16 | 0 | 16.9ms |
| h264 | RealTime 5000ms | 983 | 16 | 52 | 2358.0ms |
| h264 | **RealTime 32ms** | **983** | **16** | **0** | **0.6ms** |

## 5% Packet Loss (1000 frames)

Frame analysis girH264: 697 intact, 214 partial-dropped, 89 partial-delivered, 0 fully dropped.
Frame analysis h264: 870 intact, 41 partial-dropped, 73 partial-delivered, 16 fully dropped.

| Sample | Config | Received | Dropped | Flush | Avg Delay |
|--------|--------|----------|---------|-------|-----------|
| girH264 | Default 5000ms | 745 | 255 | 109 | 4583.9ms |
| girH264 | Default 32ms | 710 | 255 | 0 | 638.5ms |
| girH264 | RealTime 5000ms | 745 | 255 | 109 | 4570.7ms |
| girH264 | **RealTime 32ms** | **745** | **255** | **0** | **8.5ms** |
| h264 | Default 5000ms | 906 | 78 | 135 | 4454.3ms |
| h264 | Default 32ms | 889 | 78 | 1 | 330.3ms |
| h264 | RealTime 5000ms | 905 | 79 | 134 | 4230.5ms |
| h264 | **RealTime 32ms** | **905** | **79** | **0** | **2.7ms** |

## Combined 2% Loss + Reorder distance=3 (1000 frames)

Frame analysis girH264: 854 intact, 105 partial-dropped, 41 partial-delivered, 0 fully dropped.
Frame analysis h264: 938 intact, 27 partial-dropped, 31 partial-delivered, 4 fully dropped.

| Sample | Config | Received | Dropped | Flush | Avg Delay |
|--------|--------|----------|---------|-------|-----------|
| girH264 | Default 5000ms | 880 | 120 | 126 | 4452.4ms |
| girH264 | Default 32ms | 714 | 270 | 0 | 236.7ms |
| girH264 | RealTime 5000ms | 880 | 120 | 126 | 4398.1ms |
| girH264 | **RealTime 32ms** | **732** | **272** | **0** | **9.0ms** |
| h264 | Default 5000ms | 956 | 40 | 134 | 4110.2ms |
| h264 | Default 32ms | 765 | 171 | 0 | 417.1ms |
| h264 | RealTime 5000ms | 956 | 41 | 117 | 3642.1ms |
| h264 | **RealTime 32ms** | **789** | **173** | **0** | **7.0ms** |

## Burst Loss — 3 bursts of 5 packets (1000 frames)

Frame analysis girH264: 995 intact, 1 partial-dropped, 4 partial-delivered, 0 fully dropped.
Frame analysis h264: 994 intact, 1 partial-dropped, 2 partial-delivered, 3 fully dropped.

| Sample | Config | Received | Dropped | Flush | Avg Delay |
|--------|--------|----------|---------|-------|-----------|
| girH264 | Default 5000ms | 997 | 3 | 0 | 1337.9ms |
| girH264 | Default 32ms | 997 | 3 | 0 | 0.1ms |
| girH264 | RealTime 5000ms | 997 | 3 | 0 | 1147.6ms |
| girH264 | **RealTime 32ms** | **997** | **3** | **0** | **0.1ms** |
| h264 | Default 5000ms | 996 | 1 | 0 | 1725.2ms |
| h264 | Default 32ms | 995 | 1 | 0 | 26.0ms |
| h264 | RealTime 5000ms | 996 | 1 | 0 | 378.7ms |
| h264 | **RealTime 32ms** | **996** | **1** | **0** | **0.1ms** |

## Periodic Loss — every 10th packet (1000 frames)

Frame analysis girH264: 318 intact, 470 partial-dropped, 212 partial-delivered, 0 fully dropped.
Frame analysis h264: 738 intact, 85 partial-dropped, 142 partial-delivered, 35 fully dropped.

| Sample | Config | Received | Dropped | Flush | Avg Delay |
|--------|--------|----------|---------|-------|-----------|
| girH264 | Default 5000ms | 415 | 585 | 62 | 4638.7ms |
| girH264 | Default 32ms | 318 | 585 | 0 | 1612.8ms |
| girH264 | RealTime 5000ms | 415 | 585 | 62 | 4634.9ms |
| girH264 | **RealTime 32ms** | **415** | **585** | **0** | **19.5ms** |
| h264 | Default 5000ms | 813 | 152 | 116 | 4576.6ms |
| h264 | Default 32ms | 756 | 152 | 0 | 1004.2ms |
| h264 | RealTime 5000ms | 813 | 152 | 116 | 4272.9ms |
| h264 | **RealTime 32ms** | **813** | **152** | **0** | **5.3ms** |

## Gilbert-Elliott Bursty Loss — p=0.05, r=0.3 (1000 frames)

Frame analysis girH264: 627 intact, 139 partial-dropped, 217 partial-delivered, 17 fully dropped.
Frame analysis h264: 773 intact, 32 partial-dropped, 96 partial-delivered, 99 fully dropped.

| Sample | Config | Received | Dropped | Flush | Avg Delay |
|--------|--------|----------|---------|-------|-----------|
| girH264 | Default 5000ms | 734 | 249 | 111 | 4586.6ms |
| girH264 | Default 32ms | 700 | 249 | 0 | 653.5ms |
| girH264 | RealTime 5000ms | 734 | 249 | 111 | 4571.7ms |
| girH264 | **RealTime 32ms** | **734** | **249** | **0** | **8.9ms** |
| h264 | Default 5000ms | 820 | 81 | 120 | 4510.2ms |
| h264 | Default 32ms | 806 | 81 | 0 | 297.6ms |
| h264 | RealTime 5000ms | 820 | 81 | 120 | 4262.8ms |
| h264 | **RealTime 32ms** | **820** | **81** | **0** | **4.8ms** |

## Single Drop in First Frame (1000 frames, girH264 only)

Frame analysis: 999 intact, 1 partial-dropped, 0 partial-delivered, 0 fully dropped.

| Config | Received | Dropped | Flush | Avg Delay |
|--------|----------|---------|-------|-----------|
| Default 5000ms | 999 | 1 | 0 | 445.4ms |
| Default 32ms | 999 | 1 | 0 | 0.0ms |
| RealTime 5000ms | 999 | 1 | 0 | 382.5ms |
| **RealTime 32ms** | **999** | **1** | **0** | **0.0ms** |

## Summary: Worst-Case Avg Delay

| Scenario | Default 5000ms | Default 32ms | RT 5000ms | RT 32ms |
|----------|---------------|-------------|-----------|---------|
| Periodic (girH264) | 4639ms | 1613ms | 4635ms | **19.5ms** |
| 5% loss (girH264) | 4584ms | 639ms | 4571ms | **8.5ms** |
| G-E bursty (girH264) | 4587ms | 654ms | 4572ms | **8.9ms** |
| Combined (girH264) | 4452ms | 237ms | 4398ms | **9.0ms** |
| 1% loss (girH264) | 4243ms | 115ms | 4064ms | **1.8ms** |
| Burst (h264) | 1725ms | 26ms | 379ms | **0.1ms** |

## Summary: Frames Received at 32ms

| Scenario | Default 32ms | RT 32ms | RT advantage |
|----------|-------------|---------|-------------|
| Periodic (girH264) | 318 | **415** | **+97 (+30%)** |
| 5% loss (girH264) | 710 | **745** | **+35 (+5%)** |
| G-E bursty (girH264) | 700 | **734** | **+34 (+5%)** |
| Combined (h264) | 765 | **789** | **+24 (+3%)** |
| 1% loss (girH264) | 938 | **945** | **+7 (+1%)** |
| Periodic (h264) | 756 | **813** | **+57 (+8%)** |

**RealTime 32ms never receives fewer frames than Default 32ms.**
