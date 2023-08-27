# Module <code>qsb_2_buildingcost</code>
Dieses Modul ermöglicht es die Kosten für den Bau und Ausbau von Gebäuden anzupassen.
 Asserdem können auch andere Baukosten angepasst werden (zB Palisaden, Mauern und Wege).</p>

<p> <b>Vorausgesetzte Module:</b>
 <ul>
 <li><a href="qsb.html">(0) Basismodul</a></li>
 <li><a href="modules.qsb_1_entity.qsb_1_entity.html">(1) Entitätensteuerung</a></li>
 </ul>

### BCS

Upgradelevel für die Gebäudekosten

| Name | Typ | Beschreibung |
|---|---|---|
| UpgradeToOne |  |  Upgrade auf Gebäudelevel 1 |
| UpgradeToTwo |  |  Upgrade auf Gebäudelevel 2 (kein Aussenposten) |
| UpgradeThree |  |  Upgrade auf Gebäudelevel 3 (Nur Hauptgebäude) |





### BCS.EditBuildingCosts (_UpgradeCategory, _Amount1, _Good2, _Amount2, _AddToBaseCost)

Überschreibt die Baukosten eines Gebäudes


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _UpgradeCategory | <span class="type">number</span> |  UpgradeKategorie des Gebäudes, zB UpgradeCategories.BroomMaker |
| _Amount1 | <span class="type">number</span> |   		 Die neue Menge des ersten Rohstoffs (bei nil wird gelöscht) |
| _Good2 | <span class="type">number</span> |     		 (Optional) Der neue zweite Rohstoff der für den Bau bezahlt werden soll |
| _Amount2 | <span class="type">number</span> |   		 (Optional) Die Menge des zweiten Rohstoffs |
| _AddToBaseCost | <span class="type">boolean</span> |    (Optional) Sollen die angegebenen Kosten für den Originalrohstoff auf die Originalkosten aufgerechnet werden? |



### Verwandte Themen:
<ul>


<a href="qsb_2_buildingcost.html#BCS.SetUpgradeCosts">BCS.SetUpgradeCosts</a>


</ul>



**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Neue Ausbaukosten definieren
</span>BCS.SetUpgradeCosts(UpgradeCategories.BroomMaker, <span class="number">100</span>, Goods.G_Gold, <span class="number">100</span>)
<span class="comment">-- Auf Originalkosten zurücksetzen
</span>BCS.SetUpgradeCosts(UpgradeCategories.BroomMaker, <span class="keyword">nil</span>)</pre>


</ul>



### BCS.EditFestivalCosts (_Factor1, _Good2, _Factor2)

Überschreibt die Kosten für Feste


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Factor1 | <span class="type">number</span> |   Der neue Faktor für den ersten Rohstoff |
| _Good2 | <span class="type">number</span> |     (Optional) Der neue zweite Rohstoff der für den Bau bezahlt werden soll |
| _Factor2 | <span class="type">number</span> |   (Optional) Die Menge des zweiten Rohstoffs |




**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Neue Kosten definieren
</span>BCS.EditFestivalCosts(<span class="number">5</span>, Goods.G_Stone, <span class="number">5</span>)
<span class="comment">-- Auf Originalkosten zurücksetzen
</span>BCS.EditFestivalCosts(<span class="keyword">nil</span>)</pre>


</ul>



### BCS.EditPalisadeCosts (_Factor1, _Good2, _Factor2)

Überschreibt die Baukosten der Palisaden


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Factor1 | <span class="type">number</span> |   Der neue Faktor für den ersten Rohstoff |
| _Good2 | <span class="type">number</span> |     (Optional) Der neue zweite Rohstoff der für den Bau bezahlt werden soll |
| _Factor2 | <span class="type">number</span> |   (Optional) Die Menge des zweiten Rohstoffs |




**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Neue Baukosten definieren
</span>BCS.EditPalisadeCosts(<span class="number">5</span>, Goods.G_Gold, <span class="number">5</span>)
<span class="comment">-- Auf Originalkosten zurücksetzen
</span>BCS.EditPalisadeCosts(<span class="keyword">nil</span>)</pre>


</ul>



### BCS.EditRoadCosts (_Factor1, _Good2, _Factor2)

Überschreibt die Baukosten der Straßen


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Factor1 | <span class="type">number</span> |   Der neue Faktor für den ersten Rohstoff |
| _Good2 | <span class="type">number</span> |     (Optional) Der neue zweite Rohstoff der für den Bau bezahlt werden soll |
| _Factor2 | <span class="type">number</span> |   (Optional) Die Menge des zweiten Rohstoffs |




**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Neue Baukosten definieren
</span>BCS.EditRoadCosts(<span class="number">5</span>, Goods.G_Gold, <span class="number">5</span>)
<span class="comment">-- Auf Originalkosten zurücksetzen
</span>BCS.EditRoadCosts(<span class="keyword">nil</span>)</pre>


</ul>



### BCS.EditTrailCosts (_Good1, _Factor1, _Good2, _Factor2)

Überschreibt die Baukosten der Wege


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Good1 | <span class="type">number</span> |     Der neue erste Rohstoff der für den Bau bezahlt werden soll |
| _Factor1 | <span class="type">number</span> |   Der neue Faktor für den ersten Rohstoff |
| _Good2 | <span class="type">number</span> |     (Optional) Der neue zweite Rohstoff der für den Bau bezahlt werden soll |
| _Factor2 | <span class="type">number</span> |   (Optional) Die Menge des zweiten Rohstoffs |




**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Neue Baukosten definieren
</span>BCS.EditTrailCosts(Goods.G_Wood ,<span class="number">5</span>, Goods.G_Gold, <span class="number">5</span>)
<span class="comment">-- Auf Originalkosten zurücksetzen
</span>BCS.EditTrailCosts(<span class="keyword">nil</span>)</pre>


</ul>



### BCS.EditUpgradeCosts (_UpgradeCategory, _Level, _Good1, _Amount1, _Good2, _Amount2)

Überschreibt die Ausbaukosten eines Gebäudes für eingegebenes Level


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _UpgradeCategory | <span class="type">number</span> |  UpgradeKategorie des Gebäudes, zB UpgradeCategories.Cathedral |
| _Level | <span class="type">number</span> |     		Das Level für das die Ausbaukosten überschrieben werden sollen |
| _Good1 | <span class="type">number</span> |     		Der neue erste Rohstoff der für den Ausbau bezahlt werden soll |
| _Amount1 | <span class="type">number</span> |   		(Optional) Die Menge des ersten Rohstoffs (bei nil wird gelöscht) |
| _Good2 | <span class="type">number</span> |     		(Optional) Der neue zweite Rohstoff der für den Ausbau bezahlt werden soll |
| _Amount2 | <span class="type">number</span> |   		(Optional) Die Menge des zweiten Rohstoffs |



### Verwandte Themen:
<ul>


<a href="qsb_2_buildingcost.html#BCS.SetUpgradeCosts">BCS.SetUpgradeCosts</a>


</ul>



**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Neue Ausbaukosten definieren
</span>BCS.SetUpgradeCosts(UpgradeCategories.Cathedral, <span class="number">1</span>, Goods.G_Wood, <span class="number">100</span>, Goods.G_Stone, <span class="number">100</span>)
<span class="comment">-- Auf Originalkosten zurücksetzen
</span>BCS.SetUpgradeCosts(UpgradeCategories.Cathedral, <span class="number">1</span>, <span class="number">0</span>)</pre>


</ul>



### BCS.EditWallCosts (_Factor1, _Good2, _Factor2)

Überschreibt die Baukosten der Mauern


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Factor1 | <span class="type">number</span> |   Der neue Faktor für den ersten Rohstoff |
| _Good2 | <span class="type">number</span> |     (Optional) Der neue zweite Rohstoff der für den Bau bezahlt werden soll |
| _Factor2 | <span class="type">number</span> |   (Optional) Die Menge des zweiten Rohstoffs |




**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Neue Baukosten definieren
</span>BCS.EditWallCosts(<span class="number">5</span>, Goods.G_Gold, <span class="number">5</span>)
<span class="comment">-- Auf Originalkosten zurücksetzen
</span>BCS.EditWallCosts(<span class="keyword">nil</span>)</pre>


</ul>



### BCS.SetConstructionAddedGoodDiscountFunction (_Function, _CanBeZero)

Übergibt eine Rabattfunktion für die Kosten des zweiten Rohstoffs für den Bauen von Gebäuden.
 Diese gelten nur für angepasste Baukosten und können nicht mehr zurückgenommen werden.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Function | <span class="type">number</span> |   Rabattfunktion die einen Wert zwischen 0 und 1 zurückgibt |
| _CanBeZero | <span class="type">boolean</span> |  Soll der zweite Rohstoff auf Null gerundet werden können? |



### Verwandte Themen:
<ul>


<a href="qsb_2_buildingcost.html#BCS.SetConstructionOriginalGoodDiscountFunction">BCS.SetConstructionOriginalGoodDiscountFunction</a>


</ul>



**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Der Spieler bekommt 20 Prozent Rabatt auf die Kosten des zweiten Rohstoffs beim Bau von Gebäuden.
</span><span class="comment">-- Die Kosten des zweiten Rohstoffs wird werden immer mindestens 1 sein.
</span>BCS.SetConstructionAddedGoodDiscountFunction(<span class="keyword">function</span>()
    <span class="keyword">return</span> <span class="number">0.2</span>
<span class="keyword">end</span>, <span class="keyword">false</span>)</pre>


</ul>



### BCS.SetConstructionCosts (_Building, _Amount1, _Good2, _Amount2, _AddToBaseCost)

Überschreibt die Baukosten eines Gebäudes
 Hier muss beachtet werden, dass der erste Kostenparameter zusätzliche Kosten für den ersten Rohstoff darstellen und nicht den neuen Kostenwert


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Building | <span class="type">number</span> |  	   UpgradeKategorie des Gebäudes, zB UpgradeCategories.BroomMaker |
| _Amount1 | <span class="type">number</span> |    	   Die neue Menge des ersten Rohstoffs (bei nil wird gelöscht) |
| _Good2 | <span class="type">number</span> |     	   (Optional) Der neue zweite Rohstoff der für den Bau bezahlt werden soll |
| _Amount2 | <span class="type">number</span> |   	   (Optional) Die Menge des zweiten Rohstoffs |
| _AddToBaseCost | <span class="type">boolean</span> |  (Optional) Sollen die angegebenen Kosten für den Originalrohstoff auf die Originalkosten aufgerechnet werden? |



### Verwandte Themen:
<ul>


<a href="qsb_2_buildingcost.html#BCS.SetUpgradeCosts">BCS.SetUpgradeCosts</a>


</ul>



**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Neue Ausbaukosten definieren (erste Rohstoffmenge wird auf Originalkosten draufgerechnet)
</span>BCS.SetUpgradeCosts(UpgradeCategories.BroomMaker, <span class="number">50</span>, Goods.G_Gold, <span class="number">100</span>, <span class="keyword">true</span>)
<span class="comment">-- Auf Originalkosten zurücksetzen
</span>BCS.SetUpgradeCosts(UpgradeCategories.BroomMaker, <span class="keyword">nil</span>)</pre>


</ul>



### BCS.SetConstructionOriginalGoodDiscountFunction (_Function, _CanBeZero)

Übergibt eine Rabattfunktion für die Zusatzkosten auf den Originalrohstoff beim den Bau von Gebäuden.
 Diese gelten nur für angepasste Baukosten und können nicht mehr zurückgenommen werden.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Function | <span class="type">number</span> |   Rabattfunktion die einen Wert zwischen 0 und 1 zurückgibt |
| _CanBeZero | <span class="type">boolean</span> |  Soll der zweite Rohstoff auf Null gerundet werden können? |



### Verwandte Themen:
<ul>


<a href="qsb_2_buildingcost.html#BCS.SetConstructionAddedGoodDiscountFunction">BCS.SetConstructionAddedGoodDiscountFunction</a>


</ul>



**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Der Spieler bekommt 20 Prozent Rabatt auf die Zusatzkosten auf den Originalrohstoff für den Bau von Gebäuden.
</span><span class="comment">-- Die Zusatzkosten können auf Null herabgerundet werden.
</span>BCS.SetConstructionOriginalGoodDiscountFunction(<span class="keyword">function</span>()
    <span class="keyword">return</span> <span class="number">0.2</span>
<span class="keyword">end</span>, <span class="keyword">true</span>)</pre>


</ul>



### BCS.SetCountGoodsOnMarketplace (_Flag)

Sollen Güter auf dem Marktplatz betrachtet werden?


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Sollen Güter auf dem Marktplatz betrachtet werden? |




**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Güter auf dem Marktplatz werden betrachtet
</span>BCS.SetCountGoodsOnMarketplace(<span class="keyword">true</span>)</pre>


</ul>



### BCS.SetHakimUpgradeDiscount (_Discount)

Gibt an welchen Rabatt Hakim auf das Ausbauen von Gebäuden erhält


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Discount | <span class="type">number</span> |  Rabatt den Hakim bekommt zwischen 0 (nichts) und 1 (alles) |



### Verwandte Themen:
<ul>


<a href="qsb_2_buildingcost.html#BCS.SetUpgradeDiscountFunction">BCS.SetUpgradeDiscountFunction</a>


</ul>



**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Hakim bekommt 20 Prozent Rabatt auf den Ausbau von Gebäuden
</span>BCS.SetHakimUpgradeDiscount(<span class="number">0.2</span>)</pre>


</ul>



### BCS.SetKnockDownFactor (_Factor1, _Factor2)

Setzt den Rückerstattungssatz beim Abriß von Gebäuden


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Factor1 | <span class="type">number</span> |   Anteil der Rückerstattung für den ersten Rohstoff |
| _Factor2 | <span class="type">number</span> |   Anteil der Rückerstattung für den zweiten Rohstoff |




**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Es wird die Hälfte Zurückerstattet
</span>BCS.SetKnockDownFactor(<span class="number">0.5</span>, <span class="number">0.5</span>)</pre>


</ul>



### BCS.SetRefundCityGoods (_Flag)

Sollen Stadtgüter zurückerstattet werden?


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Sollen Stadtgüter zurückerstattet werden? |




**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Stadtgüter werden zurückerstattet
</span>BCS.SetRefundCityGoods(<span class="keyword">true</span>)</pre>


</ul>



### BCS.SetUpgradeCosts (_Building, _Level, _Good1, _Amount1, _Good2, _Amount2)

Überschreibt die Ausbaukosten eines Gebäudes für eingegebenes Level


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Building | <span class="type">number</span> |  Der Typ des Gebäudes, zB Entities.B_Cathedral |
| _Level | <span class="type">number</span> |     Das Level für das die Ausbaukosten überschrieben werden sollen |
| _Good1 | <span class="type">number</span> |     Der neue erste Rohstoff der für den Ausbau bezahlt werden soll |
| _Amount1 | <span class="type">number</span> |   (Optional) Die Menge des ersten Rohstoffs (bei nil wird gelöscht) |
| _Good2 | <span class="type">number</span> |     (Optional) Der neue zweite Rohstoff der für den Ausbau bezahlt werden soll |
| _Amount2 | <span class="type">number</span> |   (Optional) Die Menge des zweiten Rohstoffs |



### Verwandte Themen:
<ul>


<a href="qsb_2_buildingcost.html#BCS.EditUpgradeCosts">BCS.EditUpgradeCosts</a>


</ul>



**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Neue Ausbaukosten definieren
</span>BCS.SetUpgradeCosts(Entities.B_Cathedral, <span class="number">1</span>, Goods.G_Wood, <span class="number">100</span>, Goods.G_Stone, <span class="number">100</span>)
<span class="comment">-- Auf Originalkosten zurücksetzen
</span>BCS.SetUpgradeCosts(Entities.B_Cathedral, <span class="number">1</span>, <span class="number">0</span>)</pre>


</ul>



### BCS.SetUpgradeDiscountFunction (_Function, _CanBeZero)

Übergibt eine Rabattfunktion für den Ausbau von Gebäuden.
 Diese gelten nur für angepasste Ausbaukosten und können nicht mehr zurückgenommen werden.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Function | <span class="type">number</span> |   Rabattfunktion die einen Wert zwischen 0 und 1 zurückgibt |
| _CanBeZero | <span class="type">boolean</span> |  Soll der zweite Rohstoff auf Null gerundet werden können? |



### Verwandte Themen:
<ul>


<a href="qsb_2_buildingcost.html#BCS.SetHakimUpgradeDiscount">BCS.SetHakimUpgradeDiscount</a>


</ul>



**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Der Spieler bekommt 20 Prozent Rabatt auf den Ausbau von Gebäuden.
</span><span class="comment">-- Die Kosten des zweiten Rohstoffs wird werden immer mindestens 1 sein.
</span>BCS.SetUpgradeDiscountFunction(<span class="keyword">function</span>()
    <span class="keyword">return</span> <span class="number">0.2</span>
<span class="keyword">end</span>, <span class="keyword">false</span>)</pre>


</ul>



### Reward_EditBuildingConstructionCosts (_upgradeCategory, _Controlled)

Setzt neue Baukosten eines Gebäudes über das BCS.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _upgradeCategory | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Die UpgradeCategory. |
| _Controlled | <span class="type">boolean</span> |  Durch KI kontrollieren an/aus |





### Reward_EditBuildingUpgradeCosts (_upgradeCategory, _Controlled)

Setzt neue Ausbaukosten eines Gebäudes über das BCS.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _upgradeCategory | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Die UpgradeCategory. |
| _Controlled | <span class="type">boolean</span> |  Durch KI kontrollieren an/aus |




