You will find few example setups in provided project. Here is detailed description of how it configured.

# Basic configuration for any project type

1. Your player character class/blueprint must inherit from **CameraVolumesCharacter** or **CameraVolumesPaperCharacter** class.
![cvw30](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw30.jpg)

In this case character will contain **CameraComponent** that processed by camera volumes system.
![cvw31](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw31.jpg)

2. You must create your own **PlayerController** class. In it, you should set Player Camera Manager Class as **CameraVolumesCameraManager**, or any other camera manager class that inherit from **CameraVolumesCameraManager** class.
![cvw32](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw32.jpg)

Then set your character and player controller classes in your **GameModeBase** class.
![cvw33](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw33.jpg)

# 2D side-scroller




# 2.5D and 3D side-scroller




# Top-down game




# 3rd person/fixed cameras game

