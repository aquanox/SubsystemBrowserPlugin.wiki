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

void RegisterSubsystemCategoryCustomizations();

struct FMyEditorModule : public IModuleInterface
{
       virtual void StartupModule() override
       {   // Call it on startup of your editor module
           RegisterSubsystemCategoryCustomizations();
       }
};

```

3. Define class that will represent category

```cpp
struct FSubsystemCategory_Game : public FSubsystemCategory
{
	FSubsystemCategory_Game()
	{
                // Configure display
		Name = TEXT("GameCategory");
		Label = INVTEXT("Game Subsystems");
		SortOrder = 50;
	}

        // Show category by default 
	virtual bool IsVisibleByDefault() const override { return true; }
        // Here is your subsystem selection logic 
	virtual void Select(UWorld* InContext, TArray<UObject*>& OutData) const override
	{
                
		for(UGameSubsystemClass* const  Instance: TObjectRange<UGameSubsystemClass>())
		{
			if (Instance->GetWorld() == InContext || !InContext)
			{
				OutData.Add(Instance);
			}
		}
	}
};
```

4. Register custom category in plugin

```cpp
void RegisterSubsystemCategoryCustomizations()
{
	FSubsystemBrowserModule& Module = FModuleManager::LoadModuleChecked<FSubsystemBrowserModule>(TEXT("SubsystemBrowser"));
	Module.RegisterCategory<FSubsystemCategory_Game>();
}
```
5. Enjoy working with subsystems



