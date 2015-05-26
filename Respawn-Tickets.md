As of V.2.0.0 there is a respawn ticket feature in the template. This works a little differently than most 'vanilla' ticket systems that you may be used to. The basics are laid out here.

# Each player has their own _personal_ respawn tickets.
* When you spawn a hint will show your remaining ticket count.
* Every time you respawn, your ticket count is reduced by 1.
* If you have 0 tickets remaining, the next time you die you will spawn as a spectator.
* Tickets are tied to the player - not the slot they are logged into and not the side they are currently playing.
* If you run out of tickets you cannot simply switch to a different slot to get more.

# If you run out of tickets, you spawn as a 'civilian spectator'
* The kinds of equipment you can use are extremely limited:
  * You cannot equip a radio.
  * You cannot ride in vehicles.
  * You cannot equip weapons, vests, helmets, or backpacks.
  * You are given civilian clothes instead of fatigues.
* You are still on Blufor as far as the game is concerned, but AI will not engage you
* You are given access to a 'Spectator Camera' in the action menu that you can use to watch the people in the mission still underway.
* You are free to move around the base and interact with other spectators or friendlies in the area using direct chat.

# Zeus can give players more tickets
* Zeus players running ares will have a custom module in the 'Mission Template' section to add a respawn ticket to a player that they drop it on:
  * Players that still have tickets remaining will have a new ticket added.
  * Players that are already 'spectating' will have the spectator cam option removed, have the restrictions on vehicles and equipment revoked, and will be re-kitted out with their default loadout (based on the slot they are in).
* More tickets can be added if necessary by dropping the module multiple times on the same unit. (You can hold CTRL when dropping the module to avoid having to re-select it).

# Tickets are reset when the map is restarted
* Currently there is no way to reset the ticket count for the side without restarting the map (this may change in the future with improvements to the Zeus module)
