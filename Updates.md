Camera Volumes project is growing and gets more features and functionality with every major update.

Project documentation is always up to date, and this page was created to make you familiar with new changes quickly.

# Update Jan 22, 2019

Initially this was a simple UE4 project, but with this update general camera volumes functionality was moved to UE4 plugin.

# Update Feb 08, 2019

Added UE4 Paper2D plugin support with new character class **CameraVolumesPaperCharacter**.

In this update coordinate system was changed to match Paper2D sprites coordinate system - now camera moving in XZ plane.

Added orthographic camera projection support.

# Update Feb 20, 2019

Added support for Android and HTML5 platforms. Project can be packaged in Unreal Editor and deployed to Android device.

# Update Mar 19, 2019

Added ability to change any Camera Volume parameter in runtime. It is possible to change volume extent, open and close it sides, modify camera parameters, etc...
You can read more in [Runtime Modification](https://github.com/redcatbox/CameraVolumes/wiki/Architecture-and-classes#camera-volume-runtime-modification) section.

Here is a small video demonstration:

[![Video](http://img.youtube.com/vi/g19TE2GWmAs/0.jpg)](https://www.youtube.com/watch?v=g19TE2GWmAs)

Also, added new maps with tests for all functionality aspects - TestMap and TestsRuntimeMap.