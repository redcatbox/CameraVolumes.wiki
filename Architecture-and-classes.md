Camera volumes system consists of:
- CameraVolumeActor. Static camera volume, that should be used for static environments.
- CameraVolumeDynamicActor. Dynamic camera volume that can be moved during runtime, and can be used for elevators, moving platforms, etc.
- CameraVolumesCameraManager. Camera manager that makes all calculations and updates camera component. Contains simple boolean switch for camera updating logic, so you can toggle it by necessity.
- CameraVolumesCameraComponent. Camera component that contains all default camera settings and array of camera volumes overlapping character. Updated by camera manager every tick.
- CameraVolumesCharacterInterface. Basic interface, implemented by characters. Contains 2 delegates for capsule component BeginOverlap and EndOverlap events, and simple getter to return camera component.
- CameraVolumesCharacter. Inherits Character class. Implements CameraVolumesCharacterInterface and contains CameraVolumesCameraComponent.
- CameraVolumesPaperCharacter. Inherits Character class. Implements CameraVolumesCharacterInterface and contains CameraVolumesCameraComponent.
- CameraVolumesFunctionLibrary. Simple function library with few shared static functions used by camera manager.