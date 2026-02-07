This is the upcoming release. This page is updated regularly after changes are pushed to the repository.

This release includes pull requests from the community: ameaninglessname, bohdon (Bohdon Sayre), Danamarik, DemonViglu, GreggoryAddison-AntiHeroGameStudio (Greggory Addison), gregorhcs (Gregor Sönnichsen), LindyHopperGT (from Riot Games), Maksym Kapelianovych, Numblaze, SilentGodot (Mor Ohana).

This is the first release for UE 5.7, and the last for UE 5.5.

# Flow plugin is now DISABLED by default
Change suggested Riot Games, but the idea isn't new. This plugin tends to be part of the codebase shared between projects in studios. In that case, it is desired to have this plugin as part of a shared codebase or repository, but it's not desired to have the plugin enabled for every project.

The easiest way to re-enable the plugin in your project is to edit your .uproject file and add this section to the Plugins list.
``` 
{
    "Name": "Flow",
    "Enabled": true
},
```

# Flow Asset
* Added `UFlowAsset::GatherNodesConnectedToAllInputs` helper function. (contributed by Riot Games)
* Made `UFlowAsset::IsBoundToWorld()` const. (contributed by gregorhcs)
* Removed the old way of injecting own Main Menu items into the Flow Asset editor, by using `FExtensibilityManager`. The deprecation message tells the programmer how exactly the code should be updated.

## Flow Subsystem
* Exposed `UFlowSubsystem` runtime state fields to subclasses. (contributed by gregorhcs)

# Flow Node
* Added a virtual method to allow saving non-executing flow nodes. (contributed by Riot Games)
* Added an `IsFinishedState()` classifier function for `EFlowNodeState`, to error-proof checking node state for "finished" states. (contributed by Riot Games)
* Added `GetRandomSeed()` function to UFlowNode. The default version uses the hash from the node's GUID. This can be overridden in subclasses (which we do) to any implementation that suits the client code. (contributed by Riot Games)
* `OnNodeDoubleClicked` logic moved to the Graph Node itself, allowing for overriding the default logic.
* Updated the ForEachAddOn templates to support a parameter to control how the function should recurse into child addons (or not). (contributed by Riot Games)
* Extracted `UFlowNodeAddOn::FindOwningFlowNode()` functionality into a function. (contributed by Riot Games)
* Added `FLOW_API` to `GetFlowPinType()` functions to allow them to be called from extension plugins. (contributed by Riot Games)
* Exposed methods to `public` to enable Flow Node status display in runtime debuggers. (contributed by gregorhcs)
* Added option to tone down on-screen error messages. (contributed by gregorhcs)
* Added enum-based constructors for `FFlowDataPinResult` structs. (contributed by Riot Games)
* Renamed `FFlowNamedDataPinOutputPropertyCustomization`, which is now also used for input pins. (contributed by Riot Games)
* Fixed some Datapin result logic. (contributed by DemonViglu)
* Fixed rare crash in LogError(..) caused by invalid flow node self or owner. (contributed by gregorhcs)
* Improvements to node validation. (contributed by Numblaze)
    * Added support for node validation via Blueprints using a new `K2_ValidateNode()` function.
    * Blueprints can now log validation messages (errors, warnings, notes) using new `LogValidation` functions exposed on `UFlowNodeBase`.
    * Flow Asset Validation Logs All Severities. Before the fix, validation logged only warnings and notes if at least one error was present. After fix: UFlowAsset validation logic ensures that all node validation messages are logged, regardless of their severity
    * The node validation code has been moved from UFlowNode to UFlowNodeBase to allow validation of Flow Node AddOns.

# Specific Flow Nodes
* Added `UFlowNode_FormatText` that formats text using input pins and the FText formatting engine. (contributed by Riot Games)
* Changed the `UFlowNode_Log` to format text (a la `UFlowNode_FormatText`) to generate its logged output string. (contributed by Riot Games)
* Changed `UFlowNode_Log` to inherit from `UFlowNode_DefineProperties`, so that it can have input properties added on the instance. (contributed by Riot Games)
* Renamed `UFlowNode_DefineProperties::OutputProperties` to `NamedProperties`, so that it can be used as the super class for `UFlowNode_FormatText`. (contributed by Riot Games)
* Fixed `UFlowNode_OnNotifyFromActor` node not using identity tag match type. (contributed by SilentGodot)
* Fixed `UFlowNode_ExecuteComponent` to handle injected components correctly in validation. (contributed by Riot Games)
* Fixed `UFlowNode_ExecuteComponent` to conform to the new style of pin generation, now using ContextPins (the old method didn't work after a refactor with flow graph node reconstruction). (contributed by Riot Games)
* Updated `UFlowNode_ExecuteComponent` to allow the component to supply data pin output values. (contributed by Riot Games)

## Data Pins refactor
Benefits
* Arrays are now supported for data pins.
* Cross-conversion between like-types is supported (eg, int<->float, tag<->tag container, etc.) when connecting pins, including all standard data pin types convertible to strings (primarily for logging and dev).
* User-addable type framework. It's definitely an advanced feature, but it is possible to extend Flow via your plugin to add new data pin types.
* Less boilerplate for nodes, etc. that interact with data pins.
* "Mostly" backward compatible with the old `FFlowDataPinProperty` classes and old TryResolveDataPin functions. The data side should auto-convert your flow graph pins without hand-fixes. It "should" work with the older classes and API in blueprint and Flow Graph data-space, but you will want to convert your pin properties to the new wrapper classes `FFlowDataPinValue` and the new, unified results signature.  There's a suite of new blueprint functions to make using data pins in blueprint Flow Nodes, etc. easier. The backward compatibility support is designed to preserve authored data through the transition process, and it worked for internal Riot Games use cases. Riot intends to preserve the legacy support code for one UE minor release (~3 months) to allow projects to update.

Detailed changelog
* Incremented `UFlowGraph::GraphVersion` to 2, created a data migration function (UpgradeAllFlowNodePins).
* `FlowPinType` namespace templates for the bulk of the "Supply/Resolve" pipeline support for data pins.
* Updated standard `FFlowPinType` and `FFlowDataPinValue` subclasses to use them with the new resolve pipeline.
* Reworked FlowSchema's pin compatibility checks to be more orderly, simpler, and data-driven connectivity.
* Created policies for schema connectivity rules for the standard types.
* Updated `FFlowNamedDataPinProperty` to use `FFlowDataPinValue` as its property payload (including migrate functions from the old data).
* Updated` FlowDataPinBlueprintLibrary` with new auto-converts and functions to support data pin manipulation in blueprint.
* Updated `FlowNodeBase` with the new Resolve pathway entry points & related refactors.
* Updated `FlowNode` with the new Supply pathway entry points & related refactors.
* Updated `FlowPin` to deprecate Enum PinType and add ContainerType (for Array data pins) and PinTypeName (the replacement for PinType Enum).
* Removed overrides `TrySupplyDataPinAs...` (now replaced by general version).
* Removed `TrySupplyDataPinAs...` variants from the IFlowDataPinValueSupplierInterface (leaving only the general replacement).
* Ported `TryResolveDataPinAs...` specialized versions to use the general version internally.
* Adapted uses of `TryResolveDataPinAs...` to the general version TryResolveDataPin.
* FlowNode (and AddOn) details customizations now inherit from `TFlowDataPinValueOwnerCustomization`, which adds a RequestRebuild() for rebuilding flow node details in a way that correctly rebuilds the `FFlowDataPinValue` customizations.
* Refactored FlowAsset's automatic pin generation mechanism to be cleaner, simpler, and work with the new system.
* Details customizations for `FFlowDataPinValue` specific subclasses.
* Details customization for `IFlowDataPinValueOwnerInterface` implementers (via template).
* Added some details customization rebuild hooks into `IFlowDataPinValueOwnerInterface` to support `FFlowDataPinValue` details rebuilding.
* Updated some flow nodes to use new Resolve functions (eg, Log, DefineProperties, Start, FormatText, etc.).
* Slighly reworked `FFlowPinSubsystem` API.
* Created new test classes and assets in `FlowGraph_DataPinsTest`.

(Contributed by LindyHopperGT)

## Breakpoint debugger
* Functional improvements. (based on the changelist submitted by Maksym Kapelianovych)
    * Open the Flow Asset editor on breakpoint hit instead of just freezing.
    * Added Debug Menu allowing to enable/disable/remove all breakpoints in the graph.
    * Added initial support for filtering out inspected instances by world. This is primarily for multiplayer to separate server instances from client ones.
    * Select the correct flow asset instance, instead of the first one spawned with the same name in multiplayer.
* Functional improvements. (contributed by LindyHopperGT)
    * Debugger will stop at breakpoints instead of continuing to trigger.
    * Data Pin values are visible in the debugger as tooltips.
* Visual improvements. (submitted by Maksym Kapelianovych)
    * In the top right corner of the graph, the PIE status will be displayed, based on the selected world/instance.
    * Visual changes for breadcrumbs (added trailing delimiter, background color, max width).
    * Clicking on a breadcrumb now will focus the `SubGraph` node that created the inspected instance.
    * The button `Go to Parent` was removed from the toolbar (the same can be achieved with breadcrumbs), but the command was kept to retain the ability to use a shortcut for this action.

## Flow Search
* Updated Search UX, displays the source(s) where the search terms were found.
* Multi-asset search capability (same time or all flow assets).
* Increased number of search sources (Eg, tooltips or property values).
* Filters to control which search sources to include.
* Improved inline object, struct and subgraph search capabilities.
* Caching search metadata for each Flow Asset, for faster re-searches, updated when the asset changes.
(Contributed by LindyHopperGT)

## Misc
* Fixed an issue where breakpoint overlay brushes weren't showing properly due to deprecated code in 5.6. (contributed by Greggory Addison)
* Preventing a crash while using Ctrl + Shift + X shortcut of the `BlueprintAssist` plugin. (contributed by Numblaze)
* Exposed some methods related to `UFlowNodeBase` to other modules. It may be needed for creating custom blueprints and extending basic AddOns logic and functionality. (contributed by Danamarik)
* Non-unity build fixes. (contributed by bohdon)
* Fixed: build error when making installed build. (contributed by ameaninglessname)
