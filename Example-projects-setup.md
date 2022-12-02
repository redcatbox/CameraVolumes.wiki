You will find few example setups in provided project. Here is detailed description of how it configured.

# Basic configuration for any project type

Please read [Configuration](https://github.com/redcatbox/CameraVolumes/wiki/Camera-volumes-usage#configuration) section for additional information.

Your player character class/blueprint must inherit from **CameraVolumesCharacter** or **CameraVolumesPaperCharacter** class.
![cvw30](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw30.jpg)

In this case character will contain **CameraComponent** that processed by camera volumes system.
![cvw31](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw31.jpg)

Your player character capsule collision component must generate overlap events to make things work.
![cv_ch_overlap](https://github.com/redcatbox/CameraVolumes/blob/pictures/cv_ch_overlap.jpg)

You must create your own **PlayerController** class. In it, you should set Player Camera Manager Class as **CameraVolumesCameraManager**, or any other camera manager class that inherit from **CameraVolumesCameraManager** class.
![cvw32](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw32.jpg)

Then set your character and player controller classes in your **GameModeBase** class.
![cvw33](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw33.jpg)

# 2D side-scroller

This project type means 2D graphics and coordinates usage, so your character movement is constrained to some plane.

In 2D project type your player character class should inherit from **CameraVolumesPaperCharacter**.

If you familiar with Unreal Engine Paper 2D system, you should know that it uses XZ coordinate plane for sprites creation, so it is assumed that you will use the same coordinate system in your game levels, and this orientation matches default camera volumes orientation.

# 2.5D and 3D side-scroller

2.5D project type means 3D graphics, but character movement is still constrained to some plane.

3D project type means game where character can move in any direction, and not constrained to plane.

Anyway, usually, in both project types, your character will use skeletal mesh, so it must inherit from **CameraVolumesCharacter** class.

# Top-down game

Top-down project does not imply some specific movement type, so it can be 2D or 3D, but this setup is a little bit tricky, because it requires specific camera volumes orientation - every volume must be rotated by it's Front side to top, and have both **bOverrideCameraLocation** and **bOverrideCameraRotation** settings enabled.

# Third person/fixed cameras game

[CameraVolumesCameraComponent](https://github.com/redcatbox/CameraVolumes/wiki/Architecture-and-classes#camera-component) supports camera rotation by pawn control rotation and camera collision in the same way it is supported by SpringArmComponent, so you can setup regular 3rd person game.

So, your character should inherit from **CameraVolumesCharacter** class. It's **CameraComponent** should have **bUsePawnControlRotationCV** and **bDoCollisionTest** enabled, and **DefaultCameraLocation** should be like (1000, 0, 0).

Fixed cameras example level is a combination of static cameras, and movable cameras that is relative to camera volumes, so camera always moves along volume's central plane.