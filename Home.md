# Description
Camera volume is an actor, which defines camera parameters and movement behavior for planar camera types (side-scroller/top-down) in specified location.
Of course, it can be used to override any other camera type if you implement it...

![Camera volume](https://forums.unrealengine.com/filedata/fetch?photoid=1567522)

Camera volume contains:
- box collision primitive component, that used to detect collision with player pawn and set camera limits;
- camera component used for preview;
- few text render components used as indicators of volume sides settings.
- bunch of parameters to set volume sides types, camera offset/FOV, to use fixed camera and more.

**Note:** Actual positions of side indicators designed mostly for side-scroller level design process.

Volume have 6 sides:
- Front
- Back
- Right
- Left
- Top
- Bottom

There are 2 options for camera movement - Open and Closed.
- open side means - camera can pass through that side.
- closed side means - camera should be blocked and not pass through it.

![Closed sides](https://forums.unrealengine.com/filedata/fetch?photoid=1567523)

There are 3 options for camera transition between camera volumes - Normal, Smooth and Cut.
- normal transition means - camera parameters will be updated according to it's settings in player pawn, especially camera lag settings.
- smooth transition means - camera parameters will be smoothly interpolated in specified time (1 sec by default).
- cut transition means - camera parameters will be instantly replaced.

**Note:** Not all 6 sides are necessary for any game type. For example, for classic side-scroller game it will be enough only 4 sides - Right, Left, Top, Bottom. So, tune it on your own.

# Camera volume types

There are 2 types of camera volumes provided:
- CameraVolumeActor - is static type of camera volume.
- CameraVolumeDynamicActor - is dynamic type of camera volume which can be moved in space.

# Camera volume parameters

**Transform**
- Location.
- Rotation. Shouldn't be changed!
- Scale. Shouldn't be changed!

**Note:** See **Limitations** section for more info.

**Camera**

Transition:
- CameraSmoothTransitionTime. Time of smooth camera transition. Clamped (0.1, 10.0).

FieldOfView:
- bOverrideCameraFieldOfView. Should override camera FOV?
- CameraFieldOfView. New camera FOV. Clamped (0.001, 360.0).

Movable camera:
- bOverrideCameraOffset. Should override camera offset?
- CameraOffset. New camera offset. Clamped (10.0, 10000.0).

Fixed camera:
- bFixedCamera. Should camera use fixed location?
- FixedCameraLocation. New camera fixed location. Uses MakeEditWidget.
- FixedCameraFocalPoint. Location that fixed camera look at. Uses MakeEditWidget.
- bFocalPointIsPlayer. Should fixed camera look at player pawn?

**Volume**

- Update Volume button. It should be used for manual volume update in case it not updated automatically in editor.
- Priority. Priority of camera volume in case of few overlapped volumes. Clamped (-100, 100).
- VolumeExtent. Extent of camera volume box collision. Uses MakeEditWidget. This always must be used to change volume size.

**Sides Info**

SideInfo structs for every side of volume:
- FrontSide
- BackSide
- RightSide
- LeftSide
- TopSide
- BottomSide

Every struct contains:
- SideType - Open or Closed.
- SideTransitionType - Normal, Smooth or Cut.

# Movable camera

Movable camera will update it's position according to player pawn position and camera volumes.

In simple side-scroller implementation, camera will be blocked on player's pawn X coordinate. This is not handy. I wanted it be controlled by camera volume, so in this implementation, camera will be blocked on VolumeExtent +X coordinate when Front side is closed.
The same for top-down game - camera must be blocked on VolumeExtent +Z coordinate, when Top side is closed.

![Blocking](https://forums.unrealengine.com/filedata/fetch?photoid=1567521)

# Fixed camera

Fixed camera always have the same position, and can look at specified point or at player pawn.

![Fixed camera](https://forums.unrealengine.com/filedata/fetch?photoid=1567517)

# Limitations

1. You can move volume in any direction, but you shouldn't change it's rotation or scale, because in current implementation it is not processed. It is also true in case when volume attached to another actor.

2. If you use volumes for side-scroller camera type, you must place volumes on exactly YZ plane (volume X coordinate must be == 0).

3. Volume parameters will be updated in editor every time you move/rotate/scale volume or change it's properties. But there is one case for dynamic volume attached to other actor - volume parameters will not be updated if you move parent actor, so use UpdateVolume button to update volume extents.

4. Do not make volumes very thin (especially on X axis), because it may cause issues with nearest side detection for transition. Try to keep extension at least 50 units.

# Side-scroller/top-down switch

This system supports planar camera types, so it is possible to use it for side-scroller or top-down game type.
But, there is no simple switch, like boolean variable or so, between this implementations, because I don't think its necessary.
You can search through the code and comment/uncomment appropriate lines. It is not so hard because there are only 3 classes containing implementation:

- CameraVolumeActor
- CameraVolumesCameraManager
- CameraVolumesCharacter

For example:

    CameraVolumeActor.cpp:
    FixedCameraLocation = FVector(CameraOffset, 0.f, 0.f); // Side-scroller
    //FixedCameraLocation = FVector(0.f, 0.f, CameraOffset); // Top-down

Do not forget to update camera volumes in level after recompiling project with those changes!

# Example project

Provided project contains:
- CameraVolumes plugin.
- Example of C++ inherited classes.
- Examples of Blueprints inherited classes.
