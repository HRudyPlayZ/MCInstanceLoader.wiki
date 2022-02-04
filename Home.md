Welcome to the `MCInstance Loader` wiki!

Please take the time to read every page and the [README](https://github.com/HRudyPlayZ/MCInstanceLoader/blob/main/README.md) file to better understand
this mod's feature set.

## Getting started
Getting started using `MCInstance Loader` is fairly easy:

Just create a new [MCInstance](https://github.com/HRudyPlayZ/MCInstanceLoader/wiki/The-MCInstance-file) file,
and name it `pack.mcinstance` then place it inside the `config/mcinstanceloader` folder.
If you don't have this folder, just run the game once with the mod enabled, the mod won't do anything if there's no pack.mcinstance file anyways.

After running the game once, you should see 2 files that have been created: a `config.cfg` file and a `details.log`.
We'll talk about the `details.log` further down, but the `config.cfg` file aims to store a bunch of general configs for the mod.
It isn't really linked with your MCInstance file, which may have its own config files using the [packconfig](https://github.com/HRudyPlayZ/MCInstanceLoader/wiki/The-packconfig-format) format.

This is where you can set the maximum amount of redirections a website can do, whether to rename or delete the mcinstance file after a successful install, or even whether to disable the file disabling completely for a faster pack development process. You can also enable `verboseMode` to also log some informations to the standard game log in addition to the `details.log` file. Finally, there's some configs affecting the GUI like whether to enable the close timer or not, after how many seconds it should automatically close the game, the maximum amount of errors on the screen, the message to display after the process and the list of class paths you can use for compatibility with mods that change the main menu.

## The carryover feature
This mod also bundles a `carryover` feature. After the mod succesfully installed the MCInstance file, a few files might have been removed in the process.
Things like resourcepacks, shaders etc. In order to prevent this while still allowing packs to clear certain folders, the `carryover` feature was put in place.

It lets modpack players put any files there (while respecting the `.minecraft` folder structure), and they will be copied back after the installation is complete. It allows players to overwrite any file they want, if they don't want a specific mod installed for example. 

To use it, simply place files into the newly created `carryover` folder in the `.minecraft` (minecraft root) folder.

## How to troubleshoot issues