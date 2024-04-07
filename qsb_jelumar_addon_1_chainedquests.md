# Module <code>qsb_jelumar_addon_1_chainedquests</code>
Dieses Addon erlaubt es Questketten zu erzeugen
 <b>Vorausgesetzte Module:</b>
 <ul>
 <li><a href="qsb.html">(0) Basismodul</a></li>
 <li><a href="modules.QSB_1_GuiControl.QSB_1_GuiControl.html">(1) Anzeigekontrolle</a></li>
 <li><a href="modules.QSB_1_Requester.QSB_1_Requester.html">(1) Requester</a></li>
 <li><a href="modules.QSB_2_Quest.QSB_2_Quest.html">(2) Aufträge</a></li>
 </ul>

### API.CreateChainedQuest (_Data)

Erzeugt eine Questkette.  Diese Quests werden alle in Folge ausgeführt, wobei die
 jeweils nächste Quest erst nach erfolg der aktuellen startet (Kann auch so eingestellt
 werden, dass ein nach Misserfolg die nächste trotzdem startet)



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Data | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> |  Daten zu der Questkette |



### Verwandte Themen:
<ul>


</ul>



**Beispiel:**
<ul>


<pre class="example">API.CreateChainedQuest {
    Name = <span class="string">"ChainedQuest"</span>,
    Segments = { <span class="comment">-- Segmente der Questkette
</span>        {
            Suggestion = <span class="string">"Wir sollten etwas Holz sammeln!"</span>,

            Goal_GoodAmount(<span class="string">"G_Wood"</span>, <span class="number">25</span>, <span class="string">"&gt;"</span>), <span class="comment">-- Jedes segment benötigt nur einen Goal da der Trigger der Erfolg der vorigen ist
</span>        },
        {
            Suggestion = <span class="string">"Nochmehr Holz, diesmal aber mit Zeitbeschränkung!"</span>,

            Result = QSB.SegmentResult.Ignore, <span class="comment">-- Nächstes Element der Chain wird auch ausgeführt bei Misserfolg
</span>            Time = <span class="number">2</span> * <span class="number">60</span>,
            Delay = <span class="number">15</span>,

            Goal_GoodAmount(<span class="string">"G_Wood"</span>, <span class="number">35</span>, <span class="string">"&gt;"</span>),
        },
        {
            Suggestion = <span class="string">"Noch etwas Holz und wir haben es geschafft"</span>,

            Goal_GoodAmount(<span class="string">"G_Wood"</span>, <span class="number">50</span>, <span class="string">"&gt;"</span>),
        },
    },

    Trigger_AlwaysActive(),  <span class="comment">-- Trigger der Questkette
</span>    Reward_VictoryWithParty(), <span class="comment">--Reward/Reprisal der gesamten Kette
</span>}</pre>


</ul>



### API.SetChainedQuestsDefaultDelay (_Delay)

Bestimmt die Wartezeit zum Start der nächsten Quest in der Questkette


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Delay | <span class="type">number</span> |  Wartezeit zur nächsten Quest der Kette |




**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Quests in einer Questkette sollen immer sofort nach der letzten starten
</span>API.SetChainedQuestsDefaultDelay(<span class="number">0</span>) </pre>


</ul>


