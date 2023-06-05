This is the upcoming release. This page is updated regularly, after pushing changes to the repository.

This release includes pull requests from the community:  LindyHopperGT (Greg Taylor), soraphis.

## Editor
* Added the `Asset Defaults` button to the Flow Asset toolbar. (contributed by LindyHopperGT)

## Flow Node
* Added the `DeinitializeInstance` method called on all Flow Nodes in the graph from `UFlowAsset::DeinitializeInstance`. (contributed by LindyHopperGT)

## Flow Asset
* Calling `CustomOutput` on the Root Flow instance now attempts to call an event on the owning Flow Component. Event it's called `OnTriggerRootFlowOutputEvent`, and it's available in the blueprint version. (contributed by LindyHopperGT)
* Improved `UFlowAsset::GetDefaultEntryNode` so it returns also an unconnected Start Node if a connected one hadn't been found. (contributed by LindyHopperGT)
* Added `HasStartedFlow` method returning True, if any node recorded a pin activation. (contributed by LindyHopperGT)
* Exposed `GetNodesInExecutionOrder` method to blueprints.

## SaveGame support
* `UFlowSubsystem::AbortActiveFlows` is now a blueprintable function. (contributed by soraphis)