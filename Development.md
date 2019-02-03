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

# Side-scroller/top-down switch

This system supports planar camera types, so it is possible to use it for side-scroller or top-down game.
But, there is no simple switch, like boolean variable or so, between this implementations, because I don't think its necessary.
You can search through the code and comment/uncomment appropriate lines. It is not so hard because there are only 3 classes containing implementation:

- ACameraVolumeActor
- ACameraVolumesCameraManager
- ACameraVolumesCharacter

For example:

    CameraVolumeActor.cpp:
    FixedCameraLocation = FVector(CameraOffset, 0.f, 0.f); // Side-scroller
    //FixedCameraLocation = FVector(0.f, 0.f, CameraOffset); // Top-down

Do not forget to update camera volumes in level after recompiling project with those changes!

In side-scroller implementation camera will be blocked on VolumeExtent +X coordinate if **Front** side is closed. Similar to this, in top-down implementation camera will be blocked on VolumeExtent +Z coordinate if **Top** side is closed.

Anyway, top-down game setup requires few additional things to be implemented, that is not fit into idea of this plugin.

![рорррооо](https://lh3.googleusercontent.com/_9xxjRsDRzdgDTkjQdor6MOYNrMjvF0t31Eo1u5BlmRapizDlzGiz6X08fBgnLoAfghwM3_eXpbLTdVnAv4UMQ_AwghGhBdMABgg7kH-6hLeGSuzXHYb96mdn9-0OXKJmwUUSSgNaq7drG3VJknNByxtZbxb03DXbexF1WSXOkHlzecTbQS7LGdhPSAA-Rg3gaAYzmmTxzBznfA2u4YylmOkf18kXef9YHnswNAmr2hOyFt7TX-_OTl0rh1jT4KjNRbUJ8-k29A6JCAarjVCypFdPsFX6HYqAZAU750XKZ_wSsZNFMImsbqHdSi4C9FrZnF7hiNejcU7H_8maFK_ajeEXcTGmXqf-8swmpNqHIX4MY-2aNCY6TO6LYQCfYa34mE2lVgJTQ-Ol5XDwu1zUHWbv6so73_MugZqPzy1paDQLX1ZPFts8GuVOzge24rA-PBQopKCeddcNX1STSXKGRyyzfjdL_wTeQNirmPGWc5c6MaCNTFx7itG9GXOPtwcmNYJRWMGKsY4Rj8i6mlYEnCv6abYjwWFZPEFKecqOpyMnWkYiP6rpNzPhu3-rSQnhUT2dsJ4HD1gTnNVUb0GbnGQhIaw2dXYicr6P6QXY9DsnmzMwzTZHruboKp7xqHCZi1gbcOdDfLcCMgm_yL-LEuCet2mzQ=w2940-h1656-no)