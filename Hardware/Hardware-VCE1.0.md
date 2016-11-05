Is your GPU not listed? If you're on Version 1.1.3 or newer, submit an Issue with your GPU (and full vendor-specific name) and the lastest OBS log!

* GPUS: R5 240, R7 240, R7 250, R7 250E, R7 250X, R7 265, R9 270, R9 270X, R9 280, R9 280X, R5 330, R5 340, R7 340, R7 350, [R7 370](#r7-370), R7 370X, HD7700, HD7800, HD 7900, HD 8570 to HD 8990, HD 7700M to HD 7970M, HD 8000, RX M2xx, R5 M330 to R9 380, R9 M390, FirePro 1st Generation
* APUS: Piledriver based, Trinity (AX - 5xxx), Richland(Ax 6xxxx)

## Limits

VCE 1.0 cards can do 1920x1080 at 30 FPS on Speed preset or 1280x720 at 60 FPS on Balanced preset. Quality preset has varying results depending on card vendor and manufacturer, but often does not work as expected.

# Devices
## R7 370
```
Type | Acc.Type | Max Bitrate | Stream # | Max Profile | Max Level | BFrames | Ref. Frames | Layer # | FSM | Instance #
 AVC | Hardware |   100000000 |       16 |         100 |        51 |      No |    1 -   16 |       1 |  No |          1
 SVC | Hardware |   100000000 |       16 |         100 |        51 |      No |    1 -   16 |       3 |  No |          1
HEVC |     None |           0 |        0 |           0 |         0 |      No |    0 -    0 |       0 |  No |          0
```
```
Type |   Flow | Min. Res. | Max. Res. | S.I | Align | Formats | Memory Types
 AVC |  Input |   64x  64 | 1920x1920 |  No |    32 | NV12 (Native), YUV420P, YV12, BGRA, RGBA, ARGB | DX11 (Native), OPENCL, OPENGL, HOST
 AVC | Output |   64x  64 | 1920x1920 |  No |    32 | NV12 (Native) | DX11 (Native), OPENCL, OPENGL, HOST
 SVC |  Input |   64x  64 | 1920x1920 |  No |    32 | NV12 (Native), YUV420P, YV12, BGRA, RGBA, ARGB | DX11 (Native), OPENCL, OPENGL, HOST
 SVC | Output |   64x  64 | 1920x1920 |  No |    32 | NV12 (Native) | DX11 (Native), OPENCL, OPENGL, HOST
HEVC |  Input |    0x   0 |    0x   0 |  No |     0 |         |            
HEVC | Output |    0x   0 |    0x   0 |  No |     0 |         |
```

