# Arena Setup
### The setup of an arena requires at least:
* a physical arena
* adding the arena to the database via commands
* warps for lobby, arena, exit, spectator

#### It is also recommended to have:
* classes (such as warrior, archer, tank, etc.)
* custom spawn points for the mobs. If you don't define spawn points it will default to the arena warp.
* rewards



# The process:
Open the chat in-game and do the following:


* */mobarena create name* - Add an arena to the database

**NOTE: "/mobarena" can be replaced with "/ma"**

 Travel to your lobby
* */mobarena set lobby name* - set the lobby warp. Keep in mind that the direction you look is also saved!

Travel to the other warps and use the set commands
* */mobarena set arena name* - set the arena warp
* */mobarena set spectator name* - set the spectator warp
* */mobarena set exit name* - set the exit warp

Add as many mob spawn points as desired
* */mobarena addmobspawn name*

Now you should be able to play in the arena by using the join command:
* */mobarena join name*