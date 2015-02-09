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

# Zeus Mission Building Tips

## Try to keep the missions simple and contained.
Long missions are fun sometimes, but often it is better to run a few small missions than one large one. A lot of players can't commit to a 4-hour marathon session and having small breaks between objectives gives people a chance to re-organize, take bio-breaks, re-arm and swap roles.

This keeps things fresh for everyone and gives JIP players a chance to catch up. It also gives you some breathing room to setup the next objective and an opportunity to alter the flow of the overall mission based on the players successes (or lack thereof) in earlier missions.

Consider tying small (30 minute or so) missions together into a 'mini-campaign' if you desire something larger. 

## Don't be afraid to start the mission before you are done placing everything.
You don't need to have everything exactly in place before you give the players their briefing.

You generally have some time while people get themselves organized - picking LZ's, routes, avenues of approach, etc.. takes time and will often buy you (at least) another 10 minutes of prep time. This is normally more than enough time to put the last minute touches on everything. For example, a lot of the time I simply place the AI down that I want and once I've given the breifing I go back and do the fiddly bits (like setting patrols, orienting guns, etc...) while the players are finishing up.

## It's OK to lie (sometimes)
You don't have to reveal everything about your mission to players - but make sure to limit your nasty surprises. Giving the players an unexpected heavy contact, extra objective or unexpected contact during a mission is a great way to add variety and keep players on their toes - but be careful not to frustrate players.

Often the most important thing is to give warning about unexpected threats. For example, if you're going unexpectedly to spawn artillery to attack the players - consider sending a few intentionally-wide rounds to give players a chance to identify the new thread and take appropriate action. 

## Give people time to breathe
Grinding against an unending wave of enemy threats can get tiring and frustrating for players after a while. Things look like they move very slowly when you're sitting watching the action from on-high as Zeus - but often things are a lot more hectic than you think. This is especially true in defense missions.

Breaks in the action help to build tension and give people a chance to take stock of the situation. Often all you need to do is move some units back from the front, or spawn units in groups rather than a constant line. Consider pulling enemy units back to 'regroup' them before making another assault or before counter-attacking a position.

## Scale your missions to the number of players
The number of players that are around at the start of a mission are vastly different than those at the end of a mission. Sometimes you need to increase the number of enemies during a mission to compensate.

Alternatively, consider giving JIP players a secondary objective nearby or tasking them with resupply while the primary group mops up.

## Don't cheat (too much)
You are in a unique position since you can see exactly where both the friendly and enemy forces are. Don't take advantage of this to have units unrealistically zero-in on the players positions. It's realistic to send some units to investigate the first stages of an assault, but take care to avoid draining the main AO of units. It's unlikely that a base command would respond to losing touch with a squad by sending their entire force.

Perhaps more importantly, don't overuse the ability to remote-control AI. When doing this you will know exactly where all the players are in relating to the controlling unit - but the players don't know where all the enemies are. Jumping out from behind a berm and hosing down the players in one go isn't going to be fun for anyone.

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

If you have a larger mission (generally, if you have large custom bases, sequences of objectives, or lots of ambient AI that need special waypoints) then it might be a good idea to setup a [[seperate mission based on the template|Building Missions]].