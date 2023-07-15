# Module <code>qsb_2_newbehavior</code>
Dieses Modul fügt neue Behavior für den Editor hinzu.
 <p><b>Vorausgesetzte Module:</b></p>
 <ul>
 <li><a href="qsb.html">(0) Basismodul</a></li>
 <li><a href="modules.QSB_1_GuiControl.QSB_1_GuiControl.html">(1) Anzeigekontrolle</a></li>
 <li><a href="modules.QSB_1_Entity.QSB_1_Entity.html">(1) Entitätensteuerung</a></li>
 </ul>

### Goal_AmmunitionAmount (_ScriptName, _Relation, _Amount)

Es muss eine Menge an Munition in der Kriegsmaschine erreicht werden.

 <u>Relationen</u>
 <ul>
 <li>>= - Anzahl als Mindestmenge</li>
 <li>< - Weniger als Anzahl</li>
 </ul>



#### Parameters:

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |   Name des Kriegsgerät |
| _Relation | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |
<pre><code>Mengenrelation
</code></pre>
 |
| _Amount | <span class="type">number</span> |
<pre><code>  Menge an Munition
</code></pre>
 |




### Goal_CityReputation (_Reputation)

Der Spieler muss mindestens den angegebenen Ruf erreichen.  Der Ruf muss
 in Prozent angegeben werden (ohne %-Zeichen).



#### Parameters:

| Name | Typ | Beschreibung |
|---|---|---|
| _Reputation | <span class="type">number</span> |  Benötigter Ruf |




### Goal_DestroySoldiers (_PlayerA, _PlayerB, _Amount)

Ein beliebiger Spieler muss Soldaten eines anderen Spielers zerstören.

 Dieses Behavior kann auch in versteckten Quests bentutzt werden, wenn die
 Menge an zerstörten Soldaten durch einen Feind des Spielers gefragt ist oder
 wenn ein Verbündeter oder Feind nach X Verlusten aufgeben soll.



#### Parameters:

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerA |  |  Angreifende Partei |
| _PlayerB |  |  Zielpartei |
| _Amount |  |  Menga an Soldaten |




### Goal_DestroySpawnedEntities (_SpawnPoint, _Amount, _Prefixed)

Eine Menge an Entities des angegebenen Spawnpoint muss zerstört werden.

 <b>Hinweis</b>: Eignet sich vor allem für Raubtiere!

 Wenn die angegebene Anzahl zu Beginn des Quest nicht mit der Anzahl an
 bereits gespawnten Entities übereinstimmt, wird dies automatisch korrigiert.
 (Neue Entities gespawnt bzw. überschüssige gelöscht)

 Wenn _Prefixed gesetzt ist, wird anstatt des Namen Entities mit einer
 fortlaufenden Nummer gesucht, welche mit dem Namen beginnen. Bei der
 ersten Nummer, zu der kein Entity existiert, wird abgebrochen.



#### Parameters:

| Name | Typ | Beschreibung |
|---|---|---|
| _SpawnPoint | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Skriptname des Spawnpoint |
| _Amount | <span class="type">number</span> |
<pre><code> Menge zu zerstörender Entities
</code></pre>
 |
| _Prefixed | <span class="type">number</span> |    Skriptname ist Präfix |




### Goal_FetchItems (_Positions, _Model, _Distance)

Der Spieler muss eine Anzahl an Gegenständen finden, die bei den angegebenen
 Positionen platziert werden.


#### Parameters:

| Name | Typ | Beschreibung |
|---|---|---|
| _Positions | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Präfix aller durchnummerierten Enttities |
| _Model | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |
<pre><code> Model für alle Gegenstände
</code></pre>
 |
| _Distance | <span class="type">number</span> |   Aktivierungsdistanz (0 = Default = 300) |




### Goal_MoveToPosition (_ScriptName, _Target, _Distance, _UseMarker)

Ein Entity muss sich zu einem Ziel bewegen und eine Distanz unterschreiten.

 Optional kann das Ziel mit einem Marker markiert werden.



#### Parameters:

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Skriptname des Entity |
| _Target | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |
<pre><code> Skriptname des Ziels
</code></pre>
 |
| _Distance | <span class="type">number</span> |    Entfernung |
| _UseMarker | <span class="type">boolean</span> |   Ziel markieren |




### Goal_SpyOnBuilding (_ScriptName, _CheatEarnings, _DeleteThief)

Der Spieler muss ein Gebäude mit einem Dieb ausspoinieren.

 Der Quest ist erfolgreich, sobald der Dieb in das Gebäude eindringt. Es
 muss sich um ein Gebäude handeln, das bestohlen werden kann (Burg, Lager,
 Kirche, Stadtgebäude mit Einnahmen)!

 Optional kann der Dieb nach Abschluss gelöscht werden. Diese Option macht
 es einfacher ihn durch z.B. einen Abfahrenden U_ThiefCart zu "ersetzen".

 <b>Hinweis</b>: Ein Dieb kann nur in Spezialgebäude oder Stadtgebäude
 eindringen!



#### Parameters:

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |   Skriptname des Gebäudes |
| _CheatEarnings | <span class="type">boolean</span> |   Einnahmen generieren |
| _DeleteThief | <span class="type">boolean</span> |  Dieb nach Abschluss löschen |




### Goal_StealFromBuilding (_ScriptName, _CheatEarnings)

Der Spieler muss ein bestimmtes Stadtgebäude bestehlen.

 Eine Kirche wird immer Sabotiert. Ein Lagerhaus verhält sich ähnlich zu
 einer Burg.

 <b>Hinweis</b>: Ein Dieb kann nur von einem Spezialgebäude oder einem
 Stadtgebäude stehlen!



#### Parameters:

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Skriptname des Gebäudes |
| _CheatEarnings | <span class="type">boolean</span> |   Einnahmen generieren |




### Goal_StealGold (_Amount, _TargetPlayerID, _CheatEarnings, _ShowProgress)

Der Spieler muss eine bestimmte Menge Gold mit Dieben stehlen.

 Dabei ist es egal von welchem Spieler. Diebe können Gold nur aus
 Stadtgebäude stehlen und nur von feindlichen Spielern.

 <b>Hinweis</b>: Es können nur Stadtgebäude mit einem Dieb um Gold
 erleichtert werden!



#### Parameters:

| Name | Typ | Beschreibung |
|---|---|---|
| _Amount | <span class="type">number</span> |
<pre><code>     Menge an Gold
</code></pre>
 |
| _TargetPlayerID | <span class="type">number</span> |  Zielspieler (-1 für alle) |
| _CheatEarnings | <span class="type">boolean</span> |   Einnahmen generieren |
| _ShowProgress | <span class="type">boolean</span> |    Fortschritt ausgeben |




### Goal_WinQuest (_QuestName)

Der Spieler muss einen bestimmten Quest abschließen.


#### Parameters:

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Name des Quest |




### Reprisal_ChangePlayer (_ScriptName, _NewOwner)

Ändert den Eigentümer des Entity oder des Battalions.


#### Parameters:

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Skriptname des Entity |
| _NewOwner | <span class="type">number</span> |    PlayerID des Eigentümers |




### Reprisal_SetModel (_ScriptName, _Model)

Ändert das Model eines Entity.

 In Verbindung mit Reward_SetVisible oder Reprisal_SetVisible können
 Script Entites ein neues Model erhalten und sichtbar gemacht werden.
 Das hat den Vorteil, das Script Entities nicht überbaut werden können.



#### Parameters:

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Skriptname des Entity |
| _Model | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |
<pre><code>  Neues Model
</code></pre>
 |




### Reprisal_SetPosition (_ScriptName, _Target, _LookAt, _Distance)

Ändert die Position eines Siedlers oder eines Gebäudes.

 Optional kann das Entity in einem bestimmten Abstand zum Ziel platziert
 werden und das Ziel anschauen. Die Entfernung darf nicht kleiner sein als 50!



#### Parameters:

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Skriptname des Entity |
| _Target | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |
<pre><code> Skriptname des Ziels
</code></pre>
 |
| _LookAt | <span class="type">boolean</span> |
<pre><code> Gegenüberstellen
</code></pre>
 |
| _Distance | <span class="type">number</span> |    Relative Entfernung (nur mit _LookAt) |




### Reprisal_SetVisible (_ScriptName, _Visible)

Ändert die Sichtbarkeit eines Entity.


#### Parameters:

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Skriptname des Entity |
| _Visible | <span class="type">boolean</span> |
<pre><code>Sichtbarkeit an/aus
</code></pre>
 |




### Reprisal_SetVulnerability (_ScriptName, _Vulnerable)

Macht das Entity verwundbar oder unverwundbar.

 Bei einem Battalion wirkt sich das Behavior auf alle Soldaten und den
 (unsichtbaren) Leader aus. Wird das Behavior auf ein Spawner Entity
 angewendet, werden die gespawnten Entities genommen.



#### Parameters:

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Skriptname des Entity |
| _Vulnerable | <span class="type">boolean</span> |  Verwundbarkeit an/aus |




### Reward_SetVisible (_ScriptName, _Visible)

Ändert die Sichtbarkeit eines Entity.


#### Parameters:

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Skriptname des Entity |
| _Visible | <span class="type">boolean</span> |
<pre><code>Sichtbarkeit an/aus
</code></pre>
 |




### Reward_AI_SetEntityControlled (_ScriptName, _Controlled)

Gibt oder entzieht einem KI-Spieler die Kontrolle über ein Entity.


#### Parameters:

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Skriptname des Entity |
| _Controlled | <span class="type">boolean</span> |  Durch KI kontrollieren an/aus |




### Reward_ChangePlayer (_ScriptName, _NewOwner)

Ändert den Eigentümer des Entity oder des Battalions.


#### Parameters:

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Skriptname des Entity |
| _NewOwner | <span class="type">number</span> |    PlayerID des Eigentümers |




### Reward_MoveToPosition (_ScriptName, _Destination, _Distance, _Angle)

Bewegt einen Siedler relativ zu einem Zielpunkt.

 Der Siedler wird sich zum Ziel ausrichten und in der angegeben Distanz
 und dem angegebenen Winkel Position beziehen.

 <p><b>Hinweis:</b> Funktioniert ähnlich wie MoveEntityToPositionToAnotherOne.
 </p>



#### Parameters:

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |   Skriptname des Entity |
| _Destination | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Skriptname des Ziels |
| _Distance | <span class="type">number</span> |
<pre><code>Entfernung
</code></pre>
 |
| _Angle | <span class="type">number</span> |
<pre><code>   Winkel
</code></pre>
 |




### Reward_SetModel (_ScriptName, _Model)

Ändert das Model eines Entity.

 In Verbindung mit Reward_SetVisible oder Reprisal_SetVisible können
 Script Entites ein neues Model erhalten und sichtbar gemacht werden.
 Das hat den Vorteil, das Script Entities nicht überbaut werden können.



#### Parameters:

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Skriptname des Entity |
| _Model | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |
<pre><code>  Neues Model
</code></pre>
 |




### Reward_SetPosition (_ScriptName, _Target, _LookAt, _Distance)

Ändert die Position eines Siedlers oder eines Gebäudes.

 Optional kann das Entity in einem bestimmten Abstand zum Ziel platziert
 werden und das Ziel anschauen. Die Entfernung darf nicht kleiner sein
 als 50!



#### Parameters:

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Skriptname des Entity |
| _Target | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |
<pre><code> Skriptname des Ziels
</code></pre>
 |
| _LookAt | <span class="type">number</span> |
<pre><code> Gegenüberstellen
</code></pre>
 |
| _Distance | <span class="type">number</span> |    Relative Entfernung (nur mit _LookAt) |




### Reward_SetVulnerability (_ScriptName, _Vulnerable)

Macht das Entity verwundbar oder unverwundbar.

 Bei einem Battalion wirkt sich das Behavior auf alle Soldaten und den
 (unsichtbaren) Leader aus. Wird das Behavior auf ein Spawner Entity
 angewendet, werden die gespawnten Entities genommen.



#### Parameters:

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Skriptname des Entity |
| _Vulnerable | <span class="type">boolean</span> |  Verwundbarkeit an/aus |




### Reward_VictoryWithParty ()

Der Spieler gewinnt das Spiel mit einem animierten Siegesfest.

 Wenn nach dem Sieg weiter gespielt wird, wird das Fest gelöscht.

 <h5>Multiplayer</h5>
 Nicht für Multiplayer geeignet.






### Reward_ToggleCommunityFeatures (...)

Aktiviert/Deaktiviert optionale Communityfeatures wie Rückbau, Viehzucht, etc.




#### Parameters:

| Name | Typ | Beschreibung |
|---|---|---|
| ... |  |

 |




### Trigger_AmmunitionDepleted (_ScriptName)

Startet den Quest, sobald die Munition in der Kriegsmaschine erschöpft ist.


#### Parameters:

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Skriptname des Entity |




### Trigger_OnAtLeastXOfYQuestsFailed (_MinAmount, _QuestAmount, _Quest1, _Quest2, _Quest3, _Quest4, _Quest5)

Startet den Quest, sobald mindestens X von Y Quests fehlgeschlagen sind.


#### Parameters:

| Name | Typ | Beschreibung |
|---|---|---|
| _MinAmount | <span class="type">number</span> |  Mindestens zu verlieren (max. 5) |
| _QuestAmount | <span class="type">number</span> |  Anzahl geprüfter Quests (max. 5 und >= _MinAmount) |
| _Quest1 | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |
<pre><code>  Name des 1. Quest
</code></pre>
 |
| _Quest2 | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |
<pre><code>  Name des 2. Quest
</code></pre>
 |
| _Quest3 | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |
<pre><code>  Name des 3. Quest
</code></pre>
 |
| _Quest4 | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |
<pre><code>  Name des 4. Quest
</code></pre>
 |
| _Quest5 | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |
<pre><code>  Name des 5. Quest
</code></pre>
 |




### Trigger_OnExactOneQuestIsLost (_QuestName1, _QuestName2)

Startet den Quest, wenn exakt einer von beiden Quests fehlgeschlagen ist.


#### Parameters:

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName1 | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Name des ersten Quest |
| _QuestName2 | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Name des zweiten Quest |




### Trigger_OnExactOneQuestIsWon (_QuestName1, _QuestName2)

Startet den Quest, wenn exakt einer von beiden Quests erfolgreich ist.


#### Parameters:

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName1 | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Name des ersten Quest |
| _QuestName2 | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Name des zweiten Quest |




