# Description
ModifierAndValueEntryController (MAVEC) is background working plugin, which has a task to manage all modifiers and value entries. It means that external plugins register their modifiers and value entries via InterfaceHub. Then all other plugins can apply additive and multiplicative values to the modifiers to have e.g. more/less homes than players. And on the value entries serves as storage for boolean, numbers and/or text values.
But MAVEC has another background mechanic, the ConditionQueryParser function. The CQP has the task to convert various query as a test into a boolean (true/false) value and then take an action if the boolean value is true. Thus in text form "If, else if" (if, else if, else) queries can be made. All this with variables. (Depending on what variables are, a third plugin must use them itself). But there are also all standard variables, which MAVEC uses itself. This includes the own modifiers and ValueEntries as well as various vanilla values and PlacerholderApi values.

# Features
- Manage all modifiers
- Calculation of all existing modifiers with a base value.
- Manage all ValueEntrys