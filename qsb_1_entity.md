# Module <code>qsb_1_entity</code>
Ermöglicht, Entities suchen und auf bestimmte Ereignisse reagieren.
 <h5>Entity Suche</h5>
 Es kann entweder mit vordefinierten Funktionen oder mit eigenen Filtern
 nach allen Entities gesucht werden.</p>

<p> <h5>Diebstahleffekte</h5>
 Die Effekte von Diebstählen können deaktiviert und mittels Event neu
 geschrieben werden.</p>

<p> <b>Vorausgesetzte Module:</b>
 <ul>
 <li><a href="qsb.html">(0) Basismodul</a></li>
 </ul>

### QSB.ScriptEvents

Events, auf die reagiert werden kann.

| Name | Typ | Beschreibung |
|---|---|---|
| EntitySpawned |  |  Ein Entity wurde aus einem Spawner erzeugt. (Parameter: EntityID, PlayerID, SpawnerID) |
| SettlerAttracted |  |  Ein Siedler kommt in die Siedlung. (Parameter: EntityID, PlayerID) |
| EntityDestroyed |  |  Ein Entity wurde zerstört. Wird auch durch Spieler ändern ausgelöst! (Parameter: EntityID, PlayerID) |
| EntityHurt |  |  Ein Entity wurde angegriffen. (Parameter: AttackedEntityID, AttackedPlayerID, AttackingEntityID, AttackingPlayerID) |
| EntityKilled |  |  Ein Entity wurde getötet. (Parameter: KilledEntityID, KilledPlayerID, KillerEntityID, KillerPlayerID) |
| EntityOwnerChanged |  |  Ein Entity wechselt den Besitzer. (Parameter: OldIDList, OldPlayer, NewIDList, OldPlayer) |
| EntityResourceChanged |  |  Resourcen im Entity verändern sich. (Parameter: EntityID, GoodType, OldAmount, NewAmount) |
| BuildingConstructed |  |  Ein Gebäude wurde fertiggestellt. (Parameter: BuildingID, PlayerID) |
| BuildingUpgraded |  |  Ein Gebäude wurde aufgewertet. (Parameter: BuildingID, PlayerID, NewUpgradeLevel) |
| BuildingUpgradeCollapsed |  |  Eine Ausbaustufe eines Gebäudes wurde zerstört. (Parameter: BuildingID, PlayerID, NewUpgradeLevel) |
| ThiefInfiltratedBuilding |  |  Ein Dieb hat ein Gebäude infiltriert. (Parameter: ThiefID, PlayerID, BuildingID, BuildingPlayerID) |
| ThiefDeliverEarnings |  |  Ein Dieb liefert seine Beute ab. (Parameter: ThiefID, PlayerID, BuildingID, BuildingPlayerID, GoldAmount) |




### API.CommenceEntitySearch (_Filter)

Führt eine benutzerdefinierte Suche nach Entities aus.

 <b>Achtung</b>: Die Reihenfolge der Abfragen im Filter hat direkten
 Einfluss auf die Dauer der Suche. Während Abfragen auf den Besitzer oder
 den Typ schnell gehen, dauern Gebietssuchen lange! Es ist daher klug, zuerst
 Kriterien auszuschließen, die schnell bestimmt werden können!



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Filter | <span class="type">function</span> |  Funktion zur Filterung |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> | Liste mit Ergebnissen |



**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Es werden alle Kühe und Schafe von Spieler 1 gefunden, die nicht auf den
</span><span class="comment">-- Territorien 7 und 15 sind.
</span><span class="keyword">local</span> Result = API.CommenceEntitySearch(
    <span class="keyword">function</span>(_ID)
        <span class="comment">-- Nur Entities von Spieler 1 akzeptieren
</span>        <span class="keyword">if</span> Logic.EntityGetPlayer(_ID) == <span class="number">1</span> <span class="keyword">then</span>
            <span class="comment">-- Nur Entities akzeptieren, die Kühe oder Schafe sind.
</span>            <span class="keyword">if</span> Logic.IsEntityInCategory(_ID, EntityCategories.CattlePasture) == <span class="number">1</span>
            <span class="keyword">or</span> Logic.IsEntityInCategory(_ID, EntityCategories.SheepPasture) == <span class="number">1</span> <span class="keyword">then</span>
                <span class="comment">-- Nur Entities akzeptieren, die nicht auf den Territorien 7 und 15 sind.
</span>                <span class="keyword">local</span> Territory = GetTerritoryUnderEntity(_ID);
                <span class="keyword">return</span> Territory ~= <span class="number">7</span> <span class="keyword">and</span> Territory ~= <span class="number">15</span>;
            <span class="keyword">end</span>
        <span class="keyword">end</span>
        <span class="keyword">return</span> <span class="keyword">false</span>;
    <span class="keyword">end</span>
);</pre>


</ul>


### API.SearchEntities (_PlayerID, _WithoutDefeatResistant)

Findet <u>alle</u> Entities.


**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |
<pre><code>           (Optional) ID des Besitzers
</code></pre>
 |
| _WithoutDefeatResistant | <span class="type">boolean</span> |  (Optional) Niederlageresistente Entities filtern |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> | Liste mit Ergebnissen |


### Verwandte Themen:
<ul>


<a href="qsb_1_entity.html#API.CommenceEntitySearch">API.CommenceEntitySearch</a>


</ul>



**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- ALLE Entities
</span><span class="keyword">local</span> Result = API.SearchEntities();
<span class="comment">-- Alle Entities von Spieler 5.
</span><span class="keyword">local</span> Result = API.SearchEntities(<span class="number">5</span>);</pre>


</ul>


### API.SearchEntitiesByScriptname (_Pattern)

Findet alle Entities deren Skriptname das Suchwort enthält.


**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Pattern | <span class="type">number</span> |  Suchwort |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> | Liste mit Ergebnissen |


### Verwandte Themen:
<ul>


<a href="qsb_1_entity.html#API.CommenceEntitySearch">API.CommenceEntitySearch</a>


</ul>



**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Findet alle Entities, deren Name mit "TreasureChest" beginnt.
</span><span class="keyword">local</span> Result = API.SearchEntitiesByScriptname(<span class="string">"^TreasureChest"</span>);</pre>


</ul>


### API.SearchEntitiesOfCategoryInArea (_Area, _Position, _Category, _PlayerID)

Findet alle Entities der Kategorie in einem Gebiet.


**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Area | <span class="type">number</span> |
<pre><code> Größe des Suchgebiet
</code></pre>
 |
| _Position |  |  Mittelpunkt (EntityID, Skriptname oder Table) |
| _Category | <span class="type">number</span> |  Category des Entity |
| _PlayerID | <span class="type">number</span> |  (Optional) ID des Besitzers |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> | Liste mit Ergebnissen |


### Verwandte Themen:
<ul>


<a href="qsb_1_entity.html#API.CommenceEntitySearch">API.CommenceEntitySearch</a>


</ul>



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> Result = API.SearchEntitiesInArea(<span class="number">5000</span>, <span class="string">"City"</span>, EntityCategories.CityBuilding, <span class="number">2</span>);</pre>


</ul>


### API.SearchEntitiesOfCategoryInTerritory (_Territory, _Category, _PlayerID)

Findet alle Entities der Kategorie in einem Territorium.


**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Territory | <span class="type">number</span> |  Territorium für die Suche |
| _Category | <span class="type">number</span> |   Category des Entity |
| _PlayerID | <span class="type">number</span> |   (Optional) ID des Besitzers |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> | Liste mit Ergebnissen |


### Verwandte Themen:
<ul>


<a href="qsb_1_entity.html#API.CommenceEntitySearch">API.CommenceEntitySearch</a>


</ul>



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> Result = API.SearchEntitiesInTerritory(<span class="number">7</span>, EntityCategories.CityBuilding, <span class="number">6</span>);</pre>


</ul>


### API.SearchEntitiesOfTypeInArea (_Area, _Position, _Type, _PlayerID)

Findet alle Entities des Typs in einem Gebiet.


**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Area | <span class="type">number</span> |
<pre><code> Größe des Suchgebiet
</code></pre>
 |
| _Position |  |  Mittelpunkt (EntityID, Skriptname oder Table) |
| _Type | <span class="type">number</span> |
<pre><code> Typ des Entity
</code></pre>
 |
| _PlayerID | <span class="type">number</span> |  (Optional) ID des Besitzers |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> | Liste mit Ergebnissen |


### Verwandte Themen:
<ul>


<a href="qsb_1_entity.html#API.CommenceEntitySearch">API.CommenceEntitySearch</a>


</ul>



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> Result = API.SearchEntitiesInArea(<span class="number">5000</span>, <span class="string">"Busches"</span>, Entities.R_HerbBush);</pre>


</ul>


### API.SearchEntitiesOfTypeInTerritory (_Territory, _Type, _PlayerID)

Findet alle Entities des Typs in einem Territorium.


**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Territory | <span class="type">number</span> |  Territorium für die Suche |
| _Type | <span class="type">number</span> |
<pre><code>  Typ des Entity
</code></pre>
 |
| _PlayerID | <span class="type">number</span> |   (Optional) ID des Besitzers |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> | Liste mit Ergebnissen |


### Verwandte Themen:
<ul>


<a href="qsb_1_entity.html#API.CommenceEntitySearch">API.CommenceEntitySearch</a>


</ul>



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> Result = API.SearchEntitiesInTerritory(<span class="number">7</span>, Entities.R_HerbBush);</pre>


</ul>


### API.ThiefDisableCathedralEffect (_Flag)

Deaktiviert die Standardaktion wenn ein Dieb in eine Kirche eindringt.

 <b>Hinweis</b>: Wird die Standardaktion deaktiviert, stielt der Dieb
 stattdessen Informationen.



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Standardeffekt deaktiviert |




**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Deaktivieren
</span>API.ThiefDisableCathedralEffect(<span class="keyword">true</span>);
<span class="comment">-- Aktivieren
</span>API.ThiefDisableCathedralEffect(<span class="keyword">false</span>);</pre>


</ul>


### API.ThiefDisableCisternEffect (_Flag)

Deaktiviert die Standardaktion wenn ein Dieb einen Brunnen sabotiert.

 <b>Hinweis</b>: Brunnen können nur im Addon gebaut und sabotiert werden.



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Standardeffekt deaktiviert |




**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Deaktivieren
</span>API.ThiefDisableCisternEffect(<span class="keyword">true</span>);
<span class="comment">-- Aktivieren
</span>API.ThiefDisableCisternEffect(<span class="keyword">false</span>);</pre>


</ul>


### API.ThiefDisableStorehouseEffect (_Flag)

Deaktiviert die Standardaktion wenn ein Dieb in ein Lagerhaus eindringt.

 <b>Hinweis</b>: Wird die Standardaktion deaktiviert, stielt der Dieb
 stattdessen Informationen.



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Standardeffekt deaktiviert |




**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Deaktivieren
</span>API.ThiefDisableStorehouseEffect(<span class="keyword">true</span>);
<span class="comment">-- Aktivieren
</span>API.ThiefDisableStorehouseEffect(<span class="keyword">false</span>);</pre>


</ul>


