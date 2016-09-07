The Plugin offers two different interfaces: A simple one for those just wanting to get it working quick and an advanced one for the quality freaks. Which one you use is up to you, it is generally recommended to always start with the Simple Interface.

# Simple Interface
## Preset
The only field most people have to touch at all, depending on what you choose here it will set up the encoder for a specific use case.

## Keyframe Interval
Defines how many seconds should pass between this and the next keyframe.  
Recommended: 1

## Quality Preset
Exposed directly from AMF, this property sets up some internal settings that can't be changed using normal means.  
Recommended: Balanced or Speed

## Profile
Which H264 Profile to use.  
Recommended: Main

## Profile Level
Which H264 Profile Level to use.  
Recommended: 5.1, or for Twitch 4.1

## Rate Control Method
Which Rate Control Method to use to meet a certain Quality/Bitrate setting.
Recommended: CBR or VBR for streaming, CQP or VBR_LAT for recording.

## Target Bitrate, Peak Bitrate
The target and maximum bitrate to use when using CBR, VBR or VBR_LAT Rate Control.  
Recommended: (Twitch) 3000, (YouTube) 6000, (Recording) 10000

## Use Custom Buffer Size, Buffer Size
Overrides the automatically calculated Buffer Size. Can have an effect on compression efficiency and quality.  
Recommended: Off

## Filler Data
CBR Only: Allows the encoder to fill up the remaining bitrate with empty data.  
Recommended: Enabled

## Frame Skipping
Recommended: Disabled

## B-Picture Pattern (Advanced)
Recommended: 3

## B-Picture Reference (Advanced)
Recommended: Enabled

## B-Picture Delta QP (Advanced)
Recommended: 0

## Reference B-Picture Delta QP (Advanced)
Recommended: 0

## Deblocking Filter (Advanced)
Enables a flag in the output that allows the decoder to smooth the border between blocks.  
Recommended: On

## Enforce HRD Compatibility (Advanced)
Recommended: Off

## Use Custom GOP Size, GOP Size (Advanced)
Overrides the default GOP size with a custom one. Has an effect on compression efficiency. [Wikipedia Entry](https://en.wikipedia.org/wiki/Group_of_pictures)  
Recommended: Off

## CABAC (Advanced)
[Wikipedia Entry](https://en.wikipedia.org/wiki/Context-adaptive_binary_arithmetic_coding)  
Recommended: On

## Debug Tracing
Enables full Debug Traces in log files. Can severely degrade performance.  
Recommended: Off