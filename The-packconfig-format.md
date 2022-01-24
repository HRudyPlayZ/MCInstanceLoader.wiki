## What is this format? Why did you chose to use this over other ones?
This is a general config file format used for multiple things in .mcinstance files, and by extension, this mod.
It is the format used for [downloading files](https://github.com/HRudyPlayZ/MCInstanceLoader/wiki/Downloading-resources) or even 
adding metadata to your mcinstance pack. It is pretty easy to use and was created to be a minimalistic config format.
It looks similar to an INI or a TOML file.

I chose to use this format as i wanted something that would be easy to read, and easy to parse. Sure, i could've used **JSON** files, but A, i don't like their syntax, B, it would've been overkill and C, it would've been way harder to parse which instantly removed it from the candidates list. I don't want to add a fully featured third-party library just to have a config format in place.

I could've chosen something like **YAML** or **XML**, but even if the former is pretty cool and lightweight, it would've still been overkill and slightly more confusing to use, and the latter is way too verbose and i don't really need to have extensive nesting support for this, not to mention it is hard to parse as well.

So my main options left would be **INI** and **TOML**. The syntax of .packconfig files is extremely similar to TOML files indeed, which is in turn very similar to INI files. Why didn't i use those over a customised format you may ask? Standards.
Like i said, i don't want to add another third-party library just for this, and even if those files are easy to parse, there is no way i would be able to fully implement those files, which might cause some confusion as to why a certain language feature doesn't work. Without forgeting that INI don't have any standardized format in the first place. Not to mention bthe fact that i use `.packconfig` files in a slightly different way compared to your standard config.

The `resources.packconfig` file, for example, isn't treated as your general config file where you seek for a specific key inside an object. It is instead treated as a list of objects, with each having their own keys. The difference is subtle but it's still there, i construct an object from values, instead of getting a value from a pre-existing object.

So, this is why i chose to use a customised format, that is very similar yet different to TOML files.

## The file syntax 
Like i said above, `packconfig` files are very similar to TOML ones, here's an example:

```INI
[object A]
key1 = value1 #This is a comment. Everything after an # is ignored.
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