# What is a modifier
A bonus or penalty is a numeric value that is applied additively, substitutively, multiplicatively or dividingly to an existing numeric value. In the MAVEC plugin, a distinction is primarily made between additive and multiplicative values, since additive values can also be negative and multiplicative values can be less than 1.0, the other 2 basic arithmetic operations can also be covered. Strictly speaking, MAVEC is a central place where all modifiers are stored and then, when queried, can be applied to the supplied basic value. The result is then the end value. Use cases can be the number of homes or a reduction/increase in any taxes, etc. Virtually everything that can be recorded numerically can be recorded with MAVEC and thus also changed.

# How to register a modifier
To register/create a modifier, just use the [Interface Modifier](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/general/modifier/Modifier .java) in the IFH connection.
There is the method:
```
public boolean register(String internName, String displayName, ModificationType type, String...explanation)

@param internName, is the internal name of the BonusMalus.
   The best way is to build it like this 'pluginname.toLowerCase()-<The actual bonus/malus name>'

@param displayName, is the text that will be displayed in the chat.
   This can also consist of a short sentence if one word is not enough.

@param ModificationType, defines in which direction the registering value is positive or negative.
   E.g. With homes it is always positive to have more of them. Therefore ModificationType.UP (So positive up)
   On the other hand, it is always positive to pay less tax. Therefore ModificationType.DOWN (so positive down)

@param String...explanation, are several sentences and lines explaining the bonus/malus.
```
This method registers modifiers from external plugins.

# Adding a modifier
There are two ways to add a modifier to a player. Once again via the [Interface Modifier](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/general/modifier/Modifier.java) in the IFH connection or via the MAVEC command.<br>
Here's a brief note: Whether a value counts as a bonus or as a penalty, you have to imagine in which direction the value has a positive influence on the player.<br>
E.g. With homes it is always positive to have more of them. Therefore Modification.UP (so positive up). In this example, this means that all additive values above 0 are positive. All below 0 are negative. For multiplicative values, anything above 1.0 is positive and anything below 1.0 is negative.<br>
On the other hand, it is always positive to pay less tax. Therefore Modification.DOWN (So positive down). In this example, this means that all additive values above 0 are negative. All below 0 are positive. For multiplicative values, anything above 1.0 is negative and anything below 1.0 is positive.

## Via interface
In the interface there are 1 methods to add a modifier to a player.<br>
```
public void addFactor(UUID uuid, String modificationName, double value, ModifierType modifierType, String internReason, String displayReason,
@Nullable String server, @Nullable String world, @Nullable Long duration)

@param uuid, is the player's UUID.

@param modificationName, is the modifier internal name.

@param value, is the value to which the player should be added additively or multiplicatively. (Depending on the method used).

@param modifierType whether the value should be calculated as additive or multiplicative.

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
To get a modifier via a command, there is the supplied command from BMC. This is console-capable, so it can also be executed by other plugins.
```
/bmc add <Modification> <player> <global/server:servername/world:servername:worldname> <value> <ADDITION/MULTIPLICATION> <0/dd-HH:mm> <internal reason> <reason...>

<Modifier> describes the internal name under which the actual modifiers are then noted.

<player> is the player who gets the modifier. The player does not have to be online.
   But he must have played on the player before.

<global/server:servername/world:servername:worldname> describes under which "location" the modifier is stored.
   It should be noted that all always apply to all global values. Servers only apply if you are on the server.
   And with the world only applies if you are on the server and the respective world.
   Of course, all values that fit are added together. Means the command must either <global>,
   <server:servername> or <world:servername:worldname>.
   The server names and world names should of course be replaced by the actual names.

<value> is the actual numeric value.
   Note that if this is a multiplicative value, anything ABOVE 1.0 is an increasing value.
   Means, if you imagine something like +10%, that is the value 1.1, not 0.1!

<ADDITION/MULTIPLICATION> sets which mathematical operation is involved.

<0/dd-HH:mm> defines with value 0 whether it is a permanent modifier or with the format how long the value lasts.
   For example 365-00:00 is exactly 1 year.

<Internal reason> defines in one word why the player received the modifier.
   Note that this reason is for everything internal. For example, if you want to delete this modifier again.

<Reason...> defines why the player received this modifier.
   This multi-word text is the reason presented later. May also contain colors.
```