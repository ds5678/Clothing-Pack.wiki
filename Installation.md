# Contents

This mod consists of 
- one DLL ("Clothing-Pack.dll") implementing the game logic
- one Unity AssetBundle ("clothing-pack.unity3d") containing the models and other assets.

All files are provided as one zip file ("Clothing-Pack-[version].zip"), containing the right files in the right structure. That zip only needs to be extracted into the "mods" folder.

"Clothing-Pack-with-dependencies-[version].zip" contains everything from the zip file above, plus all of the mods Clothing-Pack depends on in the correct version.

The current version of both zip files can always be found under [Releases](https://github.com/ds5678/Clothing-Pack/releases/latest)
> Do not move any files after extracting them!

# Mod Loader

Using this mod requires the [Mod Loader](https://github.com/zeobviouslyfakeacc/ModLoaderInstaller) for injection into the game.<br/>
Install it according to its instructions before installing this mod.

> ### Note:
> If you need help with this step, try this [tutorial](https://github.com/ds5678/ModComponent/wiki/Installing-Mod-Loader)

# Prerequisites
> ### Note:
> If you are installing "Clothing-Pack-with-dependencies" you don't need to install these prerequistes and can skip this step.

This mod uses other infrastructure mods for proper integration. These need to be installed as well.
- AssetLoader, [version 1.0.3](https://github.com/ds5678/AssetLoader/releases/tag/1.0.3)
- ModComponent, [version 1.3.0](https://github.com/ds5678/ModComponent/releases/tag/1.3.0)

### DeveloperConsole
If you want / need to spawn any item from this pack manually, you will also want [DeveloperConsole](https://github.com/FINDarkside/TLD-Developer-Console), but this is not a strict requirement.

# Installation

* Copy "Clothing-Pack-[version].zip" or "Clothing-Pack-with-dependencies-[version].zip" into the "mods" folder
* Unpack the zip file into this folder.
* Delete the zip file.

When done, your "mods" folder should contain this

    MODS
    |   AssetLoader.dll
    |   ModComponentAPI.dll
    |   ModComponentMapper.dll
    |   
    \---auto-mapped
        \---Clothing-Pack
                Clothing-Pack.dll
                clothing-pack.unity3d

> ### Note:
> If you need more help finding the right files and folders to copy them to, try this [tutorial](https://github.com/ds5678/ModComponent/wiki/Installing-a-Mod).