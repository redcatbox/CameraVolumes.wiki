Camera volume is an actor, which defines camera parameters and movement behavior for planar camera types (side-scroller/top-down) in specified location.
Of course, it can be used to override any other camera type if you implement it...

![Camera volume](https://forums.unrealengine.com/filedata/fetch?id=1567678&d=1546432351)

As you can see, it contains:
- box collision primitive component, that used to detect collision with player pawn and set camera limits;
- camera component used for preview purpose;
- few text render components used as indicators of volume sides settings.
- bunch of parameters to set volume sides types, camera offset/FOV, to use fixed camera and more.
Note: Actual positions of side indicators are designed mostly for side-scroller level design process.

You can find camera volume parameters description in source code.

Volume have 6 sides - Front, Back, Left, Right, Top and Bottom.
There are 2 options for camera movement - Open and Closed. Open side means - camera can pass through that side. Closed side means - camera should be blocked and not pass through it.
There are 2 options for camera transition between camera volumes - Smooth and Cut. Smooth transition means - camera parameters will be interpolated. Cut transition means - camera parameters will be instantly replaced.
Note: Maybe not all of them are necessary for your game type. For classical side-scroller game it will be enough only last 4 sides. So, use it on your own.

In simple side-scroller implementation, camera will be blocked on player's pawn X coordinate. This is not handy. I wanted it be controlled by camera volume, so in this implementation, camera must be blocked on VolumeExtent +X coordinate, so Front side always must be closed.
The same for top-down game. Camera must be blocked on VolumeExtent +Z coordinate, so Top side always must be closed.

Side-scroller and top-down implementation switch:
There is no simple switch, like boolean variable or so, between side-scroller and top-down implementations, because I don't think its necessary. Just search through code and comment/uncomment appropriate lines. It is not so hard because there are only 3 source files containing implementation. For example:

Code:

CameraVolumeActor.cpp:

    FixedCameraLocation = FVector(CameraOffset, 0.f, 0.f); // Side-scroller
    //FixedCameraLocation = FVector(0.f, 0.f, CameraOffset); // Top-down

Do not forget to update camera volumes in level after recompiling project with those changes!