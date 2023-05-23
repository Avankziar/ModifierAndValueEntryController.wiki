# What is a ValueEntry
A ValueEntry is simply an entry of a value under a keyword. This entry is saved as a truth value (true/false), as a floating point number (10.00) or of course as text (one or more words and characters).

# How to register a ValueEntry
To register/create a ValueEntry, just use the [Interface ValueEntry](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/general/valueentry/ValueEntry.java) in the IFH connection.
There is the method:
```
public boolean register(String internName, String displayName, String...explanation)

@param internName, is the internal name of the ValueEntry.
   The best way is to build it like this 'pluginname.toLowerCase()-<The actual ValueEntry Name>'

@param displayName, is the text that will be displayed in the chat.
   This can also consist of a short sentence if one word is not enough.

@param String...explanation, are several sentences and lines to explain the ValueEntry.
```
This method registers its ValueEntry from external plugins.

# Add a ValueEntry
There are two ways to add a ValueEntry to a player. Once again via the [Interface ValueEntry](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/general/valueentry/ValueEntry.java) in the IFH connection or via the MAVEC command.<br>

## Via interface
In the interface there are 2 methods to add a ValueEntry to a player.
```
public boolean addValueEntry(UUID uuid, String valueEntryName, String value, ValueType type,
String internReason, @Nullable String displayReason,
@Nullable String server, @Nullable String world,
@Nullable Long duration);

@param uuid, is the player's UUID.

@param valueEntryName, is the ValueEntry internal name.

@param value, is the value to which the player should be added additively or multiplicatively. (Depending on the type used).

@param type is the type that describes how to read the value. There are BOOLEAN, NUMBER, TEXT.

@param internReason, is a word or phrase used internally to determine why the player got that value.
   This should be very unique and easily distinguishable by certain repetitions.
   For example: quest:kill_npc_y or something else.

@param displayReason, is a word or phrase used for better display in chat etc.
   For example: You eliminated the nasty villain Y.

@param server is a variable you can set if you want this value to be active only on a specific server.
   However, this variable must also be set if the "world" variable is specified.

@param world, is a variable you can set if you want this value to be active only on a specific world.

@param duration, is a number that defines how long the value should be active. If this variable is zero or the value behind it is less than 1,
   then this value is defined as permanent value.
```

## Via command
To get a condition from a command, there is the supplied command from CCS. This is console-capable, so it can also be executed by other plugins.
```
/mavec valueentry add <ValueEntry> <player> <global/server:servername/world:servername:worldname> <type> <value> <0/dd-HH:mm> <internal reason> <reason...>

<ValueEntry> describes the internal name under which the actual ValueEntry is then noted.

<player> is the player who gets the condition. The player does not have to be online.
   But he must have played on the player before.

<global/server:servername/world:servername:worldname> describes under which "location" the condition is saved.
   It should be noted that all always apply to all global values. Servers only apply if you are on the server.
   And with the world only applies if you are on the server and the respective world.
   Of course, all values that fit are added together. Means the command must either <global>,
   <server:servername> or <world:servername:worldname>.
   The server names and world names should of course be replaced by the actual names.

<Type> is the type that defines what the value should be seen as. BOOLEAN, NUMBER and TEXT are possible.

<value> is the actual value. "true/false" are boolean values, "10 or 10.0" are numbers.
   The rest is treated as text.

<0/dd-HH:mm> defines, with value 0, whether it is a permanent ValueEntry or with the format how long the value will last.
   For example 365-00:00 is exactly 1 year.

<internal reason> defines in one word why the player received the ValueEntry.
   Note that this reason is for everything internal. For example, if you want to delete this ValueEntry again.

<Reason...> defines why the player received this ValueEntry. 
  This text of several words is the reason presented later. Can also contain colors.