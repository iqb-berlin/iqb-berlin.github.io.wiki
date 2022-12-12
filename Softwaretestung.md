## Einführung

Softwaretestungen stellen zu einem gewissen Grad sicher, dass Anwendungen ihren Anforderungen entsprechend funktionieren. Das IQB testet die Anwendungen ausführlich bevor diese veröffentlich werden und stellt damit sicher, dass die Anwendungen die gewünschten Funktionen fehlerfrei ausfweisen. Da es sich um komplexe Gebilde handelt, die noch dazu in komplexe Infrastrukturen (Server/Client, Netzwerk etc.) eingebettet werden, sind Fehler allerdings nie völlig auszuschließen. Für Studiendurchführungen mittels der Anwendung **Testcenter** werden im Vorfeld spezifische Testdateien von den Verantwortlichen produziert. Hier genannt seien einmal bswp. die Booklet- und Testtaker-XML. Diese Testdateien können unterschiedlichst strukturiert und mit vielen Parametern versehen sein. Zusätzlich steht mittlerweile eine breite Palette an Aufgabenelementen mittels Editor zur Verfügung.  Dies alles erhöht noch einmal die Komplexität und damit auch die Fehleranfälligkeit der Anwendung. Um die Wahrscheinlichkeit eines fehlerhaften Zustandes während einer Studiendurchführung zu veringern, wird daher empfohlen die Anwendung entsprechenden Testungen zu unterziehen. Da solche Testungen eine gewisse Zeit in Anspruch nehmen, sollten diese weit im Vorfeld einer Studiendurchführungen geplant und ausgeführt werden.

Wie kann nun eine solche Testung entworfen und organisiert werden?<br>
Im Vorfeld sollten sich die Testverantwortlichen die Frage stellen, mittels welcher Testszenarien, sie die Wahrscheinlichkeit eines Fehlerzustandes während der Studiendruchführung, verringern können. Hierfür könnte sich die Testleitung bspw. die folgenden Fragen stellen:

* Können sich stichprobeweise, die in der **Testtaker-XML** angelegten Testpersonen, am **Testcenter** annmelden?
* Können die angelegten Booklets gestartet werden?
* Werden die vorgesehenen Aufgaben in festgelegter Reihenfolge dargestellt?
* Funktioniert das Blättern zwischen den Aufgaben auf die gewünschte Weise?
* Sind vorgesehene Bezeichner und Schaltflächen vorhanden?
* Darf erst zur nächsten Aufgabe geblättert werden, wenn Pflichfelder zuvor ausgefüllt wurden?
* Wenn Zeitbeschränkungen eingerichtet sind, sind diese während der Testung aktiv und funktional?
* Weisen Aufgabenelemente die gewünschten Funktionen auf, sprich können diese wie vorgesehen bedient werden?
* Werden die gegebenen Antworten auch korrekt gespeichert?

Anhand der gestellten Fragen enstehen weitere, darauf aufbauende, Fragen:

* Welche Testdaten werden benötigt?
* Auf welchen Endgeräten und mit welchen Browsern, soll die Studie durchgeführt werden?
* In welchem Stadium der Studienplanung können Testdaten repräsentativ eingesetzt werden?
* Mit welcher Version der Anwendung soll die Studie durchgeführt werden und steht diese zum Testzeitpunkt in der eigenen IT-Infrastruktur zur Verfügung?

Der Fragenkatalog könnte hier immer weiter fortgeführt werden. Erschwerend hinzukommen würde an dieser Stelle nun auch noch die Tatsache, dass eine Studie selten nur auf einem Endgerät mit nur einem Browser zum Einsatz kommt. Einige Testungen müssen also auch noch auf verschiedenen Endgeräten und Browsern durchgeführt werden. Es wird schnell ersichtlich, dass eine solche Testung durchaus komplex werden kann. Es ist daher entscheidend im Vorfeld eine gute Planung der Testung vorzunehmen und Prioritäten zu setzen. Es muss nicht alles getestet werden. Mit einer Testung können nicht alle Fehler gefunden werden, aber immerhin einige. Das **IQB** kann an dieser Stelle durch eigens gemachte Erfahrungen während interner Testentwürfe unterstützend tätig sein. Hier bestehen einerseits Erfahrungen in der **automatisierten**, als auch in der **manuellen** Testung. 

Es stellt sich nun also eine weitere Frage: Wie wollen Sie testen? Automatisiert oder manuell?<br>
Es kann keine pauschale Empfehlung gegeben werden, ob manuell oder automatisiert getestet werden sollte. Dies hängt einfach von zuviele Faktoren ab und muss individuell entschieden werden. Beides hat seine Vor- und Nachteile. Nachfolgend wird eine kurze Gegenüberstellung aufgezeigt, die Ihnen vielleicht hilft hinsichtlicht dieser Frage eine Entscheidung zu treffen.

**Manuelles vs. automatisiertes Testen** <br>
Sollen Studien nur einmal durchgeführt werden, sind manuelle Testungen günstig, da zwar die Ausführungzeit etwas länger dauert, dafür aber der Testentwurf weniger zeitaufwändig ist. Meist reicht hierfür schon ein entsprechendes Handlungsskript, um die Testung durchzuführen. Bei der manuellen Testung werden eventuell Fehler erkannt, die bei einer automatisierten Testungen nicht erkannt werden würden. Dies ist schlicht dem Umstand geschuldet, dass die Tester\*innen immer das Ganze im Blick haben und individuell mit der Software umgehen, währenddessen ein Automatismus nur das im Blick hat, was bei der Testerstellung festgelegt wurde. Manuelle Testungen sind in ihrer Pflege weniger aufwändig, bei Änderungen müssen nur die entsprechenden Handlungsskripte und die Testdaten angepasst werden. In automatisierten Testungen müssen bei Änderungen hingegen entsprechende Variablen, eventuell auch Versionen und andere techn. nicht ganz triviale Abläufe angepasst werden. Automatisierte Testung spielen ihre Vorteile erst aus, wenn bspw. wechselnde Studien mehrfach durchgeführt werden sollen. Sind solche Testungen einmal mit den entsprechenden Testdaten im Verbund entworfen, können sie schnell und wiederholgenau durchgeführt werden. Ein weiterer Vorteil der automatisierten Testung ist die Speicherung von Auswertungen. So ist es bspw. möglich Auswertungen miteinander zu vergleichen und Schwachstellen der Studie aufzudecken.

Haben Sie sich für das **automatisierte Testen** entschieden, können wir Ihnen nachfolgende Hilfsmittel vorstellen, die Sie für den Testentwurf und zur Testdurchführung nutzen können. Diese Hilfsmittel sind bzgl. folgender Kriterien ausgewählt:

* kostenlos (open source)
* weit verbreitete Dokumentation und entsprechende Foren sind vorhanden
* sowohl rein grafische, als auch programmierbare Testentwürfe möglich
```yaml
Dokumentstatus: Review (THuste)
Stand: 12.12.2022
todo: - In Bearbeitung
      
```
