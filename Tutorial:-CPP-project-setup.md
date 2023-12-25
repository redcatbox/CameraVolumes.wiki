To use this plugin in your C++ project you can follow few simple steps.

### Plugin module

Add "CameraVolumes" module to your project *.Build.cs file to PublicDependencyModuleNames:

	using UnrealBuildTool;

	public class MyGame : ModuleRules
	{
		public MyGame(ReadOnlyTargetRules Target) : base(Target)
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

### Camera manager

You must use **ACameraVolumesCameraManager** as your player camera manager class (or inherit your camera manager from it) and set it in your player controller class:

	#include "MyPlayerController.h"
	#include "CameraVolumesCameraManager.h"

	AMyPlayerController::AMyPlayerController()
	{
		PlayerCameraManagerClass = ACameraVolumesCameraManager::StaticClass();
	}

### Player character

You can use **ACameraVolumesCharacter** or **ACameraVolumesPaperCharacter** as your player character class, or inherit your character class from it:

	#include "CameraVolumesCharacter.h"
	#include "MyCharacter.generated.h"

	UCLASS()
	class AMyCharacter : public ACameraVolumesCharacter
	{
		GENERATED_BODY()

	public:
		AMyCharacter();
	};

Or you can implement **ICameraVolumesCharacterInterface** in your pawn / character class:

// MyCharacter.h

	#include "GameFramework/Character.h"
	#include "CameraVolumesCharacterInterface.h"
	#include "MyCharacter.generated.h"

	UCLASS()
	class AMyCharacter : public ACharacter, public ICameraVolumesCharacterInterface
	{
		GENERATED_BODY()

	public:
		AMyCharacter();
		virtual void PostInitializeComponents() override;
		virtual class UCameraVolumesCameraComponent* GetCameraComponent() const override;
		virtual class UPrimitiveComponent* GetCollisionPrimitiveComponent() const override;

	protected:
		UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = CameraVolumes)
		class UCameraVolumesCameraComponent* CameraComponent;

		virtual void OnCollisionPrimitiveComponentBeginOverlap(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult& SweepResult) override;

		virtual void OnCollisionPrimitiveComponentEndOverlap(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex) override;
	};

// MyCharacter.cpp

	AMyCharacter::AMyCharacter()
	{
		CameraComponent = CreateDefaultSubobject<UCameraVolumesCameraComponent>(TEXT("Camera"));
		CameraComponent->bUsePawnControlRotation = false;
	}

	void AMyCharacter::PostInitializeComponents()
	{
		Super::PostInitializeComponents();

		GetCollisionPrimitiveComponent()->OnComponentBeginOverlap.AddDynamic(this, &AMyCharacter::OnCollisionPrimitiveComponentBeginOverlap);
		GetCollisionPrimitiveComponent()->OnComponentEndOverlap.AddDynamic(this, &AMyCharacter::OnCollisionPrimitiveComponentEndOverlap);
	}

	void AMyCharacter::OnCollisionPrimitiveComponentBeginOverlap(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult& SweepResult)
	{
		if (ACameraVolumeActor* CameraVolume = Cast<ACameraVolumeActor>(OtherActor))
		{
			if (GetCameraComponent()->OverlappingCameraVolumes.Num() == 0)
			{
				if (APlayerController* PC = Cast<APlayerController>(GetController()))
				{
					if (ACameraVolumesCameraManager* CameraVolumePCM = Cast<ACameraVolumesCameraManager>(PC->PlayerCameraManager))
					{
						CameraVolumePCM->SetCheckCameraVolumes(true);
					}
				}
			}
	
			GetCameraComponent()->OverlappingCameraVolumes.AddUnique(CameraVolume);
		}
	}

	void AMyCharacter::OnCollisionPrimitiveComponentEndOverlap(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex)
	{
		if (ACameraVolumeActor* CameraVolume = Cast<ACameraVolumeActor>(OtherActor))
		{
			GetCameraComponent()->OverlappingCameraVolumes.Remove(CameraVolume);
		}
	}

	UCameraVolumesCameraComponent* AMyCharacter::GetCameraComponent() const
	{
		return CameraComponent;
	}
	
	UPrimitiveComponent* AMyCharacter::GetCollisionPrimitiveComponent() const
	{
		return GetCapsuleComponent();
	}