If you want to skip all this and just use a working discovered one, [click here](https://github.com/Xaymar/OBS-AMD-Media-Framework/wiki/Tested-Configurations).

# Static Properties
The following Properties can't be changed while encoding and will just be ignored if attempted.

## Frame Size, Frame Rate
Determines the Frame Size and Rate that should be attempted to encode at. Recommendations depend on your Hardware, if you aren't sure what to use make sure to open an Issue and ask or ask in one of the forums this plugin is (officially) in.

## Type
AMF currently supports Advanced Video Coding (AVC) and Scalable Video Coding (SVC). It is unknown on which GPUs SVC actually works or if it works at all.  
Recommended: Advanced Video Coding

## Usage Type
Completely sets up the Encoder for a specific type of usage, including output codec and headers.  
Recommended: Transcoding

## Quality Preset
Sets up additional Encoding parameters for a specific quality. Some values may not be available for all GPUs.
Recommended (Recording): Quality, Speed
Recommended (Streaming): Speed

## Profile & Profile Level
Defines which h264 Profile and level should be used for encoding, this defines some limits in quality. Scalable profiles are supported from 3rd Generation GCN.
Recommended: <From Preset & Usage>, <From Preset & Usage>

## Maximum LTR Frames
Long-Term-Reference (LTR) Frames are used in Hierarchical B-Picture-Based Video Coding.  
Recommended Value: -1

## Scan Type
AMF VCE supports Progressive and Interlaced stream types. Many GPUs only support Progressive.  
Recommended: <From Preset & Usage>

# Dynamic Properties
These Properties can be changed during encoding and will not require restarting the stream or recording.

## Rate Control Method
Defines how AMF should attempt to limit the bitrate and quality of the encoded files. Recommendations depend on what you intend to do.  
Recommended (High Quality -Recording): VBR (Latency Constrained), CBR or Constrained QP
Recommended (Streaming): VBR (Peak Constrained), CBR or Constrained QP

## Frame Skipping
Weether or not to skip frames if the encoder can't keep up. AMF will dynamically set this to Enabled or Disabled if not modified.
Recommended: <From Preset & Usage>

## Filler Data
Use unknown, seems to be ignored by anything but VBR (Peak Constrained). Supposedly used to fill up the bitstream up to Target Bitrate with void data.  
Described in AMF pipelineEncoder: "Enables filler data to handle decoder buffer overflow. Works only with CBR rate control mode"

## Enforce HRD Compatability
One of the more obscure options that seems to have no effect. Enforces Hypothetical Reference Decoder compatability.  
Described in AMF pipelineEncoder: "Disables/Enables constraints on QP variation within a picture to meet HRD requirements"

## Intra-Refresh MBs Number Per Slot
No. of Intra-refresh MBs/slot (Min: 0 to Max: # MBs in Picture)  
Setting to '0' DISABLES IntraRefreshMBsNumberPerSlot
IntraRefreshMBsNumberPerSlot is NOT compatible with Interlaced Content (set ScanType to PROGRESSIVE), B-Frames (set BPicturesPattern to '0'), LTR frames (set MaxOfLTRFrames to '0')