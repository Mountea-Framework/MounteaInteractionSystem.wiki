# 1. Download the Plugin
## Marketplace
If you have already the plugin claimed, simply select the plugin and install it to the Engine version you are working with. Marketplace release always supports the last three major releases according to [Epic Games policies](https://www.unrealengine.com/en-US/marketplace-guidelines?sessionInvalidated=true#263d).

If you don't see your Engine version listed on the Marketplace, you can always download the GitHub release.

## GitHub release
If you feel experimental or simply need an older project to work with, the GitHub release page got you covered. All releases are listed [HERE](https://github.com/Mountea-Framework/ActorInteractionPlugin/releases). 

There are always two versions:
* ActorInteractionPlugin
* ActorInteractionPlugin_Binaries

The _Binaries_ version skips the code build when opening the project and is recommended for Blueprint-based projects.

***
# 2. Instal the Plugin
## Marketplace
Epic Games Launcher does the job for you, so you can continue to another chapter.

## GitHub
With the GitHub release, there are two ways to install the plugin. Both have their advantages and disadvantages.

### Game Folder
If you instal the plugin in Game Folder, this plugin will be available for this specific project only. If you are using the Blueprint project, it might require creating a dummy C++ class for packaging.

Installation to Game Folder requires you to drop the plugin into: `...`/`ProjectFolder`/`Plugins`

If you have no `Plugins` folder, simply create a new one.

### Engine Folder
If you instal the plugin in Engine Folder, this plugin will be available to all projects using this Version! With Engine Folder you shouldn't need to create a dummy C++ class for packaging.

Installation to Engine Folder requires you to drop the plugin into: `...`/`EngineFolder`/`EngineVersionFolder`/`Engine`/`Plugins`/

Engine is usually installed in: `C:`/`Users`/`{user}`/`UnrealEngine`/`{engine_version}`

***
# 3. Enable the Plugin
## Marketplace
If you are opening the project for the first time, you need to enable the plugin in `Edit`/`Plugins`/`Mountea Framework`

![image](https://user-images.githubusercontent.com/37410226/219002944-7f3baaec-5b25-4ad2-bc50-812db0c8b480.png)
![image](https://user-images.githubusercontent.com/37410226/219003180-ea75f536-2039-4c2e-bca9-89ce2aaa1c26.png)


It will ask you to restart your Editor.

## GitHub
If you are using the GitHub release, the plugin should be installed by default. If not, you need to enable the plugin in `Edit`/`Plugins`/`Mountea Framework`

It will ask you to restart your Editor.

***
# 4. Open the Project
If you are opening the project for the first time, you will be greeted by a `Welcome Screen`. This popup window shows:
* If you open the project for the first time
* If a new version is released

`Welcome Screen` contains useful links as well as full **Changelog**, so you can see what version with what features.

❗ `Welcome Screen` requests those data from GitHub page, so if you have no access to the internet, this popup will not show any Changelog information ❗

![image](https://user-images.githubusercontent.com/37410226/219003501-a0f72d3a-4537-4bbc-bea6-272191a67b78.png)
