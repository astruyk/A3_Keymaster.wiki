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

