This tutorial will guide you step-by-step through the process of setting up a Stop that Tank! server. It is assumed that you already have installed a TF2 server with [SteamCMD](https://developer.valvesoftware.com/wiki/SteamCMD).

## Step one: Install MetaMod & SourceMod
* [MetaMod](http://www.metamodsource.net)
* [SourceMod](http://www.sourcemod.net/snapshots.php) - **1.8+ required**. Pick a version from the top of the **1.8, development branch** column.

## Step two: Install the Stop that Tank! mod

### Extensions
STT requires a few extensions not included with SourceMod. Here's a handy list of them:
* [TF2Items](https://builds.limetech.org/?p=tf2items)
* [DHooks](http://users.alliedmods.net/~drifter/builds/dhooks/2.0/)
* (optional) [SteamTools](https://builds.limetech.org/?p=steamtools) - Overrides the game from 'Team Fortress' to 'Stop that Tank!' in the server browser.
* (optional) [SendProxy](https://github.com/akowald/sendproxy/releases) - Allows the Giant Engineer to destroy sapped buildings. Removes the miniboss health meter from the Super Spy when he is disguised.

### Plugin
Download the latest release of STT [here](https://github.com/akowald/StopThatTank/releases) then extract the files into your server's tf/ directory.

## Step three: Configuration
At this point, Stop that Tank! should be installed. If you switch over to a payload or payload race maps, you should see the [tank boss](https://wiki.teamfortress.com/wiki/Tank_Robot).


### 24/7 Stop that Tank!
This option means that you'd like to run STT all the time and only maps that function with STT. To set up a custom map cycle, create an empty text file called `mapcycle_tank.txt` in your server's tf/ directory. Populate it with the maps you wish to run. Below is an example:

pl_badwater
pl_barnblitz
pl_frontier_final
pl_goldrush
pl_hoodoo_final
pl_upward
pl_cactuscanyon
plr_hightower
plr_pipeline
plr_nightfall_final
pl_thundermountain
pl_borneo
