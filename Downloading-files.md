## Creating the resources.packconfig
As now mentionned multiple times, it is possible to include a list of files that won't be directly included in the `MCInstance` file,
but will instead be downloaded from a remote location on the first launch. This can become very useful to distribute `external` files or
forks on platforms with strict policies like `Curseforge`. It also removes the need of tirelessly inspecting every file license to absolutely make sure you have the legal rights to redistribute it. Linking to a file isn't redistribution and as such you won't have to worry about any legal issue this way.

Those files are called `resources` and can be easily configured by creating a new [packconfig](https://github.com/HRudyPlayZ/MCInstanceLoader/wiki/The-packconfig-format) file. You should name this file `resources.packconfig` and put it in the root of your [mcinstance](https://github.com/HRudyPlayZ/MCInstanceLoader/wiki/The-MCInstance-file) file.

Each resource is created by creating a new object, the resource name gets defined by the object name, read more about the syntax [here](https://github.com/HRudyPlayZ/MCInstanceLoader/wiki/The-packconfig-format#the-file-syntax).

## Downloading resources from a URL
Downloading files from a web URL is pretty simple with this system. Just create a new resource like so:
```ini
[My resource]
type = url #This line isn't mandatory, resources default to the url type when no type is given.
destination = path/toResource.jar #The file name needs to be put at the end of the path as well. Any file extension will work, don't worry.
url = https://www.example.com/MyResource.jar #A direct link to the file, or a link to the page where follows will be used (see below)
```
This will download the file and save it to the specified location.

You also have the option to specify `follows` for URL files. Think of them as a `list` of `buttons` that would be pressed in order to allow the download.
This can be useful on websites like `Mediafire` or the official `Optifine` website which creates a new download address each time you click the download link. To do so, just add the `follows` property to your resource. 

This property is a `list` of strings separated by commas. If you ever need to put a comma in your text, just put a backlash (`\`) in front of it like so: `\,`. Each string represents a button that will be `clicked` in a certain order.

Example below:
```ini
[Optifine]
type = url
destination = mods/Optifine 1.7.10 E7.jar
url = https://optifine.net/adloadx?f=OptiFine_1.7.10_HD_U_E7.jar
follows = Download
```
This will download the 1.7.10 version of Optifine by simulating a click on the `Download` button.

**NOTE:** The text used by the `follows` property is the one present inside the html button (`<blabla> This would be the text here </blabla>`).



## Downloading resources from Curseforge

The mod has built-in support to download files hosted on [curseforge](https://www.curseforge.com/).
There are currently two ways to download resources from it, each with their own advantages, they can be both used simultaneously:
- Using the official API:

[MCInstance](https://github.com/HRudyPlayZ/MCInstanceLoader/wiki/The-MCInstance-file) files have support, by default, for the Curseforge API.
It is fairly simple to use, although it is definitely slower (as the mod needs to extract the URL from a `JSON` file) and less reliable. Please note that Curseforge's API may break at some point, breaking any download relying on it until it gets fixed.

To do so, just write your resource like this:
```ini
[My Resource]
type = curseforge
destination = path/toResource.jar
projectId = 000000 # The ProjectID of the project you want to download, on the right of the project's page on Curseforge.
fileId = 000000 # The FileID of the file you want to download, present inside the download URL of the specific file you want.
```

- Automatically guessing the file URL without using the API

It is also possible for the mod to guess the correct download URL for a Curseforge file if the users adds the `sourceFileName` property to the resource.
It will try to do as Curseforge files follow a certain URL pattern. If it fails, it will try again with the previous method instead.
The `sourceFileName` represents the name of the file hosted on `Curseforge`'s servers.
Only the `sourceFileName` and `fileId` properties are required to use this way, but it is also recommended to add the `projectId` as well, so the mod can try to use the API as a backup plan.

This is how the resource would be written:
```ini
[My Resource]
type = curseforge
destination = path/toResource.jar
projectId = 000000 # optional but recommended
fileId = 000000 # The FileID of the file you want, see above.
sourceFileName = TheSuperAmazingMod-1.0.jar # The name of the file hosted on curseforge's servers, aka the name of the file if you never renamed it.
```


## Downloading resources from Modrinth

The mod also has built-in support for the [Modrinth](https://modrinth.com/) API, meaning that you can also download files from there.
Please note that the API might be subject to change at some point and this mod might have to be updated for it to work. It is also slower than direct links, like `Curseforge`'s API, as it needs to extract data from a `JSON` file.
To do so, you just need to get the `versionId` and the `sourceFileName` of the file you want to download, then write your resource this way:

```ini
[My Resource]
type = modrinth
destination = path/toResource.jar
versionId = 000000 # The VersionID of the file you want, you can get it from the URL on the download page for the "version" you want.
sourceFileName = TheSuperAmazingMod-1.0.jar # The name of the file hosted on modrinth's servers, aka the name of the file if you never renamed it.
```


## Using hashing to check files

## Creating side-specific files

## Notes