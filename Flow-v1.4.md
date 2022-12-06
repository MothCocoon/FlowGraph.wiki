This is the upcoming release. This page is updated regularly, after pushing changes to the repository.

This release includes pull requests from the community: ArseniyZvezda (Arseniy Zvezda), lfowles (Landon Fowles), michalmocarskiintermarum (Michał Mocarski).  

## Upgrade notes
Do not update directly from version 1.0 to this version. Important fixups of deprecated properties have been removed in this version.

## Editor
* `Refresh Asset` command now also recreates `UFlowGraphNode` instances if a given `UFlowNode` now has a different `UFlowGraphNode` assigned. Only applicable to C++ classes, as blueprint nodes cannot have custom `UFlowGraphNode. (reworked pull request by ArseniyZvezda)

## Runtime
* (UE 5.1+) Fixed applying `FMovieSceneSequencePlaybackSettings` while creating `UFlowLevelSequencePlayer`. (submitted by michalmocarskiintermarum)
* Fixed: Component Observer may continue triggering outputs if the last component triggered a finish during `UFlowNode_ComponentObserver::StartObserving`. (fix proposed by lfowles)
* Added `LogMessage` method to `UFlowNode` which construct the message in the same way as `LogError`, including a full path to a given node.
* Added log message while node executes in `Disabled` or `PassThrough` mode.
* Fixed: `UFlowNode::LogError` doesn't execute its logic in Shipping builds anymore.
