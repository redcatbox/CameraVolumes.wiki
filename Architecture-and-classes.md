# Classes overview

Camera volumes system consists of:
- CameraVolumeActor. Static camera volume, that should be used for static environments.
- CameraVolumeDynamicActor. Dynamic camera volume that can be moved during runtime, and can be used for elevators, moving platforms, etc.
- CameraVolumesCameraManager. Camera manager that makes all calculations and updates camera component. Contains simple boolean switch for camera updating logic, so you can toggle it by necessity.
- CameraVolumesCameraComponent. Camera component that contains all default camera settings and array of camera volumes overlapping character. Updated by camera manager every tick.
- CameraVolumesCharacterInterface. Basic interface, implemented by characters. Contains 2 delegates for capsule component BeginOverlap and EndOverlap events, and simple getter to return camera component.
- CameraVolumesCharacter. Inherits Character class. Implements CameraVolumesCharacterInterface and contains CameraVolumesCameraComponent.
- CameraVolumesPaperCharacter. Inherits Character class. Implements CameraVolumesCharacterInterface and contains CameraVolumesCameraComponent.
- CameraVolumesFunctionLibrary. Simple function library with few shared static functions used by camera manager.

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