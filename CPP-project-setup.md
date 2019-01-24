To use this plugin in your C++ project, follow the next steps:

In your project *.Build.cs file, in PublicDependencyModuleNames add: "CameraVolumes". For example:

`using UnrealBuildTool;`

`public class MyGame : ModuleRules`
`{`
	`public MyGame(ReadOnlyTargetRules Target) : base(Target)`
	`{`
		`PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;`

		`PublicDependencyModuleNames.AddRange(`
			`new string[] { `
			`"Core", `
			`"CoreUObject", `
			`"Engine", `
			`"InputCore", `
			`"CameraVolumes"`
			`}`
		`);`
	`}`
`}`

Now you can include / inherit plugin classes.

Basically, you must use ACameraVolumesCameraManager as your player camera manager class, or inherit from it, and set it in your player controller class. For example:

`#include "MyPlayerController.h"`
`#include "CameraVolumesCameraManager.h"`

`AMyPlayerController::AMyPlayerController()`
`{`
	`PlayerCameraManagerClass = ACameraVolumesCameraManager::StaticClass();`
`}`

And use ACameraVolumesCharacter as your player character class, or inherit from it. For example:

`#pragma once`

`#include "CameraVolumesCharacter.h"`
`#include "MyCharacter.generated.h"`

`UCLASS(config = Game)`
`class AMyCharacter : public ACameraVolumesCharacter`
`{`
	`GENERATED_BODY()`

`public:`
	`AMyCharacter();`

 `protected:`
 	`/** Called for side to side input */`
 	`void MoveRight(float Val);`
 
 	`/** Called for front to back input */`
 	`void MoveForward(float Val);`
 
	`// APawn interface`
	`virtual void SetupPlayerInputComponent(class UInputComponent* InputComponent) override;`
	`// End of APawn interface`
`};`