# Module <code>qsb_2_promotion</code>
Diese Funktion muss entweder in der QSB modifiziert oder sowohl im globalen
 als auch im lokalen Skript überschrieben werden.
 Ideal ist laden des
 angepassten Skriptes als separate Datei. Bei Modifikationen muss das Schema
 für Aufstiegsbedingungen und Rechtevergabe immer beibehalten werden.</p>

<p> <b>Hinweis</b>: Diese Funktion wird <b>automatisch</b> vom Code ausgeführt.
 Du rufst sie <b>niemals</b> selbst auf!

### QSB.ScriptEvents

Events, auf die reagiert werden kann.

| Name | Typ | Beschreibung |
|---|---|---|
| KnightTitleChanged |  |  Der Spieler hat einen neuen Titel erlangt (Parameter: PlayerID, TitleID) |
| GoodsConsumed |  |
<pre><code>  Güter werden von Siedlern konsumiert (Parameter: ConsumerID, GoodType, BuildingID)
</code></pre>
 |




### API.CanKnightBePromoted (_PlayerID, _KnightTitle)

Prüft, ob der Spieler befördert werden kann.


#### Parameters:

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  ID des Spielers |
| _KnightTitle | <span class="type">number</span> |  Nächster Titel |




