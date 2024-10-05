# Foreword
All commands and command-related permissions can be changed! Everything that follows are the standard settings!<br>
<b>Tip: If only one permission should be assigned for a permission group, to make everything a little easier, you can use this for all commands in commands.yml. This saves you work. Simply transfer the YAML to the other servers.</b>

# Meaning of characters
Characters are always used in commands to describe states. Here is a list for your understanding.
* [] = argument is optional
* <> = argument must be used
* [<> <> []] = argument sequence is optional, but if used, arguments 1 and 2 are mandatory, argument 3 is still optional
* <[] <>> [] [] = argument sequence is mandatory, but if 2 arguments are specified, the 1st argument is no longer optional.
* Page numbers always start at 0.

# Commands
|Usage|Description|
|---------|---------|
|/vss|InfoCommand for all commands of the SaLE plugin that you have permission for.|
|/vss storage|Intermediate command|
|/vss storage breaktoggle|Toggles that you can directly knock off camp signs, regardless of who they belong to. These camps are deleted immediately.|
|/vss storage toggle|Toggles that you can use other camps' settings.|
|/vss storage delete &lt;xxx:yyy...&gt;|Deletes all camps that respond to the specified parameters. Parameters can be combined. Parameters are: id: number, player: player name, server: server name, world: world name, radius: number (also sets the server and the world) and item: item (takes the item that is in the main hand).|