Is your GPU not listed? If you're on Version 1.1.3 or newer, submit an Issue with your GPU (and full vendor-specific name) and the lastest OBS log!

* GPUS: [RX 460](#rx-460), [RX 470](rx#470), [RX 480](#rx-480)
* APUS: None

## Limits
Accurate data is still missing, but the encoder sits inbetween VCE1.0 and VCE2.0 performance. This is most likely due to the HEVC encoder also taking up space.

### Quality
* 1920x1080, up to 60 FPS
* 1280x720, 60 FPS

### Balanced
* 1920x1080, 60 FPS
* 1280x720, 90 FPS

### Speed
* 1920x1080, 60 FPS
* 1280x720, 120 FPS

## RX 480
```
Type | Acc.Type | Max Bitrate | Stream # | Max Profile | Max Level | BFrames | Ref. Frames | Layer # | FSM | Instance #
 AVC | Hardware |   100000000 |       16 |         100 |        52 |      No |    1 -   16 |       1 |  No |          1
 SVC | Hardware |   100000000 |       16 |         100 |        51 |      No |    1 -   16 |       3 |  No |          1
HEVC |     None |           0 |        0 |           0 |         0 |      No |    0 -    0 |       0 |  No |          0
```
```
Type |   Flow | Min. Res. | Max. Res. | S.I | Align | Formats | Memory Types
 AVC |  Input |   64x  64 | 4096x2160 |  No |    32 | NV12 (Native), YUV420P, YV12, BGRA, RGBA, ARGB | DX11 (Native), OPENCL, OPENGL, HOST
 AVC | Output |   64x  64 | 4096x2160 |  No |    32 | NV12 (Native) | DX11 (Native), OPENCL, OPENGL, HOST
 SVC |  Input |   64x  64 | 4096x2160 |  No |    32 | NV12 (Native), YUV420P, YV12, BGRA, RGBA, ARGB | DX11 (Native), OPENCL, OPENGL, HOST
 SVC | Output |   64x  64 | 4096x2160 |  No |    32 | NV12 (Native) | DX11 (Native), OPENCL, OPENGL, HOST
```