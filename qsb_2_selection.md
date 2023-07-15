# Module <code>qsb_2_selection</code>
Die Optionen für selektierte Einheiten können individualisiert werden.
 Es wird ein Button zum Entlassen von Einheiten hinzugefügt.</p>

<p> <table border="1">
 <tr><td><b>Einheitentyp</b></td><td><b>Vorsteinstellung</b></td></tr>
 <tr><td>Soldaten</td><td>aktiv</td></tr>
 <tr><td>Kriegsmaschinen</td><td>aktiv</td></tr>
 <tr><td>Diebe</td><td>deaktiviert</td></tr>
 </table></p>

<p> Trebuchets haben nun das gleiche Menü, wie die anderen Kriegsmaschinen. Sie
 können jedoch nicht abgebaut werden.</p>

<p> <b>Vorausgesetzte Module:</b>
 <ul>
 <li><a href="qsb.html">(0) Basismodul</a></li>
 <li><a href="modules.QSB_1_GuiControl.QSB_1_GuiControl.html">(1) Anzeigekontrolle</a></li>
 </ul>

### QSB.ScriptEvents

Events, auf die reagiert werden kann.

| Name | Typ | Beschreibung |
|---|---|---|
| SelectionChanged |  |  Die Selektion hat sich geändert (Parameter: PlayerID, OldIdList, NewIdList) |




### API.DisableReleaseSiegeEngines (_Flag)

Deaktiviert oder aktiviert das Entlassen von Kriegsmaschinen.


**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Deaktiviert (false) / Aktiviert (true) |




**Beispiel:**
<ul>


<pre class="example">API.DisableReleaseSiegeEngines(<span class="keyword">true</span>);</pre>


</ul>


### API.DisableReleaseSoldiers (_Flag)

Deaktiviert oder aktiviert das Entlassen von Soldaten.


**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Deaktiviert (false) / Aktiviert (true) |




**Beispiel:**
<ul>


<pre class="example">API.DisableReleaseSoldiers(<span class="keyword">false</span>);</pre>


</ul>


### API.DisableReleaseThieves (_Flag)

Deaktiviert oder aktiviert das Entlassen von Dieben.


**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Deaktiviert (false) / Aktiviert (true) |




**Beispiel:**
<ul>


<pre class="example">API.DisableReleaseThieves(<span class="keyword">false</span>);</pre>


</ul>


### API.GetSelectedEntities (_PlayerID)

Gibt alle selektierten Entities zurück.


**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  ID des Spielers |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> | ID des selektierten Entities |



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> Selection = API.GetSelectedEntities(<span class="number">1</span>);</pre>


</ul>


### API.GetSelectedEntity (_PlayerID)

Gibt die ID des selektierten Entity zurück.

 Wenn mehr als ein Entity selektiert sind, wird das erste Entity
 zurückgegeben. Sind keine Entities selektiert, wird 0 zurückgegeben.



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  ID des Spielers |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | ID des selektierten Entities |



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> SelectedEntity = API.GetSelectedEntity(<span class="number">1</span>);</pre>


</ul>


### API.IsEntityInSelection (_Entity, _PlayerID)

Prüft ob das Entity selektiert ist.


**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity |  |
<pre><code>            Entity das selektiert sein soll (Skriptname oder ID)
</code></pre>
 |
| _PlayerID | <span class="type">number</span> |  ID des selektierenden Spielers |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">boolean</span> | Entity ist selektiert |



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">if</span> API.IsEntityInSelection(<span class="string">"hakim"</span>, <span class="number">1</span>) <span class="keyword">then</span>
    <span class="comment">-- Do something
</span><span class="keyword">end</span></pre>


</ul>


