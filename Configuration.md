# Version Differences

**AllocSurface** (Recommened)  
Directly copies the frame data to an allocated AMF Surface, reducing the CPU load. In case of crashing, this might cause more issues.

**CreateSurfaceFromHostNative**  
Copies the frame data into an intermediate buffer and lets AMF handle the copying to GPU memory. More crash resistant, higher CPU usage due to dual-copy instructions.

# Static Properties

The following Properties can't be changed while encoding and will just be ignored if attempted.

## Usage Type
Completely sets up the Encoder for a specific type of usage, including output codec and headers.  
It is recommended to set this to Transcoding for Streaming.

## Quality Preset
Sets up additional Encoding parameters for a specific quality. Speed is usually used for high-performance encoding (surveillance, desktop sharing, ...), Balanced for streaming and Quality for recording.

## Profile & Profile Level
Defines which h264 Profile and level should be used for encoding, this defines some limits in quality. Scalable profiles are supported from 3rd Generation GCN.


