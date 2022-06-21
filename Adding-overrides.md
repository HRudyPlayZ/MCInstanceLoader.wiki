## How does it work?

Like said in the [file formats](https://github.com/HRudyPlayZ/MCInstanceLoader/wiki/File-formats) page, `MCInstance` files are basically renamed `zip` files. 

Whenever the game starts, the first thing the mod is gonna do (after having checked for updates and such) will be to extract the `pack.mcinstance` file in a temporary folder. Then, it will download every resources and selected optional resources into the `overrides` folder. Finally the mod will try to merge the `overrides` folder with the `.minecraft` root folder. 

And then, if there was no errors beforehand, the mod will simply disable the `pack.mcinstance` file (it will either add `.disabled` to its name or delete it entirely, depending on the config) so you can launch the game back afterwards.

## How to use the overrides feature?

If you understood the previous point correctly, you'll easily understand that you can include any file in the `overrides` folder.
Simply place your files inside it like you would in a standard `.minecraft` folder. Then, just add the `overrides` folder to your `MCInstance` archive.