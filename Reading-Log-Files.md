The log output of the plugin is pretty simple to read, but if for some reason you are having trouble, this guide is for you. 

# The Basics
## How to tell apart Plugin output from OBS output?
It's actually pretty simple, here let me show you an example:

```
02:59:19.147: 	fps:               60/1
02:59:19.147: 	format:            NV12
02:59:19.149: ---------------------------------
02:59:19.152: [CoreAudio encoder]: CoreAudio AAC encoder not installed on the system or couldn't be loaded
02:59:19.154: Required module function 'obs_module_load' in module '../../obs-plugins/64bit/d3dcompiler_46.dll' not found, loading of module failed
02:59:19.156: [AMF Encoder] Version 1.3.0-1.3.0.5
02:59:19.156: [AMF Encoder] <Plugin::AMD::AMF::AMF> Initializing...
02:59:19.158: [AMF Encoder] <Plugin::AMD::AMF::AMF> Loaded 'amfrt64.dll'.
```

As you can see the Plugins output is tagged with [AMF Encoder].