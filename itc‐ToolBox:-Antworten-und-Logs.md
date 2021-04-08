In Csv-Dateien, die aus dem IQB-Testcenter heruntergeladen werden, sind Werte in einer bestimmten Art und Weise aufgelistet und voneinander abgegrenzt. Die Abgrenzung erfolgt mittels
Semikolon, Hochkommata und Komma. Tabellenkalkulationsprogramme, wie bspw. Excel, können dieses Format lesen und erkennen über die 
entsprechende Zeichensetzung, welche Werte bspw. in den Tabellenkopf, in eine bestimmte Zeile oder Spalte gehören. 
Eine Csv-Datei ist vorwiegend als Werteransportmittel gedacht und ist daher nur schlecht für den Menschen lesbar. 
Daher ist es sinnvoll diese Csv-Datei in eine entsprechende Tabelle zu überführen. Damit erhöht sich die Lesbarkeit deutlich und macht 
die Auswertung zudem deutlich weniger fehleranfällig. Das IQB bietet zur Tabellenkonvertierung ein kleines Tool mit dem Namen: 
**ITC-Toolbox** für Windows an. Dieses ist frei verfügbar und kann von Anwender\*innen genutzt werden. Sie können das 
Programm über die IQB-Website herunterladen:<br>
https://www.iqb.hu-berlin.de/institut/ab/it/itc-ToolBox

Nach dem Öffnen des Programms stehen folgende Optionen zur Auswahl:

* Booklet-Xlsx
* Login-Xlsx
* SysCheck csv- > xlsx
* Antworten und Logs csv -> xlsx

Mittels der ersten beiden Punkte ist es zum einen möglich aus einer Excel-Tabelle eine *Booklet.xml* zu erzeugen und zum 
anderen die Logindaten übersichtlicher zu organisieren. Näheres dazu entnehmen Sie bitte dem Kapitel:<br>
[Testcenter / Vorbearbeitung Testdateien](https://github.com/iqb-berlin/iqb-berlin.github.io/wiki/2.3-Vorbearbeitung-der-Testdateien)

Mittels der letzten beiden Punkte können Csv-Dateien in Exceldateien (xlsx-Dateien) konvertiert werden. 
Wenn Sie zuvor heruntergeladenen Antworten und Logs eines Probanden in ein Xlsx-Format konvertieren möchten, 
betätigen Sie einfach den Button: *Antworten und Logs csv -> xlsx*. Anschließend wählen Sie den Ort aus an welchem sich die 
Dateien befinden und wählen einen Namen und einen Speicherort für die zu generierende Excel-Tabelle aus. 
Selbiges können Sie auch für zuvor heruntergeladene SysCheck-Dateien tun. Am Ende werden somit 3 Excel-Tabellen erzeugt, 
die Sie frei bezeichnen können.

Wie sind die Inhalte in diesen 3 Tabellen zu deuten?

### Tabelle Anworten

```yaml
Dokumentstatus: Entwurf (Tobias Huste)
Stand: 27.03.2021
Prio: high
todo:
  - Die Tabellenwerte entstammen einem alten Text auf GitHub. Nach Download einer 
    Antwort-/ und Logdatei vom Testcenter und Konvertierung in Excel
    haben die Spalten andere Namen als die in der Tbl aufgeführten. Sind diese Angaben nachfolgend sicher noch gültig??? 
```

| Spaltenbezeichnung | Bedeutung |
| :------------- | :---------- |
|ID|Kombination aus anderen (nachfolgenden) Informationen. Diese ID wird benötigt, um eine Zeile eindeutig zu identifizieren. Es handelt sich um eine Testsitzung, also eine Testperson beantwortet ein konkretes Booklet. Diese Kombination ist nötig, weil eine Testperson mehrere Booklets haben könnte und in einem Booklet theoretisch dieselbe Unit enthalten sein kann (z. B. Motivationsabfrage). Es muss eindeutig sein, in welchem Booklet diese Unit platziert war.<br> Diese ID wird auch in den anderen zwei Tabellen verwendet, so dass hierüber eine Zusammenführung der Informationen erfolgen kann.|
|Group|Gruppe, in der das Anmelde-Login platziert war. Dies ist normalerweise nur ein Ordnungsmerkmal für das Monitoring der Durchführung.|
|Login+Code|Entsprechend der Anmeldung der Testperson|
| Booklet | ID des Booklets |
| Variablen nach dem Schema<br>`<Unit-ID>##<innere ID>`<br>z. B. `EL105R##canvasElement10` | Der Player des Testcenters speichert im bisherigen Modell die Antwortdaten als Paarung ID->Wert ab, wobei nicht definiert ist, was ID kennzeichnet (Item, Aspekt eines Items, Eingabeelement des Formulars usw.; hier mal als innere ID bezeichnet). Sicher ist nur, dass diese ID innerhalb der Unit eindeutig ist, und da die Unit-ID eindeutig für das Testheft ist, erlaubt die Kombination Unit-ID mit dieser inneren ID eine eindeutige Zuordnung des Antwort-Wertes zu einer Testperson in einem Booklet, wodurch sich die übliche zweidimensionale Struktur der Antwortdaten ergibt.<br> Es werden nur Units berücksichtigt, die tatsächlich Antwortdaten produziert haben. Reine Textseiten, die z. B. nur Instruktionen enthalten, werden nicht in die Tabelle aufgenommen.<br>Die Variablenspalten werden alphabetisch sortiert ausgegeben.<br>Sollte eine Unit mehrfach in einem Test vorkommen, fügt das System ab dem zweiten Vorkommen der Unit automatisch ein Suffix hinzu:<br>`<Unit-ID>%<n>`<br>n steht hier für die fortlaufende Nummerierung, beginnend mit 1 bei dem zweiten Vorkommen der Unit|

Die Zeilen dieser Tabelle sind nach ID sortiert. Sollte eine Testperson den Test nur gestartet, aber keine Antwortdaten abgeschickt haben, erscheint sie nicht in der Liste.


### Tabelle Logs

```yaml
Dokumentstatus: Entwurf (Tobias Huste)
Stand: 21.03.2021
Prio: high
todo:
  - Die Tabellenwerte entstammen einem alten Text auf GitHub. 
    Nach Download einer Antwort-/ und Logdatei vom Testcenter und Konvertierung in Excel
    haben die Spalten andere Namen als die in der Tbl aufgeführten. Sind die nachfolgenden Angaben sicher noch gültig?
```

Für die weitere Beurteilung der Antworten schickt das IQB-Testcenter eine größere 
Menge zeitpunktbezogener Daten, sog. Log-Daten. Hierbei wird stets ein Zeitstempel 
mitgeliefert (Datum und Uhrzeit auf dem Computer der Testperson) sowie Art des 
Ereignisses und ggf. weitere Informationen. Aus dieser Folge von Ereignissen lässt 
sich die Navigation zwischen Units und Seiten und somit die Zeit ermitteln, die eine 
Testperson während des Tests auf einer bestimmten Seite verbracht hat.

Die Tabelle TimeOnUnit listet alle Zeiten auf, die die Testpersonen auf einer Unit 
verbracht hat. Dabei kann der Besuch einer Unit mehrfach auftreten. Folgende Spalten 
enthalten Informationen hierzu:

* `Start At`: Zeitstempel des Starts der Navigation in die Unit
* `Player Load Time`: Anzahl Millisekunden nach Start bis zu dem Zeitpunkt, an 
dem der Player "RUNNING" meldet
* `Stay Time`: Verweildauer bei dieser Unit in Milisekunden. Das Verweilen beginnt 
erst nach Laden des Players und der Unit-Daten und wird 
als beendet angesehen, wenn eine andere Unit angewählt wurde oder der Test terminiert. 
Achtung: Sollte der Controller ein PAUSE-Commando geben, läuft die Zeit weiter.
* `Was Paused`: (True/False) Der Controller hat zwischendurch ein PAUSE-Commando geben.
* `Lost Focus`: (True/False) Die Test hat einen Fokusverlust festgestellt, d. h. 
die Testperson hat im Browser das Test-Tab verlassen oder den Browser
* `Responses Some Time`: Zeit in Millisekunden nach Laden des Players und der 
Unitdaten bis der Player "Responses Progress: Some" meldet
* `Responses Complete Time`: Zeit in Millisekunden nach Laden des Players und der 
Unitdaten bis der Player "Responses Progress: Complete" meldet

### Tabelle Syscheck

```yaml
Dokumentstatus: Entwurf (Tobias Huste)
Stand: 27.03.2021
Prio: high
todo:
  - Von Martin prüfen lassen ob Tbl+Werte noch gültig sind.
```

In dieser Tabelle sind weitere eventuell interessante Daten einer Testsitzung 
aufgelistet:

| Spaltenbezeichnung | Bedeutung |
| :------------- | :---------- |
|ID|ID der Testsitzung wie in den anderen Tabellen|
|Start at|Beginn des ersten Ladens der Testinhalte nach Auswahl des Booklets durch die Testperson (Zeitstempel).|
|loadcomplete after|Dauer des Ladevorganges in Millisekunden|
|loadspeed|Ladegeschwindigkeit als Quotient aus Bookletgröße (aus der zusätzlich zugewiesenen txt-Datei) und Ladedauer. Wenn die Bookletgröße in Bytes und die Dauer in Millisekunden angegeben werden (wie hier aktuell im Testcenter), dann ist die Einheit des Wertes kBytes/sec|
|firstUnitRunning after|Zeit zwischen Start des Ladens der Testinhalte und Eintritt in die erste Unit. Achtung: In Abhängigkeit von Testhefteinstellungen kann die erste Unit angezeigt werden, bevor alle Testinhalte geladen wurden.|
|os|Betriebssystem (operating system)|
|browser|Name und Version|
|screen|Breite x Höhe in Pixels|

---

### Konfiguration über YAML-Datei

Eine YAML-Datei ist eine einfache Textdatei, in der über eine spezielle Syntax Informationen 
hinterlegt sind. Es können drei Konfigurationseinträge `bookletSizes`, `omitUnits`und `variables` definiert werden. 
Hier ein Beispiel:

```
bookletSizes:
  THETLK: 19138814
omitUnits:
- Ex_MC
- Ex_SA
- Ex_MM
- Ex_Audio
variables:
  EL639v2:
    EL639v201:
    - canvasElement10
    - canvasElement11
    - canvasElement12
    - canvasElement13
    EL639v202:
    - canvasElement14
    - canvasElement15
    - canvasElement16
    - canvasElement17
    __omit__:
    - canvasElement3
    - canvasElement4
    - pagesViewed
    - responsesGiven
  EL666:
    EL66601:
    - canvasElement18
    EL66602:
    - canvasElement19
    EL66604:
    - canvasElement20
    EL66605:
    - canvasElement21
    EL66606:
    - canvasElement22
    __omit__:
    - canvasElement17
    - canvasElement34
    - canvasElement51
    - canvasElement37
    - pagesViewed
    - responsesGiven
```

#### bookletSizes

Hier wird eine ID eines Testheftes erwartet, Doppelpunkt, und dahinter die Größe des Testheftes in Bytes.
Die Größe der Testhefte erhält man im IQB-Testcenter über die Admin-Funktion `Arbeitsbereich prüfen`. Bitte 
vor dem Übertragen jeweils die Punkte aus der Zahl entfernen. Mit Hilfe der Testheftgröße kann die 
Download-Geschwindigkeit berechnet werden (s. oben).

#### omitUnits

Die hier aufgeführten Units werden bei der Berichtstransformation ignoriert. Normalerweise sind den eigentlichen 
Testaufgaben Probe- bzw. Trainingsaufgaben vorgeschaltet, die der Einstellung der Lautstärke usw. dienen. Deren 
Ergebnisse interessieren üblicherweise nicht.

#### variables

Für jede Unit (Angabe der ID) werden neue Variablen definiert. Die darunter jeweils aufgeführten Bezeichner 
entsprechen IDs von Daten, die in den Csv zu finden sind. Hier gibt es die Fälle
* Umbenennen: Wenn nur eine einzige Csv-ID genannt ist, erhält die neue Variable deren Wert
* Transformation von Radiobutton-Gruppen: Wenn mehrere Csv-IDs aufgeführt sind geht der Transformator davon aus, dass 
es sich um Radiobuttons handelt, bei denen nur ein Wert true (also ausgewählt) ist. Dann wird der neuen Variable 
eine Zahl zugewiesen, die der Position der Csv-ID in der Liste entspricht. Eine 0 oder leer zeigt an, dass 
keine Option ausgewählt wurde.
* Ignorieren: Wenn das Schlüsselwort `__omit__` verwendet wird, dann ignoriert der Transformator die hier gelisteten 
IDs. Damit kann man z. B. Audioelemente oder Beispielitems entfernen, deren Wert nicht interessiert.

---

<!--++++++++++++++++++++++++++++++++++++++++++++++++++++++++forward+++++++++++++++++++++++++++++++++++++++++++++++++++++++++-->
<a href="https://github.com/iqb-berlin/iqb-berlin.github.io/wiki/2.4-Modi-der-Testdurchführung">
<img src="https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/Fw_Button_final.png" align="right">
</a>
</div>
<!--+++++++++++++++++++++++++++++++++++++++++++++++++++++++++backward++++++++++++++++++++++++++++++++++++++++++++++++++++++++-->
<a href="https://github.com/iqb-berlin/iqb-berlin.github.io/wiki/2.2-Vorbearbeitung-der-Testdateien">
<img src="https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/Bw_Button_final.png" align="left">
</a>
</div>
<!--+++++++++++++++++++++++++++++++++++++++++++++++++home+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++-->
<div align='center'>
<a href="https://github.com/iqb-berlin/iqb-berlin.github.io/wiki">
<img src="https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/Button_Home_final.png">
</a>
</div>