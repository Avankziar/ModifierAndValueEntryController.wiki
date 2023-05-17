# foreword
All commands and command-related permissions can be changed! All that follows are the default settings!<br>
<b>Tip: If only one permission is to be assigned for a permission group to make everything a bit easier, you can use this for all commands in commands.yml. This saves you work. Simply drag the Yaml over to the other servers.</b>

# Meaning of characters
Characters are always used for commands to describe states. So here is a list to help you understand.
* [] = argument is optional
* <> = argument must be inserted
* [<> <> []] = argument series is optional, but if used, argument 1 and 2 are mandatory, argument 3 is still optional
* <[] &lt;&gt;> [] [] = A series of arguments is mandatory, but if 2 arguments are specified, the 1st argument is no longer optional.
* Page numbers always start at 0.

# commands
|Usage|Description|
|---------|---------|
|/mavec|Info command for all commands of the MAvec plugin, which you have permission for yourself.|
|/mavec modifier|intermediate command|
|/mavec modifier add &lt;Modifier&gt; &lt;Player&gt; &lt;global/server:servername/world:servername:worldname&gt; &lt;value&gt; &lt;ADDITION/MULTIPLICATION&gt; &lt;0/dd-HH:mm&gt; &lt;Internal reason&gt; &lt;Reason...&gt;|Adds a modifier to the specified player.|
|/mavec modifier list [page] [playername] [global/server/world]|Lists all active modifiers of the player with hover explanation.|
|/mavec modifier registered [page]|Lists all plugin-based registered modifiers.|
|/mavec modifier remove &lt;Modifier&gt;&lt;Player&gt; [Internal Reason]|Removes a modifier from the specified player.|
|/mavec valueentry|intermediate command|
|/mavec valueentry add &lt;ValueEntry&gt; &lt;Player&gt; &lt;global/server:servername/world:servername:worldname&gt; &lt;value&gt; &lt;0/dd-HH:mm&gt; &lt;Internal reason&gt; &lt;Reason...&gt;|Adds a ValueEntry to the specified player.|
|/mavec valueentry list [page] [playername] [global/server/world]|Lists all active valueentry of the player with hover explanation.|
|/mavec valueentry registered [page]|Lists all plugin-based registered ValueEntries.|
|/mavec valueentry remove &lt;Condition&gt;&lt;Player&gt; [Internal reason]|Removes a ValueEntry from the specified player.|