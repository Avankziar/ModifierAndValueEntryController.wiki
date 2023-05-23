# What is the ConditionQueryParser?
The interface ConditionQueryParser is in effect a way to write queries "If, if else" in text, equip them with variables and then evaluate them to get an output (what to do). All QueryParser(QueryParser) are to be divided into different levels:

## BaseConditionQuery
The BaseConditionQuery method is used to determine simple boolean values.
```
public boolean parseBaseConditionQuery(String conditionQuery);
```

The string conditionQuery is to be seen here as the actual query in text form. But it must be written in a certain format. The following applies:
```
"value1:comparisonoperation:value2"
```
Possible comparison operators are:
```
For boolean(true/false) apply:
"==" for "equal"
"!=" for "not equal
Example: "true:==:false" returns false(false).

For Numeric values(10 or 10.1)(integer, long, float and double) apply:
"==" for equal
"!=" for not equal
">" for value1 is greater than value2
"<" for value1 is smaller than value2
">=" for value1 is greater than or equal to value2
"<=" for value1 is less than or equal to value2

For text values(Single characters, words or whole sentences) apply:
"eq"(equals) for equals
"neq"(not equals) for unequal
"eqic"(equalsIgnoreCase) for equal regardless of case
"neqic"(not equalsIgnoreCase) for not equal case-insensitive
"cont"(contains) for contains
"ncont"(not contains) for does not contain
"contic"(containsIgnoreCase) for contains case-insensitive
"ncontic"(not containsIgnoreCase) for does not contain case insensitive
```

## SimpleConditionQuery
The SimpleConditionQuery is used to determine simple queries consisting of multiple boolean statements.
```
public Boolean parseSimpleConditionQuery(String conditionQuery, LinkedHashMap<String, Boolean> variables);
```

Note, when using this method, it can return "null" as a value if the query is not written correctly. For example, if parentheses open but do not close, etc.. Also it is to be said that here already all variables must be indicated as boolean values as HashMap. Means, there is no direct connection between the BaseConditionQuery method and the SimpleConditionQuery.

## BranchedConditionQuery
The main method is the BranchedConditionQuery. It consists of 2 options:
```
public ArrayList<String> parseBranchedConditionQuery(UUID uuid, UUID uuidTwo ArrayList<String> conditionQuery_Vars_Output_List)

and 

public ArrayList<String> parseBranchedConditionQuery(UUID uuid, UUID uuidTwo ArrayList<String> conditionQueryList,
			LinkedHashMap<String, String> variables, LinkedHashMap<String, ArrayList<String>> outputOptions,
			boolean asEvent, String pluginnameForPossibleEvent)
```
Method 1 is mainly for getting everything, query/variables/output, out of a List<String>(A possible config or similar). method 1 sorts everything for itself and then passes everything on to method 2.
```
A config based query might look like this(Does NOT have to be in this order):
ConditionQuery:
- if:(a && b || c):abc_def.ddd
- elseif:(a && b && c) || d:abc_def.eee
- else:(d || e) && f):abc_def.fff
- output:abc_def.ddd:cmd:/warp p
- output:abc_def.eee:spigotcmd:/warp p
- output:abc_def.fff:cmd:/give %player% 1 Stone
- output:abc_def.fff:bungeecmd:/warp p
- event:herepluginname
- a:true
- b:10:>:5
- c:Evan:eq:Todd
- d:var1=sale-shop_creation_amount_:>:5
- e:var1=sale-shop_creation:==:true
- f:var2=PlayerName:eq:Avankziar
```
Now how to proceed? First everything is sorted by query(if, elseif and else), variable(a:.... etc.) and by output(output:..). Then the variables are converted into boolean values. If "var1=" or "var2=" is behind a variable declaration, this is a user defined variable ("var1=" stands for clearing this variable for the first UUID). "var2=" is meant for the uuidTwo. This also allows a comparison between two players. Both UUID can be zero though). Everything after "var1=" or "var2=" will be tried to find in the Condition as an entry. If the condition is found, it will be checked if this was stored with the same name as bonus/malus in the interface with the same name. If so, these are then also taken. If the variable after "var1=" or "var2=" starts and ends with a %, the system tries to fill a placeholder from the PlaceholderAPI. If the variable could not be resolved, the text without "var1=" or "var2=" remains there.

If all variables are now resolved, the resolution of the query, e.g. "if:(a && b || c):abc_def.ddd", is started. If now the query is true, the part "abc_def.ddd" is returned as text. Theoretically, the plugin can also wrap the return text in an event and trigger this (namely [ConditionQueryOutputEvent](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/spigot/event/misc/ConditionQueryOutputEvent.java)). Outputting it as an event has the advantage that other plugins listening to this event could now react to it. Both outputs will have the UUID and the output (as an ArrayList). This can then be used to work with.
```
- output:abc_def.ddd:cmd:/warp p
```
By the way, everything behind the second : doesn't matter. There must be only at least 2 : (say here after "output:abc_def.ddd:"), and before and after all : something stand to be classified (So minimum "output:abc_def.ddd:cmd" must stand there). Furthermore, in all "output" lines no Replacer is replaced. This should be done by the other plugins!

```
- event:herepluginname
```
This line here, handles that the query is output as an event with the plugin name "herepluginname". The specified UUID is also supplied.

Method 2 then handles the actual complex query. Different to the SimpleConditionQuery it handles its variables as HashMap with Key and Value as String. This means that external variables can be processed here as well. More about this below.

# ConditionVariable
As variables for ConditionQueryParse there are 3 possibilities:

PlaceholderAPI, for this the actual variable must start and end with a %.

Condition as entries through the Condition Interface. These can be called whatever they want, but there are also reserved terms that do not work. So it would be advisable to always write the condition "yourpluginname-theactualterm".

The reserved variables. Most variables are exactly what they say. Look up almost all of them [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Player.html). These are empty in the description.
|variable name|description|
|---------|---------|
|AbsorptionAmount||
|AllowFlight||
|ArrowCooldown||
|ArrowsInBody||
|AttackCooldown||
|CanPickupItems||
|ClientViewDistance||
|Exhaustion||
|Exp|The total exp of the player. (Not the progress to the next level)|
|EyeHeight||
|FallDistance||
|FireTicks||
|FoodLevel||
|Health||
|Level||
|MaxHealth||
|RemainingAir||
|SaturatedRainRate||
|StarvationRate||
|TotalExperience||
|UnsaturatedRegenRate||
|WalkSpeed||
|CustomName||
|DisplayName||
|PlayerName||
|Server|The server the player is on|
|PlayerUUID||
|World|The world on which the player is located.|
|isBanned||
|isBlocking||
|isClimbing||
|isCollidable||
|isCustomNameVisible||
|isDead||
|isFlying||
|isFrozen||
|isGliding||
|isGlowing||
|isHandRaised||
|isInsideVehicle||
|isInvisible||
|isInvulnerable||
|isInWater||
|isOnline||
|isOp||
|isRiptiding||
|isSilent||
|isSleeping||
|isSleepingIgnored||
|isSneaking||
|isSprinting||
|isSwimming||
|isVisualFire||
|isWhitelisted||
|hasGravity||