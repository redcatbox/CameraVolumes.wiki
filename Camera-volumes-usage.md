### Placement

You can place camera volume in map like any other actor - simply search Camera Volume Actor in "Search Classes" field.

![ACTOR](https://forums.unrealengine.com/filedata/fetch?photoid=1576623)

You can move volume in any direction, but you shouldn't change it's rotation and scale, because in current implementation it is not processed. Use only VolumeExtent parameter to change volume size.

### Sides info

Volume sides can be Open or Closed. Camera can pass through Open sides and will be blocked on screen edges on Closed sides.

For example, you want to block camera inside some room. So, you set it's Right, Left, Top and Bottom sides Closed. But if you start the game, you will notice that camera is not blocked as expected. This is because camera calculations performed according to all 6 sides.
If you'd make calculations only for 4 sides, your camera will be blocked on player character X coordinate (left image). This is not handy, so this system also uses Front side to block camera on it's X coordinate (right image):

![BL2](https://forums.unrealengine.com/filedata/fetch?photoid=1576910)

So, to block camera properly in this room, you must set Closed for Front, Right, Left, Top and Bottom sides.
Basically, in side-scroller game, all volumes should have closed front sides. It is easy to apply if you use "Ctrl + Shift + A" hotkey to select all camera volumes actors and change Front side settings for all of them.

Also, this system uses all 6 sides to support characters that moving in any direction, not only plane-constrained. So if you have a volume inside of other volume, you can use all it's 6 sides for passing through and have desired transitions during it. On image below you can see volume with higher priority that placed inside other volume with lower priority, and character can pass any of it's side with Normal transition.

![PR](https://forums.unrealengine.com/filedata/fetch?photoid=1576921)

There are Normal, Smooth and Cut transitions possible when character passed through volume side.
- Normal transition uses camera parameters from player character and basically depends on camera lag settings. Usually should be used with Open sides, but sometimes can be used with Closed sides.
- Smooth transition works like simple linear interpolation in time specified in volume settings. Usually should be used with Closed sides.
- Cut transition simply replaces previous volume parameters with parameters from current volume. Usually should be used with Closed sides.

### Priority

Priority should be used to let system know which one of few overlapped volumes is more important.

For example, you can have one big volume that covers some big room and have big camera offset, and few smaller volumes inside of it that covers specific parts of that room with small offsets to zoom in.
Because we are talking about volumes in volumes, it is true that inner volume always have bigger priority.

Camera will pass through open sides.
In case when character passed from void into volume, or between nearby volumes - transition set in side he passed in will be used.
In case when character passed from volume that is inside another volume, or from volume to void - transition set in side he passed from will be used.

For better player experience, it is desired to use the same side types and transitions types for adjoining sides of nearby volumes.

![AD](https://forums.unrealengine.com/filedata/fetch?photoid=1576890)

If you need to disable whole camera updating process, you can call SetUpdateCamera function in CameraVolumeCameraManager:
![DIS](https://forums.unrealengine.com/filedata/fetch?photoid=1576889)

**Limitations:**
1. Camera volume actors shouldn't be rotated or scaled, because in current implementation it is not processed.