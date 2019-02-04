# Description
Camera volume is an actor, which defines camera parameters and movement behavior for side-scroller camera in specified location.

This system created to achieve camera behavior similar to games like Child of Light, Shadow Complex, Rayman Origins and more.

**Video of example project:**

[![EV](http://img.youtube.com/vi/c_o-6IRxnRc/0.jpg)](http://www.youtube.com/watch?v=c_o-6IRxnRc)

# Game types and camera

By definition, this system applies only to third-person camera games, and, by default, only to side-scroller games.

It is possible to use this system in top-down camera games, similar to GTA1&2, Hotline Miami or Battle City. Please read [Side-scroller/top-down switch](https://github.com/redcatbox/CameraVolumes/wiki/Development#side-scroller-top-down-switch) for more info.

Also, for now, only perspective camera supported.

# Player character

Player character contains camera component, that contains default camera parameters in **DefaultCameraParameters** category.

- DefaultCameraLocation. Camera location that relative to player character location.
- DefaultCameraFocalPoint. Camera focal point that relative to player character location.
- DefaultCameraRoll. Default camera roll.
- DefaultCameraFieldOfView. Default camera FOV.

- bEnableCameraLocationLag. Should camera use location lag?
- CameraLocationLagSpeed. Camera location lag speed.
- bEnableCameraRotationLag. Should camera use rotation lag?
- CameraRotationLagSpeed. Camera rotation lag speed.
- bEnableCameraFOVInterpolation. Should camera use FOV interpolation?
- CameraFOVInterpolationSpeed. Camera FOV Interpolation speed.

Because default camera location is relative to player character location, camera will move with him in any direction, especially into screen depth (+X direction for side-scroller), of course if character can move into depth.

But usually camera should stay on the same depth, so camera offset must be relative to camera volume depth. 
In camera volume you will find parameter that controls this. Read more in section [Camera volume parameters](https://github.com/redcatbox/CameraVolumes/wiki#camera-volume-parameters).

Also, player character uses BeginOverlap and EndOverlap events of it's capsule collision primitive, to update array of overlapped camera volumes that used to process camera calculations. So, to make this system work properly, capsule component must at least return overlap events for WorldStatic and WorldDynamic objects.

# Camera volume types

There are 2 types of camera volumes provided:
- CameraVolumeActor - static camera volume.
- CameraVolumeDynamicActor - dynamic camera volume, that can be moved in space during runtime.

# Camera volume components

- Root billboard component.
- Box collision primitive component, used to detect collision with player character and set camera limits;
- Camera component, used for preview;
- Few text render components, used as indicators of priority and volume sides settings. Actual positions of side indicators designed mostly for side-scroller level design process.

![cvw1](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw1.jpg)

Volume have 6 sides:
- Right
- Left
- Top
- Bottom
- Front
- Back

By default, only Right, Left, Top and Bottom sides are processed in side-scroller game.

There are 2 options for camera movement - Open and Closed.
- Open side means - camera can pass through that side.
- Closed side means - camera should be blocked and not pass through it.

There are 3 options for camera transition between camera volumes - Normal, Smooth and Cut.
- Normal transition means - camera parameters will be updated according to it's settings in player character, especially camera lag settings.
- Smooth transition means - camera parameters will be smoothly interpolated in specified time (1 sec by default).
- Cut transition means - camera parameters will be instantly replaced.

# Coordinate system

![cvw2](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw2.jpg)

As you can see on image above - in side-scroller game, movable camera oriented to -Y direction, and moves in XZ plane.

# Camera volume parameters

## Transform

- Location.
- Rotation and Scale. Shouldn't be changed. See [Limitations](https://github.com/redcatbox/CameraVolumes/wiki#limitations) section for more info.

## Camera

**bUseZeroDepthExtent.** Use zero volume extent by depth for camera blocking (for 2D games). This option makes camera volume extent on Y coordinate equal to 0, so it behaves like 2D camera volume. By default, it is set to false.

**bUse6DOFVolume.** Enable all volume sides. Enables all 6 volume sides for processing.

**CameraMobility.** 

"Movable" camera updates it's position according to player character position and camera volumes sides info.
![Closed sides](https://forums.unrealengine.com/filedata/fetch?photoid=1567523)

In this case:
- CameraLocation used as relative to player character location.
- CameraFocalPoint used as relative to player character location.
- bFocalPointIsPlayer will be true.

"Static" camera stays on the same position, and looks at specified focal point or at player character.
![Static camera](https://forums.unrealengine.com/filedata/fetch?photoid=1567517)

In this case:
- CameraLocation used as world location.
- bOverrideCameraFocalPoint will be true.

If bFocalPointIsPlayer = false:
- CameraFocalPoint used as world focal point.

If bFocalPointIsPlayer = true:
- CameraFocalPoint used as relative to player character location.

**bOverrideCameraLocation.** Should override camera location?

**CameraLocation.** New camera location.

**bCameraLocationRelativeToVolume.** Should camera location be relative to volume? This parameter controls is camera offset is relative to player character depth or to camera volume depth.

**bOverrideCameraRotation.** Should override camera rotation by focal point and camera roll?

**CameraFocalPoint.** New camera focal point.

**CameraRoll.** New camera roll.

**bFocalPointIsPlayer.** Should camera look at player character?

**bOverrideCameraFieldOfView.** Should override camera FOV?

**CameraFieldOfView.** New camera FOV.

**CameraSmoothTransitionSpeed.** Speed of smooth camera transition. Clamped (0.1, 10.0).

## Volume

**Update Volume button.** Should be used for manual volume update in case it not updated automatically in editor.

**Priority.** Priority of camera volume in case of few overlapped volumes. Clamped (-100, 100).

**VolumeExtent.** Extent of camera volume box collision. Must be used to change volume size.

## Sides Info

6 SideInfo structs for every side of volume:
- RightSide
- LeftSide
- TopSide
- BottomSide
- FrontSide
- BackSide

Every struct contains:
- SideType - Open or Closed.
- SideTransitionType - Normal, Smooth or Cut.

# Limitations

1. You shouldn't change (and you can't) volume rotation or scale, because in current implementation it is not processed. It is also true in case when dynamic volume attached to another actor.

2. Volume parameters will be updated in editor every time you move/rotate/scale volume or change it's properties. But there is one case for dynamic volume attached to other actor - volume parameters will not be updated if you move parent actor, so use UpdateVolume button to update volume extents before save your map.

3. It is bad when you make volumes very thin (especially on X axis), because it may cause issues with detection of nearest side to player character for transition.

# Related links

1. [How to integrate this system into your Blueprints project](https://github.com/redcatbox/CameraVolumes/wiki/Blueprints-project-setup)

2. [How to integrate this system into your C++ project](https://github.com/redcatbox/CameraVolumes/wiki/CPP-project-setup)

3. [How to use camera volumes](https://github.com/redcatbox/CameraVolumes/wiki/Camera-volumes-usage)