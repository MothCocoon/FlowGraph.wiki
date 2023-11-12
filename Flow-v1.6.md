This is the upcoming release. This page is updated regularly, after pushing changes to the repository.

This release includes pull requests from the community: DoubleDeez, IllusiveS (Patryk Wysocki), InfiniteAutomaton (Mark Price).

## Flow Asset
* Change the C++ protection level of remaining runtime methods from private to protected.
* Fixed crash when doing a diff of a Flow Graph vs Perforce. (submitted by InfiniteAutomaton), DoubleDeez
* Fix incorrect `MustImplement` paths. (submitted by DoubleDeez)

## Flow Node
* Exposed the `CanFinishGraph` and `Finish` methods as public C++ methods.
* Add `EFlowNodeDoubleClickTarget::PrimaryAssetOrNodeDefinition` to support opening the Asset and falling back to opening the Node Class if the node doesn't have an asset. (submitted by DoubleDeez)
* Exposing gameplay tag `Match Type` on the `NotifyActor` node. (submitted by IllusiveS)

## Misc
* Non-unity mode build fixes. (submitted by InfiniteAutomaton)