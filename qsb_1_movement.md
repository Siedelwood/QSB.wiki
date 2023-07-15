# Module <code>qsb_1_movement</code>
Ermoglicht die Bewegung von Entities und Berechnung von Pfaden.
 <b>Vorausgesetzte Module:</b>
 <ul>
 <li><a href="qsb.html">(0) Basismodul</a></li>
 </ul>

### QSB.ScriptEvents

Events, auf die reagiert werden kann.

| Name | Typ | Beschreibung |
|---|---|---|
| EntityArrived |  |
<pre><code>   Ein Entity hat das Ziel erreicht. (Parameter: EntityID, Position, DataIndex)
</code></pre>
 |
| EntityStuck |  |
<pre><code>     Ein Entity kann das Ziel nicht erreichen. (Parameter: EntityID, Position, DataIndex)
</code></pre>
 |
| EntityAtCheckpoint |  |   Ein Entity hat einen Wegpunkt erreicht. (Parameter: EntityID, Position, DataIndex) |
| PathFindingFinished |  |  Ein Pfad wurde erfolgreich gefunden (Parameter: PathID) |
| PathFindingFailed |  |    Ein Pfad konnte nicht ermittelt werden (Parameter: PathID) |




### API.MoveEntity (_Entity, _Target, _IgnoreBlocking)

Bewegt ein Entity zum Zielpunkt.

 Wenn das Ziel zu irgend einem Zeitpunkt nicht erreicht werden kann, wird die
 Bewegung abgebrochen und das Event QSB.ScriptEvents.EntityStuck geworfen.

 Das Ziel gilt als erreicht, sobald sich das Entity nicht mehr bewegt. Dann
 wird das Event QSB.ScriptEvents.EntityArrived geworfen.



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity |  |
<pre><code>     Bewegtes Entity (Skriptname oder ID)
</code></pre>
 |
| _Target |  |
<pre><code>     Ziel (Skriptname, ID oder Position)
</code></pre>
 |
| _IgnoreBlocking | <span class="type">boolean</span> |  Direkten Weg benutzen |




**Beispiel:**
<ul>


<li><pre class="example"><span class="comment">-- Beispiel #1: Normale Bewegung
</span>API.MoveEntity(<span class="string">"Marcus"</span>, <span class="string">"Target"</span>);</pre></li>


<li><pre class="example"><span class="comment">-- Beispiel #2: Schiff bewegen
</span>API.MoveEntity(<span class="string">"Ship"</span>, <span class="string">"Harbor"</span>, <span class="keyword">true</span>);</pre></li>


</ul>


### API.MoveEntityAndExecute (_Entity, _Target, _Action, _IgnoreBlocking)

Bewegt ein Entity zum Zielpunkt und führt die Funktion aus.

 Wenn das Ziel zu irgend einem Zeitpunkt nicht erreicht werden kann, wird die
 Bewegung abgebrochen und das Event QSB.ScriptEvents.EntityStuck geworfen.

 Das Ziel gilt als erreicht, sobald sich das Entity nicht mehr bewegt. Dann
 wird das Event QSB.ScriptEvents.EntityArrived geworfen.



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity |  |
<pre><code>     Bewegtes Entity (Skriptname oder ID)
</code></pre>
 |
| _Target |  |
<pre><code>     Ziel (Skriptname, ID oder Position)
</code></pre>
 |
| _Action | <span class="type">function</span> |
<pre><code>     Funktion wenn Entity ankommt
</code></pre>
 |
| _IgnoreBlocking | <span class="type">boolean</span> |  Direkten Weg benutzen |




**Beispiel:**
<ul>


<pre class="example">API.MoveEntityAndExecute(<span class="string">"Marcus"</span>, <span class="string">"Target"</span>, <span class="keyword">function</span>()
    Logic.DEBUG_AddNote(<span class="string">"Marcus ist angekommen!"</span>);
<span class="keyword">end</span>);</pre>


</ul>


### API.MoveEntityAndLookAt (_Entity, _Target, _LookAt, _IgnoreBlocking)

Bewegt ein Entity zum Zielpunkt und lässt es das Ziel anschauen.

 Wenn das Ziel zu irgend einem Zeitpunkt nicht erreicht werden kann, wird die
 Bewegung abgebrochen und das Event QSB.ScriptEvents.EntityStuck geworfen.

 Das Ziel gilt als erreicht, sobald sich das Entity nicht mehr bewegt. Dann
 wird das Event QSB.ScriptEvents.EntityArrived geworfen.



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity |  |
<pre><code>     Bewegtes Entity (Skriptname oder ID)
</code></pre>
 |
| _Target |  |
<pre><code>     Ziel (Skriptname, ID oder Position)
</code></pre>
 |
| _LookAt |  |
<pre><code>     Angeschaute Position (Skriptname, ID oder Position)
</code></pre>
 |
| _IgnoreBlocking | <span class="type">boolean</span> |  Direkten Weg benutzen |




**Beispiel:**
<ul>


<pre class="example">API.MoveEntityAndLookAt(<span class="string">"Marcus"</span>, <span class="string">"Target"</span>, <span class="string">"Alandra"</span>);</pre>


</ul>


### API.MoveEntityOnCheckpoints (_Entity, _WaypointList, _IgnoreBlocking)

Bewegt ein Entity über den angegebenen Pfad.

 Wenn das Ziel zu irgend einem Zeitpunkt nicht erreicht werden kann, wird die
 Bewegung abgebrochen und das Event QSB.ScriptEvents.EntityStuck geworfen.

 Jedes Mal wenn das Entity einen Wegpunkt erreicht hat, wird das Event
 QSB.ScriptEvents.EntityAtCheckpoint geworfen.

 Das Ziel gilt als erreicht, sobald sich das Entity nicht mehr bewegt. Dann
 wird das Event QSB.ScriptEvents.EntityArrived geworfen.



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity |  |
<pre><code>     Bewegtes Entity (Skriptname oder ID)
</code></pre>
 |
| _WaypointList |  |    Liste mit Wegpunkten |
| _IgnoreBlocking | <span class="type">boolean</span> |  Direkten Weg benutzen |




**Beispiel:**
<ul>


<pre class="example">API.MoveEntityOnCheckpoints(<span class="string">"Marcus"</span>, {<span class="string">"WP1"</span>, <span class="string">"WP2"</span>, <span class="string">"WP3"</span>, <span class="string">"Target"</span>});</pre>


</ul>


### API.MoveEntityToPosition (_Entity, _Target, _Distance, _Angle, _IgnoreBlocking)

Bewegt ein Entity relativ zu einer Position.

 Wenn das Ziel zu irgend einem Zeitpunkt nicht erreicht werden kann, wird die
 Bewegung abgebrochen und das Event QSB.ScriptEvents.EntityStuck geworfen.

 Das Ziel gilt als erreicht, sobald sich das Entity nicht mehr bewegt. Dann
 wird das Event QSB.ScriptEvents.EntityArrived geworfen.



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity |  |
<pre><code>     Bewegtes Entity (Skriptname oder ID)
</code></pre>
 |
| _Target |  |
<pre><code>     Ziel (Skriptname, ID oder Position)
</code></pre>
 |
| _Distance | <span class="type">number</span> |
<pre><code>   Entfernung zum Ziel
</code></pre>
 |
| _Angle | <span class="type">number</span> |
<pre><code>      Winkel zum Ziel
</code></pre>
 |
| _IgnoreBlocking | <span class="type">boolean</span> |  Ignoriere Blocking |




**Beispiel:**
<ul>


<pre class="example">API.MoveEntityToPosition(<span class="string">"Marcus"</span>, <span class="string">"Target"</span>, <span class="number">1000</span>, <span class="number">90</span>);</pre>


</ul>


### API.PlaceEntityAndLookAt (_Entity, _Target, _LookAt)

Positioniert ein Entity und lässt es einen Ort ansehen.


**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity |  |  Bewegtes Entity (Skriptname oder ID) |
| _Target |  |  Ziel (Skriptname, ID oder Position) |
| _LookAt |  |  Angeschaute Position (Skriptname, ID oder Position) |




**Beispiel:**
<ul>


<pre class="example">API.PlaceEntityAndLookAt(<span class="string">"Marcus"</span>, <span class="string">"Target"</span>, <span class="string">"Alandra"</span>);</pre>


</ul>


### API.PlaceEntityToPosition (_Entity, _Target, _Distance, _Angle)

Positioniert ein Entity relativ zu einer Position.


**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity |  |   Bewegtes Entity (Skriptname oder ID) |
| _Target |  |   Ziel (Skriptname, ID oder Position) |
| _Distance | <span class="type">number</span> |  Entfernung zum Ziel |
| _Angle | <span class="type">number</span> |
<pre><code>Winkel zum Ziel
</code></pre>
 |




**Beispiel:**
<ul>


<pre class="example">API.PlaceEntityAndLookAt(<span class="string">"Marcus"</span>, <span class="string">"Target"</span>, <span class="number">1000</span>, <span class="number">90</span>);</pre>


</ul>


### API.IsPathBeingCalculated (_ID)

Prüft ob ein Pfad mit der ID noch gesucht wird.


**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ID | <span class="type">number</span> |  ID des Pfad |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">boolean</span> | Der Pfad wird gesucht |



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">if</span> API.IsPathBeingCalculated(MyPathID) <span class="keyword">then</span>
    <span class="comment">-- Mach was
</span><span class="keyword">end</span></pre>


</ul>


### API.IsPathExisting (_ID)

Prüft ob ein Pfad mit der ID existiert.


**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ID | <span class="type">number</span> |  ID des Pfad |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">boolean</span> | Der Pfad existiert |



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">if</span> API.IsPathExisting(MyPathID) <span class="keyword">then</span>
    <span class="comment">-- Mach was
</span><span class="keyword">end</span></pre>


</ul>


### API.RetrievePath (_ID)

Gibt den Pfad mit der ID als Liste von Entity-IDs zurück.


**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _ID | <span class="type">number</span> |  ID des Pfad |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> | Liste mit IDs |



**Beispiel:**
<ul>


<pre class="example">WaypointList = API.RetrievePath(MyPathID);</pre>


</ul>


### API.StartPathfinding (_StartPosition, _EndPosition, _NodeFilter)

Beginnt die Wegsuche zwischen zwei Punkten.

 Der Pfad wird nicht sofort zurückgegeben. Stattdessen eine ID. Der Pfad wird
 asynchron gesucht, damit das Spiel nicht einfriert. Wenn die Pfadsuche
 abgeschlossen wird, werden entsprechende Events ausgelöst.

 <ul>
 <li><b>QSB.ScriptEvents.PathFindingFinished</b><br/>
 Ein Pfad zwischen den Punkten wurde gefunden.</li>
 <li><b>QSB.ScriptEvents.PathFindingFailed</b><br/>
 Es konnte kein Pfad gefunden werden.</li>
 </ul>

 Wird der Node Filter weggelassen, wird automatisch eine Funktion erstellt,
 die alle Positionen ausschließt, die geblockt sind.



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _StartPosition |  |  Beginn des Pfad (Position, Skriptname oder ID) |
| _EndPosition |  |    Ende des Pfad (Position, Skriptname oder ID) |
| _NodeFilter | <span class="type">function</span> |
<pre><code>(Optional) Filterfunktion für Wegpunkte
</code></pre>
 |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | ID des Pfad |



**Beispiel:**
<ul>


<li><pre class="example"><span class="comment">-- Beispiel #1: Standard Wegsuche
</span>MyPathID = API.StartPathfinding(<span class="string">"Start"</span>, <span class="string">"End"</span>);</pre></li>


<li><pre class="example"><span class="comment">-- Beispiel #2: Wegsuche mit Filter
</span>MyPathID = API.StartPathfinding(<span class="string">"Start"</span>, <span class="string">"End"</span>, <span class="keyword">function</span>(_CurrentNode, _AdjacentNodes)
    <span class="comment">-- Position verwerfen, wenn sie im Blocking ist
</span>    <span class="keyword">if</span> Logic.DEBUG_GetSectorAtPosition(_CurrentNode.X, _CurrentNode.Y) == <span class="number">0</span> <span class="keyword">then</span>
        <span class="keyword">return</span> <span class="keyword">false</span>;
    <span class="keyword">end</span>
    <span class="comment">-- Position verwerfen, wenn sie auf Territorium 16 liegt
</span>    <span class="keyword">if</span> Logic.GetTerritoryAtPosition(_CurrentNode.X, _CurrentNode.Y) == <span class="number">16</span> <span class="keyword">then</span>
        <span class="keyword">return</span> <span class="keyword">false</span>;
    <span class="keyword">end</span>
    <span class="comment">-- Position akzeptieren
</span>    <span class="keyword">return</span> <span class="keyword">true</span>;
<span class="keyword">end</span>);</pre></li>


</ul>


