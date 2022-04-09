# Classes overview

Camera volumes system consists of:
- **CameraVolumeActor** - Static camera volume, that should be used for static environments.
- **CameraVolumeDynamicActor** - Dynamic camera volume that can be moved and rotated during runtime, and should be used for dynamic environment.
- **CameraVolumesCameraManager** - Camera manager that makes all calculations and updates camera component.
- **CameraVolumesCameraComponent** - Camera component that contains all default camera settings and array of camera volumes that overlapping character. Updated by camera manager every tick.
- **CameraVolumesCharacterInterface** - Interface that characters must implement to work with camera volumes. Contains 2 delegates for character capsule component BeginOverlap and EndOverlap events, getter to return camera component and one more getter to return main collision primitive (capsule component for regular characters).
- **CameraVolumesCharacter** - Inherits **Character** class. Implements **CameraVolumesCharacterInterface** and contains **CameraVolumesCameraComponent**.
- **CameraVolumesPaperCharacter** - Inherits **PaperCharacter** class. Implements **CameraVolumesCharacterInterface** and contains **CameraVolumesCameraComponent**.
- **CameraVolumesFunctionLibrary** - Simple function library with few shared static functions.

# Camera component

Player characters classes contains **CameraVolumesCameraComponent**, that have all camera parameters in **CameraSettings** category:
- DefaultParameters
- AdditionalParameters
- CameraCollision
- CameraRotation

![cvw10](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw10.jpg)

- **ProjectionMode.** Camera projection mode. Perspective or Orthographic. This used by camera manager to select which camera options should be used - perspective or orthographic.

## DefaultParameters

- **DefaultCameraLocation** - Camera location that relative to player character location.
- **DefaultCameraFocalPoint** - Camera focal point that relative to player character location.
- **DefaultCameraRoll** - Default camera roll.
- **DefaultCameraFieldOfView** - Default camera FOV. For perspective cameras.
- **DefaultCameraOrthoWidth** - Default camera OrthoWidth. For orthographic cameras.

- **bEnableCameraLocationLag** - Should camera use location lag?
- **CameraLocationLagSpeed** - Camera location lag speed.
- **bEnableCameraRotationLag** - Should camera use rotation lag?
- **CameraRotationLagSpeed** - Camera rotation lag speed.
- **bEnableCameraFOVInterp** - Should camera use FOV interpolation? For perspective cameras.
- **CameraFOVInterpSpeed** - Camera FOV interpolation speed. For perspective cameras.
- **bEnableCameraOrthoWidthInterp** - Should camera use OrthoWidth interpolation? For orthographic cameras.
- **CameraOrthoWidthInterpSpeed** - Camera OrthoWidth interpolation speed. For orthographic cameras.

Default camera location is relative to player character location, and camera will move with him in any direction, even into screen depth (local -Y direction), of course if character can move into depth.

Usually in side-scroller games, camera should stay on the same depth, so camera offset must be relative to camera volume, not player character. In camera volume actor you will find a parameter **bCameraLocationRelativeToVolume** that switches is camera relative to player character or to current camera volume. Read more in [Camera volume parameters](https://github.com/redcatbox/CameraVolumes/wiki/Architecture-and-classes#parameters).

As mentioned above, player character uses BeginOverlap and EndOverlap events of it's capsule collision component, to update array of overlapped camera volumes in camera component, to process camera calculations. So, to make this system work properly, character capsule collision component must, at least, return overlap events for WorldStatic and WorldDynamic objects.

## AdditionalParameters

You can modify camera behavior with additional camera parameters:
- **bUseAdditionalCameraParams** - Should use additional camera parameters?
- **AdditionalCameraLocation** - Additional location.
- **AdditionalCameraRotation** - Additional rotation.
- **AdditionalCameraFOV** - Additional FOV. For perspective cameras.
- **AdditionalCameraOrthoWidth** - Additional OrthoWidth. For orthographic cameras.

Read more about it in [Camera behavior modification](https://github.com/redcatbox/CameraVolumes/wiki/Camera-volumes-usage#camera-behavior-modification)

## CameraCollision

Camera collision is not really required in side-scroller camera games, but maybe you will find it useful for some other game types. Camera collision will work only when there is no camera volume and in camera volumes with movable camera settings. Collision settings is the same as used in SpringArmComponent:
- **bDoCollisionTest** - If true, do a collision test using ProbeChannel and ProbeSize to prevent camera clipping into level.
- **ProbeSize** - How big should the query probe sphere be (in unreal units).
- **ProbeChannel** - Collision channel of the query probe (defaults to ECC_Camera).

## CameraControlRotation

Camera rotation used to get pawn control rotation and apply it to camera, when there is no active camera volume present.
Some more information in [Camera rotation and control rotation](https://github.com/redcatbox/CameraVolumes/wiki/Camera-volumes-usage#camera-rotation-and-control-rotation).

- **bUpdateControlRotationFromCameraRotation** - Should update control rotation from camera rotation when not in bUsePawnControlRotation mode?
- **bUsePawnControlRotationCV** - Should use pawn control rotation when it's possible?
- **bInheritPitchCV** - Should use pitch?
- **bInheritYawCV** - Should use yaw?
- **bInheritRollCV** - Should use roll?

## Runtime setters

If you want to change default camera parameters in runtime, you can use special setters:
- **SetDefaultCameraLocation**. Set default camera location.
![cvw22](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw22.jpg)

- **SetDefaultCameraFocalPoint**. Set default camera focal point.
![cvw23](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw23.jpg)

- **SetDefaultCameraRoll**. Set default camera roll.
![cvw24](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw24.jpg)

To change camera **ProjectionMode**, you should call **UpdateCameraComponent()** from **CameraVolumesCameraComponent** after setting it:

![cvw16](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw16.jpg)

To disable camera component updating use **bUpdateCamera** boolean variable. This is "last" switch for camera updating. If you disable it, camera manager will perform all calculations and checks, but camera will not be updated.
![cvw21](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw21.jpg)

# Player camera manager

This system uses it's own player camera manager class - **CameraVolumesCameraManager**, that performs camera calculations and must be set in PlayerController class.

Functions that can be called with blueprints:
- **SetUpdateCamera**. Should perform camera calculations? Use this to enable/disable camera updates if it's necessary.
![cvw25](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw25.jpg)

- **SetCheckCameraVolumes**. Should check for camera volumes. Used by player character according to overlapping camera volumes.
![cvw27](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw27.jpg)

- **SetPerformBlockingCalculations**. Should perform camera blocking calculations?  Read more about in [Camera Blocking](https://github.com/redcatbox/CameraVolumes/wiki/Camera-volumes-usage#camera-blocking)
![cvw26](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw26.jpg)

- **ResetFirstPass**. Reset first pass calculations. This function is useful in case of level start and teleportation, to make camera manager to ignore all blends and special conditions and just calculate and set correct camera parameters in first pass.
Handled automatically when traveling to a new map.

You can check for example usage in [Optimization](https://github.com/redcatbox/CameraVolumes/wiki/Camera-volumes-usage#optimization)

Camera manager also have **OnCameraVolumeChanged** event, that fires when camera volume changed. It returns camera volume actor reference and passed side info.
This event can be useful, for example, if you want to play some sound when passing through closed side of volume with cut transition:

![cvw20](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw20.jpg)

# Camera volume

## Components

- Root billboard component.
- Box collision primitive component. Detects collision with player character, reflects volume size, uses Overlap Pawn collision and WorldDynamic object type.
- Camera component for preview.
- Few text render components, used as indicators of volume priority and sides settings. Actual positions of side indicators designed for side-scroller level design process.

![cvw1](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw1.jpg)

Volume have 6 sides:

- Main Right, Left, Top and Bottom sides

![cvw12](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw12.jpg)

- Additional Front and Back sides

![cvw13](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw13.jpg)

By default, only Right, Left, Top and Bottom sides are processed in side-scroller game. If your character can pass any volume side, enable **bUse6DOFVolume** to process all of them.

There are 2 options for camera movement - Open and Closed.
- Open side means - camera can pass through this side.
- Closed side means - camera should be blocked and not pass through it.

There are 3 options for camera transition between camera volumes - Normal, Smooth and Cut.
- Normal transition means - camera parameters will be updated according to it's settings in player character, especially camera lag settings.
- Smooth transition means - camera parameters will be smoothly interpolated with specified speed.
- Cut transition means - camera parameters will be instantly replaced.

## Parameters

![cvw11](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw11.jpg)

## Transform

- Location.
- Rotation.
- Scale. Can't be changed, but you can use scale tool to change volume extent. Read [Placement](https://github.com/redcatbox/CameraVolumes/wiki/Camera-volumes-usage#placement) section for more information.

## Camera

**CameraProjectionMode** - Camera projection mode (for camera frustrum preview only).

![cvw14](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw14.jpg)

**CameraMobility**

> Movable camera updates it's position according to player character position and camera volumes sides info.
> ![Movable](https://github.com/redcatbox/CameraVolumes/blob/pictures/ss2.png)

> In this case:
> - CameraLocation used as relative to player character location.
> - CameraFocalPoint used as relative to player character location.
> - bFocalPointIsPlayer will be true.

> Static camera stays on the same position, and looks at specified focal point or at player character.
> ![Static camera](https://github.com/redcatbox/CameraVolumes/blob/pictures/ss4.png)

> In this case:
> - CameraLocation used as world location.
> - bOverrideCameraFocalPoint will be true.

> If bFocalPointIsPlayer = false:
> - CameraFocalPoint used as world focal point.

> If bFocalPointIsPlayer = true:
> - CameraFocalPoint used as relative to player character location.

**bUseCameraRotationAxis** - Should rotate camera around volume's central axis?

### Location

**bOverrideCameraLocation** - Should override camera location?

**CameraLocation** - New camera location.

**bCameraLocationRelativeToVolume** - Should camera location be relative to volume? This parameter controls is camera offset is relative to player character depth or to camera volume depth.

### Rotation

**bOverrideCameraRotation** - Should override camera rotation by focal point and camera roll?

**CameraFocalPoint** - New camera focal point.

**CameraRoll** - New camera roll.

**bFocalPointIsPlayer.** Should camera look at player character?

### FOV/OW

**bOverrideCameraFieldOfView.** Should override camera FOV? For perspective cameras.

**CameraFieldOfView.** New camera FOV. For perspective cameras.

**bOverrideCameraOrthoWidth.** Should override camera OrthoWidth? For orthographic cameras.

**CameraOrthoWidth.** New camera OrthoWidth. For orthographic cameras.

### Utils

**bDisableCameraLocationLag** - Should disable camera location lag in this particular volume?

**bDisableCameraRotationLag** - Should disable camera rotation lag in this particular volume?

**bDoCollisionTest** - Should do a camera collision test in this particular volume?

## Volume

**Priority** - Priority of camera volume in case of few overlapped volumes. Clamped (-100, 100).

**VolumeExtent** - Extent of camera volume box collision. Must be used to change volume size.

**bUseZeroDepthExtent** - Use zero volume extent by depth for camera blocking (for 2D games). This option makes camera volume extent on Y coordinate equal to 0, so it behaves like 2D camera volume. By default, it is set to false.

**bUse6DOFVolume** - Enable all volume sides. Enables all 6 volume sides for processing.

**bPerformCameraBlocking.** Should perform camera blocking calculations in this volume? Read more about in [Camera Blocking](https://github.com/redcatbox/CameraVolumes/wiki/Camera-volumes-usage#camera-blocking)

**bDisableMainBoxCollision.** Should disable collision for main box primitive?

**[Update Volume]** button. Should be used for manual volume update in case it not updated automatically in editor.

## Volume Sides

6 SideInfo structs for every side of volume:
- **RightSide**
- **LeftSide**
- **TopSide**
- **BottomSide**
- **FrontSide**
- **BackSide**

Every struct contains:
- **SideType** - Open or Closed.
- **SideTransitionType** - Normal, Smooth or Cut.

**TextSize.** Text size of sides indicators. Can be changed per volume or globally in config file.

### Smooth transition settings

- **CameraSmoothTransitionSpeed** - Speed of smooth camera transition. Clamped (0.01, 10.0).
- **SmoothTransitionEasingFunc** - Smooth camera transition easing function (**SinusoidalInOut** by default).
- **EasingFuncBlendExp** - Easing function exponent (if supported by function).
- **EasingFuncSteps** - Easing function steps (if supported by function).

Quick change buttons:
- **[Set All Closed]**
- **[Set All Cut]**
- **[Set All Normal]**
- **[Set All Open]**
- **[Set All Smooth]**

# Camera volume runtime modification

Camera volumes can be modified during runtime. You can change ANY volume parameter directly or using special setter function.
With it you can change volume size, priority, open or close volume sides, etc...

## Parameters that are writable during runtime

Camera:
- bCameraLocationRelativeToVolume;
- bFocalPointIsPlayer;
- bOverrideCameraFieldOfView;
- CameraFieldOfView;
- bOverrideCameraOrthoWidth;
- CameraOrthoWidth;
- CameraSmoothTransitionSpeed; (in case this parameter changed during active smooth transition - it will be changed, but not applied to current transition)
- bUseCameraRotationAxis;

Volume:
- Priority;
- bPerformCameraBlocking;

Example:

![cvw17](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw17.jpg)

## Parameters that have runtime setter

Camera:
- CameraMobility (SetCameraMobility);
- bOverrideCameraLocation (SetOverrideCameraLocation);
- CameraLocation (SetCameraLocation);
- bOverrideCameraRotation (SetOverrideCameraRotation);
- CameraFocalPoint (SetCameraFocalPoint);
- CameraRoll (SetCameraRoll);

Volume:
- VolumeExtent (SetVolumeExtent);
- bUseZeroDepthExtent (SetUseZeroDepthExtent);
- bUse6DOFVolume (SetUse6DOFVolume);
- bDisableMainBoxCollision;

Sides Info:
- RightSide (SetRightSide);
- LefttSide (SetLeftSide);
- TopSide (SetTopSide);
- BottomSide (SetBottomSide);
- FrontSide (SetFrontSide);
- BackSide (SetBackSide);

Example:

![cvw18](https://github.com/redcatbox/CameraVolumes/blob/pictures/cvw18.jpg)