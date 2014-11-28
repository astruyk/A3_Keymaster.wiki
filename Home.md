![http://en.wikipedia.org/wiki/Ghostbusters](http://cdn5.movieclips.com/sony/g/ghostbusters-1984/0191715_5971_MC_Tx304.jpg)

Keymaster is aimed at solving a specific problem with some third-party server hosting sites:
> ARMA only allows one folder for server keys. Our server often switches between a 'private' and a 'public' setup - but moving the right set of keys into and out of the 'keys' folder is error prone and tedious. Often it is easier to simply leave all the keys on the server - even if they aren't being used - which leads to people being able to connect and use mods that might interfere with public play.

This is a quick script intended to make updating server keys on an ARMA 3 server as painless as possible for novice users. It handles gathering a list of keys required for a specific mod set, locating the latest version of them from a pool of the keys, and then updating the keys folder on an FTP server.

The config files can all be updated on the fly (for example, via DropBox) so that pushing updates to users is only necessary for program updates or if the config file location changes.

# Usage

Normally an end user will only have to type something like the following:
```
keymaster.exe --config=https://path/to/remote/config/file.json
```
and the program should take care of the rest.

The steps it actually performs are:
* Download the config file with the latest settings for the mods to use, locations of the various keystores, and some authentication information for logging into the server.
  * Don't worry if you're not an admin you don't need to worry about any of the specifics here. It should all be setup for you.
* Download a mapping file that is used to determine what keys are needed for what mods.
* (optional) Download and examine a play-with-six server repository file to determine which mods are needed.
* Download the individual keys that are associated with each mod.
* Login to an FTP server and update the keys.

# Setup

For end-users there should be little or no setup required. You only need to know the `--config` path to pass to the program, and not even that if your admin has setup batch files for you to use. Simply type in the command or double-click the batch file to setup the server.

Admins, you have a little bit of work to do. See the [[Advanced Setup]] page for more information.
