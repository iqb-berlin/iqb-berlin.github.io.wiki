```yaml
Dokumentstatus: Review (T.Huste)
Stand: 6.4.2021
```

Das IQB-Testcenter ist eine Web-Anwendung für die Durchführung von Kompetenztests oder Befragungen. 
Nach der Installation auf einem Webserver wählt man diesen Server über seine Adresse an, d. h. man schreibt 
dessen Internet-Adresse in die Adresszeile eines Internet-Browsers. Dadurch werden die Programmierungen geladen 
und man sieht ein Formular zum Anmelden. Alle Daten für einen Test sind vorher auf dem Server zu speichern. 
Das kann über ein integriertes Verwaltungsportal erfolgen oder über andere Webanwendungen, die auf den Server zugreifen.

Eine grobe Einführung in das Testcenter geben auch die nachfolgenden Verlinkungen.                        
Das IQB bietet folgende Video-Präsentationen bzgl. des Testcenters an:

* [Einführung in das IQB-Testcenter](https://box.hu-berlin.de/f/a8f7aea9c751493c8d35/)
* [Diskussion der Optionen Testcenter-Einsatz oder Implementation der Verona-Schnittstelle](https://box.hu-berlin.de/f/d23af87168fa4e9f9bb0/)

Des Weiteren besteht das folgende Forum: [Testcenter-Forum](https://github.com/iqb-berlin/testcenter-frontend/discussions)<br> 
Hier finden Sie häufig gestellte Fragen und Antworten sowie Berichte über Einsätze des IQB-Testcenters.

**Installation**

Das IQB hat alle Programmierungen unter einer Open Source veröffentlicht und erleichtert die Installation durch ein sog. 
Docker-Setup. Für die Installation muss man einen Server bereitstellen (Linux oder Windows), und dieser Server muss dann über 
eine Internet-Adresse erreichbar sein. Die Installation sollte erfahrenes IT-Fachpersonal durchführen. 
Die Dokumentation hierzu setzt Wissen vor allem zur Virtualisierungssoftware Docker voraus. 
Es ist weiterhin Wissen zu Datensicherheit nötig, denn sobald ein Server öffentlich verfügbar ist, müssen Maßnahmen 
gegen Angriffe durch Schadsoftware ergriffen werden. Das IQB ist bemüht, die Installationspakete gut abzusichern, 
übernimmt aber im Schadensfall keine Verantwortung.

**Verwaltung der Tests**

Nach der Installation ist zunächst ein Standard-Konto für die Verwaltung von Tests angelegt. 
Außerdem ist ein Arbeitsbereich angelegt mit einem Beispieltest. Als erste Schritte sind über ein Verwaltungsportal die Testinhalte 
(Aufgaben, Testabläufe usw., z. B. als XML-Dateien) in das Testcenter zu laden. Nach der Durchführung des Tests kann man über 
dieses Verwaltungsportal die Ergebnisse herunterladen (Csv-Dateien). Die Texte dieses Wikis sind vor allem für Personen gedacht, 
die diese Verwaltungsaufgaben ausführen.

Man kann eine Installation des IQB-Testcenters weitgehend anpassen. Begrüßungsnachrichten, Logo auf der Startseite und selbst der Name 
kann an eigene Wünsche angepasst werden.

**Durchführung von Tests oder Befragungen**

Durch Anwählen der Internet-Adresse des Testcenter-Servers erhält man ein Anmeldeformular. 
Eine Testperson muss über Zugangsdaten verfügen, und es startet dann das für diese Person vorbereitete Testheft 
(d. h. die Abfolge von Aufgaben bzw. Fragen). Folgende besonderen Funktionen sind im IQB-Testcenter derzeit umgesetzt:

* Verschiedene Varianten der Anmeldung: Anmeldung über einen Link, zweistufige Anmeldung zur Vereinfachung der Durchführung, 
spezieller Modus für das Ausprobieren eines Tests (Review) usw.
* Mehrere Testhefte: Eine Testperson kann auch mehrere Testhefte nacheinander bearbeiten mit denselben Anmeldedaten
* zeitliche Beschränkung von Testteilen: Für eine bestimmte Anzahl Aufgaben steht der Testperson eine begrenzte Zeit zur Verfügung
* Fortsetzung erst mit Freigabewort: Die Testdurchführung z. B. in einer Klasse kann synchronisiert werden, indem die Testleitung 
ein Wort ansagt, mit dem dann der Test fortgesetzt werden kann
* Fortsetzung erst nach vollständiger Anzeige: Um zu vermeiden, dass Teile einer Aufgabe übersehen werden, 
kann das Weiterblättern solange unterbunden werden, bis alle Audio-Sequenzen abgespielt wurden und alle Seiten vollständig angezeigt wurden
* Fortsetzung erst nach vollständiger Beantwortung
* sofortige Speicherung: Alle Antworten werden sofort zum Testcenter-Server gesendet; 
nach Abbruch oder Absturz eines Computers oder des Browsers kann daher der vorherige Stand wiederhergestellt werden

Es können mehrere Tests oder Befragungen gleichzeitig laufen.

**System-Check**

Da die Programmierungen des Testcenters online in einem Browser ablaufen, ist keine vorherige Installation von Software auf einem Computer nötig, 
mit dem der Test oder die Befragung durchgeführt werden soll. Es ist nur ein Internet-Zugriff und ein Browser nötig. Allerdings kann man bei der 
enormen Vielfalt der Hardware (Tablet, Smartphone usw.) und Software (Apple, Linux, Android usw.) nicht garantieren, dass ein Test oder eine 
Befragung so wie beabsichtigt funktioniert. Je nach Anforderung an den Test wird das auch nicht sinnvoll sein, z. B. wenn eine Mindestbreite 
für den Bildschirm erforderlich ist.

Das IQB bemüht sich, hier eine möglichst breite Palette an Systemen abzudecken. 
Wenn man jedoch erfahren möchte, ob die Zielsysteme geeignet sind, kann man im IQB-Testcenter einen System-Check konfigurieren. 
Dann können z. B. die verantwortlichen Lehrkräfte in der Vorbereitungsphase im Testcenter einen auf die speziellen Anforderungen des 
Tests abgestimmten Check durchführen. Auch die Internetverbindung kann hierüber bewertet werden.

**Testleitungskonsole**

Soll ein Test für eine bestimmte Personengruppe (z. B. Klasse) gleichzeitig stattfinden, kann ein Monitor dafür eingerichtet werden. 
Die Testleitung kann dann für jede Testperson den Fortschritt beobachten, ggf. das Weiterblättern erzwingen, Personen ausschließen oder eine 
Sperre wieder aufheben.

<!--++++++++++++++++++++++++++++++++++++++++++++++forward+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++-->
<a href="https://github.com/iqb-berlin/iqb-berlin.github.io/wiki/2.1-Daten-und-Prozesse">
<img src="https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/Fw_Button_final.png" align="right">
</a>
</div>
<!--+++++++++++++++++++++++++++++++++++++++++++++++++home+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++-->
<div align='center'>
<a href="https://github.com/iqb-berlin/iqb-berlin.github.io/wiki">
<img src="https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/Button_Home_final.png">
</a>
</div>

---