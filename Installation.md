1. Install the [Visual Studio 2015 Redistributables](https://www.microsoft.com/en-us/download/details.aspx?id=48145) for x86 and x64.
2. Download the latest Plugin version.
3. Close Open Broadcaster Studio if it is running, make sure it is closed with the Task Manager.
4. Open the 7z file using a [compatible Tool](http://7-zip.org/).
5. Extract all the files in it into your Open Broadcaster Studio Installation Directory.
6. Start Open Broadcaster Studio

If you did the above steps right, you should have an entry for "h264 Video Encoder (AMD Media Framework)" as an Encoder.

# Troubleshooting

* If your Output menu looks like [this](http://cdn.xaymar.com/private/2016/08/obs64_2016-08-01_17-09-25.png), change Output Mode to Advanced. Then it should look something like [this](http://cdn.xaymar.com/private/2016/08/obs64_2016-08-01_17-09-57.png).
* If the Encoder is not listed, make sure that you extracted it right and have the latest Visual Studio 2015 Redistributables installed. If nothing helps, open an Issue with your Hardware Specifications, Windows Version (include 32 and 64 bit), OBS Studio Version, Plugin Version and last 4 OBS log files (found it %APPDATA%\obs-studio\logs).

# Version Differences

**AllocSurface** (Recommdened)  
Directly copies the frame data to an allocated AMF Surface, reducing the CPU load. In case of crashing, this might cause more issues. This is parallelized, so for multi-core users this is technically faster.

**CreateSurfaceFromHostNative**  
Copies the frame data into an intermediate buffer and lets AMF handle the copying to GPU memory. More crash resistant, higher CPU usage due to dual-copy instructions.