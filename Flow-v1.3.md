This is the upcoming release. This page is updated regularly, after pushing changes to the repository.
Check [board for all planned tasks](https://github.com/MothCocoon/FlowGraph/projects/1).

This release includes pull requests from the community: [no one yet]

## New: Asset Search
* Implemented Asset Search for Flow Assets. It's now possible to use properties of Flow Assets and Flow Nodes. Sadly, it requires engine modification in engine versions prior to UE 5.1. See this [short documentation](https://github.com/MothCocoon/FlowGraph/wiki/Asset-Search).

## SaveGame support
* Fixed case where restoring Root Flow from the save might not work, if we were loading the game without changing or reloading the world.
* Added throwing a permanent onscreen error if Flow Component starting Root Flow has no Identity Tag assigned. This is important, as it would break loading SaveGame for this component.

## Fixes
* Prevented crash if `SubGraph` node would try to instantiate the same Flow Asset as the asset containing this `SubGraph` node. Such an option is still disabled by default, so we could avoid triggering an accidental infinite loop. Users can remove this limitation by checking the `bCanInstanceIdenticalAsset` flag on the specific `SubGraph` nodes.
* Fixed issue where clicking the `Add Pin` button on the node would add Input pin instead of the Output pin. It was happening if adding both Input and Output pins have been enabled on the given node class.



