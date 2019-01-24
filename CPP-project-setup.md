To use this plugin in your C++ project, follow the next steps:

In your project *.Build.cs file, in PublicDependencyModuleNames add: "CameraVolumes".
For example:

using UnrealBuildTool;

public class CamVol : ModuleRules
{
	public CamVol(ReadOnlyTargetRules Target) : base(Target)
	{
		PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;

		PublicDependencyModuleNames.AddRange(
			new string[] { 
			"Core", 
			"CoreUObject", 
			"Engine", 
			"InputCore", 
			"CameraVolumes"
			}
		);
	}
}

Now you can include / inherit plugin classes.

