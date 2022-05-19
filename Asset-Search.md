Searching inside Flow Assets is available since version 1.3. 

It's based on the engine plugin added in UE 4.26. The plugin is marked as beta, probably because of the search performance.

It requires trivial changes in the engine code, so it's not available in launcher engine builds. However, both changes have been accepted by Epic, so Asset Search will be active in launcher builds since UE 5.1.
* [Added ASSETSEARCH_API to Asset Indexer classes](https://github.com/EpicGames/UnrealEngine/pull/9070)
* [Fixed Asset Search indexing for FSoftObjectPtr representing references to non-assets (i.e. AActor instances)](https://github.com/EpicGames/UnrealEngine/pull/9175)

# Unlocking feature
You can easily unlock this feature prior to UE 5.1, if you're compiling the engine from the source.
- Merge the aforementioned pull requests.
- Open `FFlowAssetIndexer` class, simply uncomment it.
- Go to `FFlowEditorModule::RegisterAssetIndexers` body and uncomment line registering that indexer class.

# Using feature
- Make sure the `Asset Search` plugin is enabled in your project.
- Open `Search` tab. You can do this via `Tools` menu in UE5, or `Window` menu in UE4.
- If you never used this Search yet, check the status of "missing indexes assets" in the bottom right corner. Click it, it gonna index all assets supported by the Asset Search. It can take many minutes, depending on your project size.
- Wait until indexing finishes and the status in the bottom left corner is `Ready` again.