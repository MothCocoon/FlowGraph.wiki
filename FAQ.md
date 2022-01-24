### Is it possible to have a Flow Graph independent from the world?
Yes, it's a common use case, i.e. if you want to have a global "meta-quest" (controlling game's story) or graph tracking achievements. You can create a Flow Asset instance from anywhere in the game by calling `UFlowSubsystem::StartRootFlow`.

![image](https://user-images.githubusercontent.com/5065057/150850841-3827e785-dd71-4c08-9ab7-aa1a94631052.png)