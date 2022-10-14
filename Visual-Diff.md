Visual Diff on Flow Asset is available since version 1.3.

It requires trivial changes in the engine code, so it's not available in launcher engine builds yet.
* [Adding KISMET_API allows creating visual Diff for custom node graph editors!](https://github.com/EpicGames/UnrealEngine/pull/9659)

# Unlocking feature
You can unlock this feature if you're compiling the UE 5.1 from the source.
* Merge the aforementioned pull request.
* Change the value of `ENABLE_FLOW_DIFF` preprocessor macro to 1.

It's probably possible to enable this for 5.0, but you'd need also backport this engine change
* [ [Feature] Blueprints - Extract Details View of BP Diff tool and set the Fidd Override for UDataAsset types for this tool](https://github.com/EpicGames/UnrealEngine/commit/64f957e8cb20e99f38cbe51b57ff522717d59850#diff-27e98b4fd3468e1c7d2d8015ba9dde2ce68cbec6afdfc438ce04be23572def5e)

![image](https://user-images.githubusercontent.com/5065057/195710806-97f131e8-383c-4497-a0ab-c8a86e13967b.png)
 