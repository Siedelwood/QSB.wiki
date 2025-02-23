# Module <code>tqsb_x_acomp</code>
Gibt die ID des kontrollierenden Spielers zurück.
 Der erste als menschlich
 definierte Spieler wird als kontrollierender Spieler angenommen.</p>

<p> <p><b>Alias:</b> PlayerGetPlayerID</p>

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



### API.DisableAutomaticQuickSave (_Flag)

Aktiviert oder deaktiviert die automatische Speicherung der History Edition.

 <b>Hinweis</b>: Diese Funktion hat keinen Effekt beim Originalspiel. Nur die
 History Edition erzeugt automatische Spielstände.

 <b>QSB:</b> API.DisableAutoSave(_Flag)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  HE Quicksave deaktivieren |




**Beispiel:**
<ul>


<pre class="example">HE-Quicksave deaktivieren: API.DisableAutomaticQuickSave(<span class="keyword">true</span>)&lt;br&gt;
HE-Quicksave aktivieren: API.DisableAutomaticQuickSave(<span class="keyword">false</span>)</pre>


</ul>



### API.GetRelativePosition (_target, _distance, _angle, _BuildingRealPos)

Errechnet eine Position relativ im angegebenen Winkel und Position zur
 Basisposition.  Die Basis kann ein Entity oder eine Positionstabelle sein.
 Im Endeffekt ist es nur ein Alias für API.GetCirclePosition.

 <p><b>Alias:</b> GetRelativePos</p>



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _target |  |              Basisposition (Skriptname, ID oder Position) |
| _distance | <span class="type">number</span> |            Entfernung |
| _angle | <span class="type">number</span> |               Winkel |
| _BuildingRealPos | <span class="type">boolean</span> |     Optional: Gebäudemitte statt Gebäudeeingang |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> | Position |



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> RelativePostion = API.GetRelativePosition(<span class="string">"pos1"</span>, <span class="number">1000</span>, <span class="number">32</span>);

<span class="keyword">local</span> RelativePostion = API.GetRelativePosition(<span class="string">"pos1"</span>, <span class="number">1000</span>, <span class="number">32</span>, <span class="keyword">true</span>);</pre>


</ul>



### API.UseBreedSheeps (_Flag)

Erlaube oder verbiete dem Spieler Schafe zu züchten.

 Die Zucht wird immer synchron für alle Spieler erlaubt oder verboten.

 <b>QSB:</b> API.ActivateSheepBreeding(_Flag)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Schafzucht aktiv/inaktiv |





### API.UseBreedCattle (_Flag)

Erlaube oder verbiete dem Spieler Kühe zu züchten.

 Die Zucht wird immer synchron für alle Spieler erlaubt oder verboten.

 <b>QSB:</b> API.ActivateCattleBreeding(_Flag)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Kuhzucht aktiv/inaktiv |





### API.SetSheepBabyMode (_Flag)

Aktiviert oder deaktiviert den "Baby Mode" für Schafe.

 Ist der Modus aktiv, werden neu gekaufte Tiere mit 40% ihrer Große erzeugt
 und wachseln allmählich heran. Dies ist nur kosmetisch und hat keinen
 Einfluss auf ihre Funktion.

 <b>QSB:</b> API.ConfigureSheepBreeding(_Data)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Baby Mode aktivieren/deaktivieren |





### API.SetCattleBabyMode (_Flag)

Aktiviert oder deaktiviert den "Baby Mode" für Kühe.

 Ist der Modus aktiv, werden neu gekaufte Tiere mit 40% ihrer Große erzeugt
 und wachseln allmählich heran. Dies ist nur kosmetisch und hat keinen
 Einfluss auf ihre Funktion.

 <b>QSB:</b> API.ConfigureCattleBreeding(_Data)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Baby Mode aktivieren/deaktivieren |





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





### API.InterfaceHideBuildMenu (_Flag)

Versteckt das Baumenü oder blendet es ein.

 <p><b>Hinweis:</b> Diese Änderung bleibt auch nach dem Laden eines Spielstandes
 aktiv und muss explizit zurückgenommen werden!</p>

 <b>QSB:</b> API.HideBuildMenu(_Flag)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Widget versteckt |





### API.InterfaceHideMinimap (_Flag)

Graut die Minimap aus oder macht sie wieder verwendbar.

 <p><b>Hinweis:</b> Diese Änderung bleibt auch nach dem Laden eines Spielstandes
 aktiv und muss explizit zurückgenommen werden!</p>

 <b>QSB:</b> API.HideMinimap(_Flag)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Widget versteckt |





### API.InterfaceHideToggleMinimap (_Flag)

Versteckt den Umschaltknopf der Minimap oder blendet ihn ein.

 <p><b>Hinweis:</b> Diese Änderung bleibt auch nach dem Laden eines Spielstandes
 aktiv und muss explizit zurückgenommen werden!</p>

 <b>QSB:</b> API.HideToggleMinimap(_Flag)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Widget versteckt |





### API.InterfaceHideDiplomacyMenu (_Flag)

Versteckt den Button des Diplomatiemenü oder blendet ihn ein.

 <p><b>Hinweis:</b> Diese Änderung bleibt auch nach dem Laden eines Spielstandes
 aktiv und muss explizit zurückgenommen werden!</p>

 <b>QSB:</b> API.HideDiplomacyMenu(_Flag)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Widget versteckt |





### API.InterfaceHideProductionMenu (_Flag)

Versteckt den Button des Produktionsmenü oder blendet ihn ein.

 <p><b>Hinweis:</b> Diese Änderung bleibt auch nach dem Laden eines Spielstandes
 aktiv und muss explizit zurückgenommen werden!</p>

 <b>QSB:</b> API.HideProductionMenu(_Flag)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Widget versteckt |





### API.InterfaceHideWeatherMenu (_Flag)

Versteckt den Button des Wettermenüs oder blendet ihn ein.

 <p><b>Hinweis:</b> Diese Änderung bleibt auch nach dem Laden eines Spielstandes
 aktiv und muss explizit zurückgenommen werden!</p>

 <b>QSB:</b> API.HideWeatherMenu(_Flag)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Widget versteckt |





### API.InterfaceHideBuyTerritory (_Flag)

Versteckt den Button zum Territorienkauf oder blendet ihn ein.

 <p><b>Hinweis:</b> Diese Änderung bleibt auch nach dem Laden eines Spielstandes
 aktiv und muss explizit zurückgenommen werden!</p>

 <b>QSB:</b> API.HideBuyTerritory(_Flag)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Widget versteckt |





### API.InterfaceHideKnightAbility (_Flag)

Versteckt den Button der Heldenfähigkeit oder blendet ihn ein.

 <p><b>Hinweis:</b> Diese Änderung bleibt auch nach dem Laden eines Spielstandes
 aktiv und muss explizit zurückgenommen werden!</p>

 <b>QSB:</b> API.HideKnightAbility(_Flag)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Widget versteckt |





### API.InterfaceHideKnightButton (_Flag)

Versteckt den Button zur Heldenselektion oder blendet ihn ein.

 <p><b>Hinweis:</b> Diese Änderung bleibt auch nach dem Laden eines Spielstandes
 aktiv und muss explizit zurückgenommen werden!</p>

 <b>QSB:</b> API.HideKnightButton(_Flag)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Widget versteckt |





### API.InterfaceHideSelectionButton (_Flag)

Versteckt den Button zur Selektion des Militärs oder blendet ihn ein.

 <p><b>Hinweis:</b> Diese Änderung bleibt auch nach dem Laden eines Spielstandes
 aktiv und muss explizit zurückgenommen werden!</p>

 <b>QSB:</b> API.HideSelectionButton(_Flag)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Widget versteckt |





### API.SpeedLimitSet (_Limit)

Diese Funktion setzt die maximale Spielgeschwindigkeit bis zu der das Spiel
 beschleunigt werden kann.

 <b>QSB:</b> API.SetSpeedLimit(_Limit)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Limit | <span class="type">number</span> |  Obergrenze für Spielgeschwindigkeit |





### API.InterfaceSetIcon (_WidgetID, _Coordinates, _Size, _Name)

Setzt einen Icon aus einer benutzerdefinierten Icon Matrix.

 Es wird also die Grafik eines Button oder Icon mit einer neuen Grafik
 ausgetauscht.

 Dabei müssen die Quellen nach gui_768, gui_920 und gui_1080 in der
 entsprechenden Größe gepackt werden. Die Ordner liegen in graphics/textures.
 Jede Map muss einen eigenen eindeutigen Namen für jede Grafik verwenden.

 <u>Größen:</u>
 Die Gesamtgröße ergibt sich aus der Anzahl der Buttons und der Pixelbreite
 für die jeweilige Grö0e. z.B. 64 Buttons -> Größe * 8 x Größe * 8
 <ul>
 <li>768: 41x41</li>
 <li>960: 52x52</li>
 <li>1200: 64x64</li>
 </ul>

 <u>Namenskonvention:</u>
 Die Namenskonvention wird durch das Spiel vorgegeben. Je nach Größe sind
 die Namen der Matrizen erweitert mit .png, big.png und verybig.png. Du
 gibst also niemals die Dateiendung mit an!
 <ul>
 <li>Für normale Icons: _Name .. .png</li>
 <li>Für große Icons: _Name .. big.png</li>
 <li>Für riesige Icons: _Name .. verybig.png</li>
 </ul>

 <b>QSB:</b> API.SetIcon(_WidgetID, _Coordinates, _Size, _Name)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _WidgetID | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Widgetpfad oder ID |
| _Coordinates | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> |  Koordinaten |
| _Size | <span class="type">number</span> |  Größe des Icon |
| _Name | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Name der Icon Matrix |





### API.InterfaceSetTooltipNormal (_Title, _Text, _DisabledText)

Ändert den Beschreibungstext eines Button oder eines Icon.

 Wichtig ist zu beachten, dass diese Funktion in der Update-Funktion des
 Button oder Icon ausgeführt werden muss.

 Die Funktion kann auch mit deutsch/english lokalisierten Tabellen als
 Text gefüttert werden. In diesem Fall wird der deutsche Text genommen,
 wenn es sich um eine deutsche Spielversion handelt. Andernfalls wird
 immer der englische Text verwendet.

 <b>QSB:</b> API.SetTooltipNormal(_Title, _Text, _DisabledText)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Title | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |         Titel des Tooltip |
| _Text | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |          Text des Tooltip |
| _DisabledText | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Textzusatz wenn inaktiv |





### API.InterfaceSetTooltipCosts (_Title, _Text, _DisabledText, _Costs, _InSettlement)

Ändert den Beschreibungstext und die Kosten eines Button.

 Wichtig ist zu beachten, dass diese Funktion in der Update-Funktion des
 Button oder Icon ausgeführt werden muss.

 <b>QSB:</b> API.SetTooltipCosts(_Title, _Text, _DisabledText, _Costs, _InSettlement)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Title | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |         Titel des Tooltip |
| _Text | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |          Text des Tooltip |
| _DisabledText | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Textzusatz wenn inaktiv |
| _Costs | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> |         Kostentabelle |
| _InSettlement | <span class="type">boolean</span> |  Kosten in Siedlung suchen |



### Verwandte Themen:
<ul>


<a href="tqsb_x_acomp.html#API.InterfaceSetTooltipNormal">API.InterfaceSetTooltipNormal</a>


</ul>




### API.InterfaceGetTerritoryName (_TerritoryID)

Gibt den Namen des Territoriums zurück.

 <b>QSB:</b> API.GetTerritoryName(_TerritoryID)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _TerritoryID | <span class="type">number</span> |  ID des Territoriums |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> | Name des Territorium |




### API.InterfaceGetPlayerName (_PlayerID)

Gibt den Namen des Spielers zurück.

 <b>QSB:</b> API.GetPlayerName(_PlayerID)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  ID des Spielers |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> | Name des Spielers |




### API.InterfaceSetPlayerName (_PlayerID, _Name)

Gibt dem Spieler einen neuen Namen.

 <b>QSB:</b> API.SetPlayerName(_PlayerID, _Name)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  ID des Spielers |
| _Name | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Name des Spielers |





### API.InterfaceSetPlayerColor (_PlayerID, _Color, _Logo, _Pattern)

Setzt eine andere Spielerfarbe.

 <b>QSB:</b> API.SetPlayerColor(_PlayerID, _Color, _Logo, _Pattern)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  ID des Spielers |
| _Color | <span class="type">number</span> |  Spielerfarbe |
| _Logo | <span class="type">number</span> |  Logo (optional) |
| _Pattern | <span class="type">number</span> |  Pattern (optional) |





### API.InterfaceSetPlayerPortrait (_PlayerID, _Portrait)

Setzt das Portrait eines Spielers.

 Dabei gibt es 3 verschiedene Varianten:
 <ul>
 <li>Wenn _Portrait nicht gesetzt wird, wird das Portrait des Primary
 Knight genommen.</li>
 <li>Wenn _Portrait ein existierendes Entity ist, wird anhand des Typs
 das Portrait bestimmt.</li>
 <li>Wenn _Portrait der Modellname eines Portrait ist, wird der Wert
 als Portrait gesetzt.</li>
 </ul>

 Wenn kein Portrait bestimmt werden kann, wird H_NPC_Generic_Trader verwendet.

 <b>QSB:</b> API.SetPlayerPortrait(_PlayerID, _Portrait)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  ID des Spielers |
| _Portrait | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Name des Models |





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



### API.SetEntityOrientation (_Entity, _Orientation)

Setzt die Ausrichtung des Entity.

 <b>Alias</b>: SetOrientation



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity |  |   Entity (Scriptname oder ID) |
| _Orientation | <span class="type">number</span> |  Neue Ausrichtung |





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



### API.TravelingSalesmanCreate (_Description)

Erstellt einen fahrender Händler mit zufälligen Angeboten.

 Soll immer das selbe angeboten werden, darf es nur genauso viele Angebote
 geben, wie als Maximum gesetzt wird.

 Es kann mehr als einen fahrender Händler auf der Map geben.

 <h5>Angebote</h5>
 Es können Waren, Soldaten oder Entertainer angeboten werden. Aus allen
 definierten Angeboten werden zufällig Angebote in der angegebenen Mange
 ausgesucht und gesetzt.

 <h5>Routen</h5>
 Um die Route anzugeben, wird ein Name eingegeben. Es werden alle fortlaufend
 nummerierte Punkte mit diesem Namen gesucht. Alternativ kann auch eine
 Liste von Punkten angegeben werden. Es muss mindestens 2 Punkte geben.

 <b>Alias</b>: TravelingSalesmanActivate

 <b>QSB:</b> API.InitHarbor(_PlayerID, ...)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Description | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> |  Definition des Händlers |




**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> TraderDescription = {
    PlayerID   = <span class="number">2</span>,       <span class="comment">-- Partei des Hafen
</span>    Path       = <span class="string">"SH2WP"</span>, <span class="comment">-- Pfad (auch als Table einzelner Punkte möglich)
</span>    Duration   = <span class="number">150</span>,     <span class="comment">-- Ankerzeit in Sekunden (Standard: 360)
</span>    Interval   = <span class="number">3</span>,       <span class="comment">-- Monate zwischen zwei Anfarten (Standard: 2)
</span>    OfferCount = <span class="number">4</span>,       <span class="comment">-- Anzahl Angebote (1 bis 4) (Standard: 4)
</span>    NoIce      = <span class="keyword">true</span>,    <span class="comment">-- Schiff kommt nicht im Winter (Standard: false)
</span>    OldHarbor  = <span class="keyword">true</span>,     <span class="comment">-- Optional, Angebote werden mit Verlassen des Schiffs wieder entfernt (Standard: false)
</span>    Name       = <span class="string">"Route1"</span>, <span class="comment">-- Optional, Pro Hafen kann nur eine Route diesen Namen haben. Wird zum Entfernen und Verändern von Routen benutzt.
</span>    Offers = {
        <span class="comment">-- Angebot, Menge
</span>        {<span class="string">"G_Gems"</span>, <span class="number">5</span>},
        {<span class="string">"G_Iron"</span>, <span class="number">5</span>},
        {<span class="string">"G_Beer"</span>, <span class="number">2</span>},
        {<span class="string">"G_Stone"</span>, <span class="number">5</span>},
        {<span class="string">"G_Sheep"</span>, <span class="number">1</span>},
        {<span class="string">"G_Cheese"</span>, <span class="number">2</span>},
        {<span class="string">"G_Milk"</span>, <span class="number">5</span>},
        {<span class="string">"G_Grain"</span>, <span class="number">5</span>},
        {<span class="string">"G_Broom"</span>, <span class="number">2</span>},
        {<span class="string">"U_CatapultCart"</span>, <span class="number">1</span>},
        {<span class="string">"U_MilitarySword"</span>, <span class="number">3</span>},
        {<span class="string">"U_MilitaryBow"</span>, <span class="number">3</span>}
    },
};
API.TravelingSalesmanCreate(TraderDescription);</pre>


</ul>



### API.AddFlights (_Cutscene)

Erzeugt die Funktionen zur Erstellung von Flights in einer Cutsceme und
 bindet sie an die Cutscene.  Diese Funktion muss vor dem Start einer
 Cutscene aufgerufen werden um Flights hinzuzufügen.
 <ul>
 <li><a href="#AF">AF</a></li>
 </ul>

 <b>Alias</b>: AddFlights

 <b>QSB:</b> API.AddCutscenePages(_Cutscene)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Cutscene | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> |  Cutscene Definition |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">function</span> | <a href="#AF">AF</a> |




### API.CutsceneStart (_Cutscene)

Startet eine Cutscene.

 Die einzelnen Flights einer Cutscene werden als CS-Dateien definiert.

 Eine Cutscene besteht aus den einzelnen Kameraflügen, also Flights, und
 speziellen Feldern, mit denen weitere Einstellungen gemacht werden können.
 Siehe dazu auch das Briefing System für einen Vergleich.

 Die Funktion gibt die ID der Cutscene zurück, mit der geprüft werden kann,
 ob die Cutscene beendet ist.

 <b>Alias</b>: StartCutscene

 <b>QSB:</b> API.StartCutscene(_Cutscene, _Name, _PlayerID)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Cutscene | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> |  Cutscene table |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | ID der Cutscene |



