# Translating
Translation is now handled by the OBS Studio CrowdIn project. You can find it here: https://crowdin.com/project/obs-studio

# Commit Messages
There is a standard way for github commit messages which will be enforced for pull requests too. Here is the format:

`module: Message to be given to developers. (Comma seperated issue list)`

'module' can be one of the following:

* project - Files that don't apply to any other module.
* resources - Files inside /enc-amf/Resource/
* locale - Files inside /enc-amf/Resources/locale/
* enc-amf - Changes inside plugin.h, plugin.cpp and the .vcxproj file.
* amd-amf - Changes inside amd-amf.cpp and amd-amf.h
* amd-amf-vce - Changes inside amd-amf-vce.cpp and amd-amf-vce.h
* amd-amf-vce-capabilities - Changes inside amd-amf-vce-capabilities.cpp and amd-amf-vce-capabilities.h
* enc-h264 - Changes inside enc-h264.cpp and enc-h264.h
* enc-h264-simple - Changes inside enc-h264-simple.cpp and enc-h264-simple.h

An example commit would look like this then:

`amd-amf-vce: Fixed crash when setting Profile to an unexpected value. (#182)`
