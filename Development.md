# Basic algorithm

Player character stores overlapped camera volumes in special array that processed in calculations.

Player character enables camera volumes check when it's BeginOverlap triggered with camera volume actor.

Camera manager disables camera volumes check if there is no overlapped, current and previous camera volume actors.

	if (camera volumes check is disabled)
	{
		use camera parameters from pawn;
		calculate new camera transform according to transition and lag;
	}
	else
	{
		get array of volumes stored in pawn;
		if (array of volumes is empty)
		{
			get array of volumes by GetOverlappingActors function;
			if (array of volumes is empty)
			{
				current volume is not valid;
				disable camera volumes check; // until character overlaps new volume
			}
		}
		else
		{
			process volumes array
			{
				if (player pivot is inside volume)
					get volume with highest priority and store as current volume;
				else
					current volume is not valid;
			}
		}
	}

	if (current volume is not valid)
	{
		// maybe we've passed from volume into void?
		if (previous volume is valid)
		{
			get nearest side for previous volume;
			get transition type from side info;
		}

		use camera parameters from pawn;
		calculate new camera transform according to transition and lag;
	}
	else (current volume is valid)
	{
		if (current volume == previous volume)
		{
			use camera parameters from volume;
			calculate new camera transform according to transition and lag;
		}
		else (current volume != previous volume)
		{
			get nearest side for current volume;
			if (previous volume is valid)
			{
				get nearest side for previous volume;

				if (nearest side for current volume is in pair with nearest side for previous volume)
				{// we've passed to nearby volume
					get transition type from current volume nearest side info;
				}
				else
				{// we've passed to volume not from side
					if (current camera volume priority > previous camera volume priority )
						get transition type from current volume nearest side info;
					else
						get transition type from previous volume nearest side info;
				}
			}

			use camera parameters from volume;
			calculate new camera transform according to transition and lag;
		}
	}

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