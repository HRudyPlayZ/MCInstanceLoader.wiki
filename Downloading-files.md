## Creating the resources.packconfig
As now mentionned multiple times, it is possible to include a list of files that won't be directly included in the `MCInstance` file,
but will instead be downloaded from a remote location on the first launch. This can become very useful to distribute `external` files or
forks on platforms with strict policies like `Curseforge`. It also removes the need of tirelessly inspecting every file license to absolutely make sure you have
the legal rights to redistribute it. Linking to a file isn't redistribution and as such you won't have to worry about any legal issue this way.

Those files are called `resources` and can be easily configured by creating a new [packconfig](https://github.com/HRudyPlayZ/MCInstanceLoader/wiki/The-packconfig-format) file. You should name this file `resources.packconfig` and put it in the root of your [mcinstance](https://github.com/HRudyPlayZ/MCInstanceLoader/wiki/The-MCInstance-file) file.

Each resource is created by creating a new object, the resource name gets defined by the object name, read more about the syntax [here](https://github.com/HRudyPlayZ/MCInstanceLoader/wiki/The-packconfig-format#the-file-syntax).

## Downloading resources from a URL
Downloading files from a web URL is pretty simple with this system. Just create a new resource like so:
```ini
[My resource]
destination = path/toResource.jar #The file name needs to be put at the end of the path as well. Any file extension will work, don't worry.
type = url #This line isn't mandatory, resources default to the url type when no type is given.
url = https://www.example.com/MyResource.jar #A direct link to the file, or a link to the page where follows will be used (see below)
```
This will download the file and save it to the specified location.

You also have the option to specify `follows` for URL files. Think of them as a `list` of `buttons` that would be pressed in order to allow the download.
This can be useful on websites like `Mediafire` or the official `Optifine` website which creates a new download address each time you click the download link. To do so, just add the `follows` property to your resource. 

This property is a `list` of strings separated by commas. If you either need to put a comma in your text, just put a backlash (`\`) in front of it like so: `\,`. Each string represents a button that will be `clicked` in a certain order.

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

There are currently two ways to download files from `Curseforge`, each with their own advantage:
- Using the official API:

[MCInstance](https://github.com/HRudyPlayZ/MCInstanceLoader/wiki/The-MCInstance-file) files have support, by default, for the Curseforge API.
It is fairly simple to use, although it is definitely slower and less reliable. Please note that Curseforge's API may break at some point, breaking any download relying on it until it gets fixed.

Then, write your resource like this:
```ini
[My Resource]
destination = path/toResource.jar
projectId = 000000 # The ProjectID of the project you want to download, on the right of the project's page on Curseforge.
fileId = 000000 # The FileID of the file you want to download, present inside the download URL of the specific file you want.
```

## Downloading resources from Modrinth

## Use hashing to check files

## Creating side-specific files

## Notes