# Overview

This tutorial describes how to integrate **CameraVolumes** plugin with other code-based plugin, for example - **PaperZD** plugin.

Code plugins can only be integrated with each other through C++ and by adding code to your blueprints‐only project.

Also, both plugins must be locally integrated to your project, and, in future, their new versions must be integrated manually.

# Example setup

As an example, **CameraVolumesExample** project will be used - [CameraVolumesExample](https://drive.google.com/drive/folders/1c9SqjOUnzyk-iM0K5juC5xVolcQ0obx4).

**CameraVolumes** and **PaperZD** plugins must be downloaded from Marketplace, installed to engine, and enabled in project.

# How to add code to your blueprints-only project

To add some basic code to blueprints-only project, you need to open it in **UnrealEditor**, and in **Tools** menu select **New C++ Class...**.

In **Add C++ Class** window select: *None -> Next> -> Create Class -> Ok -> No*. This will create simple MyClass.

Wait until process to be completed and close **UnrealEditor**.

![ppz_01](https://github.com/redcatbox/CameraVolumes/blob/pictures/ppz_01.jpg)

![ppz_02](https://github.com/redcatbox/CameraVolumes/blob/pictures/ppz_02.jpg)

![ppz_03](https://github.com/redcatbox/CameraVolumes/blob/pictures/ppz_03.jpg)

For now in project root you can find **Source** folder. It contains C++/C# code files with project name.

In my case it's:
- CamVol.Target.cs
- CamVolEditor.Target.cs
- CamVol/CamVol.Build.cs
- CamVol/CamVol.cpp
- CamVol/CamVol.h
- CamVol/MyClass.cpp
- CamVol/MyClass.h

Files **MyClass.cpp** and **MyClass.h** no longer needed, delete them.

Also, *.uproject file now contains **Modules** section that is required to make code work:

`
	"Modules": [
		{
			"Name": "CamVol",
			"Type": "Runtime",
			"LoadingPhase": "Default"
		}
	],
`

# How to integrate plugins with each other

**CameraVolumes** plugin has it's own Character and PaperCharacter classes to inherit from - CameraVolumesCharacter and CameraVolumesPaperCharacter.

So, to integrate **CameraVolumes** plugin into another plugin that has it's own Character or PaperCharacter classes, it is required to inherit another plugin's classes from **CameraVolumes** classes. This should be done with few steps.

1. Store plugins files locally - in project root create **Plugins** folder.

Open <engine installation folder>/Engine/Plugins/Marketplace, find both **CameraVolumes** and **PaperZD** plugins and copy them into your project **Plugins** folder.

2. Connect plugins code and inherit classes.

Open <project>/Plugins/PaperZD/PaperZD.uplugin in notepad, and in "Plugins", section after Paper2D plugin, add CameraVolumes plugin:

`
	"Plugins": [
		{
			"Name": "Paper2D",
			"Enabled": true
		},
		{
			"Name": "CameraVolumes",
			"Enabled": true
		}
	]
`

Open <project>/Plugins/PaperZD/Source/PaperZD/PaperZD.Build.cs in notepad and in **PublicDependencyModuleNames** after Paper2D add CameraVolumes:

`
		PublicDependencyModuleNames.AddRange(
			new string[]
			{
				"Core",
				"CoreUObject",
				"Paper2D",
				"CameraVolumes"
				// ... add other public dependencies that you statically link with here ...
			}
			);
`

Open <project>/Plugins/PaperZD/Source/PaperZD/Public/PaperZDCharacter.h and replace:

- `#include "PaperCharacter.h"` with `#include "CameraVolumesPaperCharacter.h"`

- `class PAPERZD_API APaperZDCharacter : public APaperCharacter, public IPaperZDSequencerSource` with `class PAPERZD_API APaperZDCharacter : public ACameraVolumesPaperCharacter, public IPaperZDSequencerSource`

3. Build project and plugins.

Press RMB on *.uproject file and select "Generate Visual Studio project files". Open generated *.sln file in Visual Studio and build project in configuration Development Editor | Win64.

![ppz_04](https://github.com/redcatbox/CameraVolumes/blob/pictures/ppz_04.jpg)

# Conclusion

Now, class APaperZDCharacter inherits from ACameraVolumesPaperCharacter, and has all it's camera functionality.
