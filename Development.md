# Side-scroller / Top-down switch

This system supports planar camera types, so it is possible to use it for side-scroller or top-down game.
But, there is no simple switch, like boolean variable or so, between this implementations, because I don't think its necessary.
You can search through the code and comment/uncomment appropriate lines. It is not so hard because there are few classes containing implementation:

- UCameraVolumesCameraComponent
- ACameraVolumeActor
- ACameraVolumesCameraManager
- UCameraVolumesFunctionLibrary

For example:

	ACameraVolumesCameraManager:

	//Side-scroller
	DeltaExtent.X = FMath::Abs((NewCamVolWorldMaxCorrected.Y - CameraVolume->GetActorLocation().Y) * PlayerCamFOVTangens);
	DeltaExtent = FVector(DeltaExtent.X, 0.f, DeltaExtent.X / ScreenAspectRatio);
	//Top-down
	//DeltaExtent.X = FMath::Abs((NewCamVolWorldMaxCorrected.Z - CameraVolume->GetActorLocation().Z) * PlayerCamFOVTangens);
	//DeltaExtent = FVector(DeltaExtent.X, DeltaExtent.X / ScreenAspectRatio, 0.f);

Do not forget to update camera volumes in level after recompiling project with those changes!

If you use 6DOF camera volumes, then:
- In side-scroller implementation camera will be blocked on VolumeExtent +Y coordinate if **Front** side is closed.
- In top-down implementation camera will be blocked on VolumeExtent +Z coordinate if **Top** side is closed.

Few screenshots of top down map:

![td1](https://github.com/redcatbox/CameraVolumes/blob/pictures/td1.jpg)

![td2](https://github.com/redcatbox/CameraVolumes/blob/pictures/td2.jpg)

![td3](https://github.com/redcatbox/CameraVolumes/blob/pictures/td3.jpg)

![td4](https://github.com/redcatbox/CameraVolumes/blob/pictures/td4.jpg)

**Note:** Anyway, top-down game setup requires few additional things to be implemented, that is not fit into idea of this plugin.