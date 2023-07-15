# Module <code>qsb_1_trade</code>
Es kann in den Ablauf von Kauf und Verkauf eingegriffen werden.
 <b>Vorausgesetzte Module:</b>
 <ul>
 <li><a href="qsb.html">(0) Basismodul</a></li>
 </ul>

### QSB.ScriptEvents

Events, auf die reagiert werden kann.

| Name | Typ | Beschreibung |
|---|---|---|
| GoodsPurchased |  |  Güter werden bei einem Händler gekauft (Parameter: OfferID, TraderType, GoodType, OfferGoodAmount, Price, PlayerID, TraderPlayerID) |
| GoodsSold |  |
<pre><code>  Güter werden im eigenen Lagerhaus verkauft (Parameter: TraderType, GoodType, GoodAmount, Price, PlayerID, TargetPlayerID)
</code></pre>
 |




### QSB.TraderTypes

Typen der Händler

| Name | Typ | Beschreibung |
|---|---|---|
| GoodTrader |  |
<pre><code>    Es werden Güter verkauft
</code></pre>
 |
| MercenaryTrader |  |    Es werden Söldner verkauft |
| EntertainerTrader |  |  Es werden Entertainer verkauft |
| Unknown |  |
<pre><code>       Unbekannter Typ (Fehler)
</code></pre>
 |




### API.AddEntertainerOffer (_VendorID, _OfferType)

Lässt einen NPC-Spieler einen Entertainer anbieten.


**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _VendorID | <span class="type">number</span> |
<pre><code>Spieler-ID des Verkäufers
</code></pre>
 |
| _OfferType | <span class="type">number</span> |    Typ des Entertainer |




**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Spieler 2 bietet einen Feuerschlucker an
</span>API.AddEntertainerOffer(<span class="number">2</span>, Entities.U_Entertainer_NA_FireEater);</pre>


</ul>


### API.AddGoodOffer (_VendorID, _OfferType, _OfferAmount, _RefreshRate)

Lässt einen NPC-Spieler Waren anbieten.


**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _VendorID | <span class="type">number</span> |
<pre><code>Spieler-ID des Verkäufers
</code></pre>
 |
| _OfferType | <span class="type">number</span> |    Typ der Angebote |
| _OfferAmount | <span class="type">number</span> |  Menge an Angeboten |
| _RefreshRate | <span class="type">number</span> |  (Optional) Regenerationsrate des Angebot |




**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Spieler 2 bietet Brot an
</span>API.AddGoodOffer(<span class="number">2</span>, Goods.G_Bread, <span class="number">1</span>, <span class="number">2</span>);</pre>


</ul>


### API.AddMercenaryOffer (_VendorID, _OfferType, _OfferAmount, _RefreshRate)

Lässt einen NPC-Spieler Söldner anbieten.

 <b>Hinweis</b>: Stadtlagerhäuser können keine Söldner anbieten!



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _VendorID | <span class="type">number</span> |
<pre><code>Spieler-ID des Verkäufers
</code></pre>
 |
| _OfferType | <span class="type">number</span> |    Typ der Söldner |
| _OfferAmount | <span class="type">number</span> |  Menge an Söldnern |
| _RefreshRate | <span class="type">number</span> |  (Optional) Regenerationsrate des Angebot |




**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Spieler 2 bietet Sölder an
</span>API.AddMercenaryOffer(<span class="number">2</span>, Entities.U_MilitaryBandit_Melee_SE, <span class="number">1</span>, <span class="number">3</span>);</pre>


</ul>


### API.GetOfferCount (_PlayerID)

Gibt die Menge an Angeboten im Lagerhaus des Spielers zurück.  Wenn
 der Spieler kein Lagerhaus hat, wird 0 zurückgegeben.



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  Player ID |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | Anzahl angebote |



**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Angebote von Spieler 5 zählen
</span><span class="keyword">local</span> Count = API.GetOfferCount(<span class="number">5</span>);</pre>


</ul>


### API.GetOfferInformation (_PlayerID)

Gibt die Angebotsinformationen des Spielers aus.  In dem Table stehen
 ID des Spielers, ID des Lagerhaus, Menge an Angeboten insgesamt und
 alle Angebote der Händlertypen.



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  Player ID |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> | Angebotsinformationen |



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> Info = API.GetOfferInformation(<span class="number">2</span>);

<span class="comment">-- Info enthält:
</span><span class="comment">-- Info = {
</span><span class="comment">--      Player = 2,
</span><span class="comment">--      Storehouse = 26796.
</span><span class="comment">--      OfferCount = 2,
</span><span class="comment">--      {
</span><span class="comment">--          Händler-ID, Angebots-ID, Angebotstyp, Wagenladung, Angebotsmenge
</span><span class="comment">--          {0, 0, Goods.G_Gems, 9, 2},
</span><span class="comment">--          {0, 1, Goods.G_Milk, 9, 4},
</span><span class="comment">--      },
</span><span class="comment">-- };</span></pre>


</ul>


### API.GetTradeOfferWaggonAmount (_PlayerID, _GoodOrEntityType)

Gibt die aktuelle Anzahl an Angeboten des Typs zurück.


**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  Player ID |
| _GoodOrEntityType | <span class="type">number</span> |  Warentyp oder Entitytyp |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | Menge an Angeboten |



**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Wie viel wird aktuell angeboten?
</span><span class="keyword">local</span> CurrentAmount = API.GetTradeOfferWaggonAmount(<span class="number">4</span>, Goods.G_Bread);</pre>


</ul>


### API.IsGoodOrUnitOffered (_PlayerID, _GoodOrEntityType)

Gibt zurück, ob das Angebot vom angegebenen Spieler im Lagerhaus zum
 Verkauf angeboten wird.


**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  Player ID |
| _GoodOrEntityType | <span class="type">number</span> |  Warentyp oder Entitytyp |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">boolean</span> | Ware wird angeboten |



**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Wird die Ware angeboten?
</span><span class="keyword">if</span> API.IsGoodOrUnitOffered(<span class="number">4</span>, Goods.G_Bread) <span class="keyword">then</span>
    Logic.DEBUG_AddNote(<span class="string">"Brot wird von Spieler 4 angeboten."</span>);
<span class="keyword">end</span></pre>


</ul>


### API.ModifyTradeOffer (_PlayerID, _GoodOrEntityType, _NewAmount)

Ändert die aktuelle Menge des Angebots im Händelrgebäude.

 Es kann ein beliebiger positiver Wert gesetzt werden. Es gibt keine
 Beschränkungen.

 <b>Hinweis</b>: Wird eine höherer Wert gesetzt, als das ursprüngliche
 Maximum, regenerieren sich die Angebote nicht, bis die zusätzlichen
 Angebote verkauft wurden.



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  Player ID |
| _GoodOrEntityType | <span class="type">number</span> |  ID des Händlers im Gebäude |
| _NewAmount | <span class="type">number</span> |  Neue Menge an Angeboten |




**Beispiel:**
<ul>


<li><pre class="example"><span class="comment">-- Beispiel #1: Angebote voll auffüllen
</span>API.ModifyTradeOffer(<span class="number">7</span>, Goods.G_Cheese, -<span class="number">1</span>);</pre></li>


<li><pre class="example"><span class="comment">-- Beispiel #2: Angebote auffüllen
</span>API.ModifyTradeOffer(<span class="number">7</span>, Goods.G_Dye, <span class="number">2</span>);</pre></li>


</ul>


### API.PurchaseSetBasePriceForPlayer (_PlayerID, _Function)

Setzt die Funktion zur Bestimmung des Basispreis.  Die Änderung betrifft nur
 den angegebenen Spieler.
 Die Funktion muss den Basispreis der Ware zurückgeben.

 Parameter der Funktion:
 <table border="1">
 <tr><th><b>Parameter</b></th><th><b>Typ</b></th><th><b>Beschreibung</b></th></tr>
 <tr><td>_Type</td><td>number</td><td>Typ des Händler</td></tr>
 <tr><td>_Good</td><td>number</td><td>Typ des Angebot</td></tr>
 <tr><td>_PlayerID1</td><td>number</td><td>ID des Käufers</td></tr>
 <tr><td>_PlayerID2</td><td>number</td><td>ID des Verkäufers</td></tr>
 </table>

 <b>Hinweis:</b> Die Funktion kann nur im lokalen Skript verwendet werden!

 <b>Hinweis</b>: Um den Standard wiederherzustellen, muss nil als Funktion
 übergeben werden.



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  Player ID des Händlers |
| _Function | <span class="type">number</span> |  Kalkulationsfunktion |




**Beispiel:**
<ul>


<pre class="example">API.PurchaseSetBasePriceForPlayer(<span class="number">2</span>, MyCalculationFunction);</pre>


</ul>


### API.PurchaseSetConditionForPlayer (_PlayerID, _Function)

Setzt eine Funktion zur Festlegung spezieller Ankaufsbedingungen.  Diese
 Bedingungen betreffen nur den angegebenen Spieler.
 Die Funktion muss true zurückgeben, wenn gekauft werden darf.

 Parameter der Funktion:
 <table border="1">
 <tr><th><b>Parameter</b></th><th><b>Typ</b></th><th><b>Beschreibung</b></th></tr>
 <tr><td>_Type</td><td>number</td><td>Typ des Händler</td></tr>
 <tr><td>_Good</td><td>number</td><td>Typ des Angebot</td></tr>
 <tr><td>_Amount</td><td>number</td><td>Verkaufte Menge</td></tr>
 <tr><td>_PlayerID1</td><td>number</td><td>ID des Käufers</td></tr>
 <tr><td>_PlayerID2</td><td>number</td><td>ID des Verkäufers</td></tr>
 </table>

 <b>Hinweis:</b> Die Funktion kann nur im lokalen Skript verwendet werden!

 <b>Hinweis</b>: Um den Standard wiederherzustellen, muss nil als Funktion
 übergeben werden.



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  Player ID des Händlers |
| _Function | <span class="type">number</span> |  Evaluationsfunktion |




**Beispiel:**
<ul>


<pre class="example">API.PurchaseSetConditionForPlayer(<span class="number">2</span>, MyCalculationFunction);</pre>


</ul>


### API.PurchaseSetDefaultBasePrice (_Function)

Setzt die Funktion zur Bestimmung des Basispreis.
 Die Funktion muss den Basispreis der Ware zurückgeben.

 Parameter der Funktion:
 <table border="1">
 <tr><th><b>Parameter</b></th><th><b>Typ</b></th><th><b>Beschreibung</b></th></tr>
 <tr><td>_Type</td><td>number</td><td>Typ des Händler</td></tr>
 <tr><td>_Good</td><td>number</td><td>Typ des Angebot</td></tr>
 <tr><td>_PlayerID1</td><td>number</td><td>ID des Käufers</td></tr>
 <tr><td>_PlayerID2</td><td>number</td><td>ID des Verkäufers</td></tr>
 </table>

 <b>Hinweis:</b> Die Funktion kann nur im lokalen Skript verwendet werden!



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Function | <span class="type">number</span> |  Kalkulationsfunktion |




**Beispiel:**
<ul>


<pre class="example">API.PurchaseSetDefaultBasePrice(MyCalculationFunction);</pre>


</ul>


### API.PurchaseSetDefaultCondition (_Function)

Setzt eine Funktion zur Festlegung spezieller Verkaufsbedingungen.
 Die Funktion muss true zurückgeben, wenn verkauft werden darf.

 Parameter der Funktion:
 <table border="1">
 <tr><th><b>Parameter</b></th><th><b>Typ</b></th><th><b>Beschreibung</b></th></tr>
 <tr><td>_Type</td><td>number</td><td>Typ des Händler</td></tr>
 <tr><td>_Good</td><td>number</td><td>Typ des Angebot</td></tr>
 <tr><td>_Amount</td><td>number</td><td>Verkaufte Menge</td></tr>
 <tr><td>_PlayerID1</td><td>number</td><td>ID des Käufers</td></tr>
 <tr><td>_PlayerID2</td><td>number</td><td>ID des Verkäufers</td></tr>
 </table>

 <b>Hinweis:</b> Die Funktion kann nur im lokalen Skript verwendet werden!



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Function | <span class="type">number</span> |  Evaluationsfunktion |




**Beispiel:**
<ul>


<pre class="example">API.PurchaseSetDefaultCondition(MyCalculationFunction);</pre>


</ul>


### API.PurchaseSetDefaultInflation (_Function)

Setzt die Funktion zur Berechnung der Preisinflation.
 Die Funktion muss den von der Inflation beeinflussten Preis zurückgeben.

 Parameter der Funktion:
 <table border="1">
 <tr><th><b>Parameter</b></th><th><b>Typ</b></th><th><b>Beschreibung</b></th></tr>
 <tr><td>_Type</td><td>number</td><td>Typ des Händler</td></tr>
 <tr><td>_Good</td><td>number</td><td>Typ des Angebot</td></tr>
 <tr><td>_Amount</td><td>number</td><td>Anzahl bereits gekaufter Angebote</td></tr>
 <tr><td>_Price</td><td>number</td><td></td>Einkaufspreis</tr>
 <tr><td>_PlayerID1</td><td>number</td><td>ID des Käufers</td></tr>
 <tr><td>_PlayerID2</td><td>number</td><td>ID des Verkäufers</td></tr>
 </table>

 <b>Hinweis:</b> Die Funktion kann nur im lokalen Skript verwendet werden!



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Function | <span class="type">number</span> |  Kalkulationsfunktion |




**Beispiel:**
<ul>


<pre class="example">API.PurchaseSetDefaultInflation(MyCalculationFunction);</pre>


</ul>


### API.PurchaseSetDefaultTraderAbility (_Function)

Setzt die allgemeine Funktion zur Kalkulation des Einkaufspreisfaktors des
 Helden.  Die Funktion muss den angepassten Preis zurückgeben.

 Parameter der Funktion:
 <table border="1">
 <tr><th><b>Parameter</b></th><th><b>Typ</b></th><th><b>Beschreibung</b></th></tr>
 <tr><td>_Type</td><td>number</td><td>Typ des Händler</td></tr>
 <tr><td>_Good</td><td>number</td><td>Typ des Angebot</td></tr>
 <tr><td>_BasePrice</td><td>number</td><td></td>Basispreis</tr>
 <tr><td>_PlayerID1</td><td>number</td><td>ID des Käufers</td></tr>
 <tr><td>_PlayerID2</td><td>number</td><td>ID des Verkäufers</td></tr>
 </table>

 <b>Hinweis:</b> Die Funktion kann nur im lokalen Skript verwendet werden!



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Function | <span class="type">number</span> |  Kalkulationsfunktion |




**Beispiel:**
<ul>


<pre class="example">API.PurchaseSetDefaultTraderAbility(MyCalculationFunction);</pre>


</ul>


### API.PurchaseSetInflationForPlayer (_PlayerID, _Function)

Setzt die Funktion zur Berechnung der Preisinflation.  Die Änderung betrifft
 nur den angegebenen Spieler.
 Die Funktion muss den von der Inflation beeinflussten Preis zurückgeben.

 Parameter der Funktion:
 <table border="1">
 <tr><th><b>Parameter</b></th><th><b>Typ</b></th><th><b>Beschreibung</b></th></tr>
 <tr><td>_Type</td><td>number</td><td>Typ des Händler</td></tr>
 <tr><td>_Good</td><td>number</td><td>Typ des Angebot</td></tr>
 <tr><td>_Amount</td><td>number</td><td>Anzahl bereits gekaufter Angebote</td></tr>
 <tr><td>_Price</td><td>number</td><td></td>Einkaufspreis</tr>
 <tr><td>_PlayerID1</td><td>number</td><td>ID des Käufers</td></tr>
 <tr><td>_PlayerID2</td><td>number</td><td>ID des Verkäufers</td></tr>
 </table>

 <b>Hinweis:</b> Die Funktion kann nur im lokalen Skript verwendet werden!

 <b>Hinweis</b>: Um den Standard wiederherzustellen, muss nil als Funktion
 übergeben werden.



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  Player ID des Händlers |
| _Function | <span class="type">number</span> |  Kalkulationsfunktion |




**Beispiel:**
<ul>


<pre class="example">API.PurchaseSetInflationForPlayer(<span class="number">2</span>, MyCalculationFunction);</pre>


</ul>


### API.PurchaseSetTraderAbilityForPlayer (_PlayerID, _Function)

Setzt die Funktion zur Kalkulation des Einkaufspreisfaktors des Helden.  Die
 Änderung betrifft nur den angegebenen Spieler.
 Die Funktion muss den angepassten Preis zurückgeben.

 Parameter der Funktion:
 <table border="1">
 <tr><th><b>Parameter</b></th><th><b>Typ</b></th><th><b>Beschreibung</b></th></tr>
 <tr><td>_Type</td><td>number</td><td>Typ des Händler</td></tr>
 <tr><td>_Good</td><td>number</td><td>Typ des Angebot</td></tr>
 <tr><td>_BasePrice</td><td>number</td><td></td>Basispreis</tr>
 <tr><td>_PlayerID1</td><td>number</td><td>ID des Käufers</td></tr>
 <tr><td>_PlayerID2</td><td>number</td><td>ID des Verkäufers</td></tr>
 </table>

 <b>Hinweis:</b> Die Funktion kann nur im lokalen Skript verwendet werden!

 <b>Hinweis</b>: Um den Standard wiederherzustellen, muss nil als Funktion
 übergeben werden.



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  Player ID des Händlers |
| _Function | <span class="type">number</span> |  Kalkulationsfunktion |




**Beispiel:**
<ul>


<pre class="example">API.PurchaseSetTraderAbilityForPlayer(<span class="number">2</span>, MyCalculationFunction);</pre>


</ul>


### API.RemoveTradeOffer (_PlayerID, _GoodOrEntityType)

Entfernt das Angebot vom Lagerhaus des Spielers, wenn es vorhanden
 ist.  Es wird immer nur das erste Angebot des Typs entfernt.



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  Player ID |
| _GoodOrEntityType | <span class="type">number</span> |  Warentyp oder Entitytyp |




**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Keinen Käse mehr verkaufen
</span>API.RemoveTradeOffer(<span class="number">7</span>, Goods.G_Cheese);</pre>


</ul>


### API.SaleSetBasePriceForPlayer (_PlayerID, _Function)

Setzt die Funktion zur Bestimmung des Basispreis.  Die Änderung betrifft nur
 den angegebenen Spieler.
 Die Funktion muss den Basispreis der Ware zurückgeben.

 Parameter der Funktion:
 <table border="1">
 <tr><th><b>Parameter</b></th><th><b>Typ</b></th><th><b>Beschreibung</b></th></tr>
 <tr><td>_Type</td><td>number</td><td>Typ des Händler</td></tr>
 <tr><td>_Good</td><td>number</td><td>Typ des Angebot</td></tr>
 <tr><td>_PlayerID1</td><td>number</td><td>ID des Verkäufers</td></tr>
 <tr><td>_PlayerID2</td><td>number</td><td>ID des Käufers</td></tr>
 </table>

 <b>Hinweis:</b> Die Funktion kann nur im lokalen Skript verwendet werden!

 <b>Hinweis</b>: Um den Standard wiederherzustellen, muss nil als Funktion
 übergeben werden.



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  Player ID des Händlers |
| _Function | <span class="type">number</span> |  Kalkulationsfunktion |




**Beispiel:**
<ul>


<pre class="example">API.SaleSetBasePriceForPlayer(<span class="number">2</span>, MyCalculationFunction);</pre>


</ul>


### API.SaleSetConditionForPlayer (_PlayerID, _Function)

Setzt eine Funktion zur Festlegung spezieller Verkaufsbedingungen.  Diese
 Bedingungen betreffen nur den angegebenen Spieler.
 Die Funktion muss true zurückgeben, wenn verkauft werden darf.

 Parameter der Funktion:
 <table border="1">
 <tr><th><b>Parameter</b></th><th><b>Typ</b></th><th><b>Beschreibung</b></th></tr>
 <tr><td>_Type</td><td>number</td><td>Typ des Händler</td></tr>
 <tr><td>_Good</td><td>number</td><td>Typ des Angebot</td></tr>
 <tr><td>_Amount</td><td>number</td><td>Verkaufte Menge</td></tr>
 <tr><td>_PlayerID1</td><td>number</td><td>ID des Verkäufers</td></tr>
 <tr><td>_PlayerID2</td><td>number</td><td>ID des Käufers</td></tr>
 </table>

 <b>Hinweis:</b> Die Funktion kann nur im lokalen Skript verwendet werden!

 <b>Hinweis</b>: Um den Standard wiederherzustellen, muss nil als Funktion
 übergeben werden.



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  Player ID des Händlers |
| _Function | <span class="type">number</span> |  Evaluationsfunktion |




**Beispiel:**
<ul>


<pre class="example">API.SaleSetConditionForPlayer(<span class="number">2</span>, MyCalculationFunction);</pre>


</ul>


### API.SaleSetDefaultBasePrice (_Function)

Setzt die Funktion zur Bestimmung des Basispreis.
 Die Funktion muss den Basispreis der Ware zurückgeben.

 Parameter der Funktion:
 <table border="1">
 <tr><th><b>Parameter</b></th><th><b>Typ</b></th><th><b>Beschreibung</b></th></tr>
 <tr><td>_Type</td><td>number</td><td>Typ des Händler</td></tr>
 <tr><td>_Good</td><td>number</td><td>Typ des Angebot</td></tr>
 <tr><td>_PlayerID1</td><td>number</td><td>ID des Verkäufers</td></tr>
 <tr><td>_PlayerID2</td><td>number</td><td>ID des Käufers</td></tr>
 </table>

 <b>Hinweis:</b> Die Funktion kann nur im lokalen Skript verwendet werden!



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Function | <span class="type">number</span> |  Kalkulationsfunktion |




**Beispiel:**
<ul>


<pre class="example">API.SaleSetDefaultBasePrice(MyCalculationFunction);</pre>


</ul>


### API.SaleSetDefaultCondition (_Function)

Setzt eine Funktion zur Festlegung spezieller Verkaufsbedingungen.
 Die Funktion muss true zurückgeben, wenn verkauft werden darf.

 Parameter der Funktion:
 <table border="1">
 <tr><th><b>Parameter</b></th><th><b>Typ</b></th><th><b>Beschreibung</b></th></tr>
 <tr><td>_Type</td><td>number</td><td>Typ des Händler</td></tr>
 <tr><td>_Good</td><td>number</td><td>Typ des Angebot</td></tr>
 <tr><td>_Amount</td><td>number</td><td>Verkaufte Menge</td></tr>
 <tr><td>_PlayerID1</td><td>number</td><td>ID des Verkäufers</td></tr>
 <tr><td>_PlayerID2</td><td>number</td><td>ID des Käufers</td></tr>
 </table>

 <b>Hinweis:</b> Die Funktion kann nur im lokalen Skript verwendet werden!



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Function | <span class="type">number</span> |  Evaluationsfunktion |




**Beispiel:**
<ul>


<pre class="example">API.SaleSetDefaultCondition(MyCalculationFunction);</pre>


</ul>


### API.SaleSetDefaultDeflation (_Function)

Setzt die Funktion zur Berechnung des minimalen Verkaufserlös.
 Die Funktion muss den von der Deflation beeinflussten Erlös zurückgeben.

 Parameter der Funktion:
 <table border="1">
 <tr><th><b>Parameter</b></th><th><b>Typ</b></th><th><b>Beschreibung</b></th></tr>
 <tr><td>_Type</td><td>number</td><td>Typ des Händler</td></tr>
 <tr><td>_Good</td><td>number</td><td>Typ des Angebot</td></tr>
 <tr><td>_SaleCount</td><td>number</td><td>Amount of sold waggons</td></tr>
 <tr><td>_Price</td><td>number</td><td>Verkaufspreis</td></tr>
 <tr><td>_PlayerID1</td><td>number</td><td>ID des Verkäufers</td></tr>
 <tr><td>_PlayerID2</td><td>number</td><td>ID des Käufers</td></tr>
 </table>

 <b>Hinweis:</b> Die Funktion kann nur im lokalen Skript verwendet werden!



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Function | <span class="type">number</span> |  Kalkulationsfunktion |




**Beispiel:**
<ul>


<pre class="example">API.SaleSetDefaultDeflation(MyCalculationFunction);</pre>


</ul>


### API.SaleSetDefaultTraderAbility (_Function)

Setzt die allgemeine Funktion zur Kalkulation des Verkreisfaktors des Helden.
 Die Funktion muss den angepassten Preis zurückgeben.

 Parameter der Funktion:
 <table border="1">
 <tr><th><b>Parameter</b></th><th><b>Typ</b></th><th><b>Beschreibung</b></th></tr>
 <tr><td>_Type</td><td>number</td><td></td>Typ des Händlers</tr>
 <tr><td>_Good</td><td>number</td><td></td>Typ des Angebot</tr>
 <tr><td>_BasePrice</td><td>number</td><td></td>Basispreis</tr>
 <tr><td>_PlayerID1</td><td>number</td><td>ID des Käufers</td></tr>
 <tr><td>_PlayerID2</td><td>number</td><td>ID des Verkäufers</td></tr>
 </table>

 <b>Hinweis:</b> Die Funktion kann nur im lokalen Skript verwendet werden!



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Function | <span class="type">number</span> |  Kalkulationsfunktion |




**Beispiel:**
<ul>


<pre class="example">API.SaleSetDefaultTraderAbility(MyCalculationFunction);</pre>


</ul>


### API.SaleSetDeflationForPlayer (_PlayerID, _Function)

Setzt die Funktion zur Berechnung des minimalen Verkaufserlös.  Die Änderung
 betrifft nur den angegebenen Spieler.
 Die Funktion muss den von der Deflation beeinflussten Erlös zurückgeben.

 Parameter der Funktion:
 <table border="1">
 <tr><th><b>Parameter</b></th><th><b>Typ</b></th><th><b>Beschreibung</b></th></tr>
 <tr><td>_Type</td><td>number</td><td>Typ des Händler</td></tr>
 <tr><td>_Good</td><td>number</td><td>Typ des Angebot</td></tr>
 <tr><td>_SaleCount</td><td>number</td><td>Amount of sold waggons</td></tr>
 <tr><td>_Price</td><td>number</td><td>Verkaufspreis</td></tr>
 <tr><td>_PlayerID1</td><td>number</td><td>ID des Verkäufers</td></tr>
 <tr><td>_PlayerID2</td><td>number</td><td>ID des Käufers</td></tr>
 </table>

 <b>Hinweis:</b> Die Funktion kann nur im lokalen Skript verwendet werden!

 <b>Hinweis</b>: Um den Standard wiederherzustellen, muss nil als Funktion
 übergeben werden.



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  Player ID des Händlers |
| _Function | <span class="type">number</span> |  Kalkulationsfunktion |




**Beispiel:**
<ul>


<pre class="example">API.SaleSetDeflationForPlayer(<span class="number">2</span>, MyCalculationFunction);</pre>


</ul>


### API.SaleSetTraderAbilityForPlayer (_PlayerID, _Function)

Setzt die Funktion zur Kalkulation des Verkreisfaktors des Helden.  Die
 Änderung betrifft nur den angegebenen Spieler.
 Die Funktion muss den angepassten Preis zurückgeben.

 Parameter der Funktion:
 <table border="1">
 <tr><th><b>Parameter</b></th><th><b>Typ</b></th><th><b>Beschreibung</b></th></tr>
 <tr><td>_Type</td><td>number</td><td></td>Typ des Händlers</tr>
 <tr><td>_Good</td><td>number</td><td></td>Typ des Angebot</tr>
 <tr><td>_BasePrice</td><td>number</td><td></td>Basispreis</tr>
 <tr><td>_PlayerID1</td><td>number</td><td>ID des Käufers</td></tr>
 <tr><td>_PlayerID2</td><td>number</td><td>ID des Verkäufers</td></tr>
 </table>

 <b>Hinweis:</b> Die Funktion kann nur im lokalen Skript verwendet werden!

 <b>Hinweis</b>: Um den Standard wiederherzustellen, muss nil als Funktion
 übergeben werden.



**Parameters:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  Player ID des Händlers |
| _Function | <span class="type">number</span> |  Kalkulationsfunktion |




**Beispiel:**
<ul>


<pre class="example">API.SaleSetTraderAbilityForPlayer(<span class="number">2</span>, MyCalculationFunction);</pre>


</ul>


