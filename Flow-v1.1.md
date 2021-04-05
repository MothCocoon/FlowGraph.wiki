This is the upcoming release. This page is updated regularly, after pushing changes to the repository.
Check [Roadmap](https://github.com/MothCocoon/FlowGraph/projects/1) board for all planned tasks. 

This release addresses the first wave of feedback I'm receiving from early adopters. This is gonna be the first version of the plugin released on the Marketplace.

It includes pull requests from the community: BorMor (Sergey Vikhirev), moadib (Marat Yakupov), sturcotte06.

## Specific Flow Nodes
* A few nodes now use a Gameplay Tag Container instead of a single Gameplay Tag. So now we have an IdentityTags container instead of a single IdentityTag. And NotifyTags container instead of a single NotifyTag. Changed nodes: UFlowNode_ComponentObserver, UFlowNode_NotifyActor, UFlowNode_NotifyFromActor. Your code might need to be updated if you have a class inheriting after any of these node classes.
* Custom Event node has been renamed to Custom Input node. It should fix the confusion caused by the previous name. Now we have pair of nodes working with custom pins on the SubGraph node: Custom Input and Custom Output.

## Flow Node
* Flow Graph editor now displays the description for Flow Node blueprints. Simply type text into the "Blueprint Description" property in Class Details.
* API change. Flow Node blueprints no longer use the custom "Category" property from the Flow Node class. You need to set the category again, from now on we use the "Blueprint Category" property in Class Details.
* Generate Pin Name dropdown on Trigger Output node. (#10) - todo!
* Added InitializeInstance function to Flow Node. It's called just after creating the node instance while initializing the Flow Asset instance. This happens before executing the graph, only called during gameplay. (proposed by sturcotte06)
* Implemented IsDataValid function in the UFlowAsset, so it would return validation result of Flow Nodes. (submitted by sturcotte06)
* Exposed methods to get active Flows and Flow Nodes. It allows for creating custom debug UI.
* Fixed. Changing inputs/outputs of the Flow Node blueprint isn't reflected in opened Flow Graphs.
* Fixed. Optimized obtaining Flow Node blueprints by editor's Palette.

## Flow Component
* Flow Components marked as blueprintable, so people could extend it freely.
* Exposed Flow Subsystem functions and delegates to blueprints. This exposes obtaining references to actors in the world containing Flow Component with valid Identity Tag.
* Added methods for adding/removing Identity Tags (in Flow Component) during gameplay. These methods update the Flow Component Registry in Flow Subsystem.

## Generic multiplayer support - entirely new!
This set of changes attempts to provide generic support for networked projects, in order to minimize the need to modify the plugin's code. It's tricky to figure out what this generic behavior should be. Great thanks to developers know as sturcotte06 and dean which helped to clarify that. 
* By default, Flow Subsystem is created on clients. This allows to access the Flow Component registry - an optimized way to find "event actors" in the world. It's also possible to instantiate client-only Flow Graphs. You can disable Flow Subsystem on clients by changing bCreateFlowSubsystemOnClients flag in Flow Settings (Flow section in Project Settings).
* By default, Flow asset assigned to the world (via World Settings) isn't instantiated on clients. This kind of Flow usually contains gameplay-critical logic, which should exist only on the server. If you need to call some code there on the client, I would recommend handling it inside a specific Flow Node. However, you can override that logic and allow for instantiating this Flow asset on clients. All you need is to create your own World Settings class and assign it to the project instead of AFlowWorldSettings
* Added generic support for replicating State Tags in Flow Component. This way designers can script custom multiplayer logic in their actors. (#8) - todo!

## Root Flow
* Added generic method to start/finish Root Flow from the Flow Component, so it's possible to reduce boilerplate code in actor classes.
* You can now specify on Flow Component, should it start RootFlow on BeginPlay? If not, you can freely script when it would be started.
* You can now specify on Flow Component, under which Net Mode would be allowed to start RootFlow? Single-player only (Standalone), Server-only, Authority (both single-player and server), Client-only, Any Mode.
* Flow Toolbar (available above the main editor viewport) isn't tied to AFlowWorldSettings class anymore. It assigns Flow Asset to Flow Component added AFlowWorldSettings. So toolbar will now work with any World Settings class, as long as it contains Flow Component.
* Owner of the Root Flow instance is now passed to all dependent Flow Asset instances. Makes it possible to obtain a reference to the Root Flow owner. By default is Flow Component from the Flow World Settings actor, but it might any other object that created Root Flow. i.e Player Controller. (submitted by sturcotte06)

## Serialization out of the box - entirely new!
* Initial support for loading/saving instanced Flow Graphs. (#15) - todo!

## Fixes
* Fixed Clang compilation. Fixed compilation with unity disabled. (submitted by sturcotte06)
* Fixed a few compilation issues. (submitted by moadib)
* Solved filename conflicts with Dungeon Architect plugin which caused compilation errors. Make sure you updated the Dungeon Architect plugin to the latest version.
* Removed links to the Flow discord server in plugin's SupportURL and ReadMe.

## API changes
* If you changed anything in the Flow Editor settings, you need to perform a manual fixup. This class has been renamed to the FlowGraphSettings (as part of fixing filename conflict with Dungeon Architect). You need to edit your DefaultEditor.ini and change the old section name "[/Script/FlowEditor.FlowEditorSettings]" to "[/Script/FlowEditor.FlowGraphSettings]".
* Two delegates in Flow Subystem became dynamic (exposed to blueprint): OnComponentRegistered and OnComponentUnregistered. You might need to add UFUNCTION() above your methods bound to these delegates in C++.
* GetComponents method in Flow Subsystem now returns TSet instead of TArray. Actually, there was no advantage of using TArray here, since we can't rely on the order of elements returned from the component registry.
* TemplateAsset property in FlowAsset is now private. Use GetTemplateAsset method, if you need to access it.
* Removed FlowAsset argument from UFlowSubsystem::FinishRootFlow method, it was redundant.