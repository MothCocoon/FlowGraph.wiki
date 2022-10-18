Visual Diff on Flow Asset is available since version 1.3. It's gonna be enabled in launcher builds since UE 5.1 Preview 3.

It requires trivial changes in the engine code, so it's not available in launcher engine builds prior to 5.1 Preview 3. Epic engineer accepted this pull request in that engine version.
* [Adding KISMET_API allows creating visual Diff for custom node graph editors!](https://github.com/EpicGames/UnrealEngine/pull/9659)

![image](https://user-images.githubusercontent.com/5065057/195710806-97f131e8-383c-4497-a0ab-c8a86e13967b.png)

# Unlocking feature
You can unlock this feature if you're compiling the UE 5.1 from the source.
* Merge the aforementioned pull request.
* Change the value of `ENABLE_FLOW_DIFF` preprocessor macro to 1.

If you'd like to have this feature in UE 5.0, there's much more work... You have to backport engine changes from 5.1.
* At least apply this one, then pull request mentioned above [ [Feature] Blueprints - Extract Details View of BP Diff tool and set the Fidd Override for UDataAsset types for this tool](https://github.com/EpicGames/UnrealEngine/commit/64f957e8cb20e99f38cbe51b57ff522717d59850#diff-27e98b4fd3468e1c7d2d8015ba9dde2ce68cbec6afdfc438ce04be23572def5e)
* Visual Diff in 5.0 doesn't look as good as in 5.1. I guess this change might help, but I didn't test it: [[BugFix] BP_Diff data flow changes ](https://github.com/EpicGames/UnrealEngine/commit/539dabc56e5a19376a6523bfa2c335aef2a64f4f#diff-7b09cc68c4a28f4d051e3d545630d134f75f91d5431e9283177edfe4d006b95e)
 