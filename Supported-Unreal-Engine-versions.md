If you're willing to compile plugins yourself, you can use it with any engine version you want. The only limitation is that plugins utilize [Programming Subystems](https://docs.unrealengine.com/4.27/en-US/ProgrammingAndScripting/Subsystems/) introduced with UE 4.22.

GitHub repository contains branches even for yet-unreleased engine versions. However, pre-compiled plugin releases are only possible for Unreal Engine versions released via the EGS launcher. The list below lets you know which engine version is supported for a given Flow Graph version.

The upcoming release is [version 1.2](https://github.com/MothCocoon/FlowGraph/wiki/Flow-v1.2).

# UE5
* UE 5.0: planning to push a quick plugin release just after UE 5.0 release
* UE5 EA: v1.1+, although it gonna be supported only until the first 5.0 Preview arrives

# UE4
* UE 4.27: v1.1+
* UE 4.26: v1.0+
* UE 4.25: v1.0, v1.1. Probably not supported in next releases, as the new major feature [#15 (Implement Asset Search for Flow assets/nodes)](https://github.com/MothCocoon/FlowGraph/issues/15) might require 4.26. 
* UE 4.24: up to v1.1
* UE 4.23: up to v1.1
* UE 4.22: up to v1.1

Older engine versions got abandoned when supporting given versions become too much hassle. It's usually caused by engine changes related to the writing editor module. And some new features require a recent engine version, can't go around that.

# GitHub UE5 branches
There are currently 2 supported UE5 branches.
* [ue5-early-access](https://github.com/MothCocoon/FlowGraph/tree/ue5-early-access) - Compiles against UE5 Early Access available from the Epic launcher. Used to create pre-compiled plugin release.
* [5.0](https://github.com/MothCocoon/FlowGraph/tree/5.0) - Compiles against 5.0 branch, yet unreleased engine version. It's updated every few weeks in random moments, so can't guarantee it works all the time as there are a lot of changes on the engine's 5.0 branch every day.