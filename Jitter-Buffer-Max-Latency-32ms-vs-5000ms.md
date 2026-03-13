# Jitter Buffer Max Latency: 32ms vs 5000ms (Baseline)

Effect of `H264_INTEGRATION_TEST_MAX_LATENCY` on jitter buffer performance across two H.264 sample sets.

## Configuration

| Parameter | Baseline | Low Latency |
|-----------|----------|-------------|
| MAX_LATENCY | 5000 ms | 32 ms |

## Results

Each test runs two sub-tests: first line is **girH264**, second is **h264SampleFrames**.

### Perfect Delivery (no loss, no reorder)

| Sample | Latency | Received | Dropped | Avg Delay (ms) |
|--------|---------|----------|---------|----------------|
| girH264 | 5000ms | 50/50 | 0 | 0.7 |
| girH264 | 32ms | 50/50 | 0 | 0.7 |
| h264SampleFrames | 5000ms | 50/50 | 0 | 0.7 |
| h264SampleFrames | 32ms | 50/50 | 0 | 0.7 |

No difference — with zero loss, latency setting is irrelevant.

### Packet Reordering (reorder distance=5, no loss)

| Sample | Latency | Received | Dropped | Avg Delay (ms) |
|--------|---------|----------|---------|----------------|
| girH264 | 5000ms | **1000**/1000 | 0 | 8.1 |
| girH264 | 32ms | **757**/1000 | 242 | 78.9 |
| h264SampleFrames | 5000ms | **1000**/1000 | 0 | 22.6 |
| h264SampleFrames | 32ms | **736**/1000 | 132 | 462.2 |

**Major impact.** At 32ms, the jitter buffer cannot wait long enough for reordered packets, dropping 13-24% of frames despite zero packet loss. girH264 (smaller frames, fewer packets) is hit harder because reordering displaces packets beyond the tight latency window.

### 1% Packet Loss

| Sample | Latency | Received | Flush-added | Dropped | Avg Delay (ms) |
|--------|---------|----------|-------------|---------|----------------|
| girH264 | 5000ms | 945 | 139 | 55 | 4242.7 |
| girH264 | 32ms | 938 | 0 | 55 | 115.4 |
| h264SampleFrames | 5000ms | 983 | 52 | 16 | 3708.8 |
| h264SampleFrames | 32ms | 981 | 0 | 16 | 16.9 |

Drop counts are nearly identical. The critical difference is **flush-added frames**: at 5000ms, 52-139 frames are only delivered during flush (buffer teardown), meaning they would have been stuck in the buffer during live playback. At 32ms, frames are delivered promptly — zero flush-added. Average delay drops from ~4000ms to ~17-115ms.

### 5% Packet Loss

| Sample | Latency | Received | Flush-added | Dropped | Avg Delay (ms) |
|--------|---------|----------|-------------|---------|----------------|
| girH264 | 5000ms | 745 | 109 | 255 | 4583.9 |
| girH264 | 32ms | 710 | 0 | 255 | 638.5 |
| h264SampleFrames | 5000ms | 906 | 135 | 78 | 4454.3 |
| h264SampleFrames | 32ms | 889 | 1 | 78 | 330.3 |

At 32ms, ~35 fewer frames received for girH264 (745→710) and ~17 fewer for h264SampleFrames (906→889). These are frames that at 5000ms were only rescued during flush. Drop counts remain identical. Delay improves dramatically: **4500ms → 330-638ms**.

### Combined Loss (2%) + Reordering (distance=3)

| Sample | Latency | Received | Flush-added | Dropped | Avg Delay (ms) |
|--------|---------|----------|-------------|---------|----------------|
| girH264 | 5000ms | 880 | 126 | 120 | 4452.0 |
| girH264 | 32ms | 707 | 0 | 276 | 287.6 |
| h264SampleFrames | 5000ms | 956 | 132 | 40 | 4110.2 |
| h264SampleFrames | 32ms | 764 | 0 | 166 | 544.6 |

**Worst-case scenario for 32ms.** Reordering combined with loss causes aggressive dropping: girH264 drops jump from 120→276 (+130%), h264SampleFrames from 40→166 (+315%). However, delay improves from ~4300ms to ~400ms.

### Burst Loss (3 bursts of 5 packets)

| Sample | Latency | Received | Flush-added | Dropped | Avg Delay (ms) |
|--------|---------|----------|-------------|---------|----------------|
| girH264 | 5000ms | 997 | 0 | 3 | 1337.9 |
| girH264 | 32ms | 997 | 0 | 3 | 0.1 |
| h264SampleFrames | 5000ms | 996 | 0 | 1 | 1725.2 |
| h264SampleFrames | 32ms | 995 | 0 | 1 | 26.0 |

Burst loss is well-tolerated by both settings. Received counts are nearly identical. Delay improvement is massive: **1338→0.1ms** for girH264, **1725→26ms** for h264SampleFrames.

### Periodic Loss (every 10th packet)

| Sample | Latency | Received | Flush-added | Dropped | Avg Delay (ms) |
|--------|---------|----------|-------------|---------|----------------|
| girH264 | 5000ms | 415 | 62 | 585 | 4638.7 |
| girH264 | 32ms | 318 | 0 | 585 | 1612.8 |
| h264SampleFrames | 5000ms | 813 | 116 | 152 | 4576.6 |
| h264SampleFrames | 32ms | 756 | 0 | 152 | 1004.2 |

Heavy periodic loss. Drop counts identical. At 32ms, ~60-97 fewer frames received (the flush-rescued frames). Delay still high but cut by ~60-65%.

### Gilbert-Elliott Bursty Loss (p=0.05, r=0.3)

| Sample | Latency | Received | Flush-added | Dropped | Avg Delay (ms) |
|--------|---------|----------|-------------|---------|----------------|
| girH264 | 5000ms | 734 | 111 | 249 | 4586.6 |
| girH264 | 32ms | 700 | 0 | 249 | 653.5 |
| h264SampleFrames | 5000ms | 820 | 120 | 81 | 4510.2 |
| h264SampleFrames | 32ms | 806 | 0 | 81 | 297.6 |

Similar pattern: identical drop counts, ~14-34 fewer received (flush-rescued), dramatic delay reduction.

### Single Drop in First Frame

| Sample | Latency | Received | Dropped | Avg Delay (ms) |
|--------|---------|----------|---------|----------------|
| girH264 | 5000ms | 999 | 1 | 445.4 |
| girH264 | 32ms | 999 | 1 | 0.0 |

At 5000ms, a single dropped packet in frame 0 causes 445ms average delay across all 999 subsequent frames (the buffer holds frames waiting for the incomplete first frame). At 32ms, the incomplete frame is quickly evicted and delay is effectively zero.

## girH264 vs h264SampleFrames

| Characteristic | girH264 | h264SampleFrames |
|---------------|---------|-----------------|
| Frames per packet | More packets per frame (larger frames) | Fewer packets per frame (smaller frames) |
| Sensitivity to packet loss | Higher — more packets per frame means higher probability any given frame is affected | Lower — fewer packets per frame |
| Reorder sensitivity at 32ms | More frames dropped (242 vs 132) | Fewer frames dropped but higher delay (462ms vs 79ms) |
| Flush-rescued frames (baseline) | Fewer (62-139) | More (52-135) |

girH264 has larger frames that packetize into more RTP packets, making it more vulnerable to per-packet loss. h264SampleFrames has smaller frames but exhibits higher delay variance under reordering at 32ms.

## Summary

| Aspect | 5000ms (Baseline) | 32ms (Low Latency) |
|--------|-------------------|-------------------|
| **Frame delivery latency** | 1300-4600ms avg | 0-640ms avg |
| **Frames lost to reordering** | 0 | 13-24% (no-loss reorder test) |
| **Frames rescued only at flush** | 52-139 per test | 0-1 |
| **Drop detection accuracy** | Same | Same |
| **Best for** | Maximum frame recovery, batch/offline | Real-time playback, live streaming |

**Key takeaway:** 32ms max latency delivers frames 10-100x faster but sacrifices frame recovery under reordering. For real-time use cases where stale frames are useless, 32ms is clearly better — frames stuck in a 5-second buffer would cause unacceptable playback lag. The "extra" frames recovered at 5000ms are almost all flush-rescued, meaning they would never have been delivered during live playback anyway.
