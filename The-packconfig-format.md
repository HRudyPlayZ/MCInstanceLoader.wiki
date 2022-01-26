## What is this format? How does it work?
This is a general config file format used for multiple things in `.mcinstance` files, and by extension, this mod.

It is the format used for [downloading files](https://github.com/HRudyPlayZ/MCInstanceLoader/wiki/Downloading-resources) or even 
[adding metadata](https://github.com/HRudyPlayZ/MCInstanceLoader/wiki/The-MCInstance-file#adding-metadata-to-your-file) to your mcinstance pack. It is pretty easy to use and was created to be a minimalistic config format.
It looks similar in syntax to an INI or a TOML file.


## The file syntax 
Like i said above, `packconfig` files are very similar to TOML ones, here's an example:

```INI
#This is a comment. Everything after an # is ignored.

[object A] #The object name, should be unique for each object.
key1 = value1
key2 = value2

[object B]
key1 = value1
key2 = another Value
key3 = this is, a "list", of strings, strings can even include a comma (\,) like that
# The list above would be seen like this: [this is], [a "list"], [of strings], [strings can even include a comma (,) like that]

# Empty lines and inexistant keys get ignored.
# Anything after the first equal is considered to be part of the value, no need to use any wrapper or anything.
# Meaning that, yes, you can even include equals (=) in values.
# Normal values are stripped from surrounding whitespaces, same for values inside lists.
```
As you can see, those files are very easy to use.
Using my own format also gives me the freedom of creating exactly the syntax i want, and adapt the parser on a per key level, which is pretty neat.


## The design choices behind the packconfig format

I chose to use this format as i wanted something that would be easy to read, and easy to parse. Sure, i could've used alternatives such as **JSON** files, which would have been way harder to implement, with a way harder syntax for users and it would've also required me to add a fully featured third-party library, which i don't want. There's other formats like **YAML** or **XML** as well, and both would still be too hard to implement, and overkill in their functionality, there's simply no way i'm gonna spend a lot of time on such a simple thing as a config language.

So the main alternatives left would be **INI** and **TOML**, both have a similar syntax, TOML could be described as a streamlined version of INI (since INI doesn't any standardized format really), and i like their syntax. In fact, the `packconfig`'s format is based on those two. It is a fantastic syntax,
easy to use, parse and customizable as wanted. The reason i made my own format based on those instead of directly using them is standards.
there is just no way i would be able to fully implement those formats, which might cause some confusion as to why a certain language feature doesn't work or works differently. Not to mention the fact that i use `.packconfig` files in slightly different ways compared to your standard config.

The `resources.packconfig` file, for example, isn't treated as your general config file where you seek for a specific key inside an object. It is instead treated as a list of objects, with each having their own keys. The difference is subtle but it's still there, i construct an object from values, instead of getting a value from a pre-existing object.

So, this is why i chose to use a customised format, that is very similar yet different to TOML or INI files.

