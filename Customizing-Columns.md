Plugin supports adding custom columns to visualize some properties of subsystem. 

## Creating column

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
// Include module and common types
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

3. Implement column functionality inheriting `FSubsystemDynamicColumn`
```cpp
// Include module and common types
#include "SubsystemBrowserModule.h"

// All columns inherit FSubsystemDynamicColumn
struct FSubsystemDynamicColumn_Tick : public FSubsystemDynamicColumn
{
        // Its your typical constructor
	FSubsystemDynamicColumn_Tick()
	{
		// Configure name and header title
		Name = TEXT("IsTickable");
		TableLabel = INVTEXT("");
		ConfigLabel = INVTEXT("Tickable");
		PreferredWidthRatio = 0.05f;
	}

        // Define how you want to visualize the column with Slate
	virtual TSharedPtr<SWidget> GenerateColumnWidget(TSharedRef<struct ISubsystemTreeItem> Item, TSharedRef<SSubsystemTableItem> TableRow) const override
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
