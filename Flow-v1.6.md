This is the upcoming release. This page is updated regularly, after pushing changes to the repository.

This release includes pull requests from the community: DoubleDeez, IllusiveS (Patryk Wysocki), InfiniteAutomaton (Mark Price), LindyHopperGT, sergeypdev, Soraphis, VintageDeveloper.

## Flow Asset
* Added Graph Alignment feature known from blueprints. (submitted by VintageDeveloper)
* Change the C++ protection level of remaining runtime methods from private to protected.
* Fixed crash when doing a diff of a Flow Graph vs Perforce. (submitted by InfiniteAutomaton), DoubleDeez
* Fixed incorrect `MustImplement` paths. (submitted by DoubleDeez)
* Fixed Palette does not indent headers for sub-categories. (submitted by Soraphis)
* Fixed: Reroute node does not format correctly when going in reverse. (submitted by VintageDeveloper)
* `bHighlightInputWiresOfSelectedNodes` set to True by default in the Flow Graph Editor Settings. (submitted by VintageDeveloper)

## Flow Node
* Exposed the `CanFinishGraph` and `Finish` methods as public C++ methods.
* Exposed `SetGuid` and `GetGuid` methods to blueprints.
* Add `EFlowNodeDoubleClickTarget::PrimaryAssetOrNodeDefinition` to support opening the Asset and falling back to opening the Node Class if the node doesn't have an asset. (submitted by DoubleDeez)
* Exposing gameplay tag `Match Type` on the `NotifyActor` node. (submitted by IllusiveS)
* Allow optional hot reload for native Flow Nodes. (submitted by sergeypdev) 
* Fixed a bug in `CallOwnerFunction` where it would not bind correctly. (submitted by LindyHopperGT)
* Fixed a bug where flow nodes were in the palette, even in inaccessible plugins (now the Flow Node palette respects plugin access rules). (submitted by LindyHopperGT)
* Added expanded `CustomOutput` access. (submitted by LindyHopperGT)
* Clarified editor-accessible vs. runtime-accessible information for custom in/outputs. (submitted by LindyHopperGT)

## Flow Component
* Split out some functionality for `Flow Subsystem` registration to be called separately (to support our object pooling model). (submitted by LindyHopperGT)

## Misc
* Non-unity mode build fixes. (submitted by InfiniteAutomaton)