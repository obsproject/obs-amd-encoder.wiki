If you want to skip all this and just use a working discovered one, [click here](https://github.com/Xaymar/OBS-AMD-Media-Framework/wiki/Tested-Configurations).

# Static Properties

The following Properties can't be changed while encoding and will just be ignored if attempted.

## Frame Size, Frame Rate
Determines the Frame Size and Rate that should be attempted to encode at.

## Usage Type
Completely sets up the Encoder for a specific type of usage, including output codec and headers.  
Recommended Value: Transcoding

## Quality Preset
Sets up additional Encoding parameters for a specific quality. Speed is usually used for high-performance encoding (surveillance, desktop sharing, ...), Balanced for streaming and Quality for recording.
Recommended Value: Quality

## Profile & Profile Level
Defines which h264 Profile and level should be used for encoding, this defines some limits in quality. Scalable profiles are supported from 3rd Generation GCN.
Recommended Value: Default, Default

## Maximum LTR Frames
Long-Term-Reference (LTR) Frames are used in Hierarchical B-Picture-Based Video Coding.  
Recommended Value: -1/Default

## Scan Type
AMF VCE supports Progressive and Interlaced stream types. Many GPUs only support Progressive.  
Recommended Value: Progressive

# Dynamic Properties

