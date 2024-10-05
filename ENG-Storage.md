The warehouses in VSS can do a lot. Most of it is shown in the GUIs themselves. It would therefore be an advantage to get to grips with it as an admin by creating a warehouse, experimenting and reading through EVERYTHING carefully!

# Installation
But before that, it is interesting to know how to set up this system for the players.<br>
After you have installed the plugin on the desired server and restarted it, you can now go to the config.yml and set up the MySQL. Attention! The plugin only works with an [InterfaceHub](https://www.spigotmc.org/resources/interfacehub.101648/) economic plugin. For example, [AdvancedEconomyPlus](https://www.spigotmc.org/resources/advanced-economy-plus.79828/). Or a Vault-based economy plugin. IFH is still required.<br>
Now that everything in the config.yml has been set to your satisfaction, restart again.<br>
The server is now ready for the settings.<br>
Now read through the commands in the commands.yml and take out the permission or set them all to the permission you want. You then assign these to the players/team members as you need them. Then look at the Bypass and CountPermission at the top of the commands.yml.<br>
These define, for example, how many camps a player can create. Or see [[here|GER permission]].<br>
After the Count/Bypass permission, you can now create your camps in-game. To do this, take your shield of choice and place it. Now enter what you entered in the config.yml in the top line (this is [VssStorage] by default).<br>
The warehouse is now set up but not ready yet. It requires an item that this shop should offer. To do this, click on the item in your hand and press it. The shop is now occupied by an item.<br>

# Add items to the warehouse or empty the warehouse
To add items, you can right-click on the sign with the warehouse item in your hand and put the number of items into the warehouse that was defined via output. With Shift-right-click, do the same but with Shift-Output.
To get items out of the warehouse, do the whole thing with an empty hand and left-click or Shift-left-click. The amount issued is controlled via the ItemInput or Shift-Input.

# ItemHologram
As soon as you have set the ItemHologram as the warehouse manager, every player can now left-click on your warehouse create a hologram that stays there for a few seconds. (As a warehouse manager, you have to pick up an item in your own warehouse that is different from the warehouse item and then left-click).