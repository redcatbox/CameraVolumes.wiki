# Description
Camera volume is an actor, which defines camera parameters and movement behavior for side-scroller camera in specified location.

This system created to achieve camera behavior similar to games like Child of Light, Shadow Complex, Rayman Origins and more.

**Video of example project:**

[![EV](http://img.youtube.com/vi/c_o-6IRxnRc/0.jpg)](http://www.youtube.com/watch?v=c_o-6IRxnRc)

# Game types and camera

By definition, this system applies only to third-person camera games, and, by default, only to side-scroller games.

It is possible to use this system in top-down camera games, similar to GTA1&2, Hotline Miami or Battle City. Please read [Side-scroller/top-down switch](https://github.com/redcatbox/CameraVolumes/wiki/Development#side-scroller-top-down-switch) for more info.

Also, for now, only perspective camera supported.

# Camera volume types

There are 2 types of camera volumes provided:
- CameraVolumeActor - static camera volume.
- CameraVolumeDynamicActor - dynamic camera volume, that can be moved in space during runtime.

# Coordinate system

![cvw2](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw2.jpg)

As you can see on image above - in side-scroller game, movable camera oriented to -Y direction, and moves in XZ plane.

# Limitations

1. You shouldn't change (and you can't) volume rotation or scale, because in current implementation it is not processed. It is also true in case when dynamic volume attached to another actor.

2. Volume parameters will be updated in editor every time you move/rotate/scale volume or change it's properties. But there is one case for dynamic volume attached to other actor - volume parameters will not be updated if you move parent actor, so use UpdateVolume button to update volume extents before save your map.

3. It is bad when you make volumes very thin (especially on X axis), because it may cause issues with detection of nearest side to player character for transition.

# Related links

1. [Plugin architecture and classes](https://github.com/redcatbox/CameraVolumes/wiki/Architecture-and-classes)

2. [How to integrate this system into your Blueprints project](https://github.com/redcatbox/CameraVolumes/wiki/Blueprints-project-setup)

3. [How to integrate this system into your C++ project](https://github.com/redcatbox/CameraVolumes/wiki/CPP-project-setup)

4. [How to use camera volumes](https://github.com/redcatbox/CameraVolumes/wiki/Camera-volumes-usage)