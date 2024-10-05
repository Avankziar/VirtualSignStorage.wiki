# Foreword
The command tree allows you to roughly divide the permissions into 3 categories. A command permission, the bypass permissions and the count permission.<br>
The command permissions are self-explanatory. They give access to the command, so only the bypass permissions remain, which are explained later.<br>
Bypass permissions are "extra" rights.
Count permissions are a way of defining "how much" of something the player is allowed to do. For example, how many camps the player is allowed to own.

# Tip
If you want to use several permissions for just one group, you can change the necessary permissions so that they all have the same name.
This saves you a lot of work when setting permissions.

# BypassPermission
Attention! The permissions listed here are the standard permissions. Remember, you can change any permission in the commands.yml!
Also remember that certain permissions end with a "." (dot). This permission then expects a number at the end, for example.

All permission paths in the commands.yml start with "Bypass." or a "Count."

A &lt;number&gt; means whole numbers (1 or 2 or 42).<br>

|Path|Permission|Description|
|----------|----------|----------|
|STORAGE_CREATION|vss.storage.creation|This permission gives the right to create storage facilities at all.|
|SHOP_GUI_BYPASS|sale.shop.gui.bypass|Gives a bypass to the things in the GUI. The permission from the button is added to the end.|
|STORAGE_CREATION_WORLDGUARD|vss.storage.creation.worldguard|Bypass if Worldguard prohibits the creation of storage facilities via a flag.|
|STORAGE_CREATION_AMOUNT_|vss.storahe.creation.amount.&lt;number&gt;|Defined how many storages the player can have. Counts down from 5000. If ADDUP is in the config.yml, ALL applicable permissions are added together. Otherwise only the highest permission is taken.|