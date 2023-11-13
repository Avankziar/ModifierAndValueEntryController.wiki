# Was ist der ConditionQueryParser
Das Interface ConditionQueryParser ist im Endeffekt ein Möglichkeit, Abfragen "Wenn, wenn sonst" in Text zu verfassen, mit Variabeln auszustatten und diese dann auswerten zu lassen um einen Ausgabe (das was zu tuen ist) zu erhalten. Alle QueryParser(AbfrageParser) sind in verschiedene Ebenen zu unterteilen:

## BaseConditionQuery
Die BaseConditionQuery Methode ist dafür da um einfachste boolische Werte zu determinieren.
```
public boolean parseBaseConditionQuery(String conditionQuery);
```

Der String conditionQuery ist hier als die eigentliche Abfrage in Textform zu sehen. Die muss aber in einem bestimmten Format geschrieben sein. Dabei gilt:
```
"Wert1:Vergleichoperation:Wert2"
```
Mögliche Vergleichsoperatoren sind:
```
Für Boolische(true/false) gelten:
"==" für "gleich"
"!=" für "ungleich"
Beispiel: "true:==:false" gibt false(falsch) heraus.

Für Numerische Werte(10 oder 10.1)(integer, long, float und double) gelten:
"==" für gleich
"!=" für ungleich
">"  für Wert1 ist größer als Wert2
"<"  für Wert1 ist kleiner als Wert2
">=" für Wert1 ist größer oder gleich als Wert2
"<=" für Wert1 ist kleiner oder gleich als Wert2

Für Textwerte(Einzelne Zeichen, Wörter oder ganze Sätze) gelten:
"eq"(equals)                      für gleich
"neq"(not equals)                 für ungleich
"eqic"(equalsIgnoreCase)          für gleich ungeachtet der Groß- und Kleinschreibung
"neqic"(not equalsIgnoreCase)     für ungleich ungeachtet der Groß- und Kleinschreibung
"cont"(contains)                  für enhält
"ncont"(not contains)             für enthält nicht
"contic"(containsIgnoreCase)      für enthält ungeachtet der Groß und Kleinschreibung
"ncontic"(not containsIgnoreCase) für enthält nicht ungeachtet der Groß- und Kleinschreibung
```

## SimpleConditionQuery
Die SimpleConditionQuery ist dafür da einfache Abfragen, welche aus mehreren Boolischen Anweisungen bestehen zu determinieren.
```
public Boolean parseSimpleConditionQuery(String conditionQuery, LinkedHashMap<String, Boolean> variables);
```

Anzumerken sein, bei der Anwendung dieser Methode kann diese "null" als Wert rausgeben, falls die Abfrage nicht korrekt geschrieben wurde. Bspw. Wenn klammern auf aber nicht zu gehen etc. Auch sei zu sagen, dass hier schon alle Variabeln als boolische Werte als HashMap angegeben werden müssen. Heißt, es gibt keine direkte Verbindung zwischen der Methode BaseConditionQuery und der SimpleConditionQuery.

## BranchedConditionQuery
Die Hauptmethode ist die BranchedConditionQuery. Sie besteht aus 2 Möglichkeiten:
```
public ArrayList<String> parseBranchedConditionQuery(UUID uuid, UUID uuidTwo ArrayList<String> conditionQuery_Vars_Output_List)

und 

public ArrayList<String> parseBranchedConditionQuery(UUID uuid, UUID uuidTwo ArrayList<String> conditionQueryList,
			LinkedHashMap<String, String> variables, LinkedHashMap<String, ArrayList<String>> outputOptions,
			boolean asEvent, String pluginnameForPossibleEvent)
```
Methode 1 ist vorallem dafür da, alles, Abfrage/Variabeln/Ausgabe, aus einer List<String> herauszuholen(Einer möglichen Config oder ähnlichem). methode 1 sortiert alles für sich selbst und gilt dann alles weiter der Methode 2 weiter.
```
Eine Config basierende Abfrage könnte so aussehen(Muss NICHT in dieser Reihenfolge sein):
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
Nun wie wird vorgegangen? Zuerst wird alles nach Abfrage(if, elseif und else), Variable(a:.... etc.) und nach Ausgabe(output:...) sortiert. Danach werden die Variabeln in Boolische Werte umgewandelt. Dabei gilt, wenn "var1=" oder "var2=" hinter einer Variabeln Deklarierung steht, ist das eine Benuzterdefinierte Variabel ("var1=" steht dafür, diese Variabel für die erste UUID aufzulöschen. "var2=" ist für die uuidTwo gemeint. Das ermöglicht auch einen Vergleich zwischen zwei Spieler. Beide UUID können aber null sein.). Alles was nach "var1=" oder "var2=" steht, wird versucht in den Condition als Eintrag zu finden. Sollte die Condition gefunden sein, so wird noch geschaut, ob dies mit dem gleiche Namen als Bonus/Malus im gleichnamigen Interface hinterlegt war. Falls ja, werden dann diese dann auch mitgenommen. Sollte die Variable nach "var1=" oder "var2=" mit einem % starten und enden, versucht das System eine Placeholder von der PlaceholderAPI zu füllen. Sollte die Variabel nicht aufgelöst werden konnte, so bleibt der Text ohne "var1=" oder "var2=" dort stehen.

Wenn alle Variabel nun aufgelöst werden, wird mit der Auflösung der Abfrage, bspw. "if:(a && b || c):abc_def.ddd", begonnen. Sollte nun die Abfrage zutreffen, wird der Teil "abc_def.ddd" als Text zurückgegeben. Theoretisch kann das Plugin den Rückgabetext auch in ein Event verpacken und dies auslösen (Namentlich [ConditionQueryOutputEvent](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/spigot/event/misc/ConditionQueryOutputEvent.java)). Es als Event auszugeben, hat den Vorteil, dass andere Plugins, die dieses Event abhören nun darauf reagieren könnten. Bei beiden Ausgängen wird ist die UUID und die Ausgabe (als ArrayListe) vorhanden. Damit kann dann gearbeitet werden.
```
- output:abc_def.ddd:cmd:/warp p
```
Im übrigen, alles was hinter dem Zweiten : steht ist egal. Es muss nur mindestens 2 : geben (Sprich hier nach "output:abc_def.ddd:"), und vor und hinter alle : etwas stehen um eingeordnet zu werden(Also minimum "output:abc_def.ddd:cmd" muss da stehen). Desweiteren, wird in allen "output" Zeilen kein Replacer ersetzt. Dies müssten die anderen Plugins machen!

```
- event:herepluginname
```
Diese Zeile hier, handhabt, dass die Abfrage als Event mit dem Pluginnamen "herepluginname" ausgegeben wird. Die angegebene UUID wird ebenfalls mitgeliefert.

Methode 2 händelt dann die eigentliche Komplexe Abfrage. Anders zu der SimpleConditionQuery handhabt es seine Variabeln als HashMap mit Key und Value als String. Das bedeutet, dass hier auch externe Variabeln verarbeitet werden können. Mehr dazu weiter unten.

# ConditionVariable
Als Variabeln für ConditionQueryParse gibt es 5 Möglichkeiten:

PlaceholderAPI, für diese muss die eigentliche Variabel mit einem % anfangen und aufhören.<br>
Bspw. wäre sowas wie %btm_home_amount% was als Zahl aufgelöst werden würde, wieviele Homes der Spieler im BTM Plugin hätte.<br>
Beispiel:```a:var1=%btm_home_amount%:>:5```<br>
Hier im Beispiel würde man den PlaceHolder von BTM nehmen, welches eine Zahl ist und sie vergleichen gegen den zweiten Term, welches eine angegebene Zahl ist. Hier würde man abfragen ob die Anzahl der Homes des Spieler größer als 5 wären.

Simple Mathematische Formeln, können genutzt werden um bei bestimmten dingen zu helfen. Bspw. ist der PlaceHolder von AfkRecord %raw_user_total_alltime% eine Zahl, welche in Millisekunden angegeben wird. Dies ist natürlich blöd, wenn man in Stunden oder Tage vergleichen möchte.<br>
Hier wäre nun der 2. Teil des Vergleichs als MatheFormel angegebn um in genau 5 Tage in Millisekunden darzustellen.
Beispiel:```a:var1=%raw_user_total_alltime%:>:var1=math=1000*60*60*24*5```<br>

Modifier können genutzt werden um eine angegeben Zahl mit einem angegebenen Modifier zu verrechnen.<br>
Beispiel: ```a:var1=mod=<angegebene Zahl>=<angegbener Modifier>```<br>
Modifier immer als "deinpluginname-derEigentlicheBegriff" schreiben.

Sollte man nur "deinpluginname-derEigentlicheBegriff" schreiben und nicht die unteren Begriffe nutzen, so wird ein ValueEntry angenommen.<br>
Man muss sich aber bewusst sein, dass ValueEntry als Boolean, Nummer oder Text daherkommen. Deswegen Achtung bei den Vergleichen.<br>
Beispiel:```a:var1=<Hier der ValueEntry>:==:<Teil 2 des Vergleiches>```

Die reservierten Variabeln. Die meisten Variabeln sind genau das, was sie aussagen. Nachzulesen fast alle [hier](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Player.html). Diese sind bei der Beschreibung leer.
|Variabelname|Beschreibung|
|---------|---------|
|AbsorptionAmount||
|AllowFlight||
|ArrowCooldown||
|ArrowsInBody||
|AttackCooldown||
|CanPickupItems||
|ClientViewDistance||
|Exhaustion||
|Exp|Die gesamte Exp des Spielers. (Nicht der Fortschritt zum nächsten Level)|
|EyeHeight||
|FallDistance||
|FireTicks||
|FoodLevel||
|Health||
|Level||
|MaxHealth||
|RemainingAir||
|SaturatedRegenRate||
|StarvationRate||
|TotalExperience||
|UnsaturatedRegenRate||
|WalkSpeed||
|CustomName||
|DisplayName||
|PlayerName||
|Server|Der Server auf dem sich der Spieler befindet.|
|PlayerUUID||
|World|Die Welt auf dem sich der Spieler befindet.|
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