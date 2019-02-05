# Description

Camera volume is an actor, which defines camera parameters and movement behavior for side-scroller camera in specified location.

This system created to achieve camera behavior similar to games like Child of Light, Shadow Complex, Rayman Origins and more in Unreal Engine 4 games.

**Video of example project:**

[![EV](http://img.youtube.com/vi/c_o-6IRxnRc/0.jpg)](http://www.youtube.com/watch?v=c_o-6IRxnRc)

## Type
- Runtime

## Supported platforms
- Win32
- Win64
- but someone should try it on Linux or Mac...

## Dependencies
- Core
- CoreUObject
- Engine
- Paper2D

# Features

- 2D / 2.5D / 3D support.
- Paper2D support.
- Static & Dynamic camera volumes.
- Movable and Static cameras with adjustable location, focus point and roll.
- Ability to block camera movement on volumes sides on specified depth.
- Normal, Smooth and Cut camera transitions between volumes.
- Camera location / rotation lag.
- Camera field of view interpolation during transitions between volumes.

# Games types and camera

By definition, this system applies to third-person camera games, and, by default, to side-scroller games.

It is possible to use this system in top-down camera games, similar to GTA1&2, Hotline Miami or Battle City. Please read [Side-scroller/top-down switch](https://github.com/redcatbox/CameraVolumes/wiki/Development#side-scrollertop-down-switch) for more info.

# Coordinate system

![cvw2](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw2.jpg)

As you can see on image above - in side-scroller game, movable camera oriented to -Y direction, and moves in XZ plane.

# Limitations

1. For now, only perspective camera supported. Orthographic camera support is under investigation.

2. Camera volume always have the same rotation. Scale shouldn't be changed, and only fixed orientation processed in current implementation. It is also true in case when volume attached to another actor.

3. Volume parameters will be updated in editor every time you move/rotate/scale volume or change it's properties. But there is one case for volume attached to other actor - volume parameters will not be updated if you move parent actor. So use UpdateVolume button to update volume extents before save your map.

4. Volumes have reasonable limitations in size. They must be equal or greater than character collision capsule. Also, it is not desired to make volumes very thin, because it may cause issues with detection of nearest side to player character for camera transition.

# Related links

1. [Plugin architecture and classes](https://github.com/redcatbox/CameraVolumes/wiki/Architecture-and-classes)

2. [How to integrate this system into your Blueprints project](https://github.com/redcatbox/CameraVolumes/wiki/Blueprints-project-setup)

3. [How to integrate this system into your C++ project](https://github.com/redcatbox/CameraVolumes/wiki/CPP-project-setup)

4. [How to use camera volumes](https://github.com/redcatbox/CameraVolumes/wiki/Camera-volumes-usage)