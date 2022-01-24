## How does this work? Why did you chose to rename the zip file?
The MCInstance file is basically a `zip` file with a specific format. Whenever the game starts, the
mod will try to extract it to a temporary folder, it will then download every file added in the `resources.packconfig` file (if it exists),
and put store them in the `overrides` folder while respecting the given destination path. After that, it will then
move and merge the content of this overrides folder with the minecraft root folder (usually `.minecraft`).

The file gets disabled (renamed to .disabled or deleted, depending on your config) after a succesful install so the game can safely ignore it on the next launch.

I chose to rename this zip file to end with `.mcinstance` in order to allow a potential use with 3rd party launchers in the future. Remember,
the goal of MCInstance files is to be an alternative modpack distribution format. Using a custom extension would allow operating systems such as
Windows or Linux to bind `mcinstance` files to a specific launcher, so users would be able to double-click the file and it immediately gets installed in their favorite launcher.

## Basic layout of the file
 
Creating an `mcinstance` file is easy, just create a password-less (non-encrypted) zip file, and rename it to `pack.mcinstance`, you can then use your favorite zip file manager to open the file and edit it afterwards. For the mod to work, you should put this file inside `config/mcinstanceloader` so it ends up being `config/mcinstanceloader/pack.mcinstance`.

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
Basically, just copy the files you want to the MCInstance's `overrides` folder, and respect the file structure you would normally use with the `.minecraft` folder.

Most folders will automatically get replaced, deleting all the existing content that was there. That's why there's the `carryover` feature in place for users as well. Some folders, like the `mods`, `config`, `saves` and `carryover` folders, are defined to only be able to merge content, so existing files won't be deleted unless there's already a file with the same name present.

**NOTE:** It is possible to overwrite existing mod files, even if they're already loaded by Forge. This works as expected, however, keep in mind that replacing a loaded `jar` file with a different one that doesn't have the same classes (different mod or version) may lead to Forge automatically crashing after the installation is complete, as the class files the game tries to load could not be found anymore. This is a minor issue, but doing so will probably prevent the GUI from happening. This isn't something i can fix on my end.

I would recommend users to delete their mods folder before doing any modpack update to prevent this. It should not matter as user-added mods should go in the `carryover` folder anyways.

## Adding metadata to your file
You can, and should add metadata to your `mcinstance` file. Sure, the mod doesn't use it as of now, but a third party launcher may use it at some point to provide more info for your pack.
Doing so is pretty easy, just create a `.packconfig` file, and name it `metadata.packconfig`, then place it in the file's root and just copy and fill out this template:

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