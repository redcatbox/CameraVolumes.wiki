# Description
Camera volume is an actor, which defines camera parameters and movement behavior for planar camera types (side-scroller/top-down) in specified location.
Of course, it can be used to override any other camera type if you implement it...

![Camera volume](https://forums.unrealengine.com/filedata/fetch?photoid=1567522)

Camera volume contains:
- box collision primitive component, that used to detect collision with player pawn and set camera limits;
- camera component used for preview;
- few text render components used as indicators of volume sides settings.
- bunch of parameters to set volume sides types, camera offset/FOV, to use fixed camera and more.
Note: Actual positions of side indicators are designed mostly for side-scroller level design process.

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

There are 2 options for camera transition between camera volumes - Smooth and Cut.
- smooth transition means - camera parameters will be interpolated.
- cut transition means - camera parameters will be instantly replaced.

**Note:** Not all 6 sides are necessary for any game type. For example, for classic side-scroller game it will be enough only 4 sides - Right, Left, Top, Bottom. So, tune it on your own.

# Camera volume parameters
## Camera
### Transition

## Volume
- Priority. Priority of camera volume in case of few overlapped volumes. Clamped to -100, 100.
- VolumeExtent. Extent of camera volume box collision.

## Sides Info
SideInfo structs for every side of volume:
- FrontSide
- BackSide
- RightSide
- LeftSide
- TopSide
- BottomSide

Every struct contains:
- SideType. Open or Closed.
- SideTransitionType. Smooth or Cut.

# Movable camera
Movable camera will update it's position according to player pawn position and camera volumes.

In simple side-scroller implementation, camera will be blocked on player's pawn X coordinate. This is not handy. I wanted it be controlled by camera volume, so in this implementation, camera will be blocked on VolumeExtent +X coordinate when Front side is closed.
The same for top-down game - camera must be blocked on VolumeExtent +Z coordinate, when Top side is closed.

![Blocking](https://forums.unrealengine.com/filedata/fetch?photoid=1567521)

# Fixed camera
Fixed camera always have the same position, and can look at specified point or at player pawn.

![Fixed camera](https://forums.unrealengine.com/filedata/fetch?photoid=1567517)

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