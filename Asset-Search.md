Searching inside Flow Assets is available since version 1.3. 

It's based on the engine plugin added in UE 4.26. The plugin is marked as beta, probably because of the search performance.

It requires trivial changes in the engine code, so it's not available in launcher engine builds. However, most of the changes have been accepted by Epic, so Asset Search will be active in launcher builds since UE 5.1.
* [Added ASSETSEARCH_API to Asset Indexer classes](https://github.com/EpicGames/UnrealEngine/pull/9070)
* [Fixed Asset Search indexing for FSoftObjectPtr representing references to non-assets (i.e. AActor instances)](https://github.com/EpicGames/UnrealEngine/pull/9175)

Not yet approved pull requests
* [Added IgnoredClasses to Asset Search settings ](https://github.com/EpicGames/UnrealEngine/pull/9332)

# Unlocking feature
You can easily unlock this feature prior to UE 5.1, if you're compiling the engine from the source.
- Merge the aforementioned pull requests.
- Open `FFlowAssetIndexer` class, simply uncomment it.
- Go to `FFlowEditorModule::RegisterAssetIndexers` body and uncomment line registering that indexer class.

# Using feature
- Make sure the `Asset Search` plugin is enabled in your project.
- Open `Search` tab. You can do this via `Tools` menu in UE5, or `Window` menu in UE4.
- If you never used this Search yet, check the status of "missing indexes assets" in the bottom right corner. Click it, and it gonna index all assets supported by the Asset Search. It can take many minutes, depending on your project size.
- Wait until indexing finishes and the status in the bottom left corner is `Ready` again.

# Limiting indexing by asset type
If you merged my last PR from the list above, you can exclude specific asset types from Asset Search indexing. Either on the project level (via Project Settings) or user level (Editor Preferences).
Simply add object types to the `IgnoredClasses` list in either of these `Search` settings.

Here's the list of asset types supported out-of-box, hardcoded in the engine's code.
![image](https://user-images.githubusercontent.com/5065057/175774889-bf4b3ed4-ba6b-47e2-af17-10320e3da8c1.png)

Copy-pasting this list would result in ignoring all almost asset types supported out-of-box. Couldn't only add `UDataAsset` since it's an abstract class.

`(Class'"/Script/Engine.DataTable"',Class'"/Script/Engine.CurveTable"',Class'"/Script/Engine.Blueprint"',Class'"/Script/UMGEditor.WidgetBlueprint"',Class'"/Script/Engine.DialogueWave"',Class'"/Script/Engine.World"',Class'"/Script/Engine.Actor"',Class'"/Script/Engine.SoundCue"',Class'"/Script/Engine.Material"',Class'"/Script/Engine.MaterialFunction"',Class'"/Script/Engine.MaterialParameterCollection"',Class'"/Script/Engine.MaterialInstanceConstant"',Class'"/Script/Engine.MaterialInstanceDynamic"')`