Before starting the mission you can customize it based on the mission you are planning to run. Often you will not _need_ to change anything in here, but there are some interesting features that can help you run the mission the way you want.

# Weather and Time

You can choose the starting weather and time for your mission. This doesn't interfere with the normal Zeus 'advance time' and 'change weather' features at all, it just allows you to set the time and weather before the map starts so you don't have to change it later. 

The default is to start on a clear sunny day at noon.

# Greenfor

You can set whether or not Greenfor is friendly to anyone. This cannot easily be changed once the maps starts, so if you want special behaviour make sure to check this ahead of time.

The default is that Greenfor is hostile to both Blufor and Redfor.

# Add objects to Zeus automatically

Enabling this feature causes a script to run in the background that periodically goes through and adds all the existing units on the map to Zeus. It is primarily intended in case the mission is modified with custom units or if a non-zeus compatible mod is running that spawns units without adding them to Zeus itself.

This feature is enabled by default.

# Add Laser Designators to helicopter pilots

Enabling this feature automatically adds laser designators to helicopters that have FLIR (notably the Hellcat and its variants). This provides a way for the co-pilot to assist with CAS or to indicate targets to units on the ground.

Note: In order for the feature to function the pilot MUST be wearing a helicopter pilot helmet.

This feature is enabled by default.

# Starting Loadouts

This feature is intended to give the GM more control over what equipment is available in the mission by adding or removing some gear from the unit's default loadout.

The following options are currently available:
* Just the basics
  * Removes everything except for the player's uniform, map, compass and watch. You will have to drop an ammo box or provide some other way for the units to equip themselves.
* Default Loadouts
  * The units start with the default BIS loadout for their classes.

The default is to spawn units with 'Just the basics'.

# XMed

This allows the mission to enable the XMed module automatically when it starts. Without this even if the player has the XMed mod active on their modlist it will not function in the mission. It is normally intended to be enabled but may be disabled if, for example, you were running a mission with the public mod list (that doesn't include XMed).

The default is to have XMed enabled on the map.

# Group Joining / Leaving

This allows players to switch groups on-the-fly without logging out and re-slotting. You may want to restrict this in order to force a more realistic group setup (i.e. No mega-groups).

The default is to allow players to join and leave groups on the fly.

# IgiLoad

This setting determines if the IgiLoad logistics script will be allowed for the mission. It is primarily available in case there are specific issues when running the scripts (say, with a weapons or vehicle mod that is enabled) that would require it to be removed.

The default is to enable the IgiLoad system.

# Item Blacklists

This setting determines what equipment is available in VAS and ASORGS weapon crates in order to restrict players from certain equipment as the mission demands.

The settings are:
* Nothing
  * All equipment from all loaded mods is available.
* Advanced Items Only
  * Advanced optics and items (e.g. Laser designators, Nightstalkers, etc..) are removed from the item lists.
* Advanced Items + Optics
  * Advanced optics (see above) are removed, and in addition most zoomed optics are removed. This includes sniper sights, rangefinders and ACOG sights.

Note: You can always add other Arsenal or normal ammo boxes that include the blacklisted items - these lists only affect VAS and ASORGS.

The default is to remove the 'Advanced Items Only'.