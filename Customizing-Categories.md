Plugin supports custom subsystem categories that will display in table.

## Creating category

For example if you want to create a separate category for your special subsystems:

1. Add `SubsystemBrowser` module dependency in Build.cs

> Since Subsystem Browser is an editor module it is recommended to access it only from other editor modules
> 
> When using a regular game module dependency has to be guarded with `if (Target.bBuildEditor)`

```cs
PrivateDependencyModuleNames.Add("SubsystemBrowser");
```

2. Declare functions for category registration and subsystem selector in your module

> Since Subsystem Browser is an editor module it is recommended to access it only from other editor modules
> 
> When using a regular game module access to editor-only types and headers has to be guarded with `#if WITH_EDITOR`

```cpp
#include "SubsystemBrowserModule.h"

struct FMyEditorModule : public IModuleInterface
{
       virtual void StartupModule() override
       { 
           RegisterCustomCategories();// Call it on startup
       }

private:
       void RegisterCustomCategories();
       static void SelectSpecialSubsystems(UWorld* InContext, TArray<UObject*>& OutData);
};

```

3. Define a function that will create and register category

```cpp
void FMyEditorModule::RegisterCustomCategories()
{
	// Get a reference to Subsystem Browser module instance or load it
	FSubsystemBrowserModule& Module = FModuleManager::LoadModuleChecked<FSubsystemBrowserModule>(TEXT("SubsystemBrowser"));
	// Construct category
	auto SampleCategory = MakeShared<FSubsystemCategory>();
        // Category identifier that will be used to save settings
	SampleCategory->Name = TEXT("Sample"); 
        // Category displayed name
	SampleCategory->Label = INVTEXT("Sample Subsystems"); 
        // Base class of your subsystem (optional)
	SampleCategory->SubsystemClass = UMySpecialTypeOfSubsystem::StaticClass(); 
        // Your data source
	SampleCategory->Selector = FEnumSubsystemsDelegate::CreateStatic(&FMyEditorModule::SelectSpecialSubsystems); 
        // Where to place category in list with 0 being topmost and 1000 last
	SampleCategory->SortOrder = 50; 
	// Register category in module
	Module.RegisterCategory(SampleCategory);
}
```

4. Define a function that will enumerate subsystems

```cpp
void FMyEditorModule::SelectSpecialSubsystems(UWorld* InContext, TArray<UObject*>& OutData)
{
	// Your code here to select subsystems matching some conditions and add them to OutData
}
```
5. Enjoy working with subsystems



