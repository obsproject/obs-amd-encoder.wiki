These values are barebone hardware access with no CPU/GPU transfer or synchronization tasks in between. Real world performance will likely be ~5% slower due to the synchronization and transfer tasks necessary.

Back to: [[Hardware-Support|Hardware Support]]


# Capabilities
* Acceleration: Hardware
* Profiles: High, Main, Baseline
* Maximum Level: 5.1
* B-Pictures Supported: Yes
* Maximum Simultaneous Streams: 16

## Input
* Resolution: 64x64 - 1920x1920
* Formats: NV12, YUV420P, YV12, BGRA, RGBA, ARGB
* Memory Types: DX11, OpenCL, OpenGL, Host
* Interlaced Supported: No

## Output
* Resolution: 64x64 - 1920x1920
* Formats: NV12
* Memory Types: DX11, OpenCL, OpenGL, Host
* Interlaced Supported: No

# Limits
All FPS values are to be read as "up to \<x\> FPS". There are no guarantees that you will achieve this value. Tests were done with B-Pictures set to 0 to achieve comparable values.

* [R7 260X](#r7-260x)
* [R9 290](#r9-290)
* [R9 290X](#r9-290x)
* [R9 390](#r9-390)

## R7 260X
| Resolution |    Speed | Balanced |  Quality |
|:----------:|---------:|---------:|---------:|
|   160x120  | 2022 FPS | 1970 FPS | 1781 FPS |
|   240x160  | 1710 FPS | 1611 FPS | 1381 FPS |
|   256x160  | 1639 FPS | 1630 FPS | 1332 FPS |
|   320x240  | 1233 FPS | 1202 FPS |  899 FPS |
|   480x320  |  827 FPS |  753 FPS |  533 FPS |
|   640x460  |  520 FPS |  455 FPS |  300 FPS |
|   640x480  |  506 FPS |  443 FPS |  291 FPS |
|   800x600  |  330 FPS |  293 FPS |  190 FPS |
|   854x480  |  375 FPS |  325 FPS |  208 FPS |
|   960x540  |  322 FPS |  278 FPS |  178 FPS |
|  1024x768  |  222 FPS |  191 FPS |  120 FPS |
|  1152x864  |  178 FPS |  153 FPS |   96 FPS |
|  1280x720  |  192 FPS |  164 FPS |  103 FPS |
|  1280x800  |  174 FPS |  149 FPS |   93 FPS |
|  1280x1024 |  136 FPS |  117 FPS |   73 FPS |
|  1366x768  |  161 FPS |  139 FPS |   88 FPS |
|  1440x900  |  133 FPS |  116 FPS |   73 FPS |
|  1600x1200 |   95 FPS |   81 FPS |   50 FPS |
|  1920x1080 |   88 FPS |   75 FPS |   46 FPS |
|  1920x1200 |   80 FPS |   68 FPS |   42 FPS |
|  1920x1440 |   67 FPS |   57 FPS |   35 FPS |
|  1920x1920 |   50 FPS |   43 FPS |   26 FPS |

## R9 290
| Resolution |    Speed | Balanced |  Quality |
|:----------:|---------:|---------:|---------:|
|   160x120  | 2421 FPS | 2359 FPS | 2067 FPS |
|   240x160  | 1908 FPS | 1870 FPS | 1566 FPS |
|   256x160  | 1954 FPS | 1851 FPS | 1473 FPS |
|   320x240  | 1387 FPS | 1332 FPS |  972 FPS |
|   480x320  |  885 FPS |  810 FPS |  560 FPS |
|   640x460  |  546 FPS |  475 FPS |  309 FPS |
|   640x480  |  530 FPS |  461 FPS |  299 FPS |
|   800x600  |  341 FPS |  302 FPS |  194 FPS |
|   854x480  |  393 FPS |  349 FPS |  226 FPS |
|   960x540  |  331 FPS |  285 FPS |  181 FPS |
|  1024x768  |  227 FPS |  194 FPS |  122 FPS |
|  1152x864  |  181 FPS |  155 FPS |   97 FPS |
|  1280x720  |  195 FPS |  167 FPS |  104 FPS |
|  1280x800  |  176 FPS |  151 FPS |   94 FPS |
|  1280x1024 |  139 FPS |  119 FPS |   74 FPS |
|  1366x768  |  166 FPS |  145 FPS |   91 FPS |
|  1440x900  |  135 FPS |  118 FPS |   73 FPS |
|  1600x1200 |   96 FPS |   82 FPS |   50 FPS |
|  1920x1080 |   88 FPS |   75 FPS |   46 FPS |
|  1920x1200 |   80 FPS |   68 FPS |   42 FPS |
|  1920x1440 |   67 FPS |   57 FPS |   35 FPS |
|  1920x1920 |   50 FPS |   43 FPS |   26 FPS |

## R9 290X
| Resolution |    Speed | Balanced |  Quality |
|:----------:|---------:|---------:|---------:|
|   160x120  | 2660 FPS | 2648 FPS | 2255 FPS |
|   240x160  | 2077 FPS | 2035 FPS | 1611 FPS |
|   256x160  | 2048 FPS | 1982 FPS | 1568 FPS |
|   320x240  | 1439 FPS | 1381 FPS | 1003 FPS |
|   480x320  |  910 FPS |  829 FPS |  567 FPS |
|   640x460  |  553 FPS |  480 FPS |  311 FPS |
|   640x480  |  536 FPS |  465 FPS |  301 FPS |
|   800x600  |  344 FPS |  304 FPS |  195 FPS |
|   854x480  |  397 FPS |  352 FPS |  227 FPS |
|   960x540  |  334 FPS |  287 FPS |  182 FPS |
|  1024x768  |  228 FPS |  195 FPS |  122 FPS |
|  1152x864  |  182 FPS |  155 FPS |   97 FPS |
|  1280x720  |  196 FPS |  167 FPS |  104 FPS |
|  1280x800  |  177 FPS |  151 FPS |   94 FPS |
|  1280x1024 |  140 FPS |  119 FPS |   74 FPS |
|  1366x768  |  167 FPS |  146 FPS |   91 FPS |
|  1440x900  |  135 FPS |  118 FPS |   74 FPS |
|  1600x1200 |   96 FPS |   82 FPS |   50 FPS |
|  1920x1080 |   89 FPS |   75 FPS |   46 FPS |
|  1920x1200 |   80 FPS |   68 FPS |   42 FPS |
|  1920x1440 |   67 FPS |   57 FPS |   35 FPS |
|  1920x1920 |   51 FPS |   43 FPS |   26 FPS |

## R9 390
| Resolution |    Speed | Balanced |   Quality |
|:----------:|---------:|---------:|----------:|
|   160x120  | 1849 FPS | 1957 FPS |  1735 FPS |
|   240x160  | 1614 FPS | 1648 FPS |  1547 FPS |
|   256x160  | 1641 FPS | 1506 FPS |  1592 FPS |
|   320x240  | 1324 FPS | 1256 FPS |  1141 FPS |
|   480x320  |  860 FPS |  819 FPS |   735 FPS |
|   640x460  |  509 FPS |  487 FPS |   432 FPS |
|   640x480  |  495 FPS |  475 FPS |   417 FPS |
|   800x600  |  331 FPS |  316 FPS |   275 FPS |
|   854x480  |  381 FPS |  364 FPS |   319 FPS |
|   960x540  |  313 FPS |  298 FPS |   260 FPS |
|  1024x768  |  215 FPS |  203 FPS |   176 FPS |
|  1152x864  |  171 FPS |  162 FPS |   140 FPS |
|  1280x720  |  185 FPS |  175 FPS |   151 FPS |
|  1280x800  |  167 FPS |  158 FPS |   137 FPS |
|  1280x1024 |  132 FPS |  124 FPS |   107 FPS |
|  1366x768  |  160 FPS |  152 FPS |   132 FPS |
|  1440x900  |  130 FPS |  123 FPS |   107 FPS |
|  1600x1200 |   91 FPS |   86 FPS |    74 FPS |
|  1920x1080 |   83 FPS |   79 FPS |    68 FPS |
|  1920x1200 |   76 FPS |   72 FPS |    62 FPS |
|  1920x1440 |   63 FPS |   60 FPS |    51 FPS |
|  1920x1920 |   48 FPS |   45 FPS |    39 FPS |