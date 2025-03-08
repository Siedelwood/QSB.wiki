# Module <code>qsb</code>
Stellt wichtige Kernfunktionen bereit.
 <h5>Behobene Fehler</h5></p>

<p> Die QSB kommt mit einigen Bugfixes mit, die Fehler im Spiel beheben.</p>

<p> <ul>
 <li>NPC-Lagerhäuser können jetzt Salz und Farbe einlagern.</li>
 <li>Die NPC-Kasernen von Mitteleuropa respawnen jetzt Soldaten.</li>
 <li>Werden Waren im Zuge eines Quests gesandt, wird bei den Zielgebäuden von
 der Position des Eingangs ausgegangen anstatt von der Gebäudemitte. Dadurch
 schlagen Lieferungen bei bestimmten Lagerhäusern nicht mehr fehl.</li>
 <li>Bei interaktiven Objekten können jetzt auch nur zwei Rohstoffe anstatt
 von Gold und einem Rohstoff als Kosten benutzt werden.</li>
 <li>Spezielle Script Entities werden bei Goal_DestroyAllPlayerUnids nicht
 mehr fälschlich mitgezählt.</li>
 </ul></p>

<p> <h5>Platzhalter</h5></p>

<p> <u>Mehrsprachige Texte:</u><br>
 Anstatt eines Strings wird ein Table mit dem gleichen Text in verschiedenen
 Sprachen angegeben. Der richtige Text wird anhand der eingestellten Sprache
 gewählt. Wenn nichts vorgegeben wird, ist die Systemsprache voreingestellt.
 Als Standard für nichtdeutsche Sprachen wird Englisch verwendet, wenn für
 die Sprache selbst kein Text vorhanden ist. Es muss also immer wenigstens
 English (en) und Deutsch (de) vorhanden sein. <br>
 Einige Features lokalisieren Texte automatisch. <br>
 (Siehe dazu: <a href="#API.Localize">API.Localize</a>)</p>

<p> <u>Platzhalter in Texten:</u><br>
 In Texten können vordefinierte Farben, Namen für Entity-Typen und benannte
 Entities, sowie Inhalte von Variablen ersetzt werden. Dies wird von einigen
 QSB-Features automatisch vorgenommen. Es kann Mittels API-Funktion auch
 manuell angestoßen werden. <br>
 (Siehe dazu: <a href="#API.ConvertPlaceholders">API.ConvertPlaceholders</a>)</p>

<p> <h5>Scripting Values</h5>
 Bei den Scripting Values handelt es sich um einige Werte, die direkt im
 Arbeitsspeicher manipuliert werden können und Auswirkungen auf Entities
 haben.<br>
 (Siehe dazu: <a href="#ScriptingValue">QSB.ScriptingValue</a>)</p>

<p> <h5>Entwicklungsmodus</h5></p>

<p> Die QSB kann verschiedene Optionen zum schnelleren Testen und finden von
 fehlern aktivieren. <br>
 (Siehe dazu: <a href="#API.ActivateDebugMode">API.ActivateDebugMode</a>)</p>

<p> <b>Befehle:</b><br>
 <i>Diese Befehle können über die Konsole (SHIFT + ^) eingegeben werden, wenn
 der Debug Mode aktiviert ist.</i><br>
 <table border="1">
 <tr>
 <td><b>Befehl</b></td>
 <td><b>Beschreibung</b></td>
 </tr>
 <tr>
 <td>restartmap</td>
 <td>Map sofort neu starten</td>
 </tr>
 <tr>
 <td>&gt; Befehl</td>
 <td>Einen Lua Befehl im globalen Skript ausführen.
 (Die Zeichen " ' { } können nicht verwendet werden)</td>
 </tr>
 <tr>
 <td>&gt;&gt; Befehl</td>
 <td>Einen Lua Befehl im lokalen Skript ausführen.
 (Die Zeichen " ' { } können nicht verwendet werden)</td>
 </tr>
 <tr>
 <td>&lt; Pfad</td>
 <td>Lua-Datei zur Laufzeit ins globale Skript laden.
 (Es muss / anstatt \ verwendet werden)</td>
 </tr>
 <tr>
 <td>&lt;&lt; Pfad</td>
 <td>Lua-Datei zur Laufzeit ins lokale Skript laden.
 (Es muss / anstatt \ verwendet werden)</td>
 </tr>
 </table></p>

<p> <b>Cheats:</b><br>
 <i>Bei aktivierten Debug Mode können diese Cheat Codes verwendet werden.</i><br>
 <table border="1">
 <tr>
 <td><b>Cheat</b></td>
 <td><b>Beschreibung</b></td>
 </tr>
 <tr>
 <td>SHIFT + ^</td>
 <td>Konsole öffnen</td>
 </tr>
 <tr>
 <td>CTRL + SHIFT + ALT + R</td>
 <td>Map sofort neu starten.</td>
 </tr>
 <td>CTRL + C</td>
 <td>Zeitanzeige an/aus</td>
 </tr>
 <tr>
 <td>CTRL + SHIFT + A</td>
 <td>Clutter (Gräser) anzeigen (an/aus)</td>
 </tr>
 <tr>
 <td>CTRL + SHIFT + C</td>
 <td>Grasobjekte anzeigen (an/aus)</td>
 </tr>
 <tr>
 <td>CTRL + SHIFT + E</td>
 <td>Laubbäume anzeigen (an/aus)</td>
 </tr>
 <tr>
 <td>CTRL + SHIFT + F</td>
 <td>FoW anzeigen (an/aus) <i>Gebiete werden dauerhaft erkundet!</i></td>
 </tr>
 <tr>
 <td>CTRL + SHIFT + G</td>
 <td>GUI anzeigen (an/aus)</td>
 </tr>
 <tr>
 <td>CTRL + SHIFT + H</td>
 <td>Steine und Tannen anzeigen (an/aus)</td>
 </tr>
 <tr>
 <td>CTRL + SHIFT + R</td>
 <td>Straßen anzeigen (an/aus)</td>
 </tr>
 <tr>
 <td>CTRL + SHIFT + S</td>
 <td>Schatten anzeigen (an/aus)</td>
 </tr>
 <tr>
 <td>CTRL + SHIFT + T</td>
 <td>Boden anzeigen (an/aus)</td>
 </tr>
 <tr>
 <td>CTRL + SHIFT + U</td>
 <td>FoW anzeigen (an/aus)</td>
 </tr>
 <tr>
 <td>CTRL + SHIFT + W</td>
 <td>Wasser anzeigen (an/aus)</td>
 </tr>
 <tr>
 <td>CTRL + SHIFT + X</td>
 <td>Render Mode des Wassers umschalten (Einfach und komplex)</td>
 </tr>
 <tr>
 <td>CTRL + SHIFT + Y</td>
 <td>Himmel anzeigen (an/aus)</td>
 </tr>
 <tr>
 <td>ALT + F10</td>
 <td>Selektiertes Gebäude anzünden</td>
 </tr>
 <tr>
 <td>ALT + F11</td>
 <td>Selektierte Einheit verwunden</td>
 </tr>
 <tr>
 <td>ALT + F12</td>
 <td>Alle Rechte freigeben / wieder sperren</td>
 </tr>
 <tr>
 <td>CTRL + SHIFT + 1</td>
 <td>FPS-Anzeige</td>
 </tr>
 <tr>
 <td>CTRL + (Num) 4</td>
 <td>Bogenschützen unter der Maus spawnen</td>
 </tr>
 <tr>
 <td>CTRL + (Num) 5</td>
 <td>Schwertkämpfer unter der Maus spawnen</td>
 </tr>
 <tr>
 <td>CTRL + (Num) 6</td>
 <td>Katapultkarren unter der Maus spawnen</td>
 </tr>
 <tr>
 <td>CTRL + (Num) 7</td>
 <td>Ramme unter der Maus spawnen</td>
 </tr>
 <tr>
 <td>CTRL + (Num) 8</td>
 <td>Belagerungsturm unter der Maus spawnen</td>
 </tr>
 <tr>
 <td>CTRL + (Num) 9</td>
 <td>Katapult unter der Maus spawnen</td>
 </tr>
 <tr>
 <td>(Num) +</td>
 <td>Spiel beschleunigen</td>
 </tr>
 <tr>
 <td>(Num) -</td>
 <td>Spiel verlangsamen</td>
 </tr>
 <tr>
 <td>(Num) *</td>
 <td>Geschwindigkeit zurücksetzen</td>
 </tr>
 <tr>
 <td>CTRL + F1</td>
 <td>+ 50 Gold</td>
 </tr>
 <tr>
 <td>CTRL + F2</td>
 <td>+ 10 Holz</td>
 </tr>
 <tr>
 <td>CTRL + F3</td>
 <td>+ 10 Stein</td>
 </tr>
 <tr>
 <td>CTRL + F4</td>
 <td>+ 10 Getreide</td>
 </tr>
 <tr>
 <td>CTRL + F5</td>
 <td>+ 10 Milch</td>
 </tr>
 <tr>
 <td>CTRL + F6</td>
 <td>+ 10 Kräuter</td>
 </tr>
 <tr>
 <td>CTRL + F7</td>
 <td>+ 10 Wolle</td>
 </tr>
 <tr>
 <td>CTRL + F8</td>
 <td>+ 10 auf alle Waren</td>
 </tr>
 <tr>
 <td>SHIFT + F1</td>
 <td>+ 10 Honig</td>
 </tr>
 <tr>
 <td>SHIFT + F2</td>
 <td>+ 10 Eisen</td>
 </tr>
 <tr>
 <td>SHIFT + F3</td>
 <td>+ 10 Fisch</td>
 </tr>
 <tr>
 <td>SHIFT + F4</td>
 <td>+ 10 Wild</td>
 </tr>
 <tr>
 <td>ALT + F5</td>
 <td>Bedürfnis nach Nahrung in Gebäude aktivieren</td>
 </tr>
 <tr>
 <td>ALT + F6</td>
 <td>Bedürfnis nach Kleidung in Gebäude aktivieren</td>
 </tr>
 <tr>
 <td>ALT + F7</td>
 <td>Bedürfnis nach Hygiene in Gebäude aktivieren</td>
 </tr>
 <tr>
 <td>ALT + F8</td>
 <td>Bedürfnis nach Unterhaltung in Gebäude aktivieren</td>
 </tr>
 <tr>
 <td>CTRL + F9</td>
 <td>Nahrung für selektiertes Gebäude erhöhen</td>
 </tr>
 <tr>
 <td>SHIFT + F9</td>
 <td>Nahrung für selektiertes Gebäude verringern</td>
 </tr>
 <tr>
 <td>CTRL + F10</td>
 <td>Kleidung für selektiertes Gebäude erhöhen</td>
 </tr>
 <tr>
 <td>SHIFT + F10</td>
 <td>Kleidung für selektiertes Gebäude verringern</td>
 </tr>
 <tr>
 <td>CTRL + F11</td>
 <td>Hygiene für selektiertes Gebäude erhöhen</td>
 </tr>
 <tr>
 <td>SHIFT + F11</td>
 <td>Hygiene für selektiertes Gebäude verringern</td>
 </tr>
 <tr>
 <td>CTRL + F12</td>
 <td>Unterhaltung für selektiertes Gebäude erhöhen</td>
 </tr>
 <tr>
 <td>SHIFT + F12</td>
 <td>Unterhaltung für selektiertes Gebäude verringern</td>
 </tr>
 <tr>
 <td>ALT + CTRL + F10</td>
 <td>Einnahmen des selektierten Gebäudes erhöhen</td>
 </tr>
 <tr>
 <td>ALT + (Num) 1</td>
 <td>Burg selektiert → Gold verringern, Werkstatt selektiert → Ware verringern</td>
 </tr>
 <tr>
 <td>ALT + (Num) 2</td>
 <td>Burg selektiert → Gold erhöhen, Werkstatt selektiert → Ware erhöhen</td>
 </tr>
 <tr>
 <td>CTRL + ALT + 1</td>
 <td>Kontrolle über Spieler 1</td>
 </tr>
 <tr>
 <td>CTRL + ALT + 2</td>
 <td>Kontrolle über Spieler 2</td>
 </tr>
 <tr>
 <td>CTRL + ALT + 3</td>
 <td>Kontrolle über Spieler 3</td>
 </tr>
 <tr>
 <td>CTRL + ALT + 4</td>
 <td>Kontrolle über Spieler 4</td>
 </tr>
 <tr>
 <td>CTRL + ALT + 5</td>
 <td>Kontrolle über Spieler 5</td>
 </tr>
 <tr>
 <td>CTRL + ALT + 6</td>
 <td>Kontrolle über Spieler 6</td>
 </tr>
 <tr>
 <td>CTRL + ALT + 7</td>
 <td>Kontrolle über Spieler 7</td>
 </tr>
 <tr>
 <td>CTRL + ALT + 8</td>
 <td>Kontrolle über Spieler 8</td>
 </tr>
 <tr>
 <td>CTRL + (Num) 0</td>
 <td>Kamera durchschalten</td>
 </tr>
 <tr>
 <td>CTRL + (Num) 1</td>
 <td>Kamerasprünge im RTS-Mode</td>
 </tr>
 <tr>
 <td>CTRL + SHIFT + V</td>
 <td>Territorien anzeigen</td>
 </tr>
 <tr>
 <td>CTRL + SHIFT + B</td>
 <td>Blocking anzeigen</td>
 </tr>
 <tr>
 <td>CTRL + SHIFT + N</td>
 <td>Gitter verstecken</td>
 </tr>
 <tr>
 <td>CTRL + SHIFT + F9</td>
 <td>DEBUG-Ausgabe einschalten</td>
 </tr>
 <tr>
 <td>ALT + F9</td>
 <td>Zufälligen Arbeiter verheiraten</td>
 </tr>
 </table>

### API.AddScriptEventListener (_EventID, _Function)

Erstellt einen neuen Listener für das Event.

 An den Listener werden die gleichen Parameter übergeben, die für das Event
 auch bei GameCallback_QSB_OnEventReceived übergeben werden.

 <b>Hinweis</b>: Event Listener für ein spezifisches Event werden nach
 GameCallback_QSB_OnEventReceived aufgerufen.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _EventID | <span class="type">number</span> |   ID des Event |
| _Function | <span class="type">function</span> |  Listener Funktion |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | ID des Listener |


### Verwandte Themen:
<ul>


<a href="qsb.html#API.RemoveScriptEventListener">API.RemoveScriptEventListener</a>


</ul>



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> ListenerID = API.AddScriptEventListener(QSB.ScriptEvents.SaveGameLoaded, <span class="keyword">function</span>()
    Logic.DEBUG_AddNote(<span class="string">"A save has been loaded!"</span>);
<span class="keyword">end</span>);</pre>


</ul>



### API.RemoveScriptEventListener (_EventID, _ID)

Entfernt einen Listener von dem Event.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _EventID | <span class="type">number</span> |  ID des Event |
| _ID | <span class="type">number</span> |       ID des Listener |



### Verwandte Themen:
<ul>


<a href="qsb.html#API.AddScriptEventListener">API.AddScriptEventListener</a>


</ul>




### QSB.ScriptEvents

Events, um auf Ereignisse zu reagieren.

 <h5>Was sind Script Events</h5>

 Um dem Mapper das (z.T. fehlerbehaftete) Überschreiben von Game Callbacks
 oder anlegen von (echten) Triggern zu ersparen, wurden die Script Events
 eingeführt. Sie vereinheitlichen alle diese Operationen. Ein Event kann
 von einem Modul oder in den Skripten des Anwenders über einen Event Listener
 oder ein spezielles Game Callback gefangen werden.

 Ein Event zu fangen bedeutet auf ein eingetretenes Ereignis - z.B. Wenn ein
 Spielstand geladen wurde - zu reagieren. Events werden immer sowohl im
 globalen als auch lokalen Skript ausgelöst, wenn ein entsprechendes Ereignis
 aufgetreten ist, anstatt vieler Callbacks, die auf eine spezifische Umgebung
 beschränkt sind.

 Module bringen manchmal Events mit. Jedes Modul, welches ein neues Event
 einführt, wird es in seiner API-Beschreibung aufgführen.

 <u>Script Events, die von der QSB direkt bereitgestellt werden:</u>


| Name | Typ | Beschreibung |
|---|---|---|
| ChatOpened |  |        Das Chatfenster wird angezeigt (Parameter: PlayerID) |
| ChatClosed |  |        Die Chateingabe wird bestätigt (Parameter: Text, PlayerID) |
| LanguageSet |  |       Die Sprache wurde geändert (Parameter: OldLanguage, NewLanguage) |
| QuestFailure |  |      Ein Quest schlug fehl (Parameter: QuestID) |
| QuestInterrupt |  |    Ein Quest wurde unterbrochen (Parameter: QuestID) |
| QuestReset |  |        Ein Quest wurde zurückgesetzt (Parameter: QuestID) |
| QuestSuccess |  |      Ein Quest wurde erfolgreich abgeschlossen (Parameter: QuestID) |
| QuestTrigger |  |      Ein Quest wurde aktiviert (Parameter: QuestID) |
| LoadscreenClosed |  |  Der Ladebildschirm wurde beendet. |
| SaveGameLoaded |  |    Der Spielstand wurde geladen. |





### QSB.Environment

Konstanten der Script Environments


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| GLOBAL |  |  Die globale Skriptumgebung |
| LOCAL |  |   Die lokale Skriptumgebung |





### QSB.GameVariant

Konstanten der Spielvarianten


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| VANILLA |  |    Das unmodifizierte Spiel |
| COMMUNITY |  |  Der Community Patch |





### QSB.GameVersion

Konstanten der Spielversionen


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| ORIGINAL |  |         Das Originalspiel |
| HISTORY_EDITION |  |  Die History Edition |





### API.ActivateDebugMode (_CheckAtRun, _TraceQuests, _DevelopingCheats, _DevelopingShell, _LogLevel)

Aktiviert oder deaktiviert Optionen des Debug Mode.

 <b>Hinweis:</b> Du kannst alle Optionen unbegrenzt oft beliebig ein-
 und ausschalten.

 <ul>
 <li><u>Prüfung zum Spielbeginn</u>: <br>
 Quests werden auf konsistenz geprüft, bevor sie starten. </li>
 <li><u>Questverfolgung</u>: <br>
 Jede Statusänderung an einem Quest löst eine Nachricht auf dem Bildschirm
 aus, die die Änderung wiedergibt. </li>
 <li><u>Eintwickler Cheaks</u>: <br>
 Aktivier die Entwickler Cheats. </li>
 <li><u>Debug Chat-Eingabe</u>: <br>
 Die Chat-Eingabe kann zur Eingabe von Befehlen genutzt werden. </li>
 </ul>

 <h3>Konsolenbefehle</h3>
 <table border=1>
 <tr>
 <th><b>Befehl</b></th>
 <th><b>Parameter</b></th>
 <th><b>Beschreibung</b></th>
 </tr>
 <tr>
 <td>clear</td>
 <td></td>
 <td>Entfernt alle Textnachrichten im Debug-Window.</td>
 </tr>
 <tr>
 <td>restartmap</td>
 <td></td>
 <td>Startet die Map sofort neu.</td>
 </tr>
 <tr>
 <td>version</td>
 <td></td>
 <td>Zeigt die Version der QSB an.</td>
 </tr>
 <tr>
 <td>stop</td>
 <td>QuestName</td>
 <td>Unterbricht den angegebenen Quest.</td>
 </tr>
 <tr>
 <td>start</td>
 <td>QuestName</td>
 <td>Startet den angegebenen Quest.</td>
 </tr>
 <tr>
 <td>win</td>
 <td>QuestName</td>
 <td>Schließt den angegebenen Quest erfolgreich ab.</td>
 </tr>
 <tr>
 <td>fail</td>
 <td>QuestName</td>
 <td>Lässt den angegebenen Quest fehlschlagen</td>
 </tr>
 <tr>
 <td>restart</td>
 <td>QuestName</td>
 <td>Startet den angegebenen Quest neu.</td>
 </tr>
 <tr>
 <td>stopped</td>
 <td>Pattern</td>
 <td>Gibt die Namen abgebrochener Quests zurück.</td>
 </tr>
 <tr>
 <td>active</td>
 <td>Pattern</td>
 <td>Gibt die Namen aktiver Quests zurück.</td>
 </tr>
 <tr>
 <td>won</td>
 <td>Pattern</td>
 <td>Gibt die Namen gewonnener Quests zurück.</td>
 </tr>
 <tr>
 <td>failed</td>
 <td>Pattern</td>
 <td>Gibt die Namen fehlgeschlagener Quests zurück.</td>
 </tr>
 <tr>
 <td>waiting</td>
 <td>Pattern</td>
 <td>Gibt die Namen nicht ausgelöster Quests zurück.</td>
 </tr>
 <tr>
 <td>find</td>
 <td>Pattern</td>
 <td>Gibt die Namen von Quests mit ähnlichen Namen zurück.</td>
 </tr>
 <tr>
 <td><</td>
 <td>Path</td>
 <td>Läd ein Skript zur Laufzeit ins globale Skript.</td>
 </tr>
 <tr>
 <td><<</td>
 <td>Path</td>
 <td>Läd ein Skript zur Laufzeit ins lokale Skript.</td>
 </tr>
 <tr>
 <td>></td>
 <td>Command</td>
 <td>Führt die Eingabe als Lua-Befahl im globalen Skript aus.</td>
 </tr>
 <tr>
 <td>>></td>
 <td>Command</td>
 <td>Führt die Eingabe als Lua-Befahl im lokalen Skript aus.</td>
 </tr>
 </table>



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _CheckAtRun | <span class="type">boolean</span> |        Custom Behavior prüfen an/aus |
| _TraceQuests | <span class="type">boolean</span> |       Quest Trace an/aus |
| _DevelopingCheats | <span class="type">boolean</span> |  Cheats an/aus |
| _DevelopingShell | <span class="type">boolean</span> |   Eingabeaufforderung an/aus |
| _LogLevel | <span class="type">numbern</span> |          Loggt informationen aus dem Script je größer die Zahl desto mehr unbedeutende Infos werden geloggt |





### API.CreateEntityName (_EntityID)

Gibt dem Entity einen eindeutigen Skriptnamen und gibt ihn zurück.
 Hat das Entity einen Namen, bleibt dieser unverändert und wird
 zurückgegeben.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _EntityID | <span class="type">number</span> |  Entity ID |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> | Skriptname |




### API.GetGameVariant ()

Gibt die Variante des Spiels zurück.

 <b>Hinweis</b>: Unter der Variante wird verstanden, ob das unveränderte
 Spiel oder der Community Patch gespielt wird.




**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">boolean</span> | Spiel ist History Edition |


### Verwandte Themen:
<ul>


<a href="qsb.html#QSB.GameVariant">QSB.GameVariant</a>


</ul>




### API.GetGameVersion ()

Gibt die Version des Spiels zurück.

 <b>Hinweis</b>: Unter der Version wird verstanden, ob das Originalspiel
 oder die History Edition gespielt wird. Zwischen den einzelnen Patches
 des Originalspiels oder der History Edition wird nicht unterschieden. Es
 wird die aktuellste Version vorausgesetzt.




**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">boolean</span> | Spiel ist History Edition |


### Verwandte Themen:
<ul>


<a href="qsb.html#QSB.GameVersion">QSB.GameVersion</a>


</ul>




### API.GetScriptEnvironment ()

Gibt die Skriptumgebung zurück.

 <b>Hinweis</b>: Unter dem Environment wird verstanden, ob es sich um das
 globale oder das lokale Skript handelt.




**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">boolean</span> | Spiel ist History Edition |


### Verwandte Themen:
<ul>


<a href="qsb.html#QSB.Environment">QSB.Environment</a>


</ul>




### API.IsHistoryEditionNetworkGame ()

Prüft, ob das laufende Spiel eine Multiplayerpartie in der History Edition
 ist.

 <b>Hinweis</b>: Es ist unmöglich, dass Original und History Edition in einer
 Partie aufeinander treffen, da die alten Server längst abgeschaltet und die
 Option zum LAN-Spiel in der HE nicht verfügbar ist.




**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">boolean</span> | Spiel ist History Edition |




### API.SendCart (_Position, _PlayerID, _GoodType, _Amount, _CartOverlay, _IgnoreReservation, _Overtake)

Sendet einen Handelskarren zu dem Spieler.  Startet der Karren von einem
 Gebäude, wird immer die Position des Eingangs genommen.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Position |  |                         Position (Skriptname oder Entity-ID) |
| _PlayerID | <span class="type">number</span> |            Zielspieler |
| _GoodType | <span class="type">number</span> |            Warentyp |
| _Amount | <span class="type">number</span> |              Warenmenge |
| _CartOverlay | <span class="type">number</span> |         (optional) Overlay für Goldkarren |
| _IgnoreReservation | <span class="type">boolean</span> |  (optional) Marktplatzreservation ignorieren |
| _Overtake | <span class="type">boolean</span> |           (optional) Mit Position austauschen |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | Entity-ID des erzeugten Wagens |



**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- API-Call
</span>API.SendCart(Logic.GetStoreHouse(<span class="number">1</span>), <span class="number">2</span>, Goods.G_Grain, <span class="number">45</span>)</pre>


</ul>



### API.ShowTextInput (_PlayerID, _AllowDebug)

Offnet das Chatfenster für eine Eingabe.

 <b>Hinweis</b>: Im Multiplayer kann der Chat nicht über Skript gesteuert
 werden.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |    Spieler für den der Chat geöffnet wird |
| _AllowDebug | <span class="type">boolean</span> |  Debug Eingaben werden bearbeitet |





### API.GetActivePlayers ()

Gibt eine Liste aller Spieler im Spiel zurück.

 <h5>Multiplayer</h5>
 Nur für Multiplayer ausgelegt! Nicht im Singleplayer nutzen!




**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> | Liste der aktiven Spieler |




### API.GetDelayedPlayers ()

Gibt alle Spieler zurück, auf die gerade gewartet wird.

 <h5>Multiplayer</h5>
 Nur für Multiplayer ausgelegt! Nicht im Singleplayer nutzen!




**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> | Liste der aktiven Spieler |




### API.GetPlayerSlotID (_PlayerID)

Gibt den Slot zurück, den der Spieler einnimmt.  Hat der Spieler keinen
 Slot okkupiert oder ist nicht menschlich, wird -1 zurückgegeben.

 <h5>Multiplayer</h5>
 Nur für Multiplayer ausgelegt! Nicht im Singleplayer nutzen!



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID |  |  |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | ID des Player</li> |
| <span class="type">number</span> | Slot ID des Player</li> |




### API.GetSlotPlayerID (_SlotID)

Gibt den Spieler zurück, welcher den Slot okkupiert.  Hat der Slot keinen
 Spieler oder ist der Spieler nicht menschlich, wird -1 zurückgegeben.

 <h5>Multiplayer</h5>
 Nur für Multiplayer ausgelegt! Nicht im Singleplayer nutzen!



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _SlotID |  |  |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | Slot ID des Player</li> |
| <span class="type">number</span> | ID des Player</li> |




### API.IsMultiplayerLoaded ()

Gibt zurück, ob die Sitzung geladen wurde.

 <h5>Multiplayer</h5>
 Nur für Multiplayer ausgelegt! Nicht im Singleplayer nutzen!




**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">boolean</span> | Sitzung ist geladen |




### API.BroadcastScriptEventToGlobal (_EventName, ...)

Triggerd ein Script Event im globalen Skript aus dem lokalen Skript.

 Das Event wird synchron für alle Spieler gesendet.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _EventName | <span class="type">number</span> |  Name des Event |
| ... |  |  Optionale Parameter (nil, string, number, boolean, (array) table) |




**Beispiel:**
<ul>


<pre class="example">API.SendScriptEventToGlobal(<span class="string">"SomeEventName"</span>, Param1, Param2, ...);</pre>


</ul>



### API.DumpTable (_Table, _Name)

Schreibt ein genaues Abbild der Table ins Log.  Funktionen, Threads und
 Metatables werden als Adresse geschrieben.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Table | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> |  Tabelle, die gedumpt wird |
| _Name | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Optionaler Name im Log |




**Beispiel:**
<ul>


<pre class="example">Table = {<span class="number">1</span>, <span class="number">2</span>, <span class="number">3</span>, {a = <span class="keyword">true</span>}}
API.DumpTable(Table)</pre>


</ul>



### API.ObtainCustomVariable (_Name, _Default)

Gibt den aktuellen Wert der Custom Variable zurück oder den Default-Wert.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Name | <span class="type">boolean</span> |     Name der Custom Variable |
| _Default |  |  (Optional) Defaultwert falls leer |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| - | Wert |



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> Value = API.ObtainCustomVariable(<span class="string">"MyVariable"</span>, <span class="number">0</span>);</pre>


</ul>



### API.RegisterScriptEvent (_Name)

Legt ein neues Script Event an.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Name | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |      Identifier des Event |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | ID des neuen Script Event |



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> EventID = API.RegisterScriptEvent(<span class="string">"MyNewEvent"</span>);</pre>


</ul>



### API.SaveCustomVariable (_Name, _Value)

Speichert den Wert der Custom Variable im globalen und lokalen Skript.

 Des weiteren wird in beiden Umgebungen ein Event ausgelöst, wenn der Wert
 gesetzt wird. Das Event bekommt den Namen der Variable, den alten Wert und
 den neuen Wert übergeben.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Name | <span class="type">boolean</span> |   Name der Custom Variable |
| _Value |  |  Neuer Wert |




**Beispiel:**
<ul>


<pre class="example">API.SaveCustomVariable(<span class="string">"MyVariable"</span>, <span class="number">0</span>);</pre>


</ul>



### API.SendScriptEvent (_EventID, ...)

Sendet das Script Event mit der übergebenen ID und überträgt optional
 Parameter.

 <h5>Multiplayer</h5>
 Im Multiplayer kann diese Funktion nicht benutzt werden, um Script Events
 synchron oder asynchron aus dem lokalen im globalen Skript auszuführen.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _EventID | <span class="type">number</span> |  ID des Event |
| ... |  |  Optionale Parameter (nil, string, number, boolean, (array) table) |




**Beispiel:**
<ul>


<pre class="example">API.SendScriptEvent(SomeEventID, Param1, Param2, ...);</pre>


</ul>



### API.SendScriptEventToGlobal (_EventName, ...)

Triggerd ein Script Event im globalen Skript aus dem lokalen Skript.

 Das Event wird asynchron für den kontrollierenden Spieler gesendet.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _EventName | <span class="type">number</span> |  Name des Event |
| ... |  |  Optionale Parameter (nil, string, number, boolean, (array) table) |




**Beispiel:**
<ul>


<pre class="example">API.SendScriptEventToGlobal(<span class="string">"SomeEventName"</span>, Param1, Param2, ...);</pre>


</ul>



### API.ToBoolean (_Value)

Wandelt underschiedliche Darstellungen einer Boolean in eine echte um.

 Jeder String, der mit j, t, y oder + beginnt, wird als true interpretiert.
 Alles andere als false.

 Ist die Eingabe bereits ein Boolean wird es direkt zurückgegeben.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Value |  |  Wahrheitswert |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">boolean</span> | Wahrheitswert |



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> Bool = API.ToBoolean(<span class="string">"+"</span>)  <span class="comment">--&gt; Bool = true
</span><span class="keyword">local</span> Bool = API.ToBoolean(<span class="string">"1"</span>)  <span class="comment">--&gt; Bool = true
</span><span class="keyword">local</span> Bool = API.ToBoolean(<span class="number">1</span>)  <span class="comment">--&gt; Bool = true
</span><span class="keyword">local</span> Bool = API.ToBoolean(<span class="string">"no"</span>) <span class="comment">--&gt; Bool = false</span></pre>


</ul>



### API.EndJob (_JobID)

Beendet den Job mit der übergebenen ID endgültig.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _JobID | <span class="type">number</span> |  ID des Jobs |




**Beispiel:**
<ul>


<pre class="example">API.EndJob(AnyJobID);</pre>


</ul>



### API.JobIsRunning (_JobID)

Gibt zurück, ob der Job mit der übergebenen ID aktiv ist.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _JobID | <span class="type">number</span> |  ID des Jobs |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">boolean</span> | Job ist aktiv |



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">if</span> API.JobIsRunning(AnyJobID) <span class="keyword">then</span>
    <span class="comment">-- Mach was
</span><span class="keyword">end</span>;</pre>


</ul>



### API.RealTimeGetSecondsPassedSinceGameStart ()

Gibt die real vergangene Zeit seit dem Spielstart in Sekunden zurück.



**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | Vergangene reale Zeit |



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> RealTime = API.RealTimeGetSecondsPassedSinceGameStart();</pre>


</ul>



### API.ResumeJob (_JobID)

Aktiviert einen pausierten Job.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _JobID | <span class="type">number</span> |  ID des Jobs |




**Beispiel:**
<ul>


<pre class="example">API.ResumeJob(AnyJobID);</pre>


</ul>



### API.StartDelay (_Waittime, _Function, ...)

Wartet die angebene Zeit in Sekunden und führt anschließend die Funktion aus.

 Die Funktion kann als Referenz, Inline oder als String übergeben werden.

 <b>Achtung</b>: Die Ausführung erfolgt asynchron. Das bedeutet, dass das
 Skript weiterläuft.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Waittime | <span class="type">number</span> |    Wartezeit in Sekunden |
| _Function | <span class="type">function</span> |  Callback-Funktion |
| ... |  |  Liste der Argumente |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | ID der Verzögerung |



**Beispiel:**
<ul>


<pre class="example">API.StartDelay(
    <span class="number">30</span>,
    <span class="keyword">function</span>()
        Logic.DEBUG_AddNote(<span class="string">"Zeit abgelaufen!"</span>);
    <span class="keyword">end</span>
)</pre>


</ul>



### API.StartHiResDelay (_Waittime, _Function, ...)

Wartet die angebene Zeit in Turns und führt anschließend die Funktion aus.

 Die Funktion kann als Referenz, Inline oder als String übergeben werden.

 <b>Achtung</b>: Die Ausführung erfolgt asynchron. Das bedeutet, dass das
 Skript weiterläuft.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Waittime | <span class="type">number</span> |    Wartezeit in Turns |
| _Function | <span class="type">function</span> |  Callback-Funktion |
| ... |  |  Liste der Argumente |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | ID der Verzögerung |



**Beispiel:**
<ul>


<pre class="example">API.StartHiResDelay(
    <span class="number">30</span>,
    <span class="keyword">function</span>()
        Logic.DEBUG_AddNote(<span class="string">"Zeit abgelaufen!"</span>);
    <span class="keyword">end</span>
)</pre>


</ul>



### API.StartHiResJob (_Function, ...)

Führt eine Funktion ein mal pro Turn aus.  Ein Turn entspricht einer 1/10
 Sekunde in der Spielzeit. Die weiteren Argumente werden an die Funktion
 übergeben.

 Die Funktion kann als Referenz, Inline oder als String übergeben werden.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Function |  |  Funktion (Funktionsreferenz oder String) |
| ... |  |        Liste von Argumenten |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | Job ID |


### Verwandte Themen:
<ul>


<a href="qsb.html#API.StartJob">API.StartJob</a>


</ul>




### API.StartJob (_Function, ...)

Führt eine Funktion ein mal pro Sekunde aus.  Die weiteren Argumente werden an
 die Funktion übergeben.

 Die Funktion kann als Referenz, Inline oder als String übergeben werden.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Function |  |  Funktion (Funktionsreferenz oder String) |
| ... |  |        Liste von Argumenten |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | Job ID |



**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Führt eine Funktion nach 15 Sekunden aus.
</span>API.StartJob(<span class="keyword">function</span>(_Time, _EntityType)
    <span class="keyword">if</span> Logic.GetTime() &gt; _Time + <span class="number">15</span> <span class="keyword">then</span>
        MachWas(_EntityType);
        <span class="keyword">return</span> <span class="keyword">true</span>;
    <span class="keyword">end</span>
<span class="keyword">end</span>, Logic.GetTime(), Entities.U_KnightHealing)

<span class="comment">-- Startet einen Job
</span>StartSimpleJob(<span class="string">"MeinJob"</span>);</pre>


</ul>



### API.StartJobByEventType (_EventType, _Function, ...)

Erzeugt einen neuen Event-Job.

 <b>Hinweis</b>: Nur wenn ein Event Job mit dieser Funktion gestartet wird,
 können ResumeJob und YieldJob auf den Job angewendet werden.

 <b>Hinweis</b>: Events.LOGIC_EVENT_ENTITY_CREATED funktioniert nicht!

 <b>Hinweis</b>: Wird ein Table als Argument an den Job übergeben, wird eine
 Kopie angelegt um Speicherprobleme zu verhindern. Es handelt sich also um
 eine neue Table und keine Referenz!



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _EventType | <span class="type">number</span> |  Event-Typ |
| _Function |  |       Funktion (Funktionsreferenz oder String) |
| ... |  |             Optionale Argumente des Job |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | ID des Jobs |



**Beispiel:**
<ul>


<pre class="example">API.StartJobByEventType(
    Events.LOGIC_EVENT_EVERY_SECOND,
    FunctionRefToCall
);</pre>


</ul>



### API.StartRealTimeDelay (_Waittime, _Function, ...)

Wartet die angebene Zeit in realen Sekunden und führt anschließend die
 Funktion aus.

 Die Funktion kann als Referenz, Inline oder als String übergeben werden.

 <b>Achtung</b>: Die Ausführung erfolgt asynchron. Das bedeutet, dass das
 Skript weiterläuft.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Waittime | <span class="type">number</span> |    Wartezeit in realen Sekunden |
| _Function | <span class="type">function</span> |  Callback-Funktion |
| ... |  |  Liste der Argumente |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | ID der Verzögerung |



**Beispiel:**
<ul>


<pre class="example">API.StartRealTimeDelay(
    <span class="number">30</span>,
    <span class="keyword">function</span>()
        Logic.DEBUG_AddNote(<span class="string">"Zeit abgelaufen!"</span>);
    <span class="keyword">end</span>
)</pre>


</ul>



### API.YieldJob (_JobID)

Pausiert einen aktivien Job.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _JobID | <span class="type">number</span> |  ID des Jobs |




**Beispiel:**
<ul>


<pre class="example">API.YieldJob(AnyJobID);</pre>


</ul>



### API.SetLogLevel (_ScreenLogLevel, _FileLogLevel)

Setzt, ab wann Log-Nachrichten geschrieben werden.

 Es wird zwischen der Ausgabe am Bildschirm und dem Wegschreiben ins Log
 unterschieden. Die Anzeige am Bildschirm kann strenger eingestellt sein,
 als das Speichern in der Log-Datei.

 Mögliche Level:
 <table border=1>
 <tr>
 <td><b>Name</b></td>
 <td><b>Beschreibung</b></td>
 </tr>
 <tr>
 <td>QSB.LogLevel.ALL</td>
 <td>Alle Stufen ausgeben (Debug, Info, Warning, Error)</td>
 </tr>
 <tr>
 <td>QSB.LogLevel.INFO</td>
 <td>Erst ab Stufe Info ausgeben (Info, Warning, Error)</td>
 </tr>
 <tr>
 <td>QSB.LogLevel.WARNING</td>
 <td>Erst ab Stufe Warning ausgeben (Warning, Error)</td>
 </tr>
 <tr>
 <td>QSB.LogLevel.ERROR</td>
 <td>Erst ab Stufe Error ausgeben (Error)</td>
 </tr>
 <tr>
 <td>QSB.LogLevel.OFF</td>
 <td>Keine Meldungen ausgeben</td>
 </tr>
 </table>

 <b>Alias:</b> API.SetLoggingLevel



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ScreenLogLevel | <span class="type">number</span> |  Level für Bildschirmausgabe |
| _FileLogLevel | <span class="type">number</span> |    Level für Dateiausgaabe |




**Beispiel:**
<ul>


<pre class="example">API.SetLogLevel(QSB.LogLevel.ERROR, QSB.LogLevel.WARNING);</pre>


</ul>



### API.FailQuest (_QuestName, _NoMessage)

Lässt den Quest fehlschlagen.

 Der Status wird auf Over und das Resultat auf Failure gesetzt.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Name des Quest |
| _NoMessage | <span class="type">boolean</span> |  Meldung nicht anzeigen |





### API.GetQuestID (_Name)

Gibt die ID des Quests mit dem angegebenen Namen zurück.  Existiert der
 Quest nicht, wird nil zurückgegeben.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Name | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Name des Quest |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | ID des Quest |




### API.IsValidQuest (_QuestID)

Prüft, ob zu der angegebenen ID ein Quest existiert.  Wird ein Questname
 angegeben wird dessen Quest-ID ermittelt und geprüft.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestID | <span class="type">number</span> |  ID oder Name des Quest |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">boolean</span> | Quest existiert |




### API.IsValidQuestName (_Name)

Prüft den angegebenen Questnamen auf verbotene Zeichen.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Name | <span class="type">number</span> |  Name des Quest |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">boolean</span> | Name ist gültig |




### API.RestartQuest (_QuestName, _NoMessage)

Startet den Quest neu.

 Der Quest muss beendet sein um ihn wieder neu zu starten. Wird ein Quest
 neu gestartet, müssen auch alle Trigger wieder neu ausgelöst werden, außer
 der Quest wird manuell getriggert.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Name des Quest |
| _NoMessage | <span class="type">boolean</span> |  Meldung nicht anzeigen |





### API.StartQuest (_QuestName, _NoMessage)

Startet den Quest sofort, sofern er existiert.

 Dabei ist es unerheblich, ob die Bedingungen zum Start erfüllt sind.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Name des Quest |
| _NoMessage | <span class="type">boolean</span> |  Meldung nicht anzeigen |





### API.StopQuest (_QuestName, _NoMessage)

Unterbricht den Quest.

 Der Status wird auf Over und das Resultat auf Interrupt gesetzt. Sind Marker
 gesetzt, werden diese entfernt.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Name des Quest |
| _NoMessage | <span class="type">boolean</span> |  Meldung nicht anzeigen |





### API.WinQuest (_QuestName, _NoMessage)

Gewinnt den Quest.

 Der Status wird auf Over und das Resultat auf Success gesetzt.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Name des Quest |
| _NoMessage | <span class="type">boolean</span> |  Meldung nicht anzeigen |





### API.DisableAutoSave (_Flag)

Deaktiviert das automatische Speichern der History Edition.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Auto-Speichern ist deaktiviert |




**Beispiel:**
<ul>


<pre class="example">HE-Quicksave deaktivieren: API.DisableAutomaticQuickSave(<span class="keyword">true</span>)&lt;br&gt;
HE-Quicksave aktivieren: API.DisableAutomaticQuickSave(<span class="keyword">false</span>)</pre>


</ul>



### API.DisableLoading (_Flag)

Deaktiviert das Laden von Spielständen.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Laden ist deaktiviert |





### API.DisableSaving (_Flag)

Deaktiviert das Speichern des Spiels.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Speichern ist deaktiviert |





### API.ConvertFloatToInteger (_Value)

Konvertiert den Wert in eine Ganzzahl.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Value | <span class="type">number</span> |  Gleitkommazahl |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | Konvertierte Ganzzahl |



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> Converted = API.ConvertFloatToInteger(Value)</pre>


</ul>



### API.ConvertIntegerToFloat (_Value)

Konvertiert den Wert in eine Gleitkommazahl.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Value | <span class="type">number</span> |  Ganzzahl |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | Konvertierte Gleitkommazahl |



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> Converted = API.ConvertIntegerToFloat(Value)</pre>


</ul>



### API.GetEntityModel (_Entity)

Gibt das Model der Entität zurück.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity |  |  Entity (Scriptname oder ID) |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | Model der Entität |



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> Model = API.GetEntityModel(<span class="string">"Scriptname"</span>)</pre>


</ul>



### API.GetEntityPlayer (_Entity)

Gibt den Besitzer des Entity zurück.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Scriptname des Entity |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | Besitzer des Entity |



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> PlayerID = API.GetEntityPlayer(<span class="string">"Scriptname"</span>)</pre>


</ul>



### API.GetEntityScale (_Entity)

Gibt den Größenfaktor des Entity zurück.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity |  |  Entity (Scriptname oder ID) |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | Größenfaktor des Entity |



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> Scale = API.GetEntityScale(<span class="string">"Scriptname"</span>)</pre>


</ul>



### API.GetFloat (_Entity, _SV)

Gibt den Wert auf dem übergebenen Index für das Entity zurück.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity | <span class="type">number</span> |  Entity |
| _SV | <span class="type">number</span> |      Typ der Scripting Value |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | Ermittelter Wert |



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> Size = API.GetFloat(<span class="string">"HansWurst"</span>, QSB.ScriptingValue.Size);</pre>


</ul>



### API.GetInteger (_Entity, _SV)

Gibt den Wert auf dem übergebenen Index für das Entity zurück.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity | <span class="type">number</span> |  Entity |
| _SV | <span class="type">number</span> |      Typ der Scripting Value |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | Ermittelter Wert |



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> PlayerID = API.GetInteger(<span class="string">"HansWurst"</span>, QSB.ScriptingValue.Player);</pre>


</ul>



### API.SetEntityPlayer (_Entity, _PlayerID)

Setzt den Besitzer des Entity.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity |  |   Entity (Scriptname oder ID) |
| _PlayerID | <span class="type">number</span> |  ID des Besitzers |




**Beispiel:**
<ul>


<pre class="example">API.SetEntityPlayer(<span class="string">"Scriptname"</span>, <span class="number">3</span>)</pre>


</ul>



### API.SetEntityScale (_Entity, _Scale)

Setzt die Größe des Entity.  Wenn es sich um einen Siedler handelt, wird
 versucht einen neuen Speedfactor zu setzen.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity |  |  Entity (Scriptname oder ID) |
| _Scale | <span class="type">number</span> |  Neuer Größenfaktor |




**Beispiel:**
<ul>


<pre class="example">API.SetEntityScale(<span class="string">"Scriptname"</span>, <span class="number">1.5</span>)</pre>


</ul>



### API.SetFloat (_Entity, _SV, _Value)

Setzt den Wert auf dem übergebenen Index für das Entity.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity | <span class="type">number</span> |  Entity |
| _SV | <span class="type">number</span> |      Typ der Scripting Value |
| _Value | <span class="type">number</span> |   Zu setzender Wert |




**Beispiel:**
<ul>


<pre class="example">API.SetFloat(<span class="string">"HansWurst"</span>, QSB.ScriptingValue.Size, <span class="number">1.5</span>);</pre>


</ul>



### API.SetInteger (_Entity, _SV, _Value)

Setzt den Wert auf dem übergebenen Index für das Entity.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity | <span class="type">number</span> |  Entity |
| _SV | <span class="type">number</span> |      Typ der Scripting Value |
| _Value | <span class="type">number</span> |   Zu setzender Wert |




**Beispiel:**
<ul>


<pre class="example">API.SetInteger(<span class="string">"HansWurst"</span>, QSB.ScriptingValue.Player, <span class="number">2</span>);</pre>


</ul>



### QSB.ScriptingValue

Liste der unterstützten Scripting Values.

 <ul>
 <li><b>QSB.ScriptingValue.Destination.X</b><br>
 Gibt die Z-Koordinate des Bewegungsziels als Float zurück.</li>
 <li><b>QSB.ScriptingValue.Destination.Y</b><br>
 Gibt die Y-Koordinate des Bewegungsziels als Float zurück.</li>
 <li><b>QSB.ScriptingValue.Health</b><br>
 Setzt die Gesundheit eines Entity ohne Folgeaktionen zu triggern.</li>
 <li><b>QSB.ScriptingValue.Player</b><br>
 Setzt den Besitzer des Entity ohne Plausibilitätsprüfungen.</li>
 <li><b>QSB.ScriptingValue.Size</b><br>
 Setzt den Größenfaktor eines Entities als Float.</li>
 <li><b>QSB.ScriptingValue.Visible</b><br>
 Sichtbarkeit eines Entities abfragen. (801280 == sichtbar)</li>
 <li><b>QSB.ScriptingValue.Model</b><br>
 Wenn ein Model gesetzt ist, wird dieses zurückgegeben.</li>
 <li><b>QSB.ScriptingValue.NPC</b><br>
 NPC-Flag eines Siedlers setzen (0 = inaktiv, 1 - 4 = aktiv)</li>
 </ul>






### API.AddEntityTypePlaceholder (_Type, _Replacement)

Fügt einen Platzhalter für einen Entity-Typ hinzu.

 Innerhalb des Textes wird der Plathalter wie folgt geschrieben:
 <pre>{t:ENTITY_TYP}</pre>
 ENTITY_TYP muss mit einem Entity-Typ ersetzt werden. Der Typ wird ohne
 Entities. davor geschrieben.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Type | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |         Typname, der ersetzt werden soll |
| _Replacement | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Wert, der ersetzt wird |




**Beispiel:**
<ul>


<pre class="example">API.AddNamePlaceholder(<span class="string">"U_KnightHealing"</span>, <span class="string">"Arroganze Ziege"</span>);
API.AddNamePlaceholder(<span class="string">"B_Castle_SE"</span>, {de = <span class="string">"Festung des Bösen"</span>, en = <span class="string">"Fortress of Evil"</span>});</pre>


</ul>



### API.AddNamePlaceholder (_Name, _Replacement)

Fügt einen Platzhalter für den angegebenen Namen hinzu.

 Innerhalb des Textes wird der Plathalter wie folgt geschrieben:
 <pre>{n:SOME_NAME}</pre>
 SOME_NAME muss mit dem Namen ersetzt werden.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Name | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |         Name, der ersetzt werden soll |
| _Replacement | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Wert, der ersetzt wird |




**Beispiel:**
<ul>


<pre class="example">API.AddNamePlaceholder(<span class="string">"Scriptname"</span>, <span class="string">"Horst"</span>);
API.AddNamePlaceholder(<span class="string">"Scriptname"</span>, {de = <span class="string">"Kuchen"</span>, en = <span class="string">"Cake"</span>});</pre>


</ul>



### API.ClearNotes ()

Löscht alle Nachrichten im Debug Window.





**Beispiel:**
<ul>


<pre class="example">API.ClearNotes();</pre>


</ul>



### API.ConvertPlaceholders (_Message)

Ersetzt alle Platzhalter im Text oder in der Table.

 Mögliche Platzhalter:
 <ul>
 <li>{n:xyz} - Ersetzt einen Skriptnamen mit dem zuvor gesetzten Wert.</li>
 <li>{t:xyz} - Ersetzt einen Typen mit dem zuvor gesetzten Wert.</li>
 <li>{v:xyz} - Ersetzt mit dem Inhalt der angegebenen Variable. Der Wert muss
 in der Umgebung vorhanden sein, in der er ersetzt wird.</li>
 </ul>

 Außerdem werden einige Standardfarben ersetzt.
 <pre>{COLOR}</pre>
 Ersetze {COLOR} in deinen Texten mit einer der gelisteten Farben.

 <table border="1">
 <tr><th><b>Platzhalter</b></th><th><b>Farbe</b></th><th><b>RGBA</b></th></tr>

 <tr><td>red</td>     <td>Rot</td>           <td>255,80,80,255</td></tr>
 <tr><td>blue</td>    <td>Blau</td>          <td>104,104,232,255</td></tr>
 <tr><td>yellow</td>  <td>Gelp</td>          <td>255,255,80,255</td></tr>
 <tr><td>green</td>   <td>Grün</td>          <td>80,180,0,255</td></tr>
 <tr><td>white</td>   <td>Weiß</td>          <td>255,255,255,255</td></tr>
 <tr><td>black</td>   <td>Schwarz</td>       <td>0,0,0,255</td></tr>
 <tr><td>grey</td>    <td>Grau</td>          <td>140,140,140,255</td></tr>
 <tr><td>azure</td>   <td>Azurblau</td>      <td>255,176,30,255</td></tr>
 <tr><td>orange</td>  <td>Orange</td>        <td>255,176,30,255</td></tr>
 <tr><td>amber</td>   <td>Bernstein</td>     <td>224,197,117,255</td></tr>
 <tr><td>violet</td>  <td>Violett</td>       <td>180,100,190,255</td></tr>
 <tr><td>pink</td>    <td>Rosa</td>          <td>255,170,200,255</td></tr>
 <tr><td>scarlet</td> <td>Scharlachrot</td>  <td>190,0,0,255</td></tr>
 <tr><td>magenta</td> <td>Magenta</td>       <td>190,0,89,255</td></tr>
 <tr><td>olive</td>   <td>Olivgrün</td>      <td>74,120,0,255</td></tr>
 <tr><td>sky</td>     <td>Himmelsblau</td>   <td>145,170,210,255</td></tr>
 <tr><td>tooltip</td> <td>Tooltip-Blau</td>  <td>51,51,120,255</td></tr>
 <tr><td>lucid</td>   <td>Transparent</td>   <td>0,0,0,0</td></tr>
 <tr><td>none</td>    <td>Standardfarbe</td> <td>(Abhängig vom Widget)</td></tr>
 </table>



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Message | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Text |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| - | Ersetzter Text |



**Beispiel:**
<ul>


<li><pre class="example"><span class="comment">-- Beispiel #1: Vordefinierte Farbe austauschen
</span><span class="keyword">local</span> Replaced = API.ConvertPlaceholders(<span class="string">"{scarlet}Dieser Text ist jetzt rot!"</span>);</pre></li>


<li><pre class="example"><span class="comment">-- Beispiel #2: Skriptnamen austauschen
</span><span class="keyword">local</span> Replaced = API.ConvertPlaceholders(<span class="string">"{n:placeholder2} wurde ersetzt!"</span>);</pre></li>


<li><pre class="example"><span class="comment">-- Beispiel #3: Typen austauschen
</span><span class="keyword">local</span> Replaced = API.ConvertPlaceholders(<span class="string">"{t:U_KnightHealing} wurde ersetzt!"</span>);</pre></li>


<li><pre class="example"><span class="comment">-- Beispiel #4: Variable austauschen
</span><span class="keyword">local</span> Replaced = API.ConvertPlaceholders(<span class="string">"{v:MyVariable.1.MyValue} wurde ersetzt!"</span>);</pre></li>


</ul>



### API.Localize (_Text)

Ermittelt den lokalisierten Text anhand der eingestellten Sprache der QSB.

 Wird ein normaler String übergeben, wird dieser sofort zurückgegeben.
 Bei einem Table mit einem passenden Sprach-Key (de, en, fr, ...) wird die
 entsprechende Sprache zurückgegeben. Sollte ein Nested Table übergeben
 werden, werden alle Texte innerhalb des Tables rekursiv übersetzt als Table
 zurückgegeben. Alle anderen Werte sind nicht in der Rückgabe enthalten.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Text | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> |  Table mit Übersetzungen |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> | Übersetzten Text oder Table mit Texten |



**Beispiel:**
<ul>


<li><pre class="example"><span class="comment">-- Beispiel #1: Table lokalisieren
</span><span class="keyword">local</span> Text = API.Localize({de = <span class="string">"Deutsch"</span>, en = <span class="string">"English"</span>});
<span class="comment">-- Rückgabe: "Deutsch"</span></pre></li>


<li><pre class="example"><span class="comment">-- Beispiel #2: Mehrstufige (Nested) Tables
</span><span class="comment">-- (Nested Tables sind in dem Fall mit Vorsicht zu genießen!)
</span>API.Localize{{de = <span class="string">"Deutsch"</span>, en = <span class="string">"English"</span>}, {{<span class="number">1</span>,<span class="number">2</span>,<span class="number">3</span>,<span class="number">4</span>, de = <span class="string">"A"</span>, en = <span class="string">"B"</span>}}}
<span class="comment">-- Rückgabe: {"Deutsch", {"A"}}</span></pre></li>


</ul>



### API.Message (_Text, _Sound)

Schreibt eine Nachricht unten in das Nachrichtenfenster.  Die Nachricht
 verschwindet nach einigen Sekunden.

 <i>Platzhalter werden automatisch im aufrufenden Environment ersetzt.</i><br>
 <i>Multilinguale Texte werden automatisch im aufrufenden Environment übersetzt.</i>

 <b>Hinweis:</b> Texte werden automatisch lokalisiert und Platzhalter ersetzt.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Text | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |   Anzeigetext |
| _Sound | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  (Optional) Soundeffekt der Nachricht |




**Beispiel:**
<ul>


<li><pre class="example"><span class="comment">-- Beispiel #1: Einfache Nachricht
</span>API.Message(<span class="string">"Das ist eine Nachricht!"</span>);</pre></li>


<li><pre class="example"><span class="comment">-- Beispiel #2: Nachricht und Ton
</span>API.Message(<span class="string">"Das ist eine WERTVOLLE Nachricht!"</span>, <span class="string">"ui/menu_left_gold_pay"</span>);</pre></li>


</ul>



### API.Note (_Text)

Schreibt eine Nachricht in das Debug Window.  Der Text erscheint links am
 Bildschirm und ist nicht statisch.

 <i>Platzhalter werden automatisch im aufrufenden Environment ersetzt.</i><br>
 <i>Multilinguale Texte werden automatisch im aufrufenden Environment übersetzt.</i>

 <b>Hinweis:</b> Texte werden automatisch lokalisiert und Platzhalter ersetzt.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Text | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Anzeigetext |




**Beispiel:**
<ul>


<pre class="example">API.Note(<span class="string">"Das ist eine flüchtige Information!"</span>);</pre>


</ul>



### API.StaticNote (_Text)

Schreibt eine Nachricht in das Debug Window.  Der Text erscheint links am
 Bildschirm und verbleibt dauerhaft am Bildschirm.

 <i>Platzhalter werden automatisch im aufrufenden Environment ersetzt.</i><br>
 <i>Multilinguale Texte werden automatisch im aufrufenden Environment übersetzt.</i>

 <b>Hinweis:</b> Texte werden automatisch lokalisiert und Platzhalter ersetzt.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Text | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Anzeigetext |




**Beispiel:**
<ul>


<pre class="example">API.StaticNote(<span class="string">"Das ist eine dauerhafte Information!"</span>);</pre>


</ul>



### API.ChangeEntityHealth (_Entity, _Health, _Relative)

Setzt die Gesundheit des Entity.  Optional kann die Gesundheit relativ zur
 maximalen Gesundheit geändert werden.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity |  |    Entity (Scriptname oder ID) |
| _Health | <span class="type">number</span> |    Neue aktuelle Gesundheit |
| _Relative | <span class="type">boolean</span> |  (Optional) Relativ zur maximalen Gesundheit |





### API.GetEntityHealth (_Entity)

Gibt die absolute Gesundheit des Entity zurück.

 <b>Alias</b>: GetHealth



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity |  |  Entity (Scriptname oder ID) |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | Aktuelle Gesundheit |




### API.GetEntityRelativeHealth (_Entity)

Gibt die relative Gesundheit des Entity zurück.

 <b>Hinweis</b>: Der Wert wird als Prozentwert zurückgegeben. Das bedeutet,
 der Wert liegt zwischen 0 und 100.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity |  |  Entity (Scriptname oder ID) |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | Aktuelle Gesundheit in Prozent |




### API.GetGroupLeader (_Entity)

Gibt den Leader des Soldaten zurück.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity |  |  Entity (Skriptname oder ID) |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | Menge an Soldaten |




### API.GetRandomFemaleSettlerType ()

Wählt aus einer Liste von Typen einen zufälligen weiblichen Siedler aus.  Es
 werden nur Stadtsiedler zurückgegeben.




**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | Zufälliger Typ |




### API.GetRandomMaleSettlerType ()

Wählt aus einer Liste von Typen einen zufälligen männlichen Siedler aus.  Es
 werden nur Stadtsiedler zurückgegeben.




**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | Zufälliger Typ |




### API.GetRandomSettlerType ()

Wählt aus einer festen Liste von Typen einen zufälligen Siedler-Typ aus.
 Es werden nur Stadtsiedler zurückgegeben. Sie können männlich oder
 weiblich sein.




**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | Zufälliger Typ |




### API.GroupHeal (_Entity, _Amount)

Heilt das Entity um die angegebene Menge an Gesundheit.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity |  |    Entity (Scriptname oder ID) |
| _Amount | <span class="type">number</span> |    Geheilte Gesundheit |





### API.GroupHurt (_Entity, _Damage, _Attacker)

Verwundet ein Entity oder ein Battallion um die angegebene
 Menge an Schaden.  Bei einem Battalion wird der Schaden solange
 auf Soldaten aufgeteilt, bis er komplett verrechnet wurde.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity |  |    Entity (Scriptname oder ID) |
| _Damage | <span class="type">number</span> |    Schaden |
| _Attacker | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Angreifer |





### API.InteractiveObjectActivate (_ScriptName, _State)

Aktiviert ein Interaktives Objekt.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Skriptname des Objektes |
| _State | <span class="type">number</span> |       State des Objektes |





### API.InteractiveObjectDeactivate (_ScriptName)

Deaktiviert ein interaktives Objekt.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Scriptname des Objektes |





### API.ReplaceEntity (_Entity, _Type, _NewOwner)

Ersetzt ein Entity mit einem neuen eines anderen Typs.  Skriptname,
 Rotation, Position und Besitzer werden übernommen.

 Für Siedler wird automatisch die Tasklist TL_NPC_IDLE gesetzt, damit
 sie nicht versteinert in der Landschaft rumstehen.

 <b>Hinweis</b>: Die Entity-ID ändert sich und beim Ersetzen von
 Spezialgebäuden kann eine Niederlage erfolgen.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity |  |       Entity (Skriptname oder ID) |
| _Type | <span class="type">number</span> |      Neuer Typ |
| _NewOwner | <span class="type">number</span> |  (optional) Neuer Besitzer |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | Entity-ID des Entity |



**Beispiel:**
<ul>


<pre class="example">API.ReplaceEntity(<span class="string">"Stein"</span>, Entities.XD_ScriptEntity)</pre>


</ul>



### API.SetEntityVulnerableFlag (_Entity, _Flag)

Setzt das Entity oder das Battalion verwundbar oder unverwundbar.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity |  |  Entity (Scriptname oder ID) |
| _Flag | <span class="type">boolean</span> |  Verwundbar |





### API.SetResourceAmount (_Entity, _StartAmount, _RefillAmount)

Setzt die Menge an Rohstoffen und die durchschnittliche Auffüllmenge
 in einer Mine.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity |  |        Rohstoffvorkommen (Skriptname oder ID) |
| _StartAmount | <span class="type">number</span> |   Menge an Rohstoffen |
| _RefillAmount | <span class="type">number</span> |  Minimale Nachfüllmenge (> 0) |




**Beispiel:**
<ul>


<pre class="example">API.SetResourceAmount(<span class="string">"mine1"</span>, <span class="number">250</span>, <span class="number">150</span>);</pre>


</ul>



### API.GetClosestToTarget (_Target, _List)

Gibt das Entity aus der Liste zurück, welches dem Ziel am nähsten ist.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Target |  |  Entity oder Position |
| _List | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> |    Liste von Entities oder Positionen |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| - | Nähste Entity oder Position |



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> Clostest = API.GetClosestToTarget(<span class="string">"HQ1"</span>, {<span class="string">"Marcus"</span>, <span class="string">"Alandra"</span>, <span class="string">"Hakim"</span>});</pre>


</ul>



### API.GetPosition (_Entity)

Lokalisiert ein Entity auf der Map.  Es können sowohl Skriptnamen als auch
 IDs verwendet werden. Wenn das Entity nicht gefunden wird, wird eine
 Tabelle mit XYZ = 0 zurückgegeben.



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


<pre class="example"><span class="keyword">local</span> Position = API.GetPosition(<span class="string">"Hans"</span>);</pre>


</ul>



### API.IsValidPosition (_Pos)

Prüft, ob eine Positionstabelle eine gültige Position enthält.

 Eine Position ist Ungültig, wenn sie sich nicht auf der Welt befindet.
 Das ist der Fall bei negativen Werten oder Werten, welche die Größe
 der Welt übersteigen.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Pos | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> |  Positionstable {X= x, Y= y} |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">boolean</span> | Position ist valide |




### API.SetPosition (_Entity, _Target)

Setzt ein Entity auf eine neue Position


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity |  |  Entity (Skriptname oder ID) |
| _Target |  |  Ziel (Skriptname, ID oder Position) |




**Beispiel:**
<ul>


<pre class="example">API.SetPosition(<span class="string">"Hans"</span>, <span class="string">"Horst"</span>);</pre>


</ul>



### API.GetAngleBetween (_Pos1, _Pos2)

Bestimmt den Winkel zwischen zwei Punkten.  Es können Entity-IDs,
 Skriptnamen oder Positionstables angegeben werden.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Pos1 |  |  Erste Vergleichsposition (Skriptname, ID oder Positions-Table) |
| _Pos2 |  |  Zweite Vergleichsposition (Skriptname, ID oder Positions-Table) |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | Winkel zwischen den Punkten |



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> Angle = API.GetAngleBetween(<span class="string">"HQ1"</span>, Logic.GetKnightID(<span class="number">1</span>))</pre>


</ul>



### API.GetCirclePosition (_Target, _Distance, _Angle, __BuildingRealPos)

Gibt eine Position auf einer Kreisbahn um einen Punkt zurück.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Target |  |              Entity oder Position |
| _Distance | <span class="type">number</span> |            Entfernung um das Zentrum |
| _Angle | <span class="type">number</span> |               Winkel auf dem Kreis |
| __BuildingRealPos | <span class="type">bool</span> |    Optional: Gebäudemitte statt Gebäudeeingang |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> | Position auf Kreisbahn |



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> Position = API.GetCirclePosition(<span class="string">"HQ1"</span>, <span class="number">3000</span>, -<span class="number">45</span>);</pre>


</ul>



### API.GetCirclePositions (_Target, _Distance, _Periode, _Offset)

Gibt Positionen im gleichen Abstand auf der Kreisbahn zurück.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Target |  |           Entity oder Position |
| _Distance | <span class="type">number</span> |         Entfernung um das Zentrum |
| _Periode | <span class="type">number</span> |          Anzahl an Positionen |
| _Offset | <span class="type">number</span> |           Start Offset |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> | Positionend auf Kreisbahn |



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> PositionList = API.GetCirclePositions(<span class="string">"Position"</span>, <span class="number">3000</span>, <span class="number">6</span>, <span class="number">45</span>);</pre>


</ul>



### API.GetDistance (_Pos1, _Pos2)

Bestimmt die Distanz zwischen zwei Punkten.  Es können Entity-IDs,
 Skriptnamen oder Positionstables angegeben werden.

 Wenn die Distanz nicht bestimmt werden kann, wird -1 zurückgegeben.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Pos1 |  |  Erste Vergleichsposition (Skriptname, ID oder Positions-Table) |
| _Pos2 |  |  Zweite Vergleichsposition (Skriptname, ID oder Positions-Table) |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | Entfernung zwischen den Punkten |



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> Distance = API.GetDistance(<span class="string">"HQ1"</span>, Logic.GetKnightID(<span class="number">1</span>))</pre>


</ul>



### API.GetGeometricFocus (...)

Bestimmt die Durchschnittsposition mehrerer Entities.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| ... |  |  Positionen mit Komma getrennt |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> | Durchschnittsposition aller Positionen |



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> Center = API.GetGeometricFocus(<span class="string">"Hakim"</span>, <span class="string">"Marcus"</span>, <span class="string">"Alandra"</span>);</pre>


</ul>



### API.GetLinePosition (_Pos1, _Pos2, _Percentage)

Gib eine Position auf einer Linie im relativen Abstand zur ersten Position
 zurück.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Pos1 |  |        Erste Position |
| _Pos2 |  |        Zweite Position |
| _Percentage | <span class="type">number</span> |  Entfernung zu Erster Position |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> | Position auf Linie |



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> Position = API.GetLinePosition(<span class="string">"HQ1"</span>, <span class="string">"HQ2"</span>, <span class="number">0.75</span>);</pre>


</ul>



### API.GetLinePositions (_Pos1, _Pos2, _Periode)

Gib Positionen im gleichen Abstand auf der Linie zurück.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Pos1 |  |     Erste Position |
| _Pos2 |  |     Zweite Position |
| _Periode | <span class="type">number</span> |  Anzahl an Positionen |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> | Positionen auf Linie |



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> PositionList = API.GetLinePositions(<span class="string">"HQ1"</span>, <span class="string">"HQ2"</span>, <span class="number">6</span>);</pre>


</ul>



### API.LookAt (_Entity, _Target, _Offset)

Rotiert ein Entity, sodass es zum Ziel schaut.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity |  |       Entity (Skriptname oder ID) |
| _Target |  |       Ziel (Skriptname, ID oder Position) |
| _Offset | <span class="type">number</span> |  Winkel Offset |




**Beispiel:**
<ul>


<pre class="example">API.LookAt(<span class="string">"Hakim"</span>, <span class="string">"Alandra"</span>)</pre>


</ul>



### Reward_AI_Aggressiveness (_PlayerID, _Aggressiveness)

Stellt den Aggressivitätswert des KI-Spielers nachträglich ein.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID |  |          PlayerID des KI-Spielers |
| _Aggressiveness |  |    Aggressivitätswert (1 bis 3) |





### Reward_AI_MountOutpost (_ScriptName, _Type)

Besetzt einen Außenposten mit Soldaten.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName |  |  Skriptname des Außenposten |
| _Type |  |        Soldatentyp |





### Reward_AI_SetEnemy (_PlayerID, _EnemyPlayerID)

Stellt den Feind des Skirmish-KI ein.

 Der Skirmish-KI (maximale Aggressivität) kann nur einen Spieler als Feind
 behandeln. Für gewöhnlich ist dies der menschliche Spieler.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID |  |       PlayerID des KI |
| _EnemyPlayerID |  |  PlayerID des Feindes |





### Reward_AI_SetNumericalFact (_PlayerID, _Fact, _Value)

Ändert die Konfiguration eines KI-Spielers.

 Optionen:
 <ul>
 <li>Courage/FEAR: Angstfaktor (0 bis ?)</li>
 <li>Reconstruction/BARB: Wiederaufbau von Gebäuden (0 oder 1)</li>
 <li>Build Order/BPMX: Buildorder ausführen (Nummer der Build Order)</li>
 <li>Conquer Outposts/FCOP: Außenposten einnehmen (0 oder 1)</li>
 <li>Mount Outposts/FMOP: Eigene Außenposten bemannen (0 oder 1)</li>
 <li>max. Bowmen/FMBM: Maximale Anzahl an Bogenschützen (min. 1)</li>
 <li>max. Swordmen/FMSM: Maximale Anzahl an Schwerkkämpfer (min. 1) </li>
 <li>max. Rams/FMRA: Maximale Anzahl an Rammen (min. 1)</li>
 <li>max. Catapults/FMCA: Maximale Anzahl an Katapulten (min. 1)</li>
 <li>max. Ammunition Carts/FMAC: Maximale Anzahl an Minitionswagen (min. 1)</li>
 <li>max. Siege Towers/FMST: Maximale Anzahl an Belagerungstürmen (min. 1)</li>
 <li>max. Wall Catapults/FMBA: Maximale Anzahl an Mauerkatapulten (min. 1)</li>
 </ul>



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID |  |  PlayerID des KI |
| _Fact |  |      Konfigurationseintrag |
| _Value |  |     Neuer Wert |





### Reward_AI_SpawnAndAttackArea (_PlayerID, _SpawnPoint, _Target, _Radius, _Sword, _Bow, _Soldier, _Reuse)

Erzeugt eine Armee, die sich zum Zielpunkt bewegt und das Gebiet angreift.

 Dabei werden die Soldaten alle erreichbaren Gebäude in Brand stecken. Ist
 Das Zielgebiet eingemauert, können die Soldaten nicht angreifen und werden
 sich zurückziehen.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID |  |    PlayerID des Angreifers |
| _SpawnPoint |  |  Skriptname des Entstehungspunktes |
| _Target |  |      Skriptname des Ziels |
| _Radius |  |      Aktionsradius um das Ziel |
| _Sword |  |       Anzahl Schwertkämpfer (Battalione) |
| _Bow |  |         Anzahl Bogenschützen (Battalione) |
| _Soldier |  |     Typ der Soldaten |
| _Reuse |  |       Freie Truppen wiederverwenden |





### Reward_AI_SpawnAndAttackTerritory (_PlayerID, _SpawnPoint, _Territory, _Sword, _Bow, _Cata, _Towers, _Rams, _Ammo, _Type, _Reuse)

Erzeugt eine Armee, die das angegebene Territorium angreift.

 Die Armee wird versuchen Gebäude auf dem Territrium zu zerstören.
 <ul>
 <li>Außenposten: Die Armee versucht den Außenposten zu zerstören</li>
 <li>Stadt: Die Armee versucht das Lagerhaus zu zerstören</li>
 </ul>



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID |  |    PlayerID der Angreifer |
| _SpawnPoint |  |  Skriptname des Entstehungspunkt |
| _Territory |  |   Zielterritorium |
| _Sword |  |       Anzahl Schwertkämpfer (Battalion) |
| _Bow |  |         Anzahl Bogenschützen (Battalion) |
| _Cata |  |        Anzahl Katapulte |
| _Towers |  |      Anzahl Belagerungstürme |
| _Rams |  |        Anzahl Rammen |
| _Ammo |  |        Anzahl Munitionswagen |
| _Type |  |        Typ der Soldaten |
| _Reuse |  |       Freie Truppen wiederverwenden |





### Reward_AI_SpawnAndProtectArea (_PlayerID, _SpawnPoint, _Target, _Radius, _Time, _Sword, _Bow, _CaptureCarts, _Type, _Reuse)

Erstellt eine Armee, die das Zielgebiet verteidigt.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID |  |      PlayerID des Angreifers |
| _SpawnPoint |  |    Skriptname des Entstehungspunktes |
| _Target |  |        Skriptname des Ziels |
| _Radius |  |        Bewachtes Gebiet |
| _Time |  |          Dauer der Bewachung (-1 für unendlich) |
| _Sword |  |         Anzahl Schwertkämpfer (Battalione) |
| _Bow |  |           Anzahl Bogenschützen (Battalione) |
| _CaptureCarts |  |  Soldaten greifen Karren an |
| _Type |  |          Typ der Soldaten |
| _Reuse |  |         Freie Truppen wiederverwenden |





### Reward_CreateBattalion (_Position, _PlayerID, _UnitType, _Orientation, _Soldiers, _HideFromAI)

Ersetzt ein Entity mit einem Batallion.

 Ist die Position ein Gebäude, werden die Battalione am Eingang erzeugt und
 Das Entity wird nicht ersetzt.

 Das erzeugte Battalion kann vor der KI des Besitzers versteckt werden.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Position |  |     Skriptname des Entity |
| _PlayerID |  |     PlayerID des Battalion |
| _UnitType |  |     Einheitentyp der Soldaten |
| _Orientation |  |  Ausrichtung in ° |
| _Soldiers |  |     Anzahl an Soldaten |
| _HideFromAI |  |   Vor KI verstecken |





### Reward_CreateEffect (_EffectName, _TypeName, _PlayerID, _Location, _Orientation)

Erzeugt einen Effekt an der angegebenen Position.

 Der Effekt kann über seinen Namen jeder Zeit gelöscht werden.

 <b>Achtung</b>: Feuereffekte sind bekannt dafür Abstürzue zu verursachen.
 Vermeide sie entweder ganz oder unterbinde das Speichern, solange ein
 solcher Effekt aktiv ist!



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _EffectName |  |   Einzigartiger Effektname |
| _TypeName |  |     Typ des Effekt |
| _PlayerID |  |     PlayerID des Effekt |
| _Location |  |     Position des Effekt |
| _Orientation |  |  Ausrichtung in ° |





### Reward_CreateEntity (_ScriptName, _PlayerID, _TypeName, _Orientation, _HideFromAI)

Ersetzt ein Entity mit dem Skriptnamen durch ein neues Entity.

 Ist die Position ein Gebäude, werden die Entities am Eingang erzeugt und
 die Position wird nicht ersetzt.

 Das erzeugte Entity kann vor der KI des Besitzers versteckt werden.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName |  |   Skriptname des Entity |
| _PlayerID |  |     PlayerID des Effekt |
| _TypeName |  |     Typname des Entity |
| _Orientation |  |  Ausrichtung in ° |
| _HideFromAI |  |   Vor KI verstecken |





### Reward_CreateSeveralBattalions (_Amount, _Position, _PlayerID, _UnitType, _Orientation, _Soldiers, _HideFromAI)

Erzeugt eine Menga von Battalionen an der Position.

 Die erzeugten Battalione können vor der KI ihres Besitzers versteckt werden.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Amount |  |       Anzahl erzeugter Battalione |
| _Position |  |     Skriptname des Entity |
| _PlayerID |  |     PlayerID des Battalion |
| _UnitType |  |     Einheitentyp der Soldaten |
| _Orientation |  |  Ausrichtung in ° |
| _Soldiers |  |     Anzahl an Soldaten |
| _HideFromAI |  |   Vor KI verstecken |





### Reward_CreateSeveralEntities (_Amount, _ScriptName, _PlayerID, _TypeName, _Orientation, _HideFromAI)

Erzeugt mehrere Entities an der angegebenen Position.

 Die erzeugten Entities können vor der KI ihres Besitzers versteckt werden.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Amount |  |       Anzahl an Entities |
| _ScriptName |  |   Skriptname des Entity |
| _PlayerID |  |     PlayerID des Effekt |
| _TypeName |  |     Einzigartiger Effektname |
| _Orientation |  |  Ausrichtung in ° |
| _HideFromAI |  |   Vor KI verstecken |





### Reward_CustomVariables (_Name, _Operator, _Value)

Ändert den Wert einer benutzerdefinierten Variable.

 Benutzerdefinierte Variablen können ausschließlich Zahlen sein. Nutze
 dieses Behavior bevor die Variable in einem Goal oder Trigger abgefragt
 wird, um sie zu initialisieren!

 <p>Operatoren</p>
 <ul>
 <li>= - Variablenwert wird auf den Wert gesetzt</li>
 <li>- - Variablenwert mit Wert Subtrahieren</li>
 <li>+ - Variablenwert mit Wert addieren</li>
 <li>* - Variablenwert mit Wert multiplizieren</li>
 <li>/ - Variablenwert mit Wert dividieren</li>
 <li>^ - Variablenwert mit Wert potenzieren</li>
 </ul>



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Name |  |      Name der Variable |
| _Operator |  |  Rechen- oder Zuweisungsoperator |
| _Value |  |     Wert oder andere Custom Variable |





### Reward_DEBUG (_CheckAtRun, _TraceQuests, _DevelopingCheats, _DevelopingShell)

Aktiviert den Debug.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _CheckAtRun | <span class="type">boolean</span> |  Prüfe Quests zur Laufzeit |
| _TraceQuests | <span class="type">boolean</span> |  Aktiviert Questverfolgung |
| _DevelopingCheats | <span class="type">boolean</span> |  Aktiviert Cheats |
| _DevelopingShell | <span class="type">boolean</span> |  Aktiviert Eingabe |



### Verwandte Themen:
<ul>


<a href="qsb.html#API.ActivateDebugMode">API.ActivateDebugMode</a>


</ul>




### Reward_Defeat ()

Der Spieler verliert das Spiel.








### Reward_DestroyEffect (_EffectName)

Zerstört einen über ein Behavior erzeugten Effekt.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _EffectName |  |  Name des Effekts |





### Reward_DestroyEntity (_ScriptName)

Ein benanntes Entity wird entfernt.

 <b>Hinweis</b>: Das Entity wird durch ein XD_ScriptEntity ersetzt. Es
 behält Name, Besitzer und Ausrichtung.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName |  |  Skriptname des Entity |





### Reward_Diplomacy (_Party1, _Party2, _State)

Änder den Diplomatiestatus zwischen zwei Spielern.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Party1 |  |    ID der ersten Partei |
| _Party2 |  |    ID der zweiten Partei |
| _State |  |     Neuer Diplomatiestatus |





### Reward_DiplomacyIncrease ()

Verbessert die diplomatischen Beziehungen zwischen Sender und Empfänger
 um einen Grad.






### Reward_FakeVictory ()

Zeigt die Siegdekoration an dem Quest an.

 Dies ist reine Optik! Der Spieler wird dadurch nicht das Spiel gewinnen.







### Reward_MapScriptFunction (_FunctionName)

Führt eine Funktion im Skript als Reward aus.

 Wird ein Funktionsname als String übergeben, wird die Funktion mit den
 Daten des Behavors und des zugehörigen Quest aufgerufen (Standard).

 Wird eine Funktionsreferenz angegeben, wird die Funktion zusammen mit allen
 optionalen Parametern aufgerufen, als sei es ein gewöhnlicher Aufruf im
 Skript.
 <pre>Reward_MapScriptFunction(ReplaceEntity, "block", Entities.XD_ScriptEntity);
 -- entspricht: ReplaceEntity("block", Entities.XD_ScriptEntity);</pre>
 <b>Achtung:</b> Nicht über den Assistenten verfügbar!



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _FunctionName |  |  Name der Funktion oder Funktionsreferenz |





### Reward_MoveSettler (_Settler, _Destination)

Bewegt einen Siedler, einen Helden oder ein Battalion zum angegebenen
 Zielort.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Settler |  |      Einheit, die bewegt wird |
| _Destination |  |  Bewegungsziel |





### Reward_ObjectActivate (_ScriptName, _State)

Aktiviert ein interaktives Objekt.

 Der Status bestimmt, wie das objekt aktiviert wird.
 <ul>
 <li>0: Kann nur mit Helden aktiviert werden</li>
 <li>1: Kann immer aktiviert werden</li>
 <li>2: Kann niemals aktiviert werden</li>
 </ul>



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName |  |  Skriptname des interaktiven Objektes |
| _State |  |  Status des Objektes |





### Reward_ObjectDeactivate (_ScriptName)

Deaktiviert ein interaktives Objekt


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName |  |  Skriptname des interaktiven Objektes |





### Reward_ObjectInit (_ScriptName, _Distance, _Time, _RType1, _RAmount, _CType1, _CAmount1, _CType2, _CAmount2, _Status)

Initialisiert ein interaktives Objekt.

 Interaktive Objekte können Kosten und Belohnungen enthalten, müssen sie
 jedoch nicht. Ist eine Wartezeit angegeben, kann das Objekt erst nach
 Ablauf eines Cooldowns benutzt werden.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName |  |  Skriptname des interaktiven Objektes |
| _Distance |  |    Entfernung zur Aktivierung |
| _Time |  |        Wartezeit bis zur Aktivierung |
| _RType1 |  |      Warentyp der Belohnung |
| _RAmount |  |     Menge der Belohnung |
| _CType1 |  |      Typ der 1. Ware |
| _CAmount1 |  |    Menge der 1. Ware |
| _CType2 |  |      Typ der 2. Ware |
| _CAmount2 |  |    Menge der 2. Ware |
| _Status |  |      Aktivierung (0: Held, 1: immer, 2: niemals) |





### Reward_PrestigePoints (_Amount)

Gibt dem Auftragnehmer eine Anzahl an Prestigepunkten.

 Prestige hat i.d.R. keine Funktion und wird nur als Zusatzpunkte in der
 Statistik angezeigt.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Amount |  |  Menge an Prestige |





### Reward_QuestActivate (_QuestName)

Triggert einen Quest.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName |  |  Name des Quest |





### Reward_QuestFailure (_QuestName)

Lässt einen Quest fehlschlagen.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName |  |  Name des Quest |





### Reward_QuestForceInterrupt (_QuestName, _EndetQuests)

Unterbricht einen Quest, selbst wenn dieser noch nicht ausgelöst wurde.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName |  |    Name des Quest |
| _EndetQuests |  |  Bereits beendete unterbrechen |





### Reward_QuestInterrupt (_QuestName)

Unterbricht einen Quest.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName |  |  Name des Quest |





### Reward_QuestRestart (_QuestName)

Startet einen Quest neu.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName |  |  Name des Quest |





### Reward_QuestRestartForceActive (_QuestName)

Startet einen Quest neu und lößt ihn sofort aus.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName |  |  Name des Quest |





### Reward_QuestSuccess (_QuestName)

Wertet einen Quest als erfolgreich.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName |  |  Name des Quest |





### Reward_ReplaceEntity (_Entity, _Type, _Owner)

Ein Entity wird durch ein neues anderen Typs ersetzt.

 Das neue Entity übernimmt Skriptname, Besitzer und Ausrichtung des
 alten Entity.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity |  |  Skriptname oder ID des Entity |
| _Type |  |    Neuer Typ des Entity |
| _Owner |  |   Besitzer des Entity |





### Reward_Resources (_Type, _Amount)

Fügt dem Lagerhaus des Auftragnehmers eine Menge an Rohstoffen hinzu.  Die
 Rohstoffe werden direkt ins Lagerhaus bzw. die Schatzkammer gelegt.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Type |  |    Rohstofftyp |
| _Amount |  |  Menge an Rohstoffen |





### Reward_SendCart (_ScriptName, _Owner, _Type, _Good, _Amount, _OtherPlayer, _NoReservation, _Replace)

Entsendet einen Karren zum angegebenen Spieler.

 Wenn der Spawnpoint ein Gebäude ist, wird der Wagen am Eingang erstellt.
 Andernfalls kann der Spawnpoint gelöscht werden und der Wagen übernimmt
 dann den Skriptnamen.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName |  |     Skriptname des Spawnpoint |
| _Owner |  |          Empfänger der Lieferung |
| _Type |  |           Typ des Wagens |
| _Good |  |           Typ der Ware |
| _Amount |  |         Menge an Waren |
| _OtherPlayer |  |    Anderer Empfänger als Auftraggeber |
| _NoReservation |  |  Platzreservation auf dem Markt ignorieren (Sinnvoll?) |
| _Replace |  |        Spawnpoint ersetzen |





### Reward_SetBuildingUpgradeLevel (_ScriptName, _Level)

Setzt das Upgrade Level des angegebenen Gebäudes.

 Ein Geböude erhält sofort eine neue Stufe, ohne dass ein Arbeiter kommen
 und es ausbauen muss. Für eine Werkstatt wird ein neuer Arbeiter gespawnt.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName |  |  Skriptname des Gebäudes |
| _Level |  |  Upgrade Level |





### Reward_SetResourceAmount (_ScriptName, _Amount)

Setzt die Menge von Rohstoffen in einer Mine.

 <b>Achtung:</b> Im Reich des Ostens darf die Mine nicht eingestürzt sein!
 Außerdem bringt dieses Behavior die Nachfüllmechanik durcheinander.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName |  |  Skriptname der Mine |
| _Amount |  |      Menge an Rohstoffen |





### Reward_Technology (_PlayerID, _Lock, _Technology)

Erlaubt oder verbietet einem Spieler ein Recht.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID |  |    ID des Spielers |
| _Lock |  |        Sperren/Entsperren |
| _Technology |  |  Name des Rechts |





### Reward_TradeOffers (_PlayerID, _Amount1, _Type1, _Amount2, _Type2, _Amount3, _Type3, _Amount4, _Type4)

Erzeugt Handelsangebote im Lagerhaus des angegebenen Spielers.

 Sollen Angebote gelöscht werden, muss "-" als Ware ausgewählt werden.

 <b>Achtung:</b> Stadtlagerhäuser können keine Söldner anbieten!



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID |  |  Partei, die Anbietet |
| _Amount1 |  |   Menge des 1. Angebot |
| _Type1 |  |     Ware oder Typ des 1. Angebot |
| _Amount2 |  |   Menge des 2. Angebot |
| _Type2 |  |     Ware oder Typ des 2. Angebot |
| _Amount3 |  |   Menge des 3. Angebot |
| _Type3 |  |     Ware oder Typ des 3. Angebot |
| _Amount4 |  |   Menge des 4. Angebot |
| _Type4 |  |     Ware oder Typ des 4. Angebot |





### Reward_Units (_Type, _Amount)

Gibt dem Auftragnehmer eine Menge an Einheiten.

 Die Einheiten erscheinen an der Burg. Hat der Spieler keine Burg, dann
 erscheinen sie vorm Lagerhaus.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Type |  |    Typ der Einheit |
| _Amount |  |  Menge an Einheiten |





### Reward_UpgradeBuilding (_ScriptName)

Baut das angegebene Gabäude um eine Stufe aus.  Das Gebäude wird durch einen
 Arbeiter um eine Stufe erweitert. Der Arbeiter muss zuerst aus dem Lagerhaus
 kommen und sich zum Gebäude bewegen.

 <b>Achtung:</b> Ein Gebäude muss erst fertig ausgebaut sein, bevor ein
 weiterer Ausbau begonnen werden kann!



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName |  |  Skriptname des Gebäudes |





### Reward_Victory ()

Der Spieler gewinnt das Spiel.






### Goal_ActivateBuff (_PlayerID, _Buff)

Der angegebene Spieler muss einen Buff aktivieren.

 <u>Buffs "Aufstieg eines Königreich"</u>
 <li>Buff_Spice: Salz</li>
 <li>Buff_Colour: Farben</li>
 <li>Buff_Entertainers: Entertainer anheuern</li>
 <li>Buff_FoodDiversity: Vielfältige Nahrung</li>
 <li>Buff_ClothesDiversity: Vielfältige Kleidung</li>
 <li>Buff_HygieneDiversity: Vielfältige Hygiene</li>
 <li>Buff_EntertainmentDiversity: Vielfältige Unterhaltung</li>
 <li>Buff_Sermon: Predigt halten</li>
 <li>Buff_Festival: Fest veranstalten</li>
 <li>Buff_ExtraPayment: Bonussold auszahlen</li>
 <li>Buff_HighTaxes: Hohe Steuern verlangen</li>
 <li>Buff_NoPayment: Sold streichen</li>
 <li>Buff_NoTaxes: Keine Steuern verlangen</li>
 <br/>
 <u>Buffs "Reich des Ostens"</u>
 <li>Buff_Gems: Edelsteine</li>
 <li>Buff_MusicalInstrument: Musikinstrumente</li>
 <li>Buff_Olibanum: Weihrauch</li>



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID |  |  Spieler, der den Buff aktivieren muss |
| _Buff |  |      Buff, der aktiviert werden soll |





### Goal_ActivateObject (_ScriptName)

Ein Interaktives Objekt muss benutzt werden.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName |  |  Skriptname des interaktiven Objektes |





### Goal_BuildRoad (_Position1, _Position2, _OnlyRoads)

Zwei Punkte auf der Spielwelt müssen mit einer Straße verbunden werden.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Position1 |  |  Erster Endpunkt der Straße |
| _Position2 |  |  Zweiter Endpunkt der Straße |
| _OnlyRoads |  |  Keine Wege akzeptieren |





### Goal_BuildWall (_PlayerID, _Position1, _Position2)

Eine Mauer muss gebaut werden um die Bewegung eines Spielers einzuschränken.

 Einschränken bedeutet, dass sich der angegebene Spieler nicht von Punkt A
 nach Punkt B bewegen kann, weil eine Mauer im Weg ist. Die Punkte sind
 frei wählbar. In den meisten Fällen reicht es, Marktplätze anzugeben.

 Beispiel: Spieler 3 ist der Feind von Spieler 1, aber Bekannt mit Spieler 2.
 Wenn er sich nicht mehr zwischen den Marktplätzen von Spieler 1 und 2
 bewegen kann, weil eine Mauer dazwischen ist, ist das Ziel erreicht.

 <b>Achtung:</b> Bei Monsun kann dieses Ziel fälschlicher Weise als erfüllt
 gewertet werden, wenn der Weg durch Wasser blockiert wird!



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID |  |   PlayerID, die blockiert wird |
| _Position1 |  |  Erste Position |
| _Position2 |  |  Zweite Position |





### Goal_Capture (_ScriptName)

Der Auftragnehmer muss eine Einheit gefangen nehmen.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName |  |  Ziel |





### Goal_CaptureType (_Typ, _Amount, _PlayerID)

Der Auftragnehmer muss eine Menge von Einheiten eines Typs von einem
 Spieler gefangen nehmen.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Typ |  |       Typ, der gefangen werden soll |
| _Amount |  |    Menge an Einheiten |
| _PlayerID |  |  Besitzer der Einheiten |





### Goal_Claim (_Territory)

Ein bestimmtes Territorium muss vom Auftragnehmer eingenommen werden.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Territory |  |  Territorium-ID oder Territoriumname |





### Goal_ClaimXTerritories (_Amount)

Der Auftragnehmer muss eine Menge an Territorien besitzen.
 Das Heimatterritorium des Spielers wird mitgezählt!



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Amount |  |  Anzahl Territorien |





### Goal_Create (_Type, _Amount, _Territory)

Der Auftragnehmer muss auf dem Territorium einen Entitytyp erstellen.

 Dieses Behavior eignet sich für Aufgaben vom Schlag "Baue X Getreidefarmen
 Auf Territorium >".



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Type |  |       Typ des Entity |
| _Amount |  |     Menge an Entities |
| _Territory |  |  Territorium |





### Goal_CustomVariables (_Name, _Relation, _Value)

Eine benutzerdefinierte Variable muss einen bestimmten Wert haben.

 Custom Variables können ausschließlich Zahlen enthalten. Bevor eine
 Variable in einem Goal abgefragt werden kann, muss sie zuvor mit
 Reprisal_CustomVariables oder Reward_CutsomVariables initialisiert
 worden sein.

 <p>Vergleichsoperatoren</p>
 <ul>
 <li>== - Werte müssen gleich sein</li>
 <li>~= - Werte müssen ungleich sein</li>
 <li>> - Variablenwert größer Vergleichswert</li>
 <li>>= - Variablenwert größer oder gleich Vergleichswert</li>
 <li>< - Variablenwert kleiner Vergleichswert</li>
 <li><= - Variablenwert kleiner oder gleich Vergleichswert</li>
 </ul>



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Name |  |      Name der Variable |
| _Relation |  |  Vergleichsoperator |
| _Value |  |     Wert oder andere Custom Variable mit wert. |





### Goal_Deliver (_GoodType, _GoodAmount, _OtherTarget, _IgnoreCapture)

Einem Spieler müssen Rohstoffe oder Waren gesendet werden.

 In der Regel wird zum Auftraggeber gesendet. Es ist aber möglich auch zu
 einem anderen Zielspieler schicken zu lassen. Wird ein Wagen gefangen
 genommen, dann muss erneut geschickt werden. Optional kann dem Spieler
 auch erlaubt werden, den Karren zurückzuerobern.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _GoodType |  |       Typ der Ware |
| _GoodAmount |  |     Menga der Ware |
| _OtherTarget |  |    Anderes Ziel als Auftraggeber |
| _IgnoreCapture |  |  Wagen kann zurückerobert werden |





### Goal_DestroyAllPlayerUnits (_PlayerID)

Alle Einheiten des Spielers müssen zerstört werden.

 <b>Achtung</b>: Bei normalen Parteien, welche ein Dorf oder eine Stadt
 besitzen, ist Goal_DestroyPlayer besser geeignet!



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID |  |  ID des Spielers |





### Goal_DestroyPlayer (_PlayerID)

Eine andere Partei muss besiegt werden.

 Die Partei gilt als besiegt, wenn ein Hauptgebäude (Burg, Kirche, Lager)
 zerstört wurde.

 <b>Achtung:</b> Bei Banditen ist dieses Behavior wenig sinnvoll, da sie
 nicht durch zerstörung ihres Hauptzeltes vernichtet werden. Hier bietet
 sich Goal_DestroyAllPlayerUnits an.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID |  |  ID des Spielers |





### Goal_DestroyScriptEntity (_ScriptName)

Ein benanntes Entity muss zerstört werden.

 Ein Entity gilt als zerstört, wenn es nicht mehr existiert oder während
 der Laufzeit des Quests seine Entity-ID oder den Besitzer verändert.

 <b>Achtung</b>: Helden können nicht direkt zerstört werden. Bei ihnen
 genügt es, wenn sie sich "in die Burg zurückziehen".



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName |  |  Skriptname des Ziels (Im lua-Script kann eine Tabelle aus Scriptnamen übergeben werden) |





### Goal_DestroyType (_EntityType, _Amount, _PlayerID)

Eine Menge an Entities eines Typs müssen zerstört werden.

 <b>Achtung</b>: Wenn Raubtiere zerstört werden sollen, muss Spieler 0
 als Besitzer angegeben werden.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _EntityType |  |  Typ des Entity |
| _Amount |  |      Menge an Entities des Typs |
| _PlayerID |  |    Besitzer des Entity |





### Goal_Diplomacy (_PlayerID, _Relation, _State)

Es muss ein bestimmter Diplomatiestatus zu einer anderen Patei erreicht
 werden.  Der Status kann eine Verbesserung oder eine Verschlechterung zum
 aktuellen Status sein.

 Die Relation kann entweder auf kleiner oder gleich (<=), größer oder gleich
 (>=), oder exakte Gleichheit (==) eingestellt werden. Exakte GLeichheit ist
 wegen der Gefahr eines Soft Locks mit Vorsicht zu genießen.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID |  |  Partei, die Entdeckt werden muss |
| _Relation |  |  Größer-Kleiner-Relation |
| _State |  |     Diplomatiestatus |





### Goal_DiscoverPlayer (_PlayerID)

Das Heimatterritorium des Spielers muss entdeckt werden.

 Das Heimatterritorium ist immer das, wo sich Burg oder Lagerhaus der
 zu entdeckenden Partei befinden.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID |  |  ID der zu entdeckenden Partei |





### Goal_DiscoverTerritory (_Territory)

Ein Territorium muss erstmalig vom Auftragnehmer betreten werden.

 Wenn ein Spieler zuvor mit seinen Einheiten auf dem Territorium war, ist
 es bereits entdeckt und das Ziel sofort erfüllt.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Territory |  |  Name oder ID des Territorium |





### Goal_EntityDistance (_ScriptName1, _ScriptName2, _Relation, _Distance)

Eine Entfernung zwischen zwei Entities muss erreicht werden.

 Je nach angegebener Relation muss die Entfernung unter- oder überschritten
 werden, um den Quest zu gewinnen.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName1 |  |   Erstes Entity |
| _ScriptName2 |  |   Zweites Entity |
| _Relation |  |      Relation |
| _Distance |  |      Entfernung |





### Goal_Festivals (_PlayerID, _Amount)

Der angegebene Spieler muss mindestens die Menge an Festen feiern.

 Ein Fest wird gewertet, sobald die Metfässer auf dem Markt erscheinen. Diese
 Metfässer erscheinen im normalen Spielverlauf nur durch ein Fest!

 <b>Achtung</b>: Wenn ein Spieler aus einem anderen Grund Metfässer besitzt,
 wird dieses Behavior nicht mehr richtig funktionieren!



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID |  |  ID des Spielers |
| _Amount |  |    Menge an Festen |





### Goal_GoodAmount (_Type, _Amount, _Relation)

Der Spieler muss eine bestimmte Menge einer Ware erreichen.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Type |  |      Typ der Ware |
| _Amount |  |    Menge an Waren |
| _Relation |  |  Mengenrelation |





### Goal_GoodTributeClaim (_Territory, _PlayerID, _Cost, _Periode, _Time, _StartMsg, _SuccessMsg, _FailMsg, _HowOften, _OtherOwner, _Abort)

Erlaubt es dem Spieler ein Territorium zu "mieten".

 Zerstört der Spieler den Außenposten, schlägt der Quest fehl und das
 Territorium wird an den Vermieter übergeben. Wenn der Spieler die Pacht
 nicht bezahlt, geht der Besitz an den Vermieter über.

 Die Zeit zum Bezahlen des Tributes muss immer kleiner sein als die
 Wiederholungsperiode.

 <b>Hinweis</b>: Je mehr Zeit sich der Spieler lässt um den Tribut zu
 begleichen, desto mehr wird sich der Start der nächsten Periode verzögern.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Territory |  |   Name des Territorium |
| _PlayerID |  |    PlayerID des Zahlungsanforderer |
| _Cost |  |        Menge an Gold |
| _Periode |  |     Zahlungsperiode in Sekunden |
| _Time |  |        Zeitbegrenzung in Sekunden |
| _StartMsg |  |    Vorschlagnachricht |
| _SuccessMsg |  |  Erfolgsnachricht |
| _FailMsg |  |     Fehlschlagnachricht |
| _HowOften |  |    Anzahl an Zahlungen (0 = endlos) |
| _OtherOwner |  |  Eroberung durch Dritte beendet Quest |
| _Abort |  |       Nach nichtbezahlen abbrechen |





### Goal_InstantFailure ()

Der Quest schlägt sofort fehl.






### Goal_InstantSuccess ()

Der Quest wird sofort erfüllt.






### Goal_KnightDistance (_ScriptName, _Disctande)

Der Primary Knight des angegebenen Spielers muss sich dem Ziel nähern.

 Die Distanz, die unterschritten werden muss, kann frei bestimmt werden.
 Wird die Distanz 0 belassen, wird sie automatisch 2500.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName |  |  Skriptname des Ziels |
| _Disctande |  |   (optional) Entfernung zum Ziel |





### Goal_KnightTitle (_Title)

Der Auftragnehmer muss wenigstens einen bestimmten Titel erreichen.

 Folgende Titel können verwendet werden:
 <table border="1">
 <tr>
 <td><b>Titel</b></td>
 <td><b>Übersetzung</b></td>
 </tr>
 <tr>
 <td>Knight</td>
 <td>Ritter</td>
 </tr>
 <tr>
 <td>Mayor</td>
 <td>Landvogt</td>
 </tr>
 <tr>
 <td>Baron</td>
 <td>Baron</td>
 </tr>
 <tr>
 <td>Earl</td>
 <td>Graf</td>
 </tr>
 <tr>
 <td>Marquees</td>
 <td>Marktgraf</td>
 </tr>
 <tr>
 <td>Duke</td>
 <td>Herzog</td>
 </tr>
 </tr>
 <tr>
 <td>Archduke</td>
 <td>Erzherzog</td>
 </tr>
 <table>



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Title |  |  Titel, der erreicht werden muss |





### Goal_MapScriptFunction (_FunctionName)

Führt eine Funktion im Skript als Goal aus.

 Die Funktion muss entweder true, false oder nichts zurückgeben.
 <ul>
 <li>true: Erfolgreich abgeschlossen</li>
 <li>false: Fehlschlag</li>
 <li>nichts: Zustand unbestimmt</li>
 </ul>

 Anstelle eines Strings kann beim Einsatz im Skript eine Funktionsreferenz
 übergeben werden. In diesem Fall werden alle weiteren Parameter direkt an
 die Funktion weitergereicht.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _FunctionName |  |  Name der Funktion |





### Goal_NoChange ()

Der Zustand des Quests ändert sich niemals  Wenn ein Zeitlimit auf dem Quest liegt, wird dieses Behavior nicht
 fehlschlagen sondern automatisch erfüllt.







### Goal_Produce (_Type, _Amount)

Der Auftragnehmer muss eine Menge von Rohstoffen produzieren.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Type |  |    Typ des Rohstoffs |
| _Amount |  |  Menge an Rohstoffen |





### Goal_Protect (_ScriptName)

Der Auftragnehmer muss das angegebene Entity beschützen.

 Wird ein Wagen zerstört oder in das Lagerhaus / die Burg eines Feindes
 gebracht, schlägt das Ziel fehl.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName |  |  Zu beschützendes Entity |





### Goal_Refill (_ScriptName)

Der Auftragnehmer muss eine Mine mit einem Geologen wieder auffüllen.

 <b>Achtung</b>: Dieses Behavior ist nur in "Reich des Ostens" verfügbar.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName |  |  Skriptname der Mine |





### Goal_ResourceAmount (_ScriptName, _Relation, _Amount)

Eine bestimmte Menge an Rohstoffen in einer Mine muss erreicht werden.

 Dieses Behavior eignet sich besonders für den Einsatz als versteckter
 Quest um eine Reaktion auszulösen, wenn z.B. eine Mine leer ist.

 <u>Relationen</u>
 <ul>
 <li>> - Mehr als Anzahl</li>
 <li>< - Weniger als Anzahl</li>
 </ul>



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName |  |  Skriptname der Mine |
| _Relation |  |    Mengenrelation |
| _Amount |  |      Menge an Rohstoffen |





### Goal_SatisfyNeed (_PlayerID, _Need)

Die Siedler des Spielers dürfen nicht aufgrund des Bedürfnisses streiken.

 <u>Bedürfnisse</u>
 <ul>
 <li>Clothes: Kleidung</li>
 <li>Entertainment: Unterhaltung</li>
 <li>Nutrition: Nahrung</li>
 <li>Hygiene: Hygiene</li>
 <li>Medicine: Medizin</li>
 </ul>



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID |  |  ID des Spielers |
| _Need |  |      Bedürfnis |





### Goal_SettlersNumber (_Amount, _PlayerID)

Der angegebene Spieler muss eine Menge an Siedlern in der Stadt haben.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Amount |  |    Menge an Siedlern |
| _PlayerID |  |  ID des Spielers (Default: 1) |





### Goal_SoldierCount (_PlayerID, _Relation, _Amount)

Ein Spieler muss eine Menge an Soldaten haben.

 <u>Relationen</u>
 <ul>
 <li>>= - Anzahl als Mindestmenge</li>
 <li>< - Weniger als Anzahl</li>
 </ul>

 Dieses Behavior kann verwendet werden um die Menge an feindlichen
 Soldaten zu zählen oder die Menge an Soldaten des Spielers.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID |  |  ID des Spielers |
| _Relation |  |  Mengenrelation |
| _Amount |  |    Menge an Soldaten |





### Goal_Spouses (_Amount)

Der Auftragnehmer muss eine Menge von Ehefrauen in der Stadt haben.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Amount |  |  Menge an Ehefrauen |





### Goal_StealInformation (_PlayerID)

Es sollen Informationen aus der Burg gestohlen werden.

 Der Spieler muss einen Dieb entsenden um Informationen aus der Burg zu
 stehlen.

 <b>Achtung:</b> Das ist nur bei Feinden möglich!



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID |  |  ID der Partei |





### Goal_TributeClaim (_Territory, _PlayerID, _Cost, _Periode, _Time, _StartMsg, _SuccessMsg, _FailMsg, _HowOften, _OtherOwner, _Abort)

Erlaubt es dem Spieler ein Territorium zu "mieten".

 Zerstört der Spieler den Außenposten, schlägt der Quest fehl und das
 Territorium wird an den Vermieter übergeben. Wenn der Spieler die Pacht
 nicht bezahlt, geht der Besitz an den Vermieter über.

 Die Zeit zum Bezahlen des Tributes muss immer kleiner sein als die
 Wiederholungsperiode.

 <b>Hinweis</b>: Je mehr Zeit sich der Spieler lässt um den Tribut zu
 begleichen, desto mehr wird sich der Start der nächsten Periode verzögern.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Territory |  |   Name des Territorium |
| _PlayerID |  |    PlayerID des Zahlungsanforderer |
| _Cost |  |        Menge an Gold |
| _Periode |  |     Zahlungsperiode in Sekunden |
| _Time |  |        Zeitbegrenzung in Sekunden |
| _StartMsg |  |    Vorschlagnachricht |
| _SuccessMsg |  |  Erfolgsnachricht |
| _FailMsg |  |     Fehlschlagnachricht |
| _HowOften |  |    Anzahl an Zahlungen (0 = endlos) |
| _OtherOwner |  |  Eroberung durch Dritte beendet Quest |
| _Abort |  |       Nach nichtbezahlen abbrechen |





### Goal_TributeDiplomacy (_GoldAmount, _Periode, _Time, _StartMsg, _SuccessMsg, _FailureMsg, _Restart)

Der Spieler kann durch regelmäßiges Begleichen eines Tributes bessere
 Diplomatie zu einem Spieler erreichen.

 Die Zeit zum Bezahlen des Tributes muss immer kleiner sein als die
 Wiederholungsperiode.

 <b>Hinweis</b>: Je mehr Zeit sich der Spieler lässt um den Tribut zu
 begleichen, desto mehr wird sich der Start der nächsten Periode verzögern.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _GoldAmount |  |  Menge an Gold |
| _Periode |  |     Zahlungsperiode in Sekunden |
| _Time |  |        Zeitbegrenzung in Sekunden |
| _StartMsg |  |    Vorschlagnachricht |
| _SuccessMsg |  |  Erfolgsnachricht |
| _FailureMsg |  |  Fehlschlagnachricht |
| _Restart |  |     Nach nichtbezahlen neu starten |





### Goal_UnitsOnTerritory (_Territory, _PlayerID, _Category, _Relation, _Amount)

Eine bestimmte Anzahl an Einheiten einer Kategorie muss sich auf dem
 Territorium befinden.

 Es kann entweder gefordert werden, weniger als die angegebene Menge auf
 dem Territorium zu haben (z.B. "<"" 1 für 0) oder mindestens so
 viele Entities (z.B. ">=" 5 für mindestens 5).



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Territory |  |   TerritoryID oder TerritoryName |
| _PlayerID |  |    PlayerID der Einheiten |
| _Category |  |    Kategorie der Einheiten |
| _Relation |  |    Mengenrelation (< oder >=) |
| _Amount |  |      Menge an Einheiten |





### Reprisal_CustomVariables (_Name, _Operator, _Value)

Ändert den Wert einer benutzerdefinierten Variable.

 Benutzerdefinierte Variablen können ausschließlich Zahlen sein. Nutze
 dieses Behavior bevor die Variable in einem Goal oder Trigger abgefragt
 wird, um sie zu initialisieren!

 <p>Operatoren</p>
 <ul>
 <li>= - Variablenwert wird auf den Wert gesetzt</li>
 <li>- - Variablenwert mit Wert Subtrahieren</li>
 <li>+ - Variablenwert mit Wert addieren</li>
 <li>* - Variablenwert mit Wert multiplizieren</li>
 <li>/ - Variablenwert mit Wert dividieren</li>
 <li>^ - Variablenwert mit Wert potenzieren</li>
 </ul>



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Name |  |      Name der Variable |
| _Operator |  |  Rechen- oder Zuweisungsoperator |
| _Value |  |     Wert oder andere Custom Variable |





### Reprisal_Defeat ()

Der Spieler verliert das Spiel.






### Reprisal_DestroyEffect (_EffectName)

Zerstört einen über ein Behavior erzeugten Effekt.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _EffectName |  |  Name des Effekts |





### Reprisal_DestroyEntity (_ScriptName)

Ein benanntes Entity wird entfernt.




**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName |  |  Skriptname des Entity |





### Reprisal_Diplomacy (_Party1, _Party2, _State)

Änder den Diplomatiestatus zwischen zwei Spielern.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Party1 |  |    ID der ersten Partei |
| _Party2 |  |    ID der zweiten Partei |
| _State |  |     Neuer Diplomatiestatus |





### Reprisal_DiplomacyDecrease ()

Der diplomatische Status zwischen Sender und Empfänger verschlechtert sich
 um eine Stufe.






### Reprisal_FakeDefeat ()

Zeigt die Niederlagedekoration am Quest an.

 Es handelt sich dabei um reine Optik! Der Spieler wird nicht verlieren.







### Reprisal_MapScriptFunction (_Function)

Führt eine Funktion im Skript als Reprisal aus.

 Wird ein Funktionsname als String übergeben, wird die Funktion mit den
 Daten des Behavors und des zugehörigen Quest aufgerufen (Standard).

 Wird eine Funktionsreferenz angegeben, wird die Funktion zusammen mit allen
 optionalen Parametern aufgerufen, als sei es ein gewöhnlicher Aufruf im
 Skript.
 <pre> Reprisal_MapScriptFunction(ReplaceEntity, "block", Entities.XD_ScriptEntity);
 -- entspricht: ReplaceEntity("block", Entities.XD_ScriptEntity);</pre>
 <b>Achtung:</b> Nicht über den Assistenten verfügbar!



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Function |  |  Name der Funktion oder Funktionsreferenz |





### Reprisal_ObjectActivate (_ScriptName, _State)

Aktiviert ein interaktives Objekt.

 Der Status bestimmt, wie das Objekt aktiviert wird.
 <ul>
 <li>0: Kann nur mit Helden aktiviert werden</li>
 <li>1: Kann immer aktiviert werden</li>
 <li>2: Kann niemals aktiviert werden</li>
 </ul>



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName |  |  Skriptname des interaktiven Objektes |
| _State |  |       Status des Objektes |





### Reprisal_ObjectDeactivate (_ScriptName)

Deaktiviert ein interaktives Objekt.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName |  |  Skriptname des interaktiven Objektes |





### Reprisal_QuestActivate (_QuestName)

Triggert einen Quest.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName |  |  Name des Quest |





### Reprisal_QuestFailure (_QuestName)

Lässt einen Quest fehlschlagen.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName |  |  Name des Quest |





### Reprisal_QuestForceInterrupt (_QuestName, _EndetQuests)

Unterbricht einen Quest, selbst wenn dieser noch nicht ausgelöst wurde.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName |  |    Name des Quest |
| _EndetQuests |  |  Bereits beendete unterbrechen |





### Reprisal_QuestInterrupt (_QuestName)

Unterbricht einen Quest.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName |  |  Name des Quest |





### Reprisal_QuestRestart (_QuestName)

Startet einen Quest neu.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName |  |  Name des Quest |





### Reprisal_QuestSuccess (_QuestName)

Wertet einen Quest als erfolgreich.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName |  |  Name des Quest |





### Reprisal_ReplaceEntity (_Entity, _Type, _Owner)

Ein Entity wird durch ein neues anderen Typs ersetzt.

 Das neue Entity übernimmt Skriptname, Besitzer  und Ausrichtung des
 alten Entity.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity |  |  Skriptname oder ID des Entity |
| _Type |  |    Neuer Typ des Entity |
| _Owner |  |   Besitzer des Entity |





### Reprisal_Technology (_PlayerID, _Lock, _Technology)

Erlaubt oder verbietet einem Spieler ein Recht.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID |  |    ID des Spielers |
| _Lock |  |        Sperren/Entsperren |
| _Technology |  |  Name des Rechts |





### Reprisal_Technology (_PlayerID, _Lock, _Technology)

Erlaubt oder verbietet einem Spieler ein Recht.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID |  |    ID des Spielers |
| _Lock |  |        Sperren/Entsperren |
| _Technology |  |  Name des Rechts |





### Trigger_AlwaysActive ()

Startet den Quest sofort.






### Trigger_CustomVariables (_Name, _Relation, _Value)

Startet den Quest, wenn eine benutzerdefinierte Variable einen bestimmten
 Wert angenommen hat.

 Benutzerdefinierte Variablen müssen Zahlen sein. Bevor eine
 Variable in einem Goal abgefragt werden kann, muss sie zuvor mit
 Reprisal_CustomVariables oder Reward_CutsomVariables initialisiert
 worden sein.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Name |  |      Name der Variable |
| _Relation |  |  Vergleichsoperator |
| _Value |  |     Wert oder Custom Variable |





### Trigger_MapScriptFunction (_FunctionName)

Führt eine Funktion im Skript als Trigger aus.

 Die Funktion muss entweder true or false zurückgeben.

 Nur Skipt: Wird statt einem Funktionsnamen (String) eine Funktionsreferenz
 übergeben, werden alle weiteren Parameter an die Funktion weitergereicht.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _FunctionName |  |  Name der Funktion |





### Trigger_NeverTriggered ()

Startet den Quest niemals.

 Quests, für die dieser Trigger gesetzt ist, müssen durch einen anderen
 Quest über Reward_QuestActive oder Reprisal_QuestActive gestartet werden.







### Trigger_OnAmountOfGoods (_PlayerID, _Type, _Amount)

Startet den Quest, sobald der angegebene Spieler eine Menge an Rohstoffen
 im Lagerhaus hat.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID |  |  ID des Spielers |
| _Type |  |      Typ des Rohstoffes |
| _Amount |  |     Menge an Rohstoffen |





### Trigger_OnAtLeastOneQuestFailure (_QuestName1, _QuestName2)

Startet den Quest, sobald wenigstens einer von zwei Quests fehlschlägt.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName1 |  |  Name des ersten Quest |
| _QuestName2 |  |  Name des zweiten Quest |





### Trigger_OnAtLeastOneQuestSuccess (_QuestName1, _QuestName2)

Startet den Quest, sobald wenigstens einer von zwei Quests erfolgreich ist.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName1 |  |  Name des ersten Quest |
| _QuestName2 |  |  Name des zweiten Quest |





### Trigger_OnAtLeastXOfYQuestsSuccess (_MinAmount, _QuestAmount, _Quest1, _Quest2, _Quest3, _Quest4, _Quest5)

Startet den Quest, sobald mindestens X von Y Quests erfolgreich sind.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _MinAmount |  |    Mindestens zu erfüllen (max. 5) |
| _QuestAmount |  |  Anzahl geprüfter Quests (max. 5 und >= _MinAmount) |
| _Quest1 |  |       Name des 1. Quest |
| _Quest2 |  |       Name des 2. Quest |
| _Quest3 |  |       Name des 3. Quest |
| _Quest4 |  |       Name des 4. Quest |
| _Quest5 |  |       Name des 5. Quest |





### Trigger_OnDiplomacy (_PlayerID, _State)

Starte den Quest, wenn zwischen dem Empfänger und der angegebenen Partei
 der geforderte Diplomatiestatus herrscht.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID |  |  ID der Partei |
| _State |  |     Diplomatie-Status |





### Trigger_OnEffectDestroyed (_EffectName)

Startet den Quest, sobald ein Effekt zerstört wird oder verschwindet.

 <b>Achtung</b>: Das Behavior kann nur auf Effekte angewand werden, die
 über Effekt-Behavior erzeugt wurden.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _EffectName |  |  Name des Effekt |





### Trigger_OnMonsoon ()

Startet den Quest sobald der Monsunregen einsetzt.

 <b>Achtung:</b> Dieses Behavior ist nur für Reich des Ostens verfügbar.







### Trigger_OnMonth (_Month)

Startet den Quest im angegebenen Monat.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Month |  |  Monat |





### Trigger_OnNeedUnsatisfied (_PlayerID, _Need, _Amount)

Starte den Quest, sobald ein Bedürfnis nicht erfüllt wird.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID |  |  ID des Spielers |
| _Need |  |      Bedürfnis |
| _Amount |  |    Menge an skreikenden Siedlern |





### Trigger_OnQuestActive (_QuestName, _Time)

Startet den Quest, sobald ein anderer aktiv ist.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName |  |  Name des Quest |
| _Time |  |       Wartezeit
 return Table mit Behavior |





### Trigger_OnQuestFailure (_QuestName, _Time)

Startet einen Quest, sobald ein anderer fehlschlägt.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName |  |  Name des Quest |
| _Time |  |       Wartezeit
 return Table mit Behavior |





### Trigger_OnQuestInterrupted (_QuestName, _Time)

Startet den Quest, sobald ein anderer unterbrochen wurde.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName |  |  Name des Quest |
| _Time |  |       Wartezeit
 return Table mit Behavior |





### Trigger_OnQuestNotTriggered (_QuestName)

Startet einen Quest, wenn ein anderer noch nicht ausgelöst wurde.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName |  |  Name des Quest
 return Table mit Behavior |





### Trigger_OnQuestOver (_QuestName, _Time)

Startet den Quest, sobald ein anderer bendet wurde.

 Dabei ist das Resultat egal. Der Quest kann entweder erfolgreich beendet
 wurden oder fehlgeschlagen sein.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName |  |  Name des Quest |
| _Time |  |       Wartezeit
 return Table mit Behavior |





### Trigger_OnQuestSuccess (_QuestName, _Time)

Startet den Quest, sobald ein anderer Quest erfolgreich abgeschlossen wurde.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName |  |  Name des Quest |
| _Time |  |       Wartezeit
 return Table mit Behavior |





### Trigger_OnResourceDepleted (_ScriptName)

Startet den Quest, wenn die angegebene Mine erschöpft ist.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ScriptName |  |  Skriptname der Mine |





### Trigger_OnWaterFreezes ()

Startet den Quest sobald das Wasser gefriert.






### Trigger_PlayerDiscovered (_PlayerID)

Starte den Quest, wenn ein anderer Spieler entdeckt wurde.

 Ein Spieler ist dann entdeckt, wenn sein Heimatterritorium aufgedeckt wird.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID |  |  Zu entdeckender Spieler |





### Trigger_Time (_Time)

Startet den Quest sobald der Timer abgelaufen ist.

 Der Timer zählt immer vom Start der Map an.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Time |  |  Zeit bis zum Start |




