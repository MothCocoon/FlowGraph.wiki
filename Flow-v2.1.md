This is the upcoming release. This page is updated regularly, after pushing changes to the repository.

This release includes pull requests from the community: 39M (Nil), Ryan DowlingSoka, Soraphis

This is the first release for UE 5.6.

## Flow Node
* `UFlowNode::TriggerOutput` won't execute its logic if a given node is deactivated. (contributed by 39M)
* Fixed `UFlowNode::Branch` never deactivating after checking its condition. (fix suggested by Geckostya)

## Flow Component
* Added `TriggerRootFlowCustomInput` method. (contributed by Soraphis)
* Renamed methods related to Custom Output events, now called `BP_OnRootFlowCustomEvent` and `OnRootFlowCustomEvent`.