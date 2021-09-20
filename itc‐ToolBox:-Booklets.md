Die Windows-Software **itc-Toolbox** konvertiert Excelinhalte in das für die `Booklet.xml` benötigte Format. 
Das Tool steht zur freien Verfügung und kann über folgenden Link heruntergeladen werden:
https://www.iqb.hu-berlin.de/institut/ab/it/itc-ToolBox

Vorteil dieser Methode: Sie müssen nicht direkt in der `Booklet.xml` arbeiten, sondern können die Werte dieser Datei mittels Excel beinflussen. 
Dies erhöht für einige Anwender\*innen die Übersichtlichkeit, eventuell verlangt es aber entsprechende Nachkontrollen der Testdatei.

Damit **itc-Toolbox** Excelinhalte entsprechend konvertieren kann, muss die Exceldatei über ein entsprechendes Format verfügen.
Eine Vorlage können Sie hier herunterladen: [Excel-Vorlage für die ITC-Toolbox](https://github.com/iqb-berlin/itc-toolbox/blob/master/Booklet-Template.xlsx)<br>

**Beachten Sie bitte:** Änderungen an Tabellenkopfbezeichner und Spalten, können ein ordnungsgemäßes Einlesen der Excelinhalte durch **itc-Toolbox** verhindern! Betrachten Sie dazu das nachfolgende Bild. In diesem sind Spalten, Zellen und Blattbezeichner farblich gekennzeichnet. Die Farben haben die folgende Bedeutung:<br>

* **rot:** Diese Spalten dürfen nicht gelöscht werden!
* **gelb:** Die textuellen Inhalte dürfen nicht verändert werden!
* **blau:** Die textuellen Inhalte können geändert werden. **itc-Toolbox** findet die entsprechenden für die XML-Dateien benötigten Inhalte. Um die Excel-Dateien einheitlich zu halten, wird jedoch von einer Unbenennung abgeraten. 

![Wichtiges zum Editieren der Excel-Vorlage](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/TC_FE_ToolBox_ExcelEdit_final.png)

Nach der Installation und dem Start der **itc-Toolbox** können Sie zwischen verschiedenen Optionen wählen:

* Booklet-Xlsx
* Login-Xlsx
* SysCheck csv- > xlsx
* Antworten und Logs csv -> xlsx

Hier interessiert uns vor allem der Punkt: *Booklet-XLSX*.

**Erzeugen / Bearbeiten der Booklet.xml**

Nach Auswahl des ersten Punktes: *Booklet-XLSX* muss der Speicherort der entsprechende Excel-Datei angegeben werden.
**itc-Toolbox** überprüft anschließend die Struktur der Excel-Datei und versucht die dort angegebenen Zusatzinformationen auf den anderen
Excel Blattseiten zu finden. Können Bezeichner nicht gefunden oder zugeordnet werden, werden entsprechende Fehlermeldung generiert.
Wurden alle Bezeichner gefunden und konnten entsprechend zugeordnet werden, erscheint eine Meldung über die erfolgreiche Erzeugung
einer `Booklet.xml`. Die `Booklet.xml` wird dann im selben Verzeichnis gespeichert in dem sich auch die Excel-Datei, die als Vorlage diente, 
befindet.

Um die Inhalte und Strukturen dieser Vorlage besser zu verstehen, betrachten Sie bitte die nachfolgenden Abbildungen. Diese gehen näher 
auf die Strukturen der Excel-Inhalte und den Auswirkungen auf die so generierte `Booklet.xml` ein. Achten Sie auch die farbliche Hervorhebung 
in Bild und Code.

![iqb online assessment applications with relations: testcenter](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/TC_FE_ToolBox_Excel_final.png)

Auf der Grundlage dieser im obigen Bild dargestellten Excel-Datei und deren Inhalten wird die folgende `Booklet.xml` erzeugt:

![iqb online assessment applications with relations: testcenter](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/TC_FE_ToolBox_BookletXml_final.png)