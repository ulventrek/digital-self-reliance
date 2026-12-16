# Validating a local camera stream before integrating an NVR

*A validation case study, not a complete camera onboarding guide or a released bridge.*

A camera producing packets is not necessarily producing usable video. When adapting an existing camera client to a local network, establish that it delivers a decodable stream before introducing recording, motion detection or remote access. Start with equipment you own or are authorized to administer. Keep the vendor's access controls intact.

## Separate the responsibilities

A small local camera client can provide discovery, authorized session establishment, stream extraction and cleanup. A separate media process can decode or publish the stream. The NVR can own recording, retention and monitoring. Keeping these roles separate makes failures easier to isolate and avoids tying a protocol adapter to one recording application.

For example, the following is a conceptual pipeline, not a configuration for a particular site:

```text
authorized camera -> local client -> raw HEVC stream -> media tool -> NVR
```

Use only a supported, owner-authorized mechanism to provide device credentials; keep them outside the source tree, screenshots, process logs and public examples. Do not assume that successful local streaming means the camera can operate without vendor connectivity.

## Begin with a bounded test

1. Capture a short stream from one authorized device into a private file. Record success or failure at each stage: session establishment, receipt of data, clean shutdown and decoded media.
2. Record the duration, codec, frame count and dimensions. Do not infer frame rate from packet count.
3. Run a strict decoder check before trying to publish the stream. A zero-length file, partial decode or nonzero decoder exit is not a pass.
4. Repeat with a continuous stream only after the finite test is understood. Stop the consumer and verify that the producer exits or recovers predictably.
5. Test reconnection, network interruption, downstream stalls and orderly shutdown. Check audio independently if applicable. Verify recording and playback before claiming NVR acceptance.

Given a locally captured, authorized sample named `sample.hevc`, two ordinary FFmpeg-family checks are:

```sh
ffprobe -v error -count_frames -select_streams v:0 \
  -show_entries stream=codec_name,width,height,nb_read_frames sample.hevc
ffmpeg -v error -xerror -i sample.hevc -f null -
```

The first describes the decoded video stream; the second attempts a strict full decode without writing media to an output file. These checks are useful on many HEVC-producing devices, irrespective of how the stream was obtained. Record the exit status and the decoder version alongside the result; use a private test location and do not distribute captured footage.

## What the experiment actually demonstrated

In a historical, approximately 30-second wired-LAN trial of one UBox B7 camera, the client received 730 video datagrams and the saved output contained 443 decoded 640 × 360 HEVC frames. The strict decode reported no errors. This was an observed single-device result, not a guarantee about other units, firmware or throughput. A subsequent bounded experiment also published raw HEVC through an external RTSP publisher to a media relay; the client itself was not an RTSP server.

The distinction matters: one decodable stream is a useful milestone, not a completed NVR deployment. Factory-state onboarding, WAN-independent operation, repeatability across multiple cameras, long-running recovery, audio recording and full NVR acceptance were not established by that test.

## Build a repeatable acceptance record

| Evidence | Why it matters |
|---|---|
| Short stream and clean decode | Distinguishes protocol success from useful media |
| Consumer disconnect and producer cleanup | Avoids abandoned sessions |
| Bounded reconnect and stall tests | Separates temporary interruption from persistent failure |
| Network-isolation trial | Tests the actual offline claim rather than assuming it |
| Independent audio and concurrent-device checks | Establishes the operating envelope |
| NVR recording and playback | Validates the end-user outcome |

The most useful contribution at this stage may be an independently reproducible test and a small correction to an existing client rather than an entire alternate deployment stack. The private implementation remains subject to source-rights and publication review. No credential extraction method, vendor files, private addresses or captured media are included here.
