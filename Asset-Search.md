Feature available since version 1.3. It requires UE 5.1 if you'd like to use it without modifying the engine.

It's based on the engine plugin added in UE 4.26. The plugin is marked as beta, probably because of the search performance.

## Using the feature
- Make sure the `Asset Search` plugin is enabled in your project.
- Open the `Search` tab. You can do this via the `Tools` menu in UE5, or the `Window` menu in UE4.
- If you never used this Search yet, check the status of "missing indexes assets" in the bottom right corner. Click it, and it gonna index all assets supported by the Asset Search. It can take many minutes, depending on your project size.
- Wait until indexing finishes and the status in the bottom left corner is `Ready` again.

## Limiting Search by asset type
If you merged my last PR from the list above, you can exclude specific asset types from Asset Search indexing. Either on the project level (via Project Settings) or user level (Editor Preferences).
Simply configure Search Roles.

Here's the list of asset types supported out-of-box, hardcoded in the engine's code. (as of UE 5.0)
![image](https://user-images.githubusercontent.com/5065057/175774889-bf4b3ed4-ba6b-47e2-af17-10320e3da8c1.png)

## Not yet approved pull requests.
* [Added Search Roles to Asset Search settings as a huge time-saver](https://github.com/EpicGames/UnrealEngine/pull/9332)
* [Jump from Asset Search result to the node in any graph editor!](https://github.com/EpicGames/UnrealEngine/pull/9882) - set the `ENABLE_JUMP_TO_INNER_OBJECT` value to 1 after integrating this change.
* [Asset Search: added option to run search on single asset, with Search Browser opened as asset editor tab](https://github.com/EpicGames/UnrealEngine/pull/9943)

## Unlocking feature prior to UE 5.1
You can unlock this feature in older engine versions if you're compiling the engine from the source.
* Merge these pull requests (accepted in UE 5.1)
  * [Added ASSETSEARCH_API to Asset Indexer classes](https://github.com/EpicGames/UnrealEngine/pull/9070)
  * [Fixed Asset Search indexing for FSoftObjectPtr representing references to non-assets (i.e. AActor instances)](https://github.com/EpicGames/UnrealEngine/pull/9175)
* Change the value of `ENABLE_FLOW_SEARCH` preprocessor macro to 1.