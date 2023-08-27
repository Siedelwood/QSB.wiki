# Module <code>qsb_1_guicontrol</code>
Ermöglicht, die Anzeige von Menüoptionen zu steuern.
 Es können verschiedene Anzeigen ausgetauscht werden.
 <ul>
 <li>Spielerfarbe</li>
 <li>Spielername</li>
 <li>Spielerportrait</li>
 <li>Territorienname</li>
 </ul></p>

<p> Es können verschiedene Zugriffsoptionen für den Spieler gesetzt werden.
 <ul>
 <li>Minimap anzeigen/deaktivieren</li>
 <li>Minimap umschalten anzeigen/deaktivieren</li>
 <li>Diplomatiemenü anzeigen/deaktivieren</li>
 <li>Produktionsmenü anzeigen/deaktivieren</li>
 <li>Wettermenü anzeigen/deaktivieren</li>
 <li>Baumenü anzeigen/deaktivieren</li>
 <li>Territorium einnehmen anzeigen/deaktivieren</li>
 <li>Ritterfähigkeit anzeigen/deaktivieren</li>
 <li>Ritter selektieren anzeigen/deaktivieren</li>
 <li>Militär selektieren anzeigen/deaktivieren</li>
 </ul></p>

<p> <b>Vorausgesetzte Module:</b>
 <ul>
 <li><a href="qsb.html">(0) Basismodul</a></li>
 </ul>

### QSB.ScriptEvents

Events, auf die reagiert werden kann.

| Name | Typ | Beschreibung |
|---|---|---|
| BuildingPlaced |  |       Ein Gebäude wurde in Auftrag gegeben. (Parameter: EntityID, PlayerID) |





### API.AddShortcutEntry (_Key, _Description)

Fügt eine Beschreibung zu einem benutzerdefinierten Hotkey hinzu.

 Ist der Hotkey bereits vorhanden, wird -1 zurückgegeben.

 <b>Hinweis</b>: Diese Funktionalität selbst muss mit Input.KeyBindDown oder
 Input.KeyBindUp separat implementiert werden!



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Key | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |          Tastenkombination |
| _Description | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Beschreibung des Hotkey |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | Index oder Fehlercode |




### API.GetPlayerName (_PlayerID)

Gibt den Namen des Spielers zurück.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  ID des Spielers |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> | Name des Spielers |




### API.GetTerritoryName (_TerritoryID)

Gibt den Namen des Territoriums zurück.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _TerritoryID | <span class="type">number</span> |  ID des Territoriums |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> | Name des Territorium |




### API.HideBuildMenu (_Flag)

Versteckt das Baumenü oder blendet es ein.

 <p><b>Hinweis:</b> Diese Änderung bleibt auch nach dem Laden eines Spielstandes
 aktiv und muss explizit zurückgenommen werden!</p>



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Widget versteckt |





### API.HideBuyTerritory (_Flag)

Versteckt den Button zum Territorienkauf oder blendet ihn ein.

 <p><b>Hinweis:</b> Diese Änderung bleibt auch nach dem Laden eines Spielstandes
 aktiv und muss explizit zurückgenommen werden!</p>



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Widget versteckt |





### API.HideDiplomacyMenu (_Flag)

Versteckt den Button des Diplomatiemenü oder blendet ihn ein.

 <p><b>Hinweis:</b> Diese Änderung bleibt auch nach dem Laden eines Spielstandes
 aktiv und muss explizit zurückgenommen werden!</p>



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Widget versteckt |





### API.HideKnightAbility (_Flag)

Versteckt den Button der Heldenfähigkeit oder blendet ihn ein.

 <p><b>Hinweis:</b> Diese Änderung bleibt auch nach dem Laden eines Spielstandes
 aktiv und muss explizit zurückgenommen werden!</p>



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Widget versteckt |





### API.HideKnightButton (_Flag)

Versteckt den Button zur Heldenselektion oder blendet ihn ein.

 <p><b>Hinweis:</b> Diese Änderung bleibt auch nach dem Laden eines Spielstandes
 aktiv und muss explizit zurückgenommen werden!</p>



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Widget versteckt |





### API.HideMinimap (_Flag)

Graut die Minimap aus oder macht sie wieder verwendbar.

 <p><b>Hinweis:</b> Diese Änderung bleibt auch nach dem Laden eines Spielstandes
 aktiv und muss explizit zurückgenommen werden!</p>



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Widget versteckt |





### API.HideProductionMenu (_Flag)

Versteckt den Button des Produktionsmenü oder blendet ihn ein.

 <p><b>Hinweis:</b> Diese Änderung bleibt auch nach dem Laden eines Spielstandes
 aktiv und muss explizit zurückgenommen werden!</p>



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Widget versteckt |





### API.HideSelectionButton (_Flag)

Versteckt den Button zur Selektion des Militärs oder blendet ihn ein.

 <p><b>Hinweis:</b> Diese Änderung bleibt auch nach dem Laden eines Spielstandes
 aktiv und muss explizit zurückgenommen werden!</p>



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Widget versteckt |





### API.HideToggleMinimap (_Flag)

Versteckt den Umschaltknopf der Minimap oder blendet ihn ein.

 <p><b>Hinweis:</b> Diese Änderung bleibt auch nach dem Laden eines Spielstandes
 aktiv und muss explizit zurückgenommen werden!</p>



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Widget versteckt |





### API.HideWeatherMenu (_Flag)

Versteckt den Button des Wettermenüs oder blendet ihn ein.

 <p><b>Hinweis:</b> Diese Änderung bleibt auch nach dem Laden eines Spielstandes
 aktiv und muss explizit zurückgenommen werden!</p>



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Widget versteckt |





### API.RemoveShortcutEntry (_ID)

Entfernt eine Beschreibung eines benutzerdefinierten Hotkeys.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ID | <span class="type">number</span> |  Index in Table |





### API.SetIcon (_WidgetID, _Coordinates, _Size, _Name)

Setzt einen Icon aus einer Icon Matrix.

 Es ist möglich, eine benutzerdefinierte Icon Matrix zu verwenden.
 Dafür müssen die Quellen nach gui_768, gui_920 und gui_1080 in der
 entsprechenden Größe gepackt werden, da das Spiel für unterschiedliche
 Auflösungen in verschiedene Verzeichnisse schaut.

 Die Dateien müssen in <i>graphics/textures</i> liegen, was auf gleicher
 Ebene ist, wie <i>maps/externalmap</i>.
 Jede Map muss einen eigenen eindeutigen Namen für jede Grafik verwenden, da
 diese Grafiken solange geladen werden, wie die Map im Verzeichnis liegt.

 Es können 3 verschiedene Icon-Größen angegeben werden. Je nach dem welche
 Größe gefordert wird, wird nach einer anderen Datei gesucht. Es entscheidet
 der als Name angegebene Präfix.
 <ul>
 <li>keine: siehe 64</li>
 <li>44: [Dateiname].png</li>
 <li>64: [Dateiname]big.png</li>
 <li>1200: [Dateiname]verybig.png</li>
 </ul>



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _WidgetID | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Widgetpfad oder ID |
| _Coordinates | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> |  Koordinaten [Format: {x, y, addon}] |
| _Size | <span class="type">number</span> |  (Optional) Größe des Icon |
| _Name | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  (Optional) Base Name der Icon Matrix |




**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Setzt eine Originalgrafik
</span>API.SetIcon(AnyWidgetID, {<span class="number">1</span>, <span class="number">1</span>, <span class="number">1</span>});

<span class="comment">-- Setzt eine benutzerdefinierte Grafik
</span>API.SetIcon(AnyWidgetID, {<span class="number">8</span>, <span class="number">5</span>}, <span class="keyword">nil</span>, <span class="string">"meinetollenicons"</span>);
<span class="comment">-- (Es wird als Datei gesucht: meinetolleniconsbig.png)
</span>
<span class="comment">-- Setzt eine benutzerdefinierte Grafik
</span>API.SetIcon(AnyWidgetID, {<span class="number">8</span>, <span class="number">5</span>}, <span class="number">128</span>, <span class="string">"meinetollenicons"</span>);
<span class="comment">-- (Es wird als Datei gesucht: meinetolleniconsverybig.png)</span></pre>


</ul>



### API.SetPlayerColor (_PlayerID, _Color, _Logo, _Pattern)

Setzt eine andere Spielerfarbe.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  ID des Spielers |
| _Color | <span class="type">number</span> |  Spielerfarbe |
| _Logo | <span class="type">number</span> |  Logo (optional) |
| _Pattern | <span class="type">number</span> |  Pattern (optional) |





### API.SetPlayerName (_PlayerID, _Name)

Gibt dem Spieler einen neuen Namen.

 <b>hinweis</b>: Die Änderung des Spielernamens betrifft sowohl die Anzeige
 bei den Quests als auch im Diplomatiemenü.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  ID des Spielers |
| _Name | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Name des Spielers |





### API.SetPlayerPortrait (_PlayerID, _Portrait)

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

 <b>Trivia</b>: Diese Funktionalität wird Umgangssprachlich als "Kopf
 tauschen" oder "Kopf wechseln" bezeichnet.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  ID des Spielers |
| _Portrait | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Name des Models |




**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Kopf des Primary Knight
</span>API.SetPlayerPortrait(<span class="number">2</span>);
<span class="comment">-- Kopf durch Entity bestimmen
</span>API.SetPlayerPortrait(<span class="number">2</span>, <span class="string">"amma"</span>);
<span class="comment">-- Kopf durch Modelname setzen
</span>API.SetPlayerPortrait(<span class="number">2</span>, <span class="string">"H_NPC_Monk_AS"</span>);</pre>


</ul>



### API.SetSpeedLimit (_Limit)

Diese Funktion setzt die maximale Spielgeschwindigkeit bis zu der das Spiel
 beschleunigt werden kann.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Limit | <span class="type">number</span> |  Obergrenze für Spielgeschwindigkeit |



### Verwandte Themen:
<ul>


<a href="qsb_1_guicontrol.html#API.SpeedLimitActivate">API.SpeedLimitActivate</a>


</ul>



**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Legt die Speedbremse auf Stufe 1 fest.
</span>API.SetSpeedLimit(<span class="number">1</span>)
<span class="comment">-- Legt die Speedbremse auf Stufe 2 fest.
</span>API.SetSpeedLimit(<span class="number">2</span>)</pre>


</ul>



### API.SetTooltipCosts (_Title, _Text, _DisabledText, _Costs, _InSettlement)

Ändert den Beschreibungstext und die Kosten eines Button.

 Wichtig ist zu beachten, dass diese Funktion in der Tooltip-Funktion des
 Button oder Icon ausgeführt werden muss.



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


<a href="qsb_1_guicontrol.html#API.SetTooltipNormal">API.SetTooltipNormal</a>


</ul>




### API.SetTooltipNormal (_Title, _Text, _DisabledText)

Ändert den Beschreibungstext eines Button oder eines Icon.

 Wichtig ist zu beachten, dass diese Funktion in der Tooltip-Funktion des
 Button oder Icon ausgeführt werden muss.

 Die Funktion kann auch mit deutsch/english lokalisierten Tabellen als
 Text gefüttert werden. In diesem Fall wird der deutsche Text genommen,
 wenn es sich um eine deutsche Spielversion handelt. Andernfalls wird
 immer der englische Text verwendet.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Title | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |         Titel des Tooltip |
| _Text | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |          Text des Tooltip |
| _DisabledText | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Textzusatz wenn inaktiv |





### API.SpeedLimitActivate (_Flag)

Setzt die Spielgeschwindigkeit auf Stufe 1 fest oder gibt sie wieder frei.

 <b>Hinweis</b>: Die Geschwindigkeitsbeschränkung wirkt sich ebenfalls auf
 Cheats aus. Es ist generell nicht mehr möglich, das Spiel zu beschleunigen,
 wenn die "Speedbremse" aktiv ist.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Speedbremse ist aktiv |




**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Geschwindigkeit auf Stufe 1 festsetzen
</span>API.SpeedLimitActivate(<span class="keyword">true</span>);
<span class="comment">-- Geschwindigkeit freigeben
</span>API.SpeedLimitActivate(<span class="keyword">false</span>);</pre>


</ul>


