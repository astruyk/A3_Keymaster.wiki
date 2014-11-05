# The User Config File

In order for the program to be run there are a few files required:
* A configuration file that holds the following information:
  * A root URL that points to the folder containing the keys to put on the server.
  * A URL to a file that contains a mapping of a set of mods to the keys required for that mod (see below for details)
  * (optional) A URL to a Play-with-six server config that holds the currently active mods
  * (optional) A set of specific keys that should always be included even if no mod requires them
  * (optional) A set of mods that should have their keys included (in addition to any pulled from a pw6 configuration file)
  * FTP credentials and access information

This file is a simple JSON file with the following format:
```
{
	"keyLocation" : "https://some/folder/with/the/keys/in/it",
	"keyMappingFile" : "https://path/to/mapping/file.json",
	"playWithSixServerConfigUrl" : "https://path/to/pw6/config/file.yml",
	"manualKeys" : ["a3.bikey"],
	"manualMods" : ["@SomeMod", "@SomeOtherMod"],
	"ftpAddress" : "192.168.0.1",
	"ftpUser" : "myLoginName",
	"ftpPassword" : "myPassword",
	"ftpPath" : "/path/to/folder/to/store/keys"
}
```

This file should be placed somewhere the user can access it using a URL (typically on a webserver or a public dropBox folder). The url is then provided as the `--config` option when running the program. For example:
```
update.server.exe --config=https://path/to/remote/config/file.json
```

# Generating a keyLocation and keyMappingFile

In order to know what keys are required for a mod the program must be pointed at a `keyMappingFile`. This is a simple JSON file with the following format:
```
{
    "@ModOne":[
        "modOne.bikey"
    ],
    "@ModTwo":[
        "modTwo.bikey",
        "modTwoOtherKey.bikey"
    ],
    "@ModThree":[
        "sharedKey.bikey"
    ],
    "@ModThree":[
        "sharedKey.bikey"
    ],

    .... and so on

}
```

This file is placed in a publicly accessible location (typically a webpage or dropBox public folder) and the URL set in the `keyMappingFile` entry of the user config file.

Any key that is listed in the `keyMappingFile` must be placed in a similar location (that is, publicly accessible via a URL).

There is a script provided to assist setting up this file [here](https://github.com/astruyk/A3_ServerManager/blob/master/src/generate_mod_mapping.py).

A typical usage of this script would be:
```
py generate_mod_mapping.py --inputDir="C:\Path\To\My\Mod\Folder" --outputFile="C:\Path\To\My\Dropbox\Public\Subfolder\my_keyMappingFile_name.json"
```
The script will (by default) also automatically copy all of the discovered keys to the same folder as the output file. This behaviour can be suppressed with the `--captureKeys=False` option.

# Play With Six Server Setups