The [Roadmap](https://github.com/MothCocoon/FlowGraph/projects/1) board is frequently updated to give you a nice overview of what is planned in the near and distant future.

# Releases
1. [Flow v1.1 (upcoming)](#1.1)
2. [Flow v1.0](#1.0)

# Flow v1.1 (upcoming) <a name="1.1"></a>
This release addresses the first wave of feedback I'm receiving from early adopters.
This is gonna be the first version of the plugin released on the Marketplace.

## Blueprint features
* Flow Components marked as blueprintable, so people could extend it freely.
* Exposed Flow Subsystem functions and delegates to blueprints. This exposes obtaining references to actors in the world containing Flow Component with valid Identity Tag.
* Added methods to get active Flows and Flow Nodes. It allows for creating custom debug UI.
* Generate Pin Name dropdown on Trigger Output node. (#10) - todo!

## Multiplayer support
This set of changes attempts to provide generic support for networked projects, in order to minimize the need to modify the plugin's code. It's tricky to figure out what this generic behavior should be. Great thanks to developers know as sturcotte06 and dean which helped to clarify that. 
* By default, Flow Subsystem is created on clients. This allows to access the Flow Component registry - an optimized way to find "event actors" in the world. It's also possible to instantiate client-only Flow Graphs. You can disable Flow Subsystem on clients by changing bCreateFlowSubsystemOnClients flag in Flow Settings (Flow section in Project Settings).
* By default, Flow asset assigned to the world (via World Settings) isn't instantiated on clients. This kind of Flow usually contains gameplay-critical logic, which should exist only on the server. If you need to call some code there on the client, I would recommend handling it inside a specific Flow Node. However, you can override that logic and allow for instantiating this Flow asset on clients. All you need is to create your own World Settings class and assign it to the project instead of AFlowWorldSettings
* Added generic support for replicating State Tags in Flow Component. This way designers can script custom multiplayer logic in their actors. (#8) - todo!

## Serialization out of the box
* Initial support for loading/saving instanced Flow Graphs. (#15) - todo!

## Other features
* Added methods for adding/removing Identity Tags (in Flow Component) during gameplay. These methods update the Flow Component Registry in Flow Subsystem.
* Owner of the Root Flow instance is now passed to all dependent Flow Asset instances. Makes it possible to obtain a reference to the Root Flow owner. By default is Flow World Settings actor, but it might any other object that created Root Flow. i.e Player Controller. (submitted by sturcotte06)
* Added InitializeInstance function to Flow Node. It's called just after creating the node instance while initializing the Flow Asset instance. This happens before executing the graph, only called during gameplay. (proposed by sturcotte06)
* Implemented IsDataValid function in the UFlowAsset, so it would return validation result of Flow Nodes. (submitted by sturcotte06)

## Fixes
* Changing inputs/outputs of the Flow Node blueprint isn't reflected in opened Flow Graphs.
* Optimized obtaining Flow Node blueprints by editor's Palette.
* Fixed Clang compilation. Fixed compilation with unity disabled. (submitted by sturcotte06)
* Fixed a few compilation issues. (submitted by moadib)
* Solved filename conflicts with Dungeon Architect plugin which caused compilation errors. Make sure you updated the Dungeon Architect plugin to the latest version.
* Removed links to the Flow discord server in plugin's SupportURL and ReadMe.

## API changes
* Flow Node blueprints no longer use custom "Category" property from the Flow Node class. You need to set the category again, from now on we use the "Blueprint Category" property in Class Details.
* Custom Event node has been renamed to Custom Input node. It should fix the confusion caused by the previous name. Now we have pair of nodes working with custom pins on the SubGraph node: Custom Input and Custom Output.
* If you changed anything in the Flow Editor settings, you need to perform a manual fixup. This class has been renamed to the FlowGraphSettings (as part of fixing filename conflict with Dungeon Architect). You need to edit your DefaultEditor.ini and change the old section name "[/Script/FlowEditor.FlowEditorSettings]" to "[/Script/FlowEditor.FlowGraphSettings]".
* Two delegates in Flow Subystem became dynamic (exposed to blueprint): OnComponentRegistered and OnComponentUnregistered. You might need to add UFUNCTION() above your methods bound to these delegates in C++.
* GetComponents method in Flow Subsystem now returns TSet instead of TArray. Actually, there was no advantage of using TArray here, since we can't rely on the order of elements returned from the component registry.
* TemplateAsset property in FlowAsset is now private. Use GetTemplateAsset method, if you need to access it.



# Flow v1.0 <a name="1.0"></a>
The first publicly released version of the plugin!
This version is available from UE 4.22 to UE 4.26. Example content is available for 4.26 only.

## Flow Graph
* Flow Graph is a custom visual scripting system in which a single node (FlowNode) represents UObject, while a blueprint node (K2Node) represents UFunction.
* Unlike blueprints, Flow Node is async/latent by design. Active nodes usually subscribe to delegates, so they can react to events by triggering output pins (or whatever you choose to).
* Its concept is described in this [24-minute in-depth presentation](https://www.youtube.com/watch?v=Rj76JP1f-I4).

## Flow Subsystem
* Flow Subsystem is a runtime [programming subsystem](https://docs.unrealengine.com/en-US/ProgrammingAndScripting/Subsystems/index.html).
* It manages the lifetime of Flow Assets that contain Flow Graph (and its Flow Nodes). In other words, the Flow Subsystem creates instances of Flow Assets.
* Flow World Settings provides a method to automatically instantiate Flow Asset assigned to the persistent level. The new toolbar in the main editor window is used to assign this asset to the Flow World Settings. You have to set Flow World Settings as your World Settings class in Project Settings.
* Flow Subsystem allows instantiating Flow Assets from any script in the game by calling StartRootFlow method. Conceptually, it's like you could instantiate your own Level Blueprint from anywhere - a graph controlling events in the level, but not part of any actor or component.

## Flow Component Registry
* Instantiated Flow Asset isn't part of the world, and it doesn't allow to reference level actors like Level Blueprints. How do we access actors then? Every actor you want to access in Flow Graph needs to have a simple Flow Component (part of the plugin). Every Flow Component in the world is registered on BeginPlay to the Flow Subsystem. 
* This what I call the "Flow Component Registry". This registry is a map of all Flow Components existing in loaded levels and spawned actors.
* It exposes methods to quickly obtain references to Flow Components existing in the world, identified by Identity Tags - a Gameplay Tag container included in Flow Component. Since you can get components, you can easily get an actor that owns a given component.
* It's possible to access Flow Component Registry in Flow Subsystem from any script. It's a cheap way of getting actor references because it filters out optimized TMap instead of iterating all actors in the world every time (like GetAllActorsOfClass method).

## Things not included
There are few things I described in that 24-minute presentation, but they're not part of the plugin.
* Variables support. Adding variables to assets and passing values to nodes. This is a core blueprint feature that I'd like to implement in some way in Flow Asset. It's not a trivial thing to do. I don't know when this would be done.
* You won't find any game-specific systems in the Flow plugin, like quest system or dialogue system. The fundamental idea of this plugin is to provide you an excellent framework for building your project-specific system. I might only provide some examples in the future. This would be added to the separate [FlowSamples](https://github.com/MothCocoon/FlowSamples) repository.
* FactsDB isn't implemented, but I have a task for implementing something similar [a generic UFlowRegistry](https://github.com/MothCocoon/FlowGraph/issues/25). 