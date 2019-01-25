
You can place camera volume in map like any other actor - simply search Camera Volume Actor in "Search Classes" field.

![ACTOR](https://forums.unrealengine.com/filedata/fetch?photoid=1576623)

By default, camera will have offset from player character. This is because this system was created to support characters that moving in any direction, not only plane-constrained.

Camera will pass through open sides.
In case when character passed from void into volume, or between nearby volumes - transition set in side he passed in will be used.
In case when character passed from volume that is inside another volume, or from volume to void - transition set in side he passed from will be used.

For better player experience, it is desired to use the same side types and transitions types for adjoining sides of nearby volumes.

![AD](https://forums.unrealengine.com/filedata/fetch?photoid=1576890)

If you need to disable whole camera updating process, you can call SetUpdateCamera function in CameraVolumeCameraManager:
![DIS](https://forums.unrealengine.com/filedata/fetch?photoid=1576889)

**Limitations:**
1. Camera volume actors shouldn't be rotated or scaled, because in current implementation it is not processed.