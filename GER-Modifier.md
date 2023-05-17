# Was ist ein Modifier
Ein Bonus oder Malus ist ein numerischer Wert, welcher additiv, substrativ, multiplikativ oder divdierend auf einen bereits vorhandenen numerischen Wert angewendet wird. In dem Plugin MAVEC wird vorallem zwischen additiven und multiplikativen Werten unterschieden, da additive Werte auch negativ sein können und multiplikative Werte kleiner als 1.0 sein können, kann man dadurch die anderen 2 Grundrechenarten ebenfalls abdecken. MAVEC ist streng genommen ein zentraler Ort, wo alle Modifier abgelegt werden um dann, bei einer Abfrage auf den mitgelieferten Grundwert angewendet werden kann. Das Resultat ergibt dann den Endwert. Anwendungsfälle können die Anzahl von Homes sein oder eine Senkung/Erhöhung irgendwelcher Steuern etc. Quasi alles, was sich numerisch erfassen lässt, kann mit MAVEC erfasst und somit auch verändert werden.

# Wie registriert man einen Modifier
Um einen Modifier zu registrieren/erstellen geht nur über die das [Interface Modifier](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/general/modifier/Modifier.java) in der IFH-Anbindung.
Dort gibt es die Methode:
```
public boolean register(String internName, String displayName, ModificationType type, String...explanation)

@param internName, ist der interne Name des BonusMalus. 
  Am besten ist es den so aufzubauen 'pluginname.toLowerCase()-<Der eigentliche Bonus/Malus Name>'

@param displayName, ist der Text, welcher im Chat angezeigt wird. 
  Dieser kann auch aus einem kleinen Satz bestehen, wenn ein Wort nicht reicht.

@param ModificationType, definiert in welche Richtung der registrierende Wert positiv oder negativ ausfällt.
  Bsp. Bei Homes ist es immer positiv mehr davon zu haben. Deshalb ModificationType.UP (Also positiv nach oben)
  Dagegen ist es immer positiv weniger Steuern zu zahlen. Deshalb ModificationType.DOWN (Also positiv nach unten)

@param String...explanation, sind mehrere Sätze und Zeilen zum erklären des Bonus/Malus.
```
Diese Methode registriert von externen Plugins ihre Modifier.

# Hinzufügen eines Modifier
Um einen Modifier einem Spieler hinzuzufügen gibt es zwei Wege. Einmal wieder über das[Interface Modifier](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/general/modifier/Modifier.java) in der IFH-Anbindung oder über dem MAVEC Befehl.<br>
Hier noch kurz eine Anmerkung: Ob ein Wert als Bonus oder als Malus zählt, muss man sich vorstellen, in welche Richtung der Wert einen positiven Einfluss auf den Spieler hat.<br>
Bsp. Bei Homes ist es immer positiv mehr davon zu haben. Deshalb Modification.UP (Also positiv nach oben). Heißt also in diesem Beispiel dass alle additiven Werte über 0 sind positiv. Alle unter 0 sind negativ. Bei multiplikative Werte sind alles über 1.0 positiv und alles unter 1.0 negativ.<br>
Dagegen ist es immer positiv weniger Steuern zu zahlen. Deshalb Modification.DOWN (Also positiv nach unten). Heißt also in diesem Beispiel dass alle additiven Werte über 0 sind negativ. Alle unter 0 sind positiv. Bei multiplikative Werte sind alles über 1.0 negativ und alles unter 1.0 positiv.

## Via Interface
Im Interface gibt es 1 Methoden um eine Modifier einem Spieler hinzufügen.<br>
```
public void addFactor(UUID uuid, String modificationName, double value, ModifierType modifierType, String internReason, String displayReason,
			@Nullable String server, @Nullable String world, @Nullable Long duration)

@param uuid, ist die UUID des Spielers.

@param modificationName, ist der Modifier interne Name.

@param value, ist der Wert welchem den Spieler additiv oder multiplikativ hinzugefügt werden soll. (Je nach genutzer Methode).

@param modifierType, ob der Wert als additiv oder multiplikativ berechnet werden soll.

@param internReason, ist ein Wort oder Satz, welcher intern genutzt wird um zu determinieren, warum der Spieler diesen Wert bekommen hat.
  Dieser sollte sehr einzigartig sein und sich durch gewisse Wiederholungen einfach zu unterscheiden um was es sich handelt.
  Bspw.: quest:kill_npc_y oder anderes.

@param displayReason, ist ein Wort oder Satz, welcher zu besseren Anzeige im Chat etc. genutzt wird.
  Bspw: Du hast den fiesen Schuft Y ausgeschaltet.

@param server, ist eine Variable, die man setzten kann, wenn man möchte, dass dieser Wert nur auf einem bestimmen Server aktiv ist.
  Diese Variable muss aber auch gesetzt werden, wenn man die Variable "world" angibt.

@param world, ist eine Variable, die man setzten kann, wenn man möchte, dass dieser Wert nur auf einer speziellen Welt aktiv ist.

@param duration, ist eine Zahl, welche definiert wie lange der Wert aktiv sein soll. Ist diese Variable null oder der Wert dahinter kleiner als 1,
  dann wird dieser Wert als permanenter Wert definiert.
```

## Via Command
Um einen Modifier über einen Befehl zu erhalten gibt es den mitgelieferten Befehl von BMC. Dieser ist konsolenfähig, somit auch von anderen Plugins ausführbar.
```
/bmc add <Modification> <Spieler> <global/server:servername/world:servername:weltname> <Wert> <ADDITION/MULTIPLICATION> <0/dd-HH:mm> <Interner Grund>  <Grund...>

<Modifier> beschreibt den internen Namen, unter den die eigentlichen Modifier dann vermerkt sind.

<Spieler> ist der Spieler, welcher der Modifier bekommt. Der Spieler muss nicht online sein. 
  Er muss aber auf dem Spieler schon mal gespielt haben.

<global/server:servername/world:servername:weltname> beschreibt unter welchem "Ort" der Modifier gespeichert ist. 
  Anzumerken sei, dass alle immer alle globalen Wert gelten. Server gelten nur, wenn man auf dem Server sich befindet. 
  Und bei der world gilt nur, wenn man sich auf dem Server und der jeweiligen Welt befindet. 
  Alle Werte werden natürlich zusammen gerechnet die gepasst haben. Heißt bei dem Befehl muss entweder <global>, 
  <server:servername> oder <world:servername:weltname> stehen. 
  Dabei die servernamen und weltennamen natürlich sollten durch die eigentlichen Namen ersetzt werden.

<Wert> ist der eigentliche numerische Wert. 
  Dabei sei anzumerken, sollte es sich um einen multiplikativen Wert handeln, so ist alles ÜBER 1.0, ein sich erhöhender Wert. 
  Bedeutet, sollte man sowas wie +10% sich vorstellen, ist das der Wert 1.1, nicht 0.1!

<ADDITION/MULTIPLICATION> setzt um welche Mathematische Operation es sich handelt.

<0/dd-HH:mm> definiert, mit Wert 0 ob es ein permanenter Modifier ist oder mit dem Format wielange der Wert noch hält. 
  Als Beispiel 365-00:00 ist genau 1 Jahr.

<Interner Grund> definiert in einem Wort, warum der Spieler den Modifier erhalten hat. 
  Bedenkt, dass dieser Grund für alles Interne gedacht ist. Bspw. wenn man diesen Modifier wieder löschen möchte.

<Grund...> definiert, warum der Spieler diesen Modifier erhalten hat. 
  Dieser Text aus mehreren Wörter ist der später dargestellte Grund. Kann auch Farben enthalten.
```