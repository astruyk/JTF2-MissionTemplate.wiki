# About the template
This mission template is intended to be used by players wanting to run a private GM'd mission. That is, it is not a specific mission but a general template where Zeus or MCC missions can be run. It can also be used as a basis for specific maps if you desire by merging it with another map.

This is a list of the basic features provided by the template (click on the links for more info):
* Compatibility with most ARMA maps through randomized starting positions (See FAQ for running on other maps)
* Support for zeus-placed respawn markers (to give players more choice in spawn position)
* A set of mission parameters to customize the behaviour of various systems including
  * Starting equipment
  * Medical system settings
* Integrated scripts with custom weapon boxes:
  * VAS: http://www.armaholic.com/page.php?id=19134
  * ASOR Gear Selector: http://www.armaholic.com/page.php?id=26181
* Integrated script to allow players to set their veiw-disance on the fly

# Downloading the template
You can always get the latest release [Here](https://github.com/astruyk/JTF2-MissionTemplate/releases)

A version is available for each map that is currently supported along with a .ZIP file of the source code at the time of the current release.

# F.A.Q

## How do I use this on other maps?
The mission is setup so that there is no map-specific information. To use it on another map just do the following:
* Download any one of the files from the [Latest Release](https://github.com/astruyk/JTF2-MissionTemplate/releases)
* Put that file in your `MpMissions` folder in your ARMA directory (or your profile directory, either will work)
* Rename the mapname portion of the map to match the extension for the map you want to play on. For example `JTF2_Dynamic_Missions.Altis.pbo` would become `JTF2_Dynamic_Missions.SomeMap.pbo`.
  * The name you want can be determined by creating a new mission in the edtor and then saving it (the contents don't matter). A folder containing the correct name should show up in your `Missions` folder in your profile directory. For example if you saved it as `Foo` you'd get `Foo.SomeMap` as the folder, the `SomeMap` bit is the part you want.
* Start a new MP mission locally and it should show up when you select the custom map

## I have a complicated mission in mind, how can I work on things ahead of time?
For small missions it's generally good enough to just build them on-the-fly in Zeus while the players are getting kitted out at the beginning of the mission. Generally if you can setup your mission within 10-15 minutes this is a good fit. You can use Zeus tools like Ares' Save/Load feature or compositions to quickly build bases so all you have to do is place down the appropriate enemy units and markers.

If you're building things on-the-fly, here are some things to keep in mind:
* Try to keep the missions simple and contained.
* Don't be afraid to start the mission before you are done placing everything.
* Don't be afraid to lie to the players (within reason)
* Scale your missions to the number of players

If you have a larger mission (generally, if you have large custom bases, sequences of objectives, or lots of ambient AI that need special waypoints) then it might be a good idea to setup a [[seperate mission based on the template|Building Missions]].