# Module <code>qsb_1_guieffects</code>
Ermöglicht die Nutzung von verschiedenen Anzeigeeffekte.
 <h5>Cinematic Event</h5>
 <u>Ein Kinoevent hat nichts mit den Script Events zu tun!</u> <br>
 Es handelt sich um eine Markierung, ob für einen Spieler gerade ein Ereignis
 stattfindet, das das normale Spielinterface manipuliert und den normalen
 Spielfluss einschränkt. Es wird von der QSB benutzt um festzustellen, ob
 bereits ein solcher veränderter Zustand aktiv ist und entsorechend darauf
 zu reagieren, damit sichergestellt ist, dass beim Zurücksetzen des normalen
 Zustandes keine Fehler passieren.</p>

<p> Der Anwender braucht sich damit nicht zu befassen, es sei denn man plant
 etwas, das mit Kinoevents kollidieren kann. Wenn ein Feature ein Kinoevent
 auslöst, ist dies in der Dokumentation ausgewiesen.</p>

<p> Während eines Kinoevent kann zusätzlich nicht gespeichert werden.</p>

<p> <b>Vorausgesetzte Module:</b>
 <ul>
 <li><a href="qsb.html">(0) Basismodul</a></li>
 </ul>

### QSB.ScriptEvents

Events, auf die reagiert werden kann.

| Name | Typ | Beschreibung |
|---|---|---|
| CinematicActivated |  |   Ein Kinoevent wurde aktiviert (Parameter: KinoEventID, PlayerID) |
| CinematicConcluded |  |   Ein Kinoevent wurde deaktiviert (Parameter: KinoEventID, PlayerID) |
| BorderScrollLocked |  |   Scrollen am Bildschirmrand wurde gesperrt (Parameter: PlayerID) |
| BorderScrollReset |  |    Scrollen am Bildschirmrand wurde freigegeben (Parameter: PlayerID) |
| GameInterfaceShown |  |   Die Spieloberfläche wird angezeigt (Parameter: PlayerID) |
| GameInterfaceHidden |  |  Die Spieloberfläche wird ausgeblendet (Parameter: PlayerID) |
| ImageScreenShown |  |     Der schwarze Hintergrund wird angezeigt (Parameter: PlayerID) |
| ImageScreenHidden |  |    Der schwarze Hintergrund wird ausgeblendet (Parameter: PlayerID) |
| TypewriterStarted |  |    Ein Schreibmaschineneffekt beginnt (Parameter: PlayerID, DataTable) |
| TypewriterEnded |  |      Ein Schreibmaschineneffekt endet (Parameter: PlayerID, DataTable) |





### API.ActivateBorderScroll (_PlayerID)

Akliviert border Scroll wieder und löst die Fixierung auf ein Entity auf.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  ID des Spielers |





### API.ActivateImageScreen (_PlayerID, _Image, _Red, _Green, _Blue, _Alpha)

Blendet eine Graphic über der Spielwelt aber hinter dem Interface ein.
 Die Grafik muss im 16:9-Format sein. Bei 4:3-Auflösungen wird
 links und rechts abgeschnitten.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  ID des Spielers |
| _Image | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |  Pfad zur Grafik |
| _Red | <span class="type">number</span> |    (Optional) Rotwert (Standard: 255) |
| _Green | <span class="type">number</span> |  (Optional) Grünwert (Standard: 255) |
| _Blue | <span class="type">number</span> |   (Optional) Blauwert (Standard: 255) |
| _Alpha | <span class="type">number</span> |  (Optional) Alphawert (Standard: 255) |





### API.ActivateNormalInterface (_PlayerID)

Zeigt das normale Interface an.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  ID des Spielers |





### API.DeactivateBorderScroll (_PlayerID, _Position)

Deaktiviert Randscrollen und setzt die Kamera optional auf das Ziel


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  ID des Spielers |
| _Position | <span class="type">number</span> |  (Optional) Entity auf das die Kamera schaut |





### API.DeactivateImageScreen (_PlayerID)

Deaktiviert ein angezeigtes Bild, wenn dieses angezeigt wird.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  ID des Spielers |





### API.DeactivateNormalInterface (_PlayerID)

Blendet das normale Interface aus.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  ID des Spielers |





### API.FinishCinematicEvent (_Name, _PlayerID)

Propagiert das Ende des Kinoevent.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Name | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |      Bezeichner |
| _PlayerID | <span class="type">number</span> |  ID des Spielers |





### API.GetCinematicEvent (_Identifier, _PlayerID)

Gibt den Zustand des Kinoevent zurück.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Identifier |  |             Bezeichner oder ID |
| _PlayerID | <span class="type">number</span> |  ID des Spielers |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">number</span> | Zustand des Kinoevent |




### API.IsCinematicEventActive (_PlayerID)

Prüft ob gerade ein Kinoevent für den Spieler aktiv ist.


**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _PlayerID | <span class="type">number</span> |  ID des Spielers |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <span class="type">boolean</span> | Kinoevent ist aktiv |




### API.StartCinematicEvent (_Name, _PlayerID)

Propagiert den Beginn des Kinoevent und bindet es an den Spieler.

 <b>Hinweis:</b>Während des aktiven Kinoevent kann nicht gespeichert werden.



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Name | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> |      Bezeichner |
| _PlayerID | <span class="type">number</span> |  ID des Spielers |





### API.StartTypewriter (_Data)

Blendet einen Text Zeichen für Zeichen ein.

 Der Effekt startet erst, nachdem die Map geladen ist. Wenn ein anderes
 Cinematic Event läuft, wird gewartet, bis es beendet ist. Wärhend der Effekt
 läuft, können wiederrum keine Cinematic Events starten.

 Mögliche Werte:
 <table border="1">
 <tr>
 <td><b>Feldname</b></td>
 <td><b>Typ</b></td>
 <td><b>Beschreibung</b></td>
 </tr>
 <tr>
 <td>Text</td>
 <td>string|table</td>
 <td>Der anzuzeigene Text</td>
 </tr>
 <tr>
 <td>PlayerID</td>
 <td>number</td>
 <td>(Optional) Spieler, dem der Effekt angezeigt wird (Default: Menschlicher Spieler)</td>
 </tr>
 <tr>
 <td>Callback</td>
 <td>function</td>
 <td>(Optional) Funktion nach Abschluss der Textanzeige (Default: nil)</td>
 </tr>
 <tr>
 <td>TargetEntity</td>
 <td>string|number</td>
 <td>(Optional) TargetEntity der Kamera (Default: nil)</td>
 </tr>
 <tr>
 <td>CharSpeed</td>
 <td>number</td>
 <td>(Optional) Die Schreibgeschwindigkeit (Default: 1.0)</td>
 </tr>
 <tr>
 <td>Waittime</td>
 <td>number</td>
 <td>(Optional) Initiale Wartezeigt bevor der Effekt startet</td>
 </tr>
 <tr>
 <td>Opacity</td>
 <td>number</td>
 <td>(Optional) Durchsichtigkeit des Hintergrund (Default: 1)</td>
 </tr>
 <tr>
 <td>Color</td>
 <td>table</td>
 <td>(Optional) Farbe des Hintergrund (Default: {R= 0, G= 0, B= 0}}</td>
 </tr>
 <tr>
 <td>Image</td>
 <td>string</td>
 <td>(Optional) Pfad zur anzuzeigenden Grafik</td>
 </tr>
 </table>

 <b>Hinweis</b>: Steuerzeichen wie {cr} oder {@color} werden als ein Token
 gewertet und immer sofort eingeblendet. Steht z.B. {cr}{cr} im Text, werden
 die Zeichen atomar behandelt, als seien sie ein einzelnes Zeichen.
 Gibt es mehr als 1 Leerzeichen hintereinander, werden alle zusammenhängenden
 Leerzeichen (vom Spiel) auf ein Leerzeichen reduziert!



**Parameter:**

| Name | Typ | Beschreibung |
|---|---|---|
| _Data | <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.5">table</a> |  Konfiguration |


**Rückgabe:**

| Typ | Beschreibung |
|---|---|
| <a class="type" href="https://www.lua.org/manual/5.1/manual.html#5.4">string</a> | Name des zugeordneten Event |



**Beispiel:**
<ul>


<pre class="example"><span class="keyword">local</span> EventName = API.StartTypewriter {
    PlayerID = <span class="number">1</span>,
    Text     = <span class="string">"Lorem ipsum dolor sit amet, consetetur sadipscing elitr, "</span>..
               <span class="string">"sed diam nonumy eirmod tempor invidunt ut labore et dolore"</span>..
               <span class="string">"magna aliquyam erat, sed diam voluptua. At vero eos et"</span>..
               <span class="string">" accusam et justo duo dolores et ea rebum. Stet clita kasd"</span>..
               <span class="string">" gubergren, no sea takimata sanctus est Lorem ipsum dolor"</span>..
               <span class="string">" sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing"</span>..
               <span class="string">" elitr, sed diam nonumy eirmod tempor invidunt ut labore et"</span>..
               <span class="string">" dolore magna aliquyam erat, sed diam voluptua. At vero eos"</span>..
               <span class="string">" et accusam et justo duo dolores et ea rebum. Stet clita"</span>..
               <span class="string">" kasd gubergren, no sea takimata sanctus est Lorem ipsum"</span>..
               <span class="string">" dolor sit amet."</span>,
    Color = { R = <span class="number">0</span>, G = <span class="number">0</span>, B = <span class="number">66</span> }, <span class="comment">-- A = 255 statt Opacity möglich
</span>    Opacity = <span class="number">255</span>,
    Callback = <span class="keyword">function</span>(_Data)
        <span class="comment">-- Hier kann was passieren
</span>    <span class="keyword">end</span>
};</pre>


</ul>


