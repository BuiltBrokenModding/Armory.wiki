All content in armory is loaded by json files. This is by far the easiest and fastest way to develop content.

## File structure
Name of the file doesn't matter as Armory & Voltz Engine will ignore the file name during loading.

The structure of any file needs to hold to .json file standards this includes having a starting and end set of braces { }. After this, each piece of content needs to be entered between the braces separated by commas {entry, entry2, entry 3}. Each entry must match it's loading setup which is normally "nameOfType":{content}.

## Author Tag
All files support setting an author and support url. You can set this up by adding an entry to each file using the following formate

```JSON
 "author":{
   "name":"Your name, organization name, team name, author list, or just the package name",
   "site": "web site where people can get support"
 }
```

## Content
Files can contain an unlimited amount of content types. However, it is recommended that each file only contains information about a single set of content. For example, if you were implementing a musket the file could contain the musket, it's ammo type, a few types of ammo for it, audio data, texture data, and rendering data.

## Repeat types
If a file contains more than one type you need to append an index number to each key. This way the gson lib that loads the json files does not override each key with the newest loaded version.

"Key:#"

Example: "ammo:0", "ammo:1", "ammo:2"

The number used in the above does nothing more than act as a placeholder to prevent over ride. Honestly, you can actually place anything after the ':' value.

## Loading content
Content can be loaded by placing it inside of the config/bbm/json folder for testing. However, no assets will be loaded from this file due to limitations of the code at the moment. This may change in the future but is unlikely.

In order to load assets make a .jar file in the same format as mods use. Then insert into this file your .json, textures, models, audio files, and language files. You will also need to make a mod.json file so Voltz Engine can generate a fake mod to load up the content & show your content in the mod list as being installed.

Format
* content
* ---yourName or modName
* ------.json files
* assets
* ---yourName or modName
* ------textures
* --------- items
* --------- blocks
* --------- models
* ------models
* --------- model files
* ------lang
* --------- lang files
* mod.json file