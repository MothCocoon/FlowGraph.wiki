This is the upcoming release. This page is updated regularly, after pushing changes to the repository.

This release includes pull requests from the community: Drakynfly (Guy Lundvall), eddieataberk (Eddie Ataberk), growlitheharpo (James Keats), LindyHopperGT (Greg Taylor), soraphis, twevs.

## Editor
* Added the `Asset Defaults` button to the Flow Asset toolbar. (contributed by LindyHopperGT)
* Added hyperlink allowing to open class of the given Flow Asset. Works the same as with blueprints. It's helpful when subclassing `UFlowAsset`. (contributed by Drakynfly)
* Fixed `JumpToInnerObject` not working when SearchTree provides the GraphNode itself. (contributed by growlitheharpo)

## Flow Node
* Added the `DeinitializeInstance` method called on all Flow Nodes in the graph from `UFlowAsset::DeinitializeInstance`. (contributed by LindyHopperGT)
* Exposed the `GetConnectedNodes` method to blueprints. (contributed by eddieataberk)

## Specific Flow Nodes
* `Play Level Sequence` - added Pause and Resume input pins. (contributed by twevs)

## Flow Asset
* Calling `CustomOutput` on the Root Flow instance now attempts to call an event on the owning Flow Component. Event it's called `OnTriggerRootFlowOutputEvent`, and it's available in the blueprint version. (contributed by LindyHopperGT)
* Improved `UFlowAsset::GetDefaultEntryNode` so it returns also an unconnected Start Node if a connected one hadn't been found. (contributed by LindyHopperGT)
* Added `HasStartedFlow` method returning True, if any node recorded a pin activation. (contributed by LindyHopperGT)
* Exposed the `GetNodesInExecutionOrder` method to blueprints.

## SaveGame support
* `UFlowSubsystem::AbortActiveFlows` is now a blueprintable function. (contributed by soraphis)