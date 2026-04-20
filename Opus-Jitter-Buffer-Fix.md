# Opus Jitter Buffer Fix: Decoupling Frame Delivery From the RTP Marker Bit

PR: [zhuker/amazon-kinesis-video-streams-webrtc-sdk-c#67](https://github.com/zhuker/amazon-kinesis-video-streams-webrtc-sdk-c/pull/67)
Branch: `opus-jitter-test` (commits `ed30d7b2`, `58c025be`)

## TL;DR

Both jitter buffers (`JitterBuffer.c` and `RealTimeJitterBuffer.c`) required the RTP marker bit to flag a single-packet frame as complete, even when `alwaysSinglePacketFrames` was set. **RFC 7587 §4.2** says every Opus RTP packet MUST carry marker=0, so against a compliant sender every Opus frame sat in the buffer until it aged out via `maxLatency` — adding ~20 ms per frame at the 32 ms tier and 2–4 seconds of head-of-line blocking under packet loss at the 5 s tier. The fix treats the arriving packet itself as end-of-frame when the stream is declared single-packet-per-frame.

## Root cause

Three call sites referenced `pRtpPacket->header.marker` in frame-completion logic that also applied to `alwaysSinglePacketFrames` streams:

1. `src/source/PeerConnection/RealTimeJitterBuffer.c:192` — `rtFrameIsComplete` returned `pFrame->hasEnd`, which is written only when `pRtpPacket->header.marker == TRUE` (line 574).
2. `src/source/PeerConnection/JitterBuffer.c:689` — the ready-to-deliver condition included `pCurPacket->header.marker`.
3. `src/source/PeerConnection/JitterBuffer.c:631/654/664/673` — the `headFrameEnded` tracker that gates contiguity checks in reorder/loss flows was seeded from `pCurPacket->header.marker`.

Our own `constructRtpPackets` sets marker=TRUE on the last sub-packet of a payload burst (for Opus, always the single packet), so the SDK's own sender/receiver pairing happened to work — but this is non-compliant with RFC 7587. Any RFC-compliant external Opus sender (Chrome, Firefox, libWebRTC, GStreamer's `rtpopuspay`, etc.) ships marker=0 and the jitter buffers stalled.

The new `tst/OpusJitterBufferIntegrationTest.cpp` explicitly clears marker=0 on every Opus packet after packetization so the test reflects real-world behaviour.

## The fix

### `RealTimeJitterBuffer.c`

```c
static BOOL rtFrameIsComplete(PRealTimeJitterBufferInternal pInternal, PRtFrameEntry pFrame)
{
    if (pInternal->alwaysSinglePacketFrames) {
        return pFrame->packetCount > 0;   // was: return pFrame->hasEnd;
    }
    ...
}
```

Any packet that has been placed into the frame entry IS the complete frame on the single-packet path.

### `JitterBuffer.c`

Every reference to `pCurPacket->header.marker` that gates end-of-frame logic is OR'd with `pInternal->alwaysSinglePacketFrames`:

```c
if (pCurPacket->header.marker || pInternal->alwaysSinglePacketFrames) {
    headFrameEnded = TRUE;
}
...
headFrameEnded = pCurPacket->header.marker || pInternal->alwaysSinglePacketFrames;
...
if ((firstFrameProcessed || alwaysSinglePacketFrames)
    && curTimestamp == headTimestamp
    && (pCurPacket->header.marker || pInternal->alwaysSinglePacketFrames)
    && containStartForEarliestFrame
    && headFrameIsContiguous) { ... }
```

The marker bit is still honoured for codecs that do use it (H.264, H.265, VP8, AV1). Only the Opus / Mulaw / Alaw path — the ones where `PeerConnection.c` sets `alwaysSinglePacketFrames = TRUE` — changes behaviour.

## Test-measured impact

Test: `tst/OpusJitterBufferIntegrationTest.cpp`. Each case packetises 50–500 Opus frames from `samples/opusSampleFrames/`, simulates packet loss / reordering, and measures:

- **Received**: frames delivered via `onFrameReady`.
- **Flush+N**: of those received frames, how many only arrived during buffer teardown (a proxy for "head-of-line-blocked and would never have played out live"). Zero is ideal.
- **Dropped-cb**: frames delivered via `onFrameDropped`.
- **Packets lost**: packets we deliberately dropped before push.
- **Avg latency**: mean of `tailTimestamp − frameTimestamp` at callback time, converted to ms at 48 kHz.

### Real-time jitter buffer, **32 ms** max latency (RT32ms)

| Test | Packets lost | Recv before → after | Drop-cb before → after | Avg latency (ms) before → after |
|------|-----:|:-----:|:-----:|:-----:|
| perfectDelivery                     | 0  | 50 *(flush+1)* → **50**       | 0  → **0** | 19.6 → **0.0** |
| packetReordering (dist 5)           | 0  | 355 *(flush+1)* → **403**     | 48 → **0** | 26.8 → **2.1** |
| packetLoss 1 %                      | 6  | 488 *(flush+1)* → **494**     | 6  → **0** | 20.2 → **0.0** |
| packetLoss 5 %                      | 26 | 449 *(flush+1)* → **474**     | 25 → **0** | 21.1 → **0.0** |
| combined loss 2 % + reorder dist 3  | 13 | 385 *(flush+1)* → **442**     | 57 → **0** | 24.3 → **1.8** |
| burstPacketLoss (3×5)               | 15 | 482 *(flush+1)* → **485**     | 3  → **0** | 20.6 → **0.0** |
| periodicPacketLoss (every 10th)     | 50 | 401 *(flush+1)* → **450**     | 49 → **0** | 22.1 → **0.0** |
| gilbertElliott p=0.05, r=0.3        | 63 | 417 *(flush+1)* → **437**     | 20 → **0** | 22.8 → **0.0** |
| singleDropInFirstFrameDelaysAll     | 1  | 499 *(flush+1)* → **499**     | 0  → **0** | 20.0 → **0.0** |

### Real-time jitter buffer, **5000 ms** max latency (RT5000ms)

| Test | Packets lost | Recv before → after | Drop-cb before → after | Avg latency (ms) before → after |
|------|-----:|:-----:|:-----:|:-----:|
| perfectDelivery                     | 0  | 50 *(flush+1)* → **50**                 | 0 *(flush+0)*  → **0** | 19.6   → **0.0** |
| packetReordering (dist 5)           | 0  | 500 *(flush+1)* → **500**               | 0 *(flush+0)*  → **0** | 37.5   → **14.4** |
| packetLoss 1 %                      | 6  | 488 *(flush+91)* → **494**              | 6 *(flush+2)*  → **0** | 2982.4 → **0.0** |
| packetLoss 5 %                      | 26 | 449 *(flush+217)* → **474**             | 25 *(flush+12)* → **0** | 3415.8 → **0.0** |
| combined loss 2 % + reorder dist 3  | 13 | 474 *(flush+217)* → **487**             | 13 *(flush+8)* → **0** | 3399.2 → **6.6** |
| burstPacketLoss (3×5)               | 15 | 482 *(flush+239)* → **485**             | 3 *(flush+2)*  → **0** | 2170.7 → **0.0** |
| periodicPacketLoss (every 10th)     | 50 | 401 *(flush+201)* → **450**             | 49 *(flush+25)* → **0** | 3623.7 → **0.0** |
| gilbertElliott p=0.05, r=0.3        | 63 | 417 *(flush+212)* → **437**             | 20 *(flush+10)* → **0** | 3383.4 → **0.0** |
| singleDropInFirstFrameDelaysAll     | 1  | 499 *(flush+1)* → **499**               | 0 *(flush+0)*  → **0** | 20.0   → **0.0** |

### Observations

- **Head-of-line blocking eliminated.** Every `flush+N > 0` column collapses to `flush+0` after the fix. Before the fix, at 5 s latency the buffer was delivering 40–50 % of every test's frames only at teardown — useless for live playback.
- **Average latency drops to near zero** on every loss-only case. The 20 ms floor before the fix matched one opus frame duration (the buffer was always one frame behind, waiting for a marker that never came).
- **More frames delivered under reordering.** RT32ms `packetReordering` jumps from 355/500 to 403/500 (intact-frame count 500 minus those evicted by the 32 ms budget); `combinedLossAndReordering` jumps 385 → 442. The before-fix runs were pushing intact frames down the **dropped** callback path because `hasEnd=FALSE` made them look incomplete until they aged out.
- **RT5000ms reorder case** stays above zero (14.4 ms avg) after the fix — that is legitimate reorder hold and still well inside the 5 s budget.

## Regression guards

The integration test asserts the tight latency bound only for **RT buffer at 32 ms** max latency:

```cpp
if (useRealTime && maxLatencyMs == 32) {
    DOUBLE latencyBudgetMs = (maxReorderDistance > 0) ? 10.0 : 1.0;
    EXPECT_LT(avgDelayMs, latencyBudgetMs);
}
```

This is the tightest configuration the SDK actually ships (production Opus track latency is small). At 5 s latency the buffer legitimately trades delay for completeness under reordering, so no strict bound is asserted there; the default buffer has broader deficiencies that are already gated via `isDefaultKnownDeficient`.

## Files changed

- `src/source/PeerConnection/RealTimeJitterBuffer.c`
- `src/source/PeerConnection/JitterBuffer.c`
- `tst/OpusJitterBufferIntegrationTest.cpp` *(new)*

## Unrelated follow-up worth noting

`constructRtpPackets` in `src/source/Rtp/RtpPacket.c:341` unconditionally sets marker=TRUE on the last sub-packet of every payload burst. That is correct for H.264/H.265 (marker = last packet of an access unit) but wrong for Opus where RFC 7587 §4.2 mandates marker=0. The receiver-side fix above makes the SDK interoperate with RFC-compliant senders; the sender-side non-compliance is cosmetic (other WebRTC stacks are required to ignore marker on Opus per the RFC) and can be addressed in a separate change if desired.
