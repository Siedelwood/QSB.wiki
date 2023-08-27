# Module <code>qsb_4_questjournal</code>
Erlaubt es Notizen zu einem Quest hinzuzufügen.
 <p><b>Vorausgesetzte Module:</b></p>
 <ul>
 <li><a href="qsb.html">(0) Basismodul</a></li>
 <li><a href="modules.QSB_1_GuiControl.QSB_1_GuiControl.html">(1) Anzeigekontrolle</a></li>
 <li><a href="modules.QSB_1_Requester.QSB_1_Requester.html">(1) Requester</a></li>
 <li><a href="modules.QSB_2_Quest.QSB_2_Quest.html">(2) Aufträge</a></li>
 </ul>

### QSB.JournalEntryNameToQuestName

Stellt Behavior bereit um die Tagebuchfunktion über den Assistenten nutzbar
 zu machen.






### QSB.ScriptEvents

Events, auf die reagiert werden kann.

| Name | Typ | Beschreibung |
|---|---|---|
| QuestJournalDisplayed |  |    (Parameter: PlayerID, QuestName, Text, NotizenErlaubt) |
| QuestJournalPlayerNote |  |   (Parameter: PlayerID, QuestName, NotizenErlaubt) |





### API.AddJournalEntryToQuest (_ID, _Quest)

Fügt einen Tagebucheintrag zu einem Quest hinzu.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ID | <span class="type">number</span> |     ID des Eintrag |
| _Quest | <span class="type">boolean</span> |  Name des Quest |




**Beispiel:**
<ul>


<pre class="example">API.AddJournalEntryToQuest(_ID, _Quest);</pre>


</ul>



### API.AllowNotesForQuest (_Quest, _Flag)

Aktiviert die Möglichkeit, selbst Notizen zu schreiben.

 <b>Hinweis</b>: Die Zusatzinformationen müssen für den Quest aktiv sein.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Quest | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Name des Quest |
| _Flag | <span class="type">boolean</span> |   Notizen aktivieren |




**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Deaktivieren
</span>API.AllowNotesForQuest(<span class="string">"MyQuest"</span>, <span class="keyword">false</span>);
<span class="comment">-- Aktivieren
</span>API.AllowNotesForQuest(<span class="string">"MyQuest"</span>, <span class="keyword">true</span>);</pre>


</ul>



### API.AlterJournalEntry (_ID, _Text)

Ändert den Text einer Zusatzinformation.

 <b>Hinweis</b>: Der neue Text bezieht sich auf den Eintrag mit der ID. Ist
 der Eintrag für alle Quests sichtbar, wird er in allen Quests geändert.
 Kopien eines Eintrags werden nicht berücksichtigt.

 <b>Hinweis</b>: Formatierungsbefehle sind deaktiviert.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ID | <span class="type">number</span> |    ID des Eintrag |
| _Text |  |  Neuer Text |




**Beispiel:**
<ul>


<pre class="example">API.AlterJournalEntry(SomeEntryID, <span class="string">"Das ist der neue Text."</span>);</pre>


</ul>



### API.CreateJournalEntry (_Text)

Fugt eine Zusatzinformation für diesen Quests hinzu.

 <b>Hinweis</b>: Die erzeugte ID ist immer eindeutig für alle Einträge,
 ungeachtet ob sie einem Quest zugeordnet sind oder nicht.

 <b>Hinweis</b>: Der Questname kann durch nil ersetzt werden. In diesem Fall
 erscheint der Eintrag bei <i>allen</i> Quests (für die das Feature aktiviert
 ist). Und das so lange, bis er wieder gelöscht wird.

 <b>Hinweis</b>: Formatierungsbefehle sind deaktiviert.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Text | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |   Text der Zusatzinfo |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | ID des neuen Eintrags |



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> NewEntryID = API.CreateJournalEntry(<span class="string">"Wichtige Information zum Anzeigen"</span>);</pre>


</ul>



### API.DeleteJournalEntry (_ID)

Entfernt einen Eintrag aus den Zusatzinformationen.

 <b>Hinweis</b>: Ein Eintrag wird niemals wirklich gelöscht, sondern nur
 unsichtbar geschaltet.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ID | <span class="type">number</span> |  ID des Eintrag |




**Beispiel:**
<ul>


<pre class="example">API.DeleteJournalEntry(SomeEntryID);</pre>


</ul>



### API.HighlightJournalEntry (_ID, _Important)

Hebt einen Eintrag aus den Zusatzinformationen als wichtig hervor oder
 setzt ihn zurück.

 <b>Hinweis</b>: Wichtige Einträge erscheinen immer als erstes und sind durch
 rote Färbung hervorgehoben. Eigene Farben in einer Nachricht beeinträchtigen
 die rote hervorhebung.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ID | <span class="type">number</span> |         ID des Eintrag |
| _Important | <span class="type">boolean</span> |  Wichtig Markierung |




**Beispiel:**
<ul>


<pre class="example">API.HighlightJournalEntry(SomeEntryID, <span class="keyword">true</span>);</pre>


</ul>



### API.RemoveJournalEntryFromQuest (_ID, _Quest)

Entfernt einen Tagebucheintrag von einem Quest.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ID | <span class="type">number</span> |     ID des Eintrag |
| _Quest | <span class="type">boolean</span> |  Name des Quest |




**Beispiel:**
<ul>


<pre class="example">API.RemoveJournalEntryFromQuest(_ID, _Quest);</pre>


</ul>



### API.RestoreJournalEntry (_ID)

Stellt einen gelöschten Eintrag in den Zusatzinformationen wieder her.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ID | <span class="type">number</span> |  ID des Eintrag |




**Beispiel:**
<ul>


<pre class="example">API.RestoreJournalEntry(SomeEntryID);</pre>


</ul>



### API.ShowJournalForQuest (_Quest, _Flag)

Aktiviert oder Deaktiviert die Verfügbarkeit der Zusatzinformationen für den
 übergebenen Quest.

 <b>Hinweis</b>: Die Sichtbarkeit der Zusatzinformationen für einzelne Quests
 ist generell deaktiviert und muss explizit aktiviert werden.

 <b>Hinweis</b>: Der Button wird auch dann angezeigt, wenn es noch keine
 Zusatzinformationen für den Quest gibt.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Quest | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Name des Quest |
| _Flag | <span class="type">boolean</span> |   Zusatzinfos aktivieren |




**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Deaktivieren
</span>API.ShowJournalForQuest(<span class="string">"MyQuest"</span>, <span class="keyword">false</span>);
<span class="comment">-- Aktivieren
</span>API.ShowJournalForQuest(<span class="string">"MyQuest"</span>, <span class="keyword">true</span>);</pre>


</ul>



### Reprisal_JournaHighlight (_QuestName, _EntryName, _Highlighted)

Hebt einen Eintrag im Tagebuch hervor oder setzt ihn auf normal zurück.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Name des Quest |
| _EntryName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |    Name des Eintrag |
| _Highlighted | <span class="type">boolean</span> |  Eintrag ist hervorgehoben |





### Reprisal_JournalEnable (_QuestName, _Active)

Zeigt das Tagebuch für einen Quest an oder versteckt es.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Name des Quest |
| _Active | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |     Tagebuch ist aktiv |





### Reprisal_JournalRemove (_QuestName, _EntryName)

Entfernt einen Tagebucheintrag von einem Quest.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Name des Quest |
| _EntryName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Name des Entry |





### Reprisal_JournalWrite (_QuestName, _EntryName, _EntryText)

Schreibt einen Tagebucheintrag zu dem angegebenen Quest.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Name des Quest |
| _EntryName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Name des Eintrag |
| _EntryText | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Text des Eintrag |





### Reward_JournaHighlight (_QuestName, _EntryName, _Highlighted)

Hebt einen Eintrag im Tagebuch hervor oder setzt ihn auf normal zurück.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Name des Quest |
| _EntryName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |    Name des Eintrag |
| _Highlighted | <span class="type">boolean</span> |  Eintrag ist hervorgehoben |





### Reward_JournalEnable (_QuestName, _Active)

Zeigt das Tagebuch für einen Quest an oder versteckt es.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Name des Quest |
| _Active | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |     Tagebuch ist aktiv |





### Reward_JournalRemove (_QuestName, _EntryName)

Entfernt einen Tagebucheintrag von einem Quest.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Name des Quest |
| _EntryName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Name des Entry |





### Reward_JournalWrite (_QuestName, _EntryName, _EntryText)

Schreibt einen Tagebucheintrag zu dem angegebenen Quest.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _QuestName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Name des Quest |
| _EntryName | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Name des Eintrag |
| _EntryText | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Text des Eintrag |




