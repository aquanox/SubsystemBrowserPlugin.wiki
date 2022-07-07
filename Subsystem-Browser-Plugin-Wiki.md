Welcome to the Subsystem Browser Plugin wiki!

## Working with Categories

Plugin supports custom subsystem categories that will display in table.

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




## Working with Columns

Plugin supports adding custom columns to visualize some properties of subsystem. 

For example if you want to add an icon to visualize if subsystem is a tickable:

1. Add `SubsystemBrowser` module dependency in Build.cs

> Since Subsystem Browser is an editor module it is recommended to access it only from other editor modules
> 
> When using a regular game module dependency has to be guarded with `if (Target.bBuildEditor)`

```cs
PrivateDependencyModuleNames.Add("SubsystemBrowser");
```

2. Declare function for column registration in your module

> Since Subsystem Browser is an editor module it is recommended to access it only from other editor modules
> 
> When using a regular game module access to editor-only types and headers has to be guarded with `#if WITH_EDITOR`

```cpp
#include "SubsystemBrowserModule.h"

struct FMyEditorModule : public IModuleInterface
{
       virtual void StartupModule() override
       { 
           RegisterCustomColumns();// Call it on startup
       }

private:
       void RegisterCustomColumns();
};

```

3. Declare and define the column type
```cpp
#include "SubsystemBrowserModule.h"

// All columns inherit FSubsystemDynamicColumn
struct FSubsystemDynamicColumn_Tick : public FSubsystemDynamicColumn
{
        // Its your typical constructor
	FSubsystemDynamicColumn_Tick()
	{
		// Configure name and header title
		Name = TEXT("IsTickable");
		Label = INVTEXT("Ticks?");
	}

        // Define how you want to visualize the column with Slate
	virtual TSharedPtr<SWidget> GenerateColumnWidget(TSharedRef<SSubsystemTableItem> TableRow) const override
	{
		// Build a widget to represent value
		return SNew(SHorizontalBox)
			+ SHorizontalBox::Slot()
			.HAlign(HAlign_Center)
			[
				SNew(SImage)
				.ColorAndOpacity(FSlateColor::UseForeground())
				.Image(FEditorStyle::GetBrush(TEXT("GraphEditor.Conduit_16x")))
				.DesiredSizeOverride(FVector2d{16,16})
				.Visibility(this, &FSubsystemDynamicColumn_Tick::ExtractIsTickable, TableRow->Item)
			];
	}
private:
	EVisibility ExtractIsTickable(TSharedPtr<ISubsystemTreeItem> Item) const
	{
		auto* Subsystem = Item->GetAsSubsystemDescriptor();
		return Subsystem && Subsystem->Class.IsValid() && Subsystem->Class->IsChildOf(UTickableWorldSubsystem::StaticClass())
			? EVisibility::Visible : EVisibility::Hidden;
	}
};
```

4. Define a function that will create and register column

```cpp
void FMyEditorModule::RegisterCategoryExample()
{
	// Get a reference to Subsystem Browser module instance or load it
	FSubsystemBrowserModule& Module = FModuleManager::LoadModuleChecked<FSubsystemBrowserModule>(TEXT("SubsystemBrowser"));
	// Construct and register new column
	Module.RegisterDynamicColumn(MakeShared<FSubsystemDynamicColumn_Tick>());
}
```

5. Enjoy working with subsystems
