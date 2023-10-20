# Module <code>qsb_2_camera</code>
Stellt Funktionen für die RTS-Camera bereit.
 <b>Vorausgesetzte Module:</b>
 <ul>
 <li><a href="qsb.html">(0) Basismodul</a></li>
 <li><a href="modules.QSB_1_GuiControl.QSB_1_GuiControl.html">(1) Anzeigekontrolle</a></li>
 <li><a href="modules.QSB_1_GuiEffects.QSB_1_GuiEffects.html">(1) Anzeigeeffekte</a></li>
 </ul>

### API.AllowExtendedZoom (_Flag)

Aktiviert oder deaktiviert den erweiterten Zoom.

 Der maximale Zoom wird erweitert. Dabei entsteht eine fast völlige
 Draufsicht. Dies kann nütztlich sein, wenn der Spieler ein größeres
 Sichtfeld benötigt.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Flag | <span class="type">boolean</span> |  Erweiterter Zoom gestattet |




**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Erweitere Kamera einschalten
</span>API.AllowExtendedZoom(<span class="keyword">true</span>);
<span class="comment">-- Erweitere Kamera abschalten
</span>API.AllowExtendedZoom(<span class="keyword">false</span>);</pre>


</ul>



### API.FocusCameraOnEntity (_Entity, _Rotation, _ZoomFactor)

Fokusiert die Kamera auf dem Entity.

 Alias: SetCameraToEntity



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Entity |  |  Entity (Skriptname oder ID) |
| _Rotation | <span class="type">number</span> |  Kamerawinkel |
| _ZoomFactor | <span class="type">number</span> |  Zoomfaktor |




**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Zentriert die Kamera über dem Entity mit dem Skriptnamen "HansWurst".
</span>API.FocusCameraOnKnight(<span class="string">"HansWurst"</span>, -<span class="number">45</span>, <span class="number">0.2</span>);</pre>


</ul>



### API.FocusCameraOnKnight (_Player, _Rotation, _ZoomFactor)

Fokusiert die Kamera auf dem Primärritter des Spielers.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Player | <span class="type">number</span> |  Partei |
| _Rotation | <span class="type">number</span> |  Kamerawinkel |
| _ZoomFactor | <span class="type">number</span> |  Zoomfaktor |




**Beispiel:**
<ul>


<pre class="example"><span class="comment">-- Zentriert die Kamera über den Helden von Spieler 3.
</span>API.FocusCameraOnKnight(<span class="number">3</span>, <span class="number">90</span>, <span class="number">0.5</span>);</pre>


</ul>


