- set the value of **Automated Setup** to *false* at *Project Settings/yasirkula/Texture Ops*
- build your project
- insert `-framework MobileCoreServices -framework ImageIO` to the **Other Linker Flags** of *Unity-iPhone Target* (and *UnityFramework Target* on Unity 2019.3 or newer):

![OtherLinkerFlags](https://github.com/yasirkula/UnityTextureOps/blob/master/.github/screenshots//2.png)