# Module <code>tqsb_x_acomp</code>
Die Kompatibilitätsfunktionen dienen dazu, dass die alte Schnittstelle der früheren QSB möglichst abgedeckt wird.
 <b>Hinweis</b>: Diese Funktionen sind derzeit nur in der qsb<em>comp.lua bzw qsb</em>comp.luac enthalten.
### API.ActivateIO (_ScriptName, _State)
Aktiviert ein interaktives Objekt, sodass es benutzt werden kann.

 Der State bestimmt, ob es immer aktiviert werden kann, oder ob der Spieler
 einen Helden benutzen muss. Wird der Parameter weggelassen, muss immer ein
 Held das Objekt aktivieren.

 <b>QSB:</b> API.ActivateIO(_ScriptName, _State)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |   Skriptname des IO |
| _State | <span class="type">number</span> |        Aktivierungszustand |




**Beispiel:**
<ul>


<pre class="example">API.ActivateIO(<span class="string">"Haus1"</span>, <span class="number">0</span>)
API.ActivateIO(<span class="string">"Hut1"</span>)</pre>


</ul>


### API.AddSaveGameAction (_Function)
Registriert eine Funktion, die nach dem laden ausgeführt wird.

 <b>Alias</b>: AddOnSaveGameLoadedAction



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Function | <span class="type">function</span> |  Funktion, die ausgeführt werden soll |




**Beispiel:**
<ul>


<pre class="example">SaveGame = <span class="keyword">function</span>()
    API.Note(<span class="string">"foo"</span>)
<span class="keyword">end</span>
API.AddSaveGameAction(SaveGame)</pre>


</ul>


### API.Confront (_entity, _entityToLookAt)
Lässt zwei Entities sich gegenseitig anschauen.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _entity |  |          Entity (Skriptname oder ID) |
| _entityToLookAt |  |  Ziel (Skriptname oder ID) |




**Beispiel:**
<ul>


<pre class="example">API.Confront(<span class="string">"Hakim"</span>, <span class="string">"Alandra"</span>)</pre>


</ul>


### API.DeactivateIO (_ScriptName)
Deaktiviert ein Interaktives Objekt, sodass es nicht mehr vom Spieler
 aktiviert werden kann.

 <b>QSB:</b> API.DeactivateIO(_ScriptName)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Skriptname des IO |




**Beispiel:**
<ul>


<pre class="example">API.DeactivateIO(<span class="string">"Hut1"</span>)</pre>


</ul>


### API.EnsureScriptName (_EntityID)
Gibt dem Entity einen eindeutigen Skriptnamen und gibt ihn zurück.
 Hat das Entity einen Namen, bleibt dieser unverändert und wird
 zurückgegeben.

 <b>QSB:</b> API.CreateEntityName(_EntityID)
 <b>Alias:</b> GiveEntityName



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _EntityID | <span class="type">number</span> |  Entity ID |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> | Skriptname |



**Beispiel:**
<ul>


<pre class="example">Skriptname = API.EnsureScriptName(_EntityID)</pre>


</ul>


### API.InstanceTable (_Source, _Dest)
Kopiert eine komplette Table und gibt die Kopie zurück.  Tables können
 nicht durch Zuweisungen kopiert werden. Verwende diese Funktion. Wenn ein
 Ziel angegeben wird, ist die zurückgegebene Table eine Vereinigung der 2
 angegebenen Tables.
 Die Funktion arbeitet rekursiv.

 <b>QSB:</b> table.copy(_Source, _Dest)
 <b>Alias:</b> CopyTableRecursive



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Source | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> |  Quelltabelle |
| _Dest | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> |    (optional) Zieltabelle |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> | Kopie der Tabelle |



**Beispiel:**
<ul>


<pre class="example">Table = {<span class="number">1</span>, <span class="number">2</span>, <span class="number">3</span>, {a = <span class="keyword">true</span>}}
Copy = API.InstanceTable(Table)</pre>


</ul>


### API.LocateEntity (_Entity)
Lokalisiert ein Entity auf der Map.  Es können sowohl Skriptnamen als auch
 IDs verwendet werden. Wenn das Entity nicht gefunden wird, wird eine
 Tabelle mit XYZ = 0 zurückgegeben.

 <b>QSB:</b> API.GetPosition(_Entity)
 <p><b>Alias:</b> GetPosition</p>



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity |  |  Entity (Skriptname oder ID) |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> | Positionstabelle {X= x, Y= y, Z= z} |



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> Position = API.LocateEntity(<span class="string">"Hans"</span>)</pre>


</ul>


### API.RealTimeWait (_Waittime, _Action, ...)
Wartet die angebene Zeit in realen Sekunden und führt anschließend das
 Callback aus.  Die Ausführung erfolgt asynchron. Das bedeutet, dass das
 Skript weiterläuft.

 Hinweis: Einmal gestartet, kann wait nicht beendet werden.

 <b>QSB:</b> API.StartRealTimeDelay(_Waittime, _Function, ...)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Waittime | <span class="type">number</span> |  Wartezeit in realen Sekunden |
| _Action | <span class="type">function</span> |  Callback-Funktion |
| ... |  |  Liste der Argumente |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | Vergangene reale Zeit |



### API.Round (_Value, _DecimalDigits)
Rundet eine Dezimalzahl kaufmännisch ab.

 <b>Hinweis</b>: Es wird manuell gerundet um den Rundungsfehler in der
 History Edition zu umgehen.

 <p><b>Alias:</b> Round</p>



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Value | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |          Zu rundender Wert |
| _DecimalDigits | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Maximale Dezimalstellen |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | Abgerundete Zahl |



### API.StartEventJob (_EventType, _Function, ...)
Erzeugt einen neuen Event-Job.

 <b>Hinweis</b>: Nur wenn ein Event Job mit dieser Funktion gestartet wird,
 können ResumeJob und YieldJob auf den Job angewendet werden.

 <b>Hinweis</b>: Events.LOGIC_EVENT_ENTITY_CREATED funktioniert nicht!

 <b>Hinweis</b>: Wird ein Table als Argument an den Job übergeben, wird eine
 Kopie angeleigt um Speicherprobleme zu verhindern. Es handelt sich also um
 eine neue Table und keine Referenz!

 <b>QSB:</b> API.StartJobByEventType (_EventType, _Function, ...)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _EventType | <span class="type">number</span> |  Event-Typ |
| _Function |  |   Funktion (Funktionsreferenz oder String) |
| ... |  |             Optionale Argumente des Job |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | ID des Jobs |



### API.TraverseTable (_Data, _Table)
Sucht in einer eindimensionalen Table nach einem Wert.  Das erste Auftreten des Suchwerts wird als Erfolg gewertet. Es können praktisch alle Lua-Werte gesucht werden.

 <b>QSB:</b> table.contains(_Data, _Table)
 <b>Alias:</b> Inside



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Data |  |  Gesuchter Eintrag (multible Datentypen) |
| _Table | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> |  Tabelle, die durchquert wird |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">boolean</span> | Wert gefunden |



**Beispiel:**
<ul>


<pre class="example">Table = {<span class="number">1</span>, <span class="number">2</span>, <span class="number">3</span>, {a = <span class="keyword">true</span>}}
<span class="keyword">local</span> Found = API.TraverseTable(<span class="number">3</span>, Table)</pre>


</ul>


### API.ValidatePosition (_Pos)
Prüft, ob eine Positionstabelle eine gültige Position enthält.

 Eine Position ist Ungültig, wenn sie sich nicht auf der Welt befindet.
 Das ist der Fall bei negativen Werten oder Werten, welche die Größe
 der Welt übersteigen.

 <b>QSB:</b> API.IsValidPosition(_Pos)
 <p><b>Alias:</b> IsValidPosition</p>



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Pos | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> |  Positionstable {X= x, Y= y} |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">boolean</span> | Position ist valide |



### API.AddHotKey (_Key, _Description)
Fügt eine Beschreibung zu einem selbst gewählten Hotkey hinzu.

 Ist der Hotkey bereits vorhanden, wird -1 zurückgegeben.

 <b>QSB:</b> API.AddShortcutEntry(_Key, _Description)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Key | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |          Tastenkombination |
| _Description | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Beschreibung des Hotkey |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | Index oder Fehlercode |



### API.RemoveHotKey (_ID)
Entfernt eine Beschreibung eines selbst gewählten Hotkeys.

 <b>QSB:</b> API.RemoveShortcutEntry(_ID)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ID | <span class="type">number</span> |  Index in Table |




### API.GetEntitiesOfCategoryInTerritory (_PlayerID, _Category, _Territory)
Ermittelt alle Entities in der Kategorie auf dem Territorium und gibt
 sie als Liste zurück.

 <b>QSB:</b> API.SearchEntitiesOfCategoryInTerritory(_Territory, _Category, _PlayerID)
 <p><b>Alias:</b> GetEntitiesOfCategoryInTerritory</p>



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |     PlayerID [0-8] oder -1 für alle |
| _Category | <span class="type">number</span> |   Kategorie, der die Entities angehören |
| _Territory | <span class="type">number</span> |  Zielterritorium |




**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> Found = API.GetEntitiesOfCategoryInTerritory(<span class="number">1</span>, EntityCategories.Hero, <span class="number">5</span>)</pre>


</ul>


### API.AddCustomBuildingButton (_Index, _Action, _Tooltip, _Update)
Fügt einen optionalen Gebäudeschalter hinzu.  Der Index bestimmt, welcher
 der beiden möglichen Buttons verwendet wird.

 Mit dieser Funktion können zwei ungenutzte Buttons im Gebäudemenu mit einer
 Funktionalität versehen werden. Es obliegt dem Mapper für welche Gebäude
 der Button angezeigt wird und welche Funktion er hat. Es ist nicht möglich
 Kosten im Tooltip anzuzeigen.

 Jeder Button kann immer nur mit einer Aktion versehen werden. Soll die
 Aktion für verschiedene Gebäudetypen unterschiedlich sein, muss in der
 Aktion eine Fallunterscheidung durchgeführt werden.

 Ein optionaler Button benötigt immer drei Funktionen:
 <ul>
 <li>Action: Steuert, was der Button tut.</li>
 <li>Tooltip: Steuert, welcher Beschreibungstext angezeigt wird.</li>
 <li>Update: Steuert, wann und wie der Button angezeigt wird.</li>
 </ul>
 Alle drei Funktionen erhalten die ID des Buttons und die ID des Gebäudes,
 das gerade selektiert ist.

 <b>QSB:</b> API.AddBuildingButton(_Action, _Tooltip, _Update)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Index | <span class="type">number</span> |  Index des Buttons |
| _Action | <span class="type">function</span> |  Aktion des Buttons |
| _Tooltip | <span class="type">function</span> |  Tooltip Control |
| _Update | <span class="type">function</span> |  Button Update |




**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Aktion
</span><span class="keyword">function</span> ExampleButtonAction(_WidgetID, _BuildingID)
    GUI.AddNote(<span class="string">"Hier passiert etwas!"</span>);
<span class="keyword">end</span>
<span class="comment">-- Tooltip
</span><span class="keyword">function</span> ExampleButtonTooltip(_WidgetID, _BuildingID)
    UserSetTextNormal(<span class="string">"Beschreibung"</span>, <span class="string">"Das ist die Beschreibung!"</span>);
<span class="keyword">end</span>
<span class="comment">-- Update
</span><span class="keyword">function</span> ExampleButtonUpdate(_WidgetID, _BuildingID)
    SetIcon(_WidgetID, {<span class="number">1</span>, <span class="number">1</span>});
<span class="keyword">end</span>

<span class="comment">-- Beispiel für einen einfachen Button, der immer angezeigt wird, das Bild
</span><span class="comment">-- eines Apfels trägt und eine Nachricht anzeigt.
</span>API.AddCustomBuildingButton(<span class="number">1</span>, ExampleButtonAction, ExampleButtonTooltip, ExampleButtonUpdate);</pre>


</ul>


### API.RemoveCustomBuildingButton (_Index)
Entfernt den optionalen Gebäudeschalter mit dem angegebenen Index.

 <b>QSB:</b> API.RemoveCustomBuildingButton(_Index)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Index | <span class="type">number</span> |  Index des Buttons |




**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Entfernt die Konfiguration für Button 1
</span>API.RemoveCustomBuildingButton(<span class="number">1</span>);</pre>


</ul>


