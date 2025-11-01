# Subsystem Browser Plugin

Welcome to the Subsystem Browser Plugin wiki! Check navigation on right side.

## Overview

Subsystems provide an easy way to extend engine functionality and implement new features.

Check [Programming Subsystems](https://dev.epicgames.com/documentation/en-us/unreal-engine/programming-subsystems) article or [this presentation slides](https://conoscerelinux.org/wp-content/uploads/2019/11/Mischitelli-Slides-Nov2019.pdf) if you haven't tried them yet.

Plugin provides a dedicated `Subsystem Browser` panel to display active subsystems with property editor.

The new `Subsystem Settings` panel provides an easy way to interact with Config properties in Subsystem-derived classes without need to create a standalone `UDeveloperSettings` class.

## Installation

There are several ways to install the plugin: from Marketplace and from GitHub.

### From Marketplace
1. Find plugin in  Unreal Engine  Marketplace under `Code Plugins` category: `Subsystem Browser Plugin`
2. Click on `Download`, launcher would download it for you to specified engine
3. Activate plugin in editor `Plugins` menu

### From Github

1. Download source code archive
* Latest development version: From main page `Clone -> Download ZIP` menu.
* Marketplace version (may be a bit out of date): From `Releases` page.
2. Unpack the contents into "YourProjectFolder/Plugins/SubsystemBrowserPlugin" (create if missing)
3. Activate plugin in editor `Plugins` menu

## Features

### User Function Calls

Function with `CallInEditor` specifier creates a clickable button in details view that will execute a function.

Function with `SBQuickAction` specifier creates a menu item in subsystem context menu to execute a function.

```cpp
// A trivial subsystem class
UCLASS()
class UMySubsystem : public UWorldSubsystem
{
   GENERATED_BODY()
public:
   // Add a basic "Call In Editor" function that will be visible in Details View and callable on any instance.
   //
   // IMPORTANT NOTE: Will be visible BUT not work in UE 5.5 and newer when viewing archetypes (including CDO), for example in Settings
   // see https://github.com/EpicGames/UnrealEngine/commit/74d38ba7a6fc2c78133827c31da65d4e9f3d2926
   UFUNCTION(CallInEditor, Category=Debug)
   void DrawDebugInfo();

   // Add a basic "Quick Action" function
   // 
   // Will be accessible from context menu on subsystem
   UFUNCTION(meta=(SBQuickAction), Category=Stats)
   void ResetStats();
}
```

### Subsystem Settings

`Subsystem Settings` feature allows viewing and editing subsystem configs in a similar way to `Developer Settings`.

If your subsystem class has `Config` you can view it in a similar way within Subsystem Settings panel.

```cpp
// Config is required to mark class configurable
// DefaultConfig to store settings in DefaultGame.ini
// Display of subsystem within settings panel can be changed with `SBSection` `SBSectionDesc` specifiers.
UCLASS(Config=Game, DefaultConfig, meta=(SBSectionDesc="My Subsystem Description"))
class UMySubsystem : public UWorldSubsystem
{
   GENERATED_BODY()
public:
   // A helper function if you need to access defaults
   UFUNCTION(BlueprintPure, Category="MyGame|Misc")
   static const UMySubsystem* GetMySubsystemDefaults() { return GetDefault<ThisClass>(); }
protected:
   // Config - marks property to be configurable
   // EditAnywhere - marks property to be editable and shown in DetailsView
   // Blueprint[ReadOnly|ReadWrite] - if you want access property in blueprint graph
   UPROPERTY(Config, EditAnywhere, BlueprintReadOnly, Category=General)
   int32 NumActorsToSpawn = 0;

   // Referencing assets has same rules as UDeveloperSettings
   UPROPERTY(Config, EditAnywhere, BlueprintReadOnly, Category=General)
   TSoftClasPtr<AActor> ActorClassToSpawn;
}
```

## Notes

> Release packages are always updated to latest marketplace release version

## Contacts 

You can find me on twitter @AquanoxTV or `Unreal Source` Discord #cpp or #programmers-hangout channel.
