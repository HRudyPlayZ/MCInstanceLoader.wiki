## Adding hashes to resources. 
[MCInstance](https://github.com/HRudyPlayZ/MCInstanceLoader/wiki/File-formats#the-mcinstance-format) files also allow to check for file integrity using `hashes` (also called `checksums`). A hash is basically a key unique to each file, it is determined using the file's content.

They can be used to make sure a downloaded file hasn't been tempered with, and that it corresponds to the one the modpack maker wants. If one of the given hashes doesn't match, the mod will throw an error and will abort the `pack.mcinstance`'s installation.

The mod currently has support for the following hashing algorithms (sorted from the strongest to the weakest):
* `SHA-512`
* `SHA-256`
* `SHA-1`
* `MD5`
* `CRC32` (only the big-endian order is supported, as it is more common and found in apps such as WinRAR or OpenHashTab, as opposed to little-endian which is more rare and mostly found in the md5sum unix tool and some libraries)

You can use multiple algorithms at once, the download will fail if any of those hashes are different.

To use those in your [resources](https://github.com/HRudyPlayZ/MCInstanceLoader/wiki/Downloading-resources), just add any of those properties to them like so:
```INI
[My resource]
# ...

# Hashes aren't case-dependant. There's no difference between using uppercase or lowercase letters.
# You can put any amount of hashes you want. You're not even forced to add one at all.
# Putting at least 2 of them is recommended though.

# SHA properties can have their dash omitted (Ex: "SHA256" and "SHA-256" both work fine)
SHA512 = 3e690fa072148b76c42f0ddc1f1f44d3ceb28347d5174c46b8455dd5b134bc53a4073a786ad33a2152c71a38290eecce3b3bc3de4d9e6d286f6fd402783f0de9
SHA-256 = 96381F47203EAD02DD11162BF74B09F5D44B9136149D42001E6475757E9CBE64
SHA-1 = CF3DF620B86F0C9F586359136950217CB3B8C035
MD5 = 23c1ca969d4c06144f0b8b3bcf55cf11
CRC32 = 678cc2b3

# Adding more hashes afterwards will just overwrite the previously defined one.
# This is because there can only be one valid hash per file anyways.
```

**NOTE**: If your `resource` is either from the `modrinth` or the `curseforge` type, the mod can use the respective platform's API and there's missing hashes that can be obtained, it will automatically grab those hashes from the API. This is mainly to allow such files to work with the caching feature (see below).


## The cache system and how it works

Starting from version 2.0, the mod has a caching system in place for downloaded files.
It will store successful downloads inside the `mcinstance-cache` folder at the `.minecraft` folder.
The way it works, the mod needs at least one hash attached to the download to store the file. 
This is to make sure the file didn't change and that there's no need to re-download it again.

This is mainly useful for modpack updates, as the mod won't have to download unchanged files again for no reasons.
This helps users save internet data and makes the mod not take as much time to update, at the cost of using more disk space. 

It is enabled by default. It can be disabled using the `Disable the cache system` setting in the `config.cfg` file. Doing so will prevent the mod checking for cached values and storing successful downloads in the folder.



