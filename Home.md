# Subsystem Browser Plugin

Welcome to the Subsystem Browser Plugin wiki! Check navigation on right side.

## Overview

Subsystems provide an easy way to extend engine functionality and implement new features!
Check [Programming Subsystems](https://docs.unrealengine.com/4.27/en-US/ProgrammingAndScripting/Subsystems/) article if you haven't tried them yet.

The Subsystem Browser Plugin provides a dedicated panel to display which subsystems currently active in world along with ability to view and edit their properties (and even invoke functions!).

## Tips & Tricks

### CallInEditor functions

CallInEditor functions are supported which means you can make a clickable button in details view that will execute a function in editor.

```cpp
UCLASS()
class UMySubsystem : public UWorldSubsystem
{
   GENERATED_BODY()
public:
   UFUNCTION(CallInEditor, Category=Debug)
   void DrawDebugInfo() { /* implement something */ }
}
```

## Notes

> Release packages are always updated to latest marketplace release version

## Contacts 

You can find me on twitter @AquanoxTV or Unreal Slackers Discord (Not for support, use GitHub Issues for that)
