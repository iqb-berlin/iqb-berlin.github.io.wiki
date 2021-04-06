```yaml
Dokumentstatus: Löschkandidat
Stand: 6.4.2021
```
### Anmeldung am Testcenter

Wie dem Einführungskapiteln bereits zu entnehmen ist, besteht ein Technologiebasierter Test aus mehreren Dateien.
Jede dieser Dateien bietet spezifische Möglichkeiten den Test bzgl. Struktur und Ablauf zu beeinflussen. Um einen Test im **Testcenter** 
abspielen zu können oder Testdateien in das **Testcenter** zu laden, zu löschen, oder aus dem **Testcenter** herunterzuladen, 
bedarf es unterschiedlicher Anmeldearten. Dabei muss in zwei Gruppen unterschieden werden: 

* Testorganisator\*in
* Testperson

#### Testorganisator\*in

Der oder die Testorganisator\*in übernimmt die administrative Rolle einer Testdurchführung. Dazu gehört die Bearbeitung von Testdateien, 
das Laden und Löschen der Testbestandteile, die Benutzerverwaltung für die Probanden und das Festlegen der Testmodi, 
sprich wie der Test im **Testcenter** ablaufen soll. Testorganisator\*innen benötigen dafür einen Zugang zum **Testcenter**. 
Dieser Zugang kann nur von den Administrator\*innen des **Testcenters** angelegt werden.

  
Wer ist nun aber Administrator\*in des Testcenters?

Derzeitig werden die meisten Anwender\*innen auf das **Testcenter** zugreifen, welches die hausinternen IT-Strukturen 
(Server, Netzwerke) des IQB nutzt. Mit der weiteren Etablierung des Technologiebasierten Testens in den Bildungseinrichtungen, 
wird der Betrieb beider Systeme, sowohl **Teststudio** als auch **Testcenter**, zunehmend in den eigenen IT-Strukturen 
der jeweiligen Bildungseinrichtungen zum Einsatz kommen. Administrator\*innen des **Testcenter** und auch des **Teststudios** 
sind somit diejenigen, die für die IT-Strukturen in welcher die Systeme betrieben werden, verantwortlich sind. 

Sobald Sie die entsprechenden Zugangsdaten von administrativer Seite erhalten haben, können Sie
nach Aufruf einer entsprechenden Internetadresse in einem Webbrowser die Anmeldung am **Testcenter** vornehmen. 
Auch die einzugebende Internetadresse ist wiederum abhängig von der IT-Struktur in welcher das **Testcenter** betrieben wird. 
Möchten Sie das **Testcenter** in der IT-Strukur des IQB nutzen, ist folgende Adresse im Browser einzugeben: https://www.iqb-testcenter.de.<br>
Nach erfolgreicher Anmeldung können dann Daten geladen oder auch gelöscht werden.

#### Testperson

Die eigentliche Testdurchführung, oder auch ein Probelauf für Testorganisator\*innen, erfolgt mit separaten Zugangsdaten.
Testpersonen haben prinzipiell nicht die Möglichkeit auf administrative Bereiche des **Testcenters** zuzugreifen. 
Die Zugangsdaten für Testpersonen legen allein die Testorganisator\*innen fest. Dies erfolgt durch Anpassung einer bestimmten Datei, 
die Bestandteil eines jeden Tests ist. Diese Datei trägt den Namen: *Testtakers.xml*. In dieser können Zugangsdaten festgelegt 
und zusätzlich ein Modi gesetzt werden. Der Modi bestimmt den Testablauf, also ob es sich z.B. um einen finalen Test oder nur um einen 
Probedurchlauf handelt. Weitere Details zu den Modis entnehmen Sie bitte dem Kapitel: [Testcenter/Modi der Testdurchführung](https://github.com/iqb-berlin/iqb-berlin.github.io/wiki/2.5-Modi-der-Testdurchf%C3%BChrung).
Nach der Bearbeitung der *Testtakers.xml* bzgl. des angepassten Logins und Modis, können die Testdateien in das **Testcenter** geladen werden. 
Anschießend können die so angelegten Zugangsdaten bei einer Neuanmeldung im **Testcenter** eingegeben werden. Der Test wird dann entsprechend des gesetzten Modis abgespielt.


**Bsp.:**<br>
Nehmen wir an Sie als Organisator\*in wollen für den Schüler Jakob einen finalen Test vorbereiten. 
So ist in der *Texttakers.xml* des gewünschten Tests ein `Username` für Jakob, ein `pw` (Passwort) und der Modi wie der Test ablaufen soll,
auszuwählen und einzutragen. Nachdem der Test inklusive der *Testtakers.xml* in das **Testcenter** geladen wurde, 
kann Jakob sich mit diesen von Ihnen eingetragenen Zugangsdaten am **Testcenter** anmelden und seinen Test in der von Ihnen 
gewünschten Art und Weise durchlaufen.

Mehr zu diesem Thema erfahren Sie auch im Kapitel: 
[Testcenter / Vorbearbeitung Testdateien](https://github.com/iqb-berlin/iqb-berlin.github.io/wiki/2.3-Vorbearbeitung-der-Testdateien)

### Laden eines Tests

Nach der Anmeldung als Testorganisator\*in am **Testcenter** können die Testbestandteile geladen werden.
Auch die Löschung einzelner Datei und das Herunterladen ist möglich. Während des Hochladens in das **Testcenter** findet eine 
Plausibilitätsprüfung statt. Dabei wird überprüft ob die definierten Bestandteile in einer Datei während des Hochladens auch gefunden werden. 

Ein einfaches Beispiel: In der Booklet.xml werden die gewünschten Units deklariert. Laden Sie zuerst die Booklet.xml und erst anschließend
die Unit.xml wird eine Fehlermeldung generiert, weil die in der Booklet.xml deklarierten Units nicht gefunden werden. 

Um die Plausibilitätsprüfung beim Upload in das **Testcenter** zu bestehen, müssen die Dateien daher in der richtigen Reihenfolge geladen werden.
Des Weiteren ist vor dem Upload zu prüfen ob die IDs in den Dateien richtig geschrieben (Groß-/Kleinschreibung beachten!) bzw. die Dateien 
richtig benannt sind. In welcher Reihenfolge die Dateien zu laden sind, ist im nachfolgenden Bild zu erkennen. Außerdem ist die Abhängigkeit 
der IDs und der Dateinamen bzgl. der Definitionen ersichtlich.

![iqb online assessment applications with relations: testcenter](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/TC_FE_Upload_Ablauf_final.png)

---

<!--++++++++++++++++++++++++++++++++++++++++++++++++++++++++forward+++++++++++++++++++++++++++++++++++++++++++++++++++++++++-->
<a href="https://github.com/iqb-berlin/iqb-berlin.github.io/wiki/2.5-Player">
<img src="https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/Fw_Button_final.png" align="right">
</a>
</div>
<!--+++++++++++++++++++++++++++++++++++++++++++++++++++++++++backward++++++++++++++++++++++++++++++++++++++++++++++++++++++++-->
<a href="https://github.com/iqb-berlin/iqb-berlin.github.io/wiki/2.3-Portal-zur-Verwaltung">
<img src="https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/Bw_Button_final.png" align="left">
</a>
</div>
<!--+++++++++++++++++++++++++++++++++++++++++++++++++home+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++-->
<div align='center'>
<a href="https://github.com/iqb-berlin/iqb-berlin.github.io/wiki">
<img src="https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/Button_Home_final.png">
</a>
</div>

---