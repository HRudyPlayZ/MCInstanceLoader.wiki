## How does this work? Why did you chose to rename the zip file?
The MCInstance file is basically a `zip` file with a specific organization. Whenever the game starts, the
mod will try to extract it to a temporary folder, it will then download every file added in the [resources.packconfig](https://github.com/HRudyPlayZ/MCInstanceLoader/wiki/Downloading-files#creating-the-resourcespackconfig) file (if it exists),
and store them in the `overrides` folder while respecting the given destination path. After that, it will then
move and merge the content of the overrides folder with the minecraft root folder (usually `.minecraft`).

The `.mcinstance` file gets disabled (renamed to .disabled or deleted, depending on your config) after a succesful install so the game can safely ignore it on the next launch.

I chose to change the file extension to be `.mcinstance` in order to allow a potential use with 3rd party launchers in the future. Using a custom extension can allow operating systems such as Windows or Linux to open `mcinstance` files in a specific launcher, so users would be able to double-click the file and it immediately would gets installed in their preferred  app of choice.

## Basic layout of the file
 
Creating an `mcinstance` file is very easy. Just create a password-less (non-encrypted) zip file, and rename it to `pack.mcinstance` (the `pack` name is necessary for the mod to recognize the MCInstance.), you can then use your favorite zip file manager to open the file and edit it afterwards. For the mod to work, you should put this file inside `config/mcinstanceloader` so it ends up being `config/mcinstanceloader/pack.mcinstance`.

The `MCInstance`'s file structure itself is pretty simple:
```
|__ metadata.packconfig
|__ OPTIONAL: resources.packconfig
|__ OPTIONAL: overrides
    |__ mods
    |__ config
    |__ options.txt
    |__ ...
```


## Adding files to the overrides folder
As said multiple times before, you can put any files you want and it will get copied to the root `minecraft` folder.
Basically, just copy the files you want to the MCInstance's `overrides` folder, and respect the file structure you would normally use in the `.minecraft` folder.

Most folders will automatically get replaced, deleting all the existing content that was previously there. That's why there's the `carryover` feature in place for users to use. Some folders, like the `mods`, `config`, `saves` and `carryover` folders, are defined to only be able to merge content, so existing files won't be deleted unless there's already a file with the same name present.

**NOTE:** It is possible to overwrite existing mod files, even if they're already loaded by Forge. This works as expected and correclty overwrites files. However, keep in mind that replacing a loaded `jar` file with a different one that doesn't have the same classes (different mod or an older version of it for example) may lead to Forge automatically crashing after the installation is complete, as the files the game tries to load could not be found anymore. This is a minor issue, but doing so will probably prevent the GUI from happening. This isn't something i can fix on my end.

I would recommend users to delete their `mods` folder before doing any modpack update to prevent this. It should not matter as user-added mods should go in the `carryover` folder anyways.


## Adding files to download
You can easily add files to download (so files not bundled with your `MCInstance` file, but that can be downloaded from the internet) by checking the [Downloading files](https://github.com/HRudyPlayZ/MCInstanceLoader/wiki/Downloading-files) page.


## Adding metadata to your file
You can, and should add metadata to your `mcinstance` file. Sure, the mod doesn't use it as of now, but a third party launcher may use it at some point to provide more info for your pack.
Doing so is pretty easy, just create a [packconfig](https://github.com/HRudyPlayZ/MCInstanceLoader/wiki/The-packconfig-format) file, and name it `metadata.packconfig`, then place it in the file's root and just copy and fill out this template:

```ini
[file]
formatVersion = 1 # Don't change this for now, only do if there's a significant format update in the future.

[modloader]
type = forge
version = [Your forge version, ex: 1614]
minecraftVersion = [Your Minecraft version, ex: 1.7.10]

[pack]
name = [Your pack name]
author = [Your name]
description = [A short description, only on one line]
version = [Your pack version]
```