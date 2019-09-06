Camera Volumes project is growing and gets more features and functionality with every major update.

Project documentation is always up to date, and this page was created to make you familiar with new changes quickly.

# Update Jan 22, 2019

Initially this was a simple UE4 project, but with this update general camera volumes functionality was moved to UE4 plugin.

# Update Feb 08, 2019

- Added UE4 Paper2D plugin support with new character class **CameraVolumesPaperCharacter**.
- Coordinate system was changed to match Paper2D sprites coordinate system - now camera moving in XZ plane.
- Added orthographic camera projection support.

# Update Feb 20, 2019

- Added support for Android and HTML5 platforms. Project can be packaged in Unreal Editor and deployed to Android device.

# Update Mar 19, 2019

- Added ability to change any Camera Volume parameter in runtime. It is possible to change volume extent, open and close it sides, modify camera parameters, etc...
You can read more in [Runtime Modification](https://github.com/redcatbox/CameraVolumes/wiki/Architecture-and-classes#camera-volume-runtime-modification) section.

Here is a small video demonstration:

[![Video](http://img.youtube.com/vi/g19TE2GWmAs/0.jpg)](https://www.youtube.com/watch?v=g19TE2GWmAs)

- Added new maps with tests for all functionality aspects - TestMap and TestsRuntimeMap.

# Update Apr 10, 2019

- Updated to UE 4.22. Last update for UE 4.21.
- Added ability to use editor's scale tool to change volume extent. Better to use with regular scale settings, not percentage based.

![cvw19](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw19_scale.gif)

# Update May 01, 2019

**Important!** This update requires all camera volumes in your maps to be updated.
So, select all camera volumes in your map by "Ctrl + Shift + A" hotkey or with World Outliner, press "Update Volume" button in it's properties, and save your map.

- Added ability to rotate camera volumes. This means that orientation limitation is no longer exits, and now you can create not only plane-constrained side-scrollers, but not side scrollers at all.
Of course rotated volumes supports all provided features - static and movable cameras, camera blocking, camera transitions, etc...

Here is a video of new side-scroller example:

[![Video](http://img.youtube.com/vi/EwlmB75D5YE/0.jpg)](https://www.youtube.com/watch?v=EwlmB75D5YE)

And a video of new "not side-scroller" example:

[![Video](http://img.youtube.com/vi/DFCOFXUjMxo/0.jpg)](https://www.youtube.com/watch?v=DFCOFXUjMxo)

So, camera will be rotated even in runtime with dynamic volume.
Old and new math takes the same camera update time (~0.1ms) in packaged build, so there is no changes in performance.

- Added **OnCameraVolumeChanged** event, that fires when camera volume changed. It returns camera volume actor reference and passed side info.
This event can be useful, for example, if you want to play some sound when passing through closed side of volume with cut transition:

![cvw20](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw20.jpg)

# Update May 09, 2019

- Added camera collision settings. Well, camera collision is not really required in side-scroller camera games, but maybe you will find it useful for some other game types. Camera collision will work only when there is no camera volume and in camera volumes with movable camera settings. Collision settings is the same as used in SpringArmComponent.

- Added new Top Down example. For now its supported by default and not requires any additional coding.

[![Video](http://img.youtube.com/vi/14zgeh36lL0/0.jpg)](https://www.youtube.com/watch?v=14zgeh36lL0)

# Update May 31, 2019

- Fixed OnVolumeChanged event, so for now it fires only after all parameters updated.
- Added runtime setters to character camera component for default camera location, focal point and roll.
- Added pawn control rotaion support. So, now you can make 3rd person camera games with pawn control rotation.
[Documentation.](https://github.com/redcatbox/CameraVolumes/wiki/Architecture-and-classes#components)

![cvw19](https://github.com/redcatbox/CameraVolumes/blob/pictures/ControlRotation.gif)

# Update Sept 06, 2019

- Plugin updated to Unreal Engine 4.23.

- Added ability to disable main box primitive component collision. So, you can add other primitive collision components to customize volume activation area. You can find bDisableMainBoxCollision control in Volume category:

![cvw28](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw28.jpg)

- Added functionality to make camera rotate around volume's central axis. It can be activated by bUseCameraRotationAxis checker in Camera category.

![cvw29](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw29.jpg)

You can use this feature, with disable main box collision feature, in case you want camera to rotate around some cylindrical objects or rounded corners. Also, it supports camera blocking on top and bottom sides. Here is how it looks like:

![RotationAxis](https://github.com/redcatbox/CameraVolumes/blob/pictures/RotationAxis.gif)