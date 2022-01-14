---

<table>
	<tr>
		<td><a href="#Überblick">Überblick</a></td>
		<td><a href="#Die Items">Die Items</a></td>
		<td><a href="#Item:Eingabefeld">Item: Eingabefeld</a></td>
		<td><a href="#Item:Optionsfeld (Bild)">Item: Optionsfeld (Bild)</a></td>
		<td><a href="#Item:Bild">Item: Bild</a></td>
		<td><a href="#Item:Audio">Item: Audio</a></td>
		<td><a href="#Item:Video">Item: Video</a></td>
		<td><a href="#Item:Optionstabelle">Item: Optionstabelle</a></td>
		<td><a href="#Item:Lückentext">Item: Lückentext</a></td>
	</tr>
</table>

---

> **[Hier](https://github.com/iqb-berlin/verona-modules-aspect)** ist der Link zum GitHub Repository.<br>
> **[Hier](https://github.com/iqb-berlin/verona-modules-aspect/releases/tag/editor%2F1.21.0%2Bplayer%2F1.15.0)** sind die letzten aktuellen Versionsstände zu finden.

Einführende Videos zum Aspect Editor sind [hier](https://github.com/iqb-berlin/iqb-berlin.github.io/wiki/SCHULUNGSVIDEOS) zu finden.

## <a name="Überblick"></a>Überblick

Hier soll ein grundlegender Überblick über den Editor verschafft werden.

### Aufbau

Der Editor ist wie folgt aufgebaut:

**Mitte:** Leinwand, auch genannt Abschnitt
* hier erfolgt die Anordnung der Aufgabenelemente, auch genannt Items
* die Anordnung kann dabei dynamisch oder auch statisch erfolgen

**Links:** Elemente oder auch genannt Items
* Auswahl aller von diesem Editor zur Verfügung gestellten Items
* Aufteilung der Items nach Funktionalität oder auch Einsatzhäufigkeit (2 Gruppen/ Tabs)

**Rechts:** Eigenschaften/ Einstellungen zu den Items
* Aufführung der Item-Parameter, aufgeteilt in Funktionen (Verhalten, Positionierung Layout) 
* Grundlegende Funktionen wie Duplizieren und Löschen eines Items

![iqb online assessment applications: workflow](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/AE_Aufbau_05.gif)


### Dynamisch vs statisch

Dieser Editor bietet die Möglichkeit Aufgaben statisch oder dynamisch anzulegen. 

Worin besteht der Unterschied?

Werden Aufgaben statisch angelegt, sind die Items dieser Aufgabe fix mit einem bestimmten Pixelwertes (x, y) auf der Leinwand bzw. Abschnitt angeordnet. Verändert sich das Endgerät auf dem die Aufgabe angezeigt wird und steht damit bspw. ein kleinerer Monitor zur Verfügung, passen sich die Items der neuen Größe nicht an. In einem solchen Fall wird die Aufgabe schnell unübersichtlich und verliert ihren ursprünglich angedachten Gesamteindruck. Benutzer\*innen müssen dann mittels vertikaler und horizontaler Schieber in der Aufgabe navigieren.
Werden hingehen dynamische Abschnitte ausgewählt, werden die Items nicht mehr fix im Abschnitt angeordnet, sondern passen sich immer den gegebenen Bildschirm-/ und Fenstergrößen an. 

Ob der Abschnitt statisch oder dynamisch sein soll, wird in den Abschnittsoptionen festgelegt. Der Abschnitt ist statisch solange der Haken bei "dynamisch" nicht gesetzt ist.

Es ist auch möglich teildynamisch zu arbeiten. Hier können dann Breiten und Höhen der Zeilen und Spalten fixe Werte erhalten. Die Werte können dann in Pixel oder in Bildanteilen angegeben werden.

![iqb online assessment applications: workflow](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/AE_Settings_dynamisch_01.gif)

### Grid Layout

Wird ein dynamischer Abschnitt angelegt, kann dieser in Zeilen und Spalten aufgeteilt werden. Das wird dann auch Grid Layout genannt.

![iqb online assessment applications: workflow](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/AE_dynamisch_05.gif)

In den so entstandenen Zellen können anschließend Items positioniert werden.

Wozu wird das Grid Layout verwendet?

Da die dynamische Anordnung der Items ein entsprechender Algorithmus übernimmt und dieser erst in der eigentlichen Vorschau bzw. während der Wiedergabe der Aufgabe aktiv wird, müssen Benutzer\*innen schon im Vorfeld die Möglichkeit haben die Anordnung in irgendeiner Weise festzulegen. Damit es möglich ist Items bestimmten Bereichen im Abschnitt und somit auf dem Bildschirm zuzuweisen, wird das Grid Layout verwendet.

Es ist auch möglich auf einer Seite mehrere Abschnitte mit unterschiedlicher Aufteilung (Zeilen, Spalten) anzulegen. Dies erhöht die Gestaltungsmöglichkeiten auf einer Seite deutlich.

### Aufteilung einer Aufgabe

Aufgaben, auch genannt Units, können in Seiten aufgeteilt werden. Jede Unit kann aus 1 oder mehreren Seiten bestehen.<br> Der Seitenwechsel innerhalb der Unit kann dann mittels einer Schaltfläche in der Vorschau oder Wiedergabe erfolgen. Für jede Seite können bestimmte Einstellungen vorgenommen werden. Zum einen kann Einfluss auf die Darstellung der Seite genommen werden (Randabstand etc.), zum anderen kann festgelegt werden, wie sich die Seite bei der Wiedergabe verhalten soll. Es kann dann bspw. eine Seite immer angezeigt (fixiert) und ihr Anteil auf dem Bildschirm festgelegt werden. 

![iqb online assessment applications: workflow](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/AE_Seiten.gif)

## <a name="Die Items"></a>Die Items

Die Items unterteilen sich in zwei Gruppen. Eine Gruppe (**1.Tab**) enthält Items die häufig zum Einsatz kommen. Die zweite Gruppe (**2.Tab**) enthält Items, die etwas spezieller sind und nicht so häufig zum Einsatz kommen.

![iqb online assessment applications: workflow](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/AE_Gruppen_Elemente_03.png)

Jedes Item stellt spezifische Parameter in den Eigenschaften zur Verfügung. Hierüber kann dann bspw. das Layout und das Verhalten eines Items verändert werden. 

**An dieser Stelle wird nicht auf jeden Parameter jedes Items eingegangen, weil die meisten Parameter selbsterklärend sein sollten.**

Die hier beschriebenen Parameter sind in den Eigenschaften des jeweiligen Items zu finden.<br> Die Eigenschaften unterteilen sich nach Funktionen (hier gekennzeichnet mit A,B,C).

![iqb online assessment applications: workflow](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/AE_Eigenschaften_Tabs_02.gif)

> **A:**

Hier sind die eigentlichen Funktionen eines Items zu finden. Am Bsp. eines Text-Items könnte hier der enthaltene Text festgelegt und Markierungsoptionen zugeschaltet werden.

> **B:**

Hier können Parameter zur Positionierung des Items bedient werden.

> **C:**
 
Hier können Einstellungen zum Layout des Items vorgenommen werden, bspw. können hier Hintergrundfarben, Schriftgrößen etc. gesetzt werden.

**Die nachfolgend beschriebenen Parameter, beginnen immer mit dem Namen der Gruppe, in der sie zu finden sind (A,B,C).**

### Globale Parameter

Nachfolgend sind Parameter erklärt, die jedes Item besitzt und die nicht unbedingt selbsterklärend sind.

**A: ID:** <br>
Jedes Item besitzt eine eindeutige ID. Über diese ID wird das Item identifiziert. Bei der Auswertung können die Antworten so einem Item zugeordnet werden.
Die ID kann individuell angepasst werden. 
> **IDs können nicht doppelt vergeben werden innerhalb einer Unit.**

**B: Mindestbreite:** <br>
Legt die Mindestbreite eines Items fest. Wird im dynamischen Layout das Wiedergaberfenster oder der Bildschirm verkleinert, verkleinert sich dieses Item nur bis zu diesem festgelegten Wert. Ist das Fenster kleiner als dieser Wert erscheint ein horizontaler Schieber. Über diesen kann dann im Bild navigiert werden.

**B: Mindesthöhe:**<br>
Gleich wie Mindestbreite, nur bezogen auf die Höhe des Items.

**B: Raster:**<br>
Legt fest über welche Bereiche im Grid Layout sich das Item erstreckt. Ein Item kann sich auch über mehrere Spalten und Zeilen erstrecken.

**B: Abstand:**<br>
Legt die X-/ Y-Position eines Items innerhalb einer Grid Layout Zelle fest. Soll bspw. ein Abstand zu einem benachbarten Element erzeugt werden, wäre das eine Möglichkeit.

**B: Z-Index:**<br>
Werden Items (Elemente) übereinander gestapelt, kann mit diesem Index festgelegt werden, welches Item sich in der Ebene ganz oben befindet. 

### <a name="Item:Eingabefeld"></a>Item: Eingabefeld

**B: Muster:**<br>
Hier können reguläre Java Script Ausdrücke eingetragen werden. Mittels dieser kann dann bestimmt werden, welche Eingaben im Eingaberfeld erlaubt sind.
Da es sehr viele Ausdruckvarianten gibt, werden diese an dieser Stelle nicht aufgeführt. Entsprechende Listen sind im Internet zugängig.

### <a name="Item:Optionsfeld (Bild)"></a>Item: Optionsfeld (Bild)

**Gut zu wissen:** Wie können Bilder eingefügt werden?

**A: Spalten:**<br>
Bilder können einzelnen Spalten zugewiesen werden. Sollen Bilder eingefügt werden, kann dies über die Spalteneinstellungen erfolgen.

![iqb online assessment applications: workflow](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/AE_Optionsfeld_Bild_02.png)

### <a name="Item:Ablegeliste"></a>Item: Ablegeliste

**A: Verbundene Ablegeliste:**<br>
Es ist möglich ein oder mehrere Listen miteinander zu verbinden. Sind Listen miteinander verbunden, können Inhalte via drag-and-drop von einer in die andere Liste bewegt werden. Zur Verbindung muss die ID der jeweiligen Liste eingetragen und anschließend das Pluszeichen betätigt werden.

> Die ID muss in gleicher Schreibweise (auch Groß-/ Kleinschreibung beachten) angegeben werden, wie sie in den Eigenschaften der jeweiligen Liste zu finden ist! Es reicht nicht aus die ID hinter das Pluszeichen zu setzen. Das Pluszeichen muss auch betätigt werden, damit die ID final übernommen wird.

### <a name="Item:Bild"></a>Item: Bild

**A: Skalieren:**<br>
Ist diese Funktion aktiv und ist genügend Platz für ein Bild vorhanden, kann das Bild aufskaliert werden. Es kann dann auch seine ursprüngliche Größe überschreiten. Eventuell leidet darunter aber die Qualität des Bildes.

### <a name="Item:Audio"></a>Item: Audio

**A: Symbol Schraubenschlüssel: Verhalten: Weitere Seiten verbergen:**<br>
Hat aktuell keine Funktion und wird demnächst entfallen.

**A: Symbol Schraubenschlüssel: Verhalten: Abspielbar nach:**<br>
Hier kann ein Audio angegeben werden, welches zuvor abgespielt werden muss. Solange dieses nicht abgespielt wird, ist der Play-Button inaktiv.

**A: Symbol Schraubenschlüssel: Verhalten: Minimale Anzahl Durchläufe:**<br>
Ist in der Booklet-Konfiguration der Parameter: `force_presentation_complete` aktiv, kann bei der Wiedergabe der Unit erst in die nächste Unit gesprungen werden, wenn das Audio mindestens so oft abgespielt wurde, wie hier eingetragen ist.

### <a name="Item:Video"></a>Item: Video

**A: Symbol Schraubenschlüssel: Verhalten: Weitere Seiten verbergen:**<br>
Hat aktuell keine Funktion und wird demnächst entfallen.

**A: Symbol Schraubenschlüssel: Verhalten: Abspielbar nach:**<br>
Hier kann ein Video angegeben werden, welches zuvor abgespielt werden muss. Solange dieses nicht abgespielt wird, ist der Play-Button inaktiv.

**A: Symbol Schraubenschlüssel: Verhalten: Minimale Anzahl Durchläufe:**<br>
Ist in der Booklet-Konfiguration der Parameter: `force_presentation_complete` aktiv, kann bei der Wiedergabe der Unit erst in die nächste Unit gesprungen werden, wenn das Video mindestens so oft abgespielt wurde, wie hier eingetragen ist.

### <a name="Item:Optionstabelle"></a>Item: Optionstabelle

**Gut zu wissen:** Kann auch die ID einer Zeile geändert werden?

**A: Zeilen:** <br>
In den erweiterten Einstellungen zu den Zeilen (Schraubenschlüsselsymbol) kann auch die ID der Zeile individuell vergeben werden.

**Gut zu wissen:** Wie können Bilder eingefügt werden?

**A: Spalten:**<br>
Bilder können einzelnen Spalten zugewiesen werden. Sollen Bilder eingefügt werden, kann dies über die erweiterten Spalteneinstellungen (Schraubenschlüsselsymbol) erfolgen.

### <a name="Item:Lückentext"></a>Item: Lückentext

**A: Text:** <br>
In einen Lückentext können bestimmte Elemente integriert werden.
Dazu gehören die folgenden 3:

* Optionsfeld (\r)
* Ablegefeld (\z)
* Eingabefeld (\i)

Diese Elemente können wie gewünscht im Text eingeordnet werden. Mittels definierter Zeichenfolge werden die Elemente an den entsprechenden Stellen im Text gesetzt.
Die Zeichenfolgen sind oben hinter den Elementen zu sehen. Entweder werden diese Zeichenfolgen im Text direkt angegeben oder sie werden mittels Klick auf ein Symbol erzeugt.

![iqb online assessment applications: workflow](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/AE_Lückentext_Part_01.gif)

**A: toogle-button (Optionsfeld)
Werden in einen Lückentext Optionsfelder eingefügt mittels Zeichenfolge `\r` , können diese Felder natürlich auch noch den gewünschten Inhalt erhalten.
Dazu sind die zuvor im Text erzeugten Felder einmal zu markieren. Anschließend können in den erweiterten Einstellungen dieser Felder entsprechende Texte vergeben werden.

![iqb online assessment applications: workflow](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/AE_Lückentext_Part_01.gif)

**A: Ablegefeld:**<br>
Kommt ein Ablegefeld innerhalb des Lückentextes zum Einsatz, kann auch dieses parametriert werden. Wie schon zuvor am Optionsfeld gezeigt, ist dazu auf das Ablegefeld im Text zu klicken. Anschließend erscheinen erweiterte Einstellungen für diese Liste. Die dortigen Einstellungen unterscheiden sich nur unwesentlich von denen einer Ablegeliste aus der Item Standardgruppe. Hier kann dann auch eine Liste mit dieser Liste verbunden werden. Somit ist es anschließend möglich aus einer entfernten Liste vordefinierte Antworten in diese Liste im Lückentext zu schieben.