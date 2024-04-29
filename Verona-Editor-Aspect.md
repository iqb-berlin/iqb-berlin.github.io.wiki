<table>
	<tr>
		<td><a href="#Element_Text">Text</a></td>
		<td><a href="#Element_Eingabefeld">Eingabefeld</a></td>
		<td><a href="#Element_Optionsfeld (Bild)">Optionsfeld (Bild)</a></td>
		<td><a href="#Element_Ablegeliste">Ablegeliste</a></td>
		<td><a href="#Element_Bild">Bild</a></td>
		<td><a href="#Element_Audio">Audio</a></td>
		<td><a href="#Element_Video">Video</a></td>
		<td><a href="#Element_Optionstabelle">Optionstabelle</a></td>
	</tr>
</table>

<table>	
	<tr>
		<td><a href="#Element_Lückentext">Lückentext</a></td>
		<td><a href="#Element_Geometrie/ GeoGebra">Geometrie/ GeoGebra</a></td>
	</tr>
</table>

---

> [**Hier**](https://github.com/iqb-berlin/verona-modules-aspect) ist der Link zum GitHub Repository.<br>
> [**Hier**](https://github.com/iqb-berlin/verona-modules-aspect/releases) sind die letzten aktuellen Versionsstände zu finden.<br>
> [**Hier**](https://github.com/iqb-berlin/iqb-berlin.github.io/wiki/Aspect-Editor-Videos) sind Videos zu finden.

---

<table>
    <tr>
        <td>
            :information_source: Hier befinden sich animierte Grafiken. Achten Sie auf dieses Zeichen:
        </td>
        <td>
            <img src="https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/Play_Gifs.png"/>
        </td>
    </tr>
	<tr>
        <td>
            :information_source: Nachfolgende Beschreibungen beziehen sich auf die Version v1.30!
        </td>
        <td>
        </td>
    </tr>
</table>

---

```yaml

Dokumentstatus: Aktualisierungen (THuste)
Stand: 28.02.2024
todo: - neue Funktionen im Editor aufzeigen, auch Abschnittstrigger und Zustandsvariablen bzgl. Markierunge etc.

```

## Überblick

An dieser Stelle soll ein allgemeiner Überblick bzgl. Aufbau, Bedienung und Funktion des Aspect Editors stattfinden. 

### Aufbau

Der Editor ist wie folgt aufgebaut:

**Mitte:** Seitenansicht mit Abschnitt
* Seitenansicht einer Unit mit den enthaltenen Abschnitten
* auf einer Seite können mehrere Abschnitte angelegt und Elemente darin angeordnet werden
* die Abschnitte können dynamisch oder statisch angelegt werden

**Links:** Aufgabenelemente
* Aufgabenelemente gruppiert nach Funktion

**Rechts:** Eigenschaftsbereich der Elemente
* Aufführung der Eigenschaften eines Elements, aufgeteilt in Gruppen (spez. Parameter des Elements, Positionierung und Dimensionierung, Gestaltung) 
* Grundlegende Funktionen wie Duplizieren und Löschen eines Elements

![PictureLoad: Aspect Editor Aufbau](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/AE_Aufbau_01.gif)

### Aufteilung einer Unit in Seiten

Units können in Seiten aufgeteilt werden. Jede Unit kann aus einer oder mehreren Seiten bestehen.<br> Der Seitenwechsel innerhalb der Unit kann dann mittels einer Schaltfläche in der Vorschau oder Wiedergabe erfolgen. Für jede Seite können bestimmte Einstellungen vorgenommen werden. Zum einen kann Einfluss auf die Darstellung der Seite genommen werden (Randabstand etc.), zum anderen kann festgelegt werden wie sich die Seite bei der Wiedergabe verhalten soll. Es kann dann bspw. eine Seite immer angezeigt (fixiert) und ihr Anteil auf dem Bildschirm festgelegt werden.

![PictureLoad: Aspect Editor Aufbau Seiten](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/AE_Seiten_01.png)

### Aufteilung einer Seite in Abschnitte

Wird ein Abschnitt auf einer Seite angelegt muss eine wesentliche Festlegung getroffen werden, wie sich der Abschnitt verhalten soll. Der Editor bietet die Möglichkeit Abschnitte statisch oder dynamisch anzulegen. Ob ein Abschnitt statisch oder dynamisch ist, wird in den Abschnittsoptionen (rotes Menu zum Abschnitt) festgelegt.

Ein Abschnitt ist statisch solange der Haken bei "dynamisch" in den Abschnittsoptionen <u>nicht</u> gesetzt ist. 

#### Statisch

Werden Abschnitte statisch angelegt, sind die Elemente fix mit einem bestimmten Pixelwertes (x, y) im Abschnitt angeordnet. Verändert sich das Endgerät auf dem die Unit angezeigt wird und steht damit bspw. ein kleinerer Monitor zur Verfügung, passen sich die Elemente der neuen Größe nicht an. In einem solchen Fall wird die Unit schnell unübersichtlich und verliert ihren ursprünglich angedachten Gesamteindruck. Benutzer\*innen müssen dann mittels vertikaler und horizontaler Bildlaufleisten in der Unit navigieren.

#### Dynamisch

Wird ein dynamischer Abschnitt angelegt, werden die Elemente nicht mehr fix im Abschnitt angeordnet sondern passen sich immer den gegebenen Bildschirm-/ bzw. Fenstergrößen an.

Da die dynamische Anordnung der Elemente ein entsprechender Algorithmus übernimmt und dieser erst in der eigentlichen Vorschau bzw. während der Wiedergabe der Aufgabe aktiv wird, müssen Benutzer\*innen schon im Vorfeld die Möglichkeit haben, die Anordnung in irgendeiner Weise festzulegen. Damit es möglich ist Elemente bestimmten Bereichen im Abschnitt und somit auf dem Wiedergabebildschirm zuzuweisen, kann in den Eigenschaften eines Elements die Position im Abschnitt festgelegt werden. Auf diese Weise findet eine Unterteilung des Abschnittes in Zeilen und Spalten statt. Um die Gestaltungsmöglichkeiten auf einer Seite offen zu halten, können weitere Abschnitte mit unterschiedlichen Rastern angelegt werden.

![PictureLoad: AE_Dynamsich](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/AE_dynamisch_01.gif)

Es ist auch möglich teildynamisch zu arbeiten. Die Spaltenbreite und Zeilenhöhe kann auch <u>statische</u> Werte erhalten. Diese Werte können entweder in Bildanteilen oder in Bildpunkten angegeben werden.

![PictureLoad: AE_Statisch_Settings](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/AE_Settings_dynamisch_02.png)

## Die Aufgabenelemente

Nach der Auswahl eines Elements, linke Maustaste, wird es im Abschnitt angelegt. Ist der Abschnitt dynamisch, wird das zuerst gewählte Element in der ersten Abschnittszeile angelegt. Kommen weitere Elemente hinzu, werden diese aufsteigend der nächsten Zeile innerhalb des Abschnittes zugeordnet. Die so angelegten Elemente haben noch keine feste Positionszuordnung im Abschnitt. Sie werden erst einmal in eine freie Zeile des Abschnittes gelegt, damit sie dort markiert und deren Eigenschaften verändert werden können. In den Eigenschaften des Elements kann dann die finale Position festgelegt werden. Die Positionierung erfolgt innerhalb eines dynamischen Abschnitts in Zeilen und Spalten. Innerhalb eines statischen Abschnitts erfolgt die Positionierung in X-, und Y-Position.

### Elementen Eigenschaften (Parameter)

:information_source: Zu beachten ist: Das **Studio** und auch der Editor haben noch einmal optische Veränderungen erfahren. Die nachfolgenden Bilder können bzgl. Optik vom aktuellen Stand des Editors und des Studios abweichen. Funktional hat sich aber nichts geändert.

Im Eigenschaftsbereich sind die Eigenschaften eines Elements zu finden. Das Eigenschaftsfenster unterteilt sich in 3 Gruppen oder Reiter (hier gekennzeichnet mit A,B,C). Die nachfolgend beschriebenen Parameter im Eigenschaftsbereich sind diesen 3 Reitern entsprechend zugeordnet.

![PictureLoad: AE Eigenschaften](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/AE_Eigenschaften_Tabs_02.gif)

**A** <br>
Hier sind die spezifischen Parameter eines Elements zu finden. Am Bsp. eines Text-Elements könnte hier der enthaltene Text festgelegt und Markierungsoptionen aktiviert werden.

**B** <br>
Hier können Parameter zur Positionierung und Dimensionierung des Elements bedient werden.

**C** <br>
Hier können Einstellungen bzgl. der Gestaltung eines Elements vorgenommen werden, bspw. können hier Hintergrundfarben, Schriftgrößen usw. gesetzt werden.

> **Alle nachfolgend beschriebenen Parameter beginnen immer mit dem Buchstaben des Reiters unter dem  sie zu finden sind (A,B,C).**

> **Da die meisten Parameter selbsterklärend sind, werden wir an dieser Stelle nicht auf jeden Parameter eingehen. Bspw. dürfte klar sein, was der Parameter: *Schriftfarbe* zu bedeuten hat.**

#### Basis-Parameter

Einige Parameter sind in jedem Element zu finden. Bspw. hat jedes Element eine ID und Parameter, die die Position eines Elementes angeben. Diese Parameter werden an dieser Stelle als **Basis-Parameter** beschrieben. Die meisten **Basis-Parameter** sind unter den Reitern **B** und **C** zu finden. Außerdem gibt es **spezifische Parameter** die nur dem entsprechenden Element zur Verfügung stehen. Damit nicht für jedes Element die **Basis-Parameter** beschrieben werden müssen, diese weisen ja immer die selbe Funktionalität auf, soll vorab eine Zusammenstellung und Beschreibung dieser erfolgen. Die **spezifischen Parameter** und deren Funktionen werden dann in den Beschreibungen zu den Elementen gesondert behandelt.

**A:** `ID:` <br>
Jedes Element besitzt eine eindeutige ID. Über diese ID wird das Element identifiziert. Bei der Auswertung können die Antworten so einem Element zugeordnet werden.
Die ID kann individuell angepasst werden. 
> **IDs können nicht doppelt vergeben werden innerhalb einer Unit.**

**A:** `Pflichtfeld:` <br>
Wird dieser Parameter aktiviert, kann bei der späteren Testdurchführung im **Testcenter** die Navigation zur nächsten Aufgabe blockiert werden. Die Navigation ist dann erst möglich, wenn dieses Element bedient wurde. Bspw. gilt ein *Eingabefeld* als bedient, wenn in dieses ein oder mehrere Zeichen eingegeben wurden.

**A:** `Schreibschutz:` <br>
Dieser Parameter ist eigentlich selbsterklärend. Er weist allerdings einige Besonderheiten auf, die an dieser Stelle genannt werden sollten.
 
Wird dieser Parameter aktiviert, werden Eingaben mittels Tastatur nicht angenommen. Auch wenn der Parameter: `Tastatur einblenden` aktiviert ist, wird die virtuelle Tastatur nicht eingeblendet. Einzige Eingabemöglichkeit stellt die Auswahl einer *Eingabehilfe* dar. Ist eine Eingabehilfe aktiviert, wird diese auch bei Schreibschutz eingeblendet und entsprechende Zeichen können in das Feld eingegeben werden. Hintergrund: Auf diese Weise ist es möglich nur bestimmte gewünschte Eingaben für ein Eingabefeld zuzulassen. <br>

**A:** `Tastatur einblenden:` <br>
Dieser Parameter wird hauptsächlich für die Nutzung an einem Tablet verwendet. Es kann gewünscht sein, dass Eingaben über die Tablet eigene Tastatur nicht erlaubt sind. Bspw. können die Automatismen bzgl. Groß-/ Kleinschreibung, die auf einer Tablet-Tastatur zum Einsatz kommen können, während einer Deutsch Rechtschreibtestung problematisch sein. Das IQB hat für diesen Zweck eine eigene Tastatur programmiert, die an dieser Stelle einmal als IQB-Tastatur bezeichnet werden soll. Ist diese Tastatur aktiv, wird die Tastatur nur an Geräten angezeigt an denen keine "echte" Tastatur erkannt wird. An einem Tablet ohne angeschlossene Tastatur würde somit die Tablet eigene Tastatur unterdrückt und nur die IQB-Tastatur angezeigt werden. Ist an einem Tablet zusätzlich noch eine "echte" Tastatur angeschlossen, wird bei einem Klick in das entsprechende Eingabefeld zuerst die IQB-Tastatur angezeigt. Erfolgt ein Tastendruck auf der "echten" Tastatur, wird diese erkannt und die IQB-Tastatur wird wieder ausgeblendet.

**A:** `Eingabehilfe:` <br>
Es können verschiedene Eingabehilfen aus einer Liste gewählt werden. Wurde eine Eingabehilfe gewählt, wird diese auch bei Elementen mit Schreibschutz eingeblendet.

**B:** `Feste Abmessungen: Mindestbreite:` <br>
Legt die Mindestbreite eines Elements fest. Wird im dynamischen Abschnitt das Wiedergabefenster oder der Bildschirm verkleinert, verkleinert sich dieses Element nur bis zu diesem festgelegten Wert. Ist das Fenster kleiner als dieser Wert erscheint eine horizontale Bildlaufleiste, über diese kann im Element navigiert werden.

**B:** `Mindesthöhe:` <br>
Gleich wie Mindestbreite, nur bezogen auf die Höhe des Elements.

**B:** `Raster:` <br>
Die hier enthalten Parameter: *Spalte, Zeile, Spalten- und Zeilenspanne* legen fest, in welcher Zeile und Spalte sich das Element befinden soll. Hier kann auch festgelegt werden, ob sich das Element über mehrere Spalten bzw. Zeilen erstrecken soll.

**B:** `Abstand:` <br>
Legt die X-/ Y-Position eines Elements innerhalb einer Zelle (Zeile, Spalte) fest. Auf diese Weise kann ein Element zu benachbarten Elementen positioniert werden.

**B:** `Z-Index:` <br>
Werden Elemente übereinander gestapelt kann mit diesem Index festgelegt werden, an welcher Stelle im Stapel sich das Element befinden soll. 

<a name="Element_Text"></a>

### Element: Text

**A:** `Anzahl der Spalten:` <br>
Es ist möglich den im Textelement enthaltenen Text in Spalten anzuordnen. Um den Text sinnvoll einer Spalte zuordnen zu können, müssen an den gewünschten Stellen im Text Zeilenumbrüche vorhanden sein.

![PictureLoad: AE Text,Spalten](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/AE_Text_Spalten.gif)

<a name="Element_Eingabefeld"></a>#

### Element: Eingabefeld

**A:** `Muster:` <br>
Hier können reguläre Ausdrücke eingetragen werden. Mittels dieser kann dann bestimmt werden, welche Eingaben im Eingabefeld erlaubt sind.

**A:** `Minimallänge:` <br>
Werden weniger Zeichen eingegeben, als hier festgelegt ist, erscheint eine Warnung.

**A:** `Maximalwert:` <br>
Werden mehr Zeichen eingegeben, als hier festgelegt ist, erscheint eine Warnung.

**A:** `Eingabehilfe:` <br>
Siehe Beschreibungen zu den Basis-Parameter.

**A:** `Tastatur einblenden:` <br>
Siehe Beschreibungen zu den Basis-Parameter.

<a name="Element_Optionsfeld (Bild)"></a>

### Element: Optionsfeld (Bild)

Dieses Element unterteilt sich noch einmal in "einfach" und "komplex". Ein "einfaches" Optionsfeld bietet die Möglichkeit einzelne Felder anzulegen und anschließend die Ausrichtung (Spalte, Zeile) dieser Felder festzulegen. In "komplexen" Optionsfeldern können die Felder nur in Spalten angeordnet werden. Der jeweiligen Spalte können dann noch zusätzlich Bilder hinzugefügt werden. Nachfolgend wird gezeigt wie ein Bild für ein komplexes Optionsfeld einer Spalte zugeordnet werden kann.

**A:** `Spalten:` *Einstellungen:*

![PictureLoad: Optionsfeld komplex Spalteneinstellungen](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/AE_Optionsfeld_Bild_02.gif)

<a name="Element_Ablegeliste"></a>

### Element: Ablegeliste

**Gut zu wissen:** Wie können Bilder eingefügt werden?

**A:** `Vorbelegung:` <br>
In den erweiterten Einstellungen einer Vorbelegung können Bilder hinzugefügt werden.<br>
Zu beachten ist dabei: Eingefügte Bilder überdecken den Text der Vorbelegung, dieser ist dann nicht mehr sichtbar.<br> Auch bei sehr kleinen Bildern wird der Text überdeckt.

![PictureLoad: AE Ablageliste](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/AE_Ablegeliste_Bilder.png)

**A:** `Verbundene Ablegeliste:` <br>
Es ist möglich ein oder mehrere Listen miteinander zu verbinden. Sind Listen miteinander verbunden, können Inhalte via drag-and-drop von einer in die andere Liste bewegt werden. Zur Verbindung muss die ID der jeweiligen Liste eingetragen und anschließend das Pluszeichen betätigt werden.

> Die ID muss in gleicher Schreibweise (auch Groß-/ Kleinschreibung beachten) angegeben werden wie sie im Eigenschaftsbereich der jeweiligen Liste zu finden ist! Es reicht nicht aus die ID hinter das Pluszeichen zu setzen. Das Pluszeichen muss auch betätigt werden damit die ID final übernommen wird.

<a name="Element_Bild"></a>

### Element: Bild

**A:** `Skalieren:` <br>
Ist diese Funktion aktiv und ist genügend Platz für ein Bild vorhanden, kann das Bild aufskaliert werden. Es kann dann auch seine ursprüngliche Größe überschreiten. Eventuell leidet darunter aber die Qualität des Bildes.

<a name="Element_Audio"></a>

### Element: Audio

Hier ist eine Vielzahl spezifischer Parameter zu finden. Wie bereits erwähnt sind die meisten jedoch selbsterklärend und werden daher an dieser Stelle nicht beschrieben.

**A:** `Symbol Schraubenschlüssel: Verhalten: Abspielbar nach:` <br>
Hier kann ein Audio angegeben werden, welches zuvor abgespielt werden muss. Solange dieses nicht abgespielt wird, ist der Play-Button inaktiv.

**A:** `Symbol Schraubenschlüssel: Verhalten: Minimale Anzahl Durchläufe:` <br>
Hierüber kann festgelegt werden wie oft das Audio mindestens abgespielt werden muss, damit der Player bei der Wiedergabe "Presentation complete" meldet.

<a name="Element_Video"></a>

### Element: Video

**A:** `Symbol Schraubenschlüssel: Verhalten: Abspielbar nach:` <br>
Hier kann ein Video angegeben werden, welches zuvor abgespielt werden muss. Solange dieses nicht abgespielt wird, ist der Play-Button inaktiv.

**A:** `Symbol Schraubenschlüssel: Verhalten: Minimale Anzahl Durchläufe:` <br>
Hierüber kann festgelegt werden wie oft das Video mindestens abgespielt werden muss, damit der Player bei der Wiedergabe "Presentation complete" meldet.

<a name="Element_Optionstabelle"></a>

### Element: Optionstabelle

**Gut zu wissen:** Ändern der Zeilen-ID und hinzufügen von Bildern:

**A:** `Zeilen:` <br>
In den erweiterten Einstellungen zu den Zeilen (Schraubenschlüsselsymbol) kann die ID der Zeile individuell vergeben werden.
Außerdem können hier auch Bilder hinzugefügt werden.

**A:** `Spalten:` <br>
Bilder können einzelnen Spalten zugewiesen werden. Sollen Bilder eingefügt werden kann dies über die erweiterten Spalteneinstellungen (Schraubenschlüsselsymbol) erfolgen.

**Gut zu wissen:** Ändern der Breite der ersten Spalte:

**A:** `Anteil der ersten Spalte:`
Hier kann das Verhältnis der ersten Spalte in Bildanteilen angegeben werden.

<a name="Element_Lückentext"></a>

### Element: Lückentext

**A:** Symbol: Schraubenschlüssel: <br>
Hier wird ein Lückentext erstellt. Die Lücken im Text können mit bestimmten Elementen besetzt werden.
Dazu gehören die folgenden 3:

* Eingabefeld
* Ablegeliste
* Optionsfeld

Diese Elemente können wie gewünscht im Text eingeordnet werden. Dazu werden die Elemente mittels Schaltfläche an gewünschter Stelle im Text positioniert.
Nachdem der Lückentext gespeichert wurde, kann durch Markierung der Elemente im Text auf deren Parameter zugegriffen werden.

> Die so eingefügten Elemente enthalten die gleichen Parameter wie die Einzelelemente: Eingabefeld, Ablegeliste und Optionsfeld.

![PictureLoad: AE Lückentext Ansicht1](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/AE_Lückentext_Part_01.png)

![PictureLoad: AE Lückentext Ansicht2](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/AE_Lückentext_Part_02.gif)

<a name="Element_Geometrie/ GeoGebra"></a>

### Element: Geometrie/ GeoGebra

:information_source: **GeoGebra-Funktionen** können ab der **Editor-Version 1.34.0** mittels des **Geometrie-Elementes** in Aufgaben eingebunden werden.

Soll eine **GeoGebra-Funktion** in eine Aufgabe eingebettet werden, ist wie folgt vorzugehen:

Gehen Sie auf die GeoGebra Seite und wählen Sie dort **GeoGebra-Classic**. Entwerfen Sie eine **GeoGebra-Funktionalität** nach Ihren Wünschen. Anschließend müssen Sie den so genannten **Base64-Code** für Ihre **GeoGebra-Funktion** kopieren. In diesem Code ist quasi der GeoGebra-Inhalt Ihrer **GeoGebra-Funktion** verschlüsselt. Mit der Tastenkombination: **STRG+SHFT+B** können Sie diesen Code in die Zwischenablage kopieren. Dazu sollten Sie vor dem Kopieren sicherstellen, dass das Fenster der Entwurfsfläche aktiv ist. Klicken Sie dazu einmal irgendwo in den Bereich Ihres Entwurfsfensters. Anschließend kopieren Sie mittels genannter Kombination den Code. 

Legen Sie nun ein **Geometrie-Element** im Studio in einer Aufgabe an. Dazu öffnen Sie im Elementenbaum die Gruppe **Sonstige** und wählen dort **Geometrie**.
Im Anschluss öffnet sich ein entsprechendes Fenster zur Eingabe des **Base64-Codes**. Fügen Sie diesen nun aus der Zwischenablage ein. Klicken Sie abschließend auf **Bestätigen**.

:information_source: Sollen Aufgaben mit **GeoGebra** in das **Testcenter** geladen werden, muss zu den üblichen **Testdateien** ein zusätzliches Paket mit dem Namen: **GeoGebra.itcr.zip** geladen werden! Diese Datei ist für IQB-interne Mitarbeiter\*innen hier: **i:\EDV\Testcenter** zu finden. Externe Anwender\*innen wenden sich bitte an die IQB-Supportadresse: iqb-tbadev-support@hu-berlin.de. Das benötigte Paket wird dann umgehend an Sie versandt.