# Module <code>qsb_2_quest</code>
Aufträge können über das Skript erstellt werden.
 Normaler Weise werden Aufträge im Questassistenten erzeugt. Dies ist aber
 statisch und das Kopieren von Aufträgen ist nicht möglich. Wenn Aufträge
 im Skript erzeugt werden, verschwinden alle diese Nachteile. Aufträge
 können im Skript kopiert und angepasst werden. Es ist ebenfalls machbar,
 die Aufträge in Sequenzen zu erzeugen.</p>

<p> Außerdem können Aufträge ineinander verschachtelt werden. Diese sogenannten
 Nested Quests vereinfachen die Schreibweise und die Verlinkung der Aufträge.</p>

<p> <b>Befehle:</b><br>
 <i>Diese Befehle können über die Konsole (SHIFT + ^) eingegeben werden, wenn
 der Debug Mode aktiviert ist.</i><br>
 <table border="1">
 <tr>
 <td><b>Befehl</b></td>
 <td><b>Parameter</b></td>
 <td><b>Beschreibung</b></td>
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
 </table></p>

<p> <h4>Bekannte Probleme</h4>
 Jede Voice Message - <b>Quests sind ebenfalls Voice Messages</b> - hat die
 Chance, dass die Message Queue des Spiels hängen bleibt und dann ein leeres
 Fenster mit dem Titel "Rhian over the Sea Chapell" angezeigt wird, welches
 das Portrait Window dauerhaft blockiert und verhindert, dass weitere Voice
 Messages - <b>auch Quests</b> - angezeigt werden können.</p>

<p> Es wird dringend geraten, Quests <b>ausschließlich</b> zur Darstellung von
 Aufgaben für den Spieler und für <b>nichts anderes</b> zu benutzen.</p>

<p> <b>Vorausgesetzte Module:</b>
 <ul>
 <li><a href="qsb.html">(0) Basismodul</a></li>
 <li><a href="modules.QSB_1_GuiControl.QSB_1_GuiControl.html">(1) Anzeigekontrolle</a></li>
 <li><a href="modules.QSB_1_Requester.QSB_1_Requester.html">(1) Requester</a></li>
 </ul>

### QuestLog.GetQuestTypeCaption (_QuestType, _Quest)

Returns the caption of the quest in the quest log.

 This overwrite allows to define custom string tables instead of the
 scheme dictated by the game.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestType |  |  integer Type of quest |
| _Quest |  |  table Quest |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| - | string Text String table text |




### Wrapped_GetStringTableText (_QuestIndex, _MessageKey)

Returns the string table text of the quest.

 This overwrite allows to define custom string tables instead of the
 scheme dictated by the game.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestIndex |  |  integer Index of quest |
| _MessageKey |  |  string String table key of message |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| - | string Text String table text |




### QSB.SegmentResult

Die Abschlussarten eines Quest Segment.

| Name | Typ | Beschreibung |
|---|---|---|
| Success |  |  Phase muss erfolgreich abgeschlossen werden. |
| Failure |  |  Phase muss fehlschlagen. |
| Ignore |  |   Erfolg und Misserfolg werden geleichermaßen akzeptiert. |





### API.CreateNestedQuest (_Data)

Erstellt einen verschachtelten Auftrag.

 Verschachtelte Aufträge (Nested Quests) vereinfachen aufschreiben und
 zuordnen der zugeordneten Aufträge. Ein Nested Quest ist selbst unsichtbar
 und hat mindestens ein ihm untergeordnetes Segment. Die Segmente eines
 Nested Quest sind wiederum Quests.

 Du kannst für Segmente die gleichen Einträge setzen, wie bei gewöhnlichen
 Quests. Zudem kannst du auch ihnen einen Namen geben. Wenn du das nicht tust,
 werden sie automatisch benannt. Der Name setzt sich dann zusammen aus dem
 Namen des Nested Quest und ihrem Index (z.B. "ExampleName@Segment1").

 Segmente haben ein erwartetes Ergebnis. Für gewöhnlich ist dies auf Erfolg
 festgelegt. Du kanns es aber auch auf Fehlschlag ändern oder ganz ignorieren.
 Ein Nested Quest ist abgeschlossen, wenn alle Segmente mit ihrem erwarteten
 Ergebnis abgeschlossen wurden (Erfolg) oder mindestens einer ein anderes
 Ergebnis als erwartet hatte (Fehlschlag).

 Werden Status oder Resultat eines Quest über Funktionen verändert (zb.
 API.StopQuest oder "stop" Konsolenbefehl), dann werden die Segmente
 ebenfalls beeinflusst.

 Es ist nicht zwingend notwendig, einen Trigger für die Segmente zu setzen.
 Alle Segmente starten automatisch sobald der Nested Quest startet. Du kannst
 weitere Trigger zu Segmenten hinzufügen, um dieses Verhalten nach deinen
 Bedürfnissen abzuändern (z.B. auf ein vorangegangenes Segment triggern).

 Nested Quests können auch ineinander verschachtelt werden. Man kann also
 innerhalb eines verschachtelten Auftrags eine weitere Ebene Verschachtelung
 aufmachen.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Data | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> |  Daten des Quest |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> | Name des Nested Quest oder nil bei Fehler |


### Verwandte Themen:
<ul>


<li><a href="qsb_2_quest.html#QSB.SegmentResult">QSB.SegmentResult</a></li>


<li><a href="qsb_2_quest.html#API.CreateQuest">API.CreateQuest</a></li>


</ul>



**Beispiel:**
<ul>


<pre class="example">API.CreateNestedQuest {
    Name        = <span class="string">"MainQuest"</span>,
    Segments    = {
        {
            Suggestion  = <span class="string">"Wir benötigen einen höheren Titel!"</span>,

            Goal_KnightTitle(<span class="string">"Mayor"</span>),
        },
        {
            <span class="comment">-- Mit dem Typ Ignore wird ein Fehlschlag ignoriert.
</span>            Result      = QSB.SegmentResult.Ignore,

            Suggestion  = <span class="string">"Wir benötigen außerdem mehr Asche! Und das sofort..."</span>,
            Success     = <span class="string">"Geschafft!"</span>,
            Failure     = <span class="string">"Versagt!"</span>,
            Time        = <span class="number">3</span> * <span class="number">60</span>,

            Goal_Produce(<span class="string">"G_Gold"</span>, <span class="number">5000</span>),

            Trigger_OnQuestSuccess(<span class="string">"MainQuest@Segment1"</span>, <span class="number">1</span>),
            <span class="comment">-- Segmented Quest wird gewonnen.
</span>            Reward_QuestSuccess(<span class="string">"MainQuest"</span>),
        },
        {
            Suggestion  = <span class="string">"Dann versuchen wir es mit Eisen..."</span>,
            Success     = <span class="string">"Geschafft!"</span>,
            Failure     = <span class="string">"Versagt!"</span>,
            Time        = <span class="number">3</span> * <span class="number">60</span>,

            Trigger_OnQuestFailure(<span class="string">"MainQuest@Segment2"</span>),
            Goal_Produce(<span class="string">"G_Iron"</span>, <span class="number">50</span>),
        }
    },

    <span class="comment">-- Wenn ein Quest nicht das erwartete Ergebnis hat, Fehlschlag.
</span>    Reprisal_Defeat(),
    <span class="comment">-- Wenn alles erfüllt wird, ist das Spiel gewonnen.
</span>    Reward_VictoryWithParty(),
};</pre>


</ul>



### API.CreateQuest (_Data)

Erstellt einen Quest.

 Ein Auftrag braucht immer wenigstens ein Goal und einen Trigger um ihn
 erstellen zu können. Hat ein Quest keinen Namen, erhält er automatisch
 einen mit fortlaufender Nummerierung.

 Ein Quest besteht aus verschiedenen Eigenschaften und Behavior, die nicht
 alle zwingend gesetzt werden müssen. Behavior werden einfach nach den
 Eigenschaften nacheinander angegeben.
 <p><u>Eigenschaften:</u></p>
 <ul>
 <li>Name: Der eindeutige Name des Quests</li>
 <li>Sender: PlayerID des Auftraggeber (Default 1)</li>
 <li>Receiver: PlayerID des Auftragnehmer (Default 1)</li>
 <li>Suggestion: Vorschlagnachricht des Quests</li>
 <li>Success: Erfolgsnachricht des Quest</li>
 <li>Failure: Fehlschlagnachricht des Quest</li>
 <li>Description: Aufgabenbeschreibung (Nur bei Custom)</li>
 <li>Time: Zeit bis zu, Fehlschlag/Abschluss</li>
 <li>Loop: Funktion, die während der Laufzeit des Quests aufgerufen wird</li>
 <li>Callback: Funktion, die nach Abschluss aufgerufen wird</li>
 </ul>



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Data | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> |  Questdefinition |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> | Name des Quests</li> |
| <span class="type">number</span> | Gesamtzahl Quests</li> |


### Verwandte Themen:
<ul>


<a href="qsb_2_quest.html#API.CreateNestedQuest">API.CreateNestedQuest</a>


</ul>



**Beispiel:**
<ul>


<pre class="example">API.CreateQuest {
    Name        = <span class="string">"UnimaginativeQuestname"</span>,
    Suggestion  = <span class="string">"Wir müssen das Kloster finden."</span>,
    Success     = <span class="string">"Dies sind die berümten Heilermönche."</span>,

    Goal_DiscoverPlayer(<span class="number">4</span>),
    Reward_Diplomacy(<span class="number">1</span>, <span class="number">4</span>, <span class="string">"EstablishedContact"</span>),
    Trigger_Time(<span class="number">0</span>),
}</pre>


</ul>



### API.CreateQuestDialog (_Messages)

Erzeugt aus einer Table mit Daten eine Reihe von Nachrichten, die nach
 einander angezeigt werden.

 Dabei sind die eingestellten Wartezeiten in Echtzeit gemessen. Somit ist es
 egal, wie hoch die Spielgeschwindigkeit ist. Die Dialoge warten alle
 automatisch 12 Sekunden, wenn nichts anderes eingestellt wird.

 Ein Dialog kann als Nachfolge auf einen Quest oder einen anderen Dialog
 erzeugt werden, indem Ancestor gleich dem Questnamen gesetzt wird. Die
 Wartezeit ist automatisch 0 Sekunden. Will man eine andere Wartezeit,
 so muss Delay gesetzt werden.

 Diese Funktion ist geeignet um längere Quest-Dialoge zu konfigurieren!

 <b>Alias</b>: QuestDialog

 <b>Wichtiger Hinweis</b>
 Da es bei der Nutzung dieser Funktion zu dem Fehler mit dem Meldungsstau kommen
 kann, wird hier empfohlen eher das Dialog System zu verwendet, da es dort nicht
 dazu kommen kann..

 Einzelne Parameter pro Eintrag:
 <ul>
 <li>Anzeigetext der Nachricht</li>
 <li>PlayerID des Sender der Nachricht</li>
 <li>PlayerID des Empfängers der Nachricht</li>
 <li>Wartezeit zur vorangegangenen Nachricht</li>
 <li>Action-Funktion der Nachricht</li>
 </ul>



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Messages | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> |  Liste der anzuzeigenden Nachrichten |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> | Name des letzten Quest</li> |
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> | Namensliste der Quests</li> |



**Beispiel:**
<ul>


<pre class="example">API.CreateQuestDialog{
    Name = <span class="string">"DialogName"</span>,
    Ancestor = <span class="string">"SomeQuestName"</span>,
    Delay = <span class="number">12</span>,

    {<span class="string">"Hallo, wie geht es dir?"</span>, <span class="number">4</span>, <span class="number">1</span>, <span class="number">8</span>},
    {<span class="string">"Mir geht es gut, wie immer!"</span>, <span class="number">1</span>, <span class="number">1</span>, <span class="number">8</span>, SomeCallbackFunction},
    {<span class="string">"Das ist doch schön."</span>, <span class="number">4</span>, <span class="number">1</span>, <span class="number">8</span>},
};</pre>


</ul>



### API.CreateQuestMessage (_Text, _Sender, _Receiver, _AncestorWt, _Callback, _Ancestor)

Erzeugt eine Nachricht im Questfenster.

 Der Quest wird immer nach Ablauf der Wartezeit nach
 Abschluss des Ancestor Quest gestartet bzw. unmittelbar, wenn es keinen
 Ancestor Quest gibt. Das Callback ist eine Funktion, die zur Anzeigezeit
 des Quests ausgeführt wird.

 Alle Paramater sind optional und können von rechts nach links weggelassen
 oder mit nil aufgefüllt werden.

 <b>Alias</b>: QuestMessage



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Text | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |         Anzeigetext der Nachricht |
| _Sender | <span class="type">number</span> |       Sender der Nachricht |
| _Receiver | <span class="type">number</span> |     Receiver der Nachricht |
| _AncestorWt | <span class="type">number</span> |   Wartezeit |
| _Callback | <span class="type">function</span> |     Callback |
| _Ancestor | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |     Vorgänger-Quest |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> | QuestName |



**Beispiel:**
<ul>


<pre class="example">API.CreateQuestMessage(<span class="string">"Das ist ein Text"</span>, <span class="number">4</span>, <span class="number">1</span>);</pre>


</ul>



### API.InterruptQuestDialog (_Dialog)

Unterbricht einen laufenden oder noch nicht gestarteten Quest-Dialog.

 Die Funktion kann entweder anhand eines Dialognamen den Dialog zurücksetzen
 oder direkt die Table der erzeugten Quests annehmen.

 <b>Alias</b>: QuestDialogInterrupt



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Dialog | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Dialog der abgebrochen wird |





### API.RestartQuestDialog (_Dialog)

Setzt einen Quest-Dialog zurück sodass er erneut gestartet werden kann.

 Die Funktion kann entweder anhand eines Dialognamen den Dialog zurücksetzen
 oder direkt die Table der erzeugten Quests annehmen.

 <b>Alias</b>: QuestDialogRestart



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Dialog | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Dialog der neu gestartet wird |




