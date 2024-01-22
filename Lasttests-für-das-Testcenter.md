# Ziel

Bei der technischen Vorbereitung einer Lernstandserhebung muss abgeschätzt werden, wieviele Schülerinnen und Schüler mit einer bestimmten Software-/Hardwarekonstellation in welchem Zeitraum den fraglichen Test absolvieren können. Diese Abschätzung führt dann in Folge zu Entscheidungen auf institutioneller (welche Abteilungen/Firmen müssen eingebunden werden?), finanzieller (Server kosten Geld!) und administrativen Ebene (wo groß kann/muss das Zeitfenster sein?). Es müssen Verträge geschlossen werden, Schulen frühzeitig informaiert  und besteht eine der Schlüsselfragen darin eingesetzt werden soll, muss 

Ein Lasttest muss valide die Belastbarkeit einer Testcenter-Installation ermitteln, um 

* Diejenigen, die unser System einsetzen wollen, benötigen bei der Entscheidung für die (server-)systemseitige Konfiguration bzw. Ausstattung eine Abschätzung, wieviele Testpersonen bewältigt werden können. Ohne Lasttest wäre das reine Spekulation.
* Die Belastbarkeit ist eine der Schlüsseleigenschaften bei der technischen Vorbereitung von Vergleichstests. Die Länder fragen kaum nach speziellen Features, sondern nur, ob eine bestimmte Anzahl von Testpersonen mit einer solchen Testcenter-Installation abgedeckt werden kann. Leider wird dann meist die Gesamtpopulation genommen, also z. B. in Schleswig Holstein 20.000, in NRW 300.000 Schülerinnen und Schüler eines Jahrganges.
    Es bietet sich die Möglichkeit, das Lastverhalten weiter zu verbessern. Vermutete Verbesserungen reichen nicht, sondern man muss belastbare Indikatoren haben.
    Unbeabsichtigt könnte ein Release das Lastverhalten negativ beeinflussen. Das muss man feststellen können.

Architektur
Server: Angreifer

Wir legen auf einen dauerhaft verfügbaren Server eine Programmierung, die die Belastungstests durchführt. Dieser Server ist nicht selbst der Engpass, d. h. er ist so ausgestattet, dass er stets eine höhere Last erzeugen könnte. Hier sollte man durchaus träumen.

    Auf dem OpenStack der HU kann ein solcher virtueller Server aufgesetzt werden.
    Es sollte dieser Server gepflegt werden (Updates usw.). Nach einem Update sollte ein Referenz-Lasttest neu gefahren werden, um eventuelle Auswirkungen des System-Updates auf den Lasttests festzustellen.
    Es können auf diesem Server auch andere Dienste bzw. Webanwendungen betrieben werden. Vor einem Lasttest sollten aber solche Fremdnutzungen soweit deaktiviert werden, dass sie keinen Einfluss auf den Lasttest haben.
    Es sollte möglichst dieselbe Maschine bleiben für die Lasttests (RAM, CPU-Anzahl usw.). Sollte ein Wechsel nötig sein, muss die neue Maschine erst über Referenz-Lasttest(s) kalibriert werden.
    Konfiguration: 8 Kerne, 8 GB RAM

Programmierung

    Die Programmierung ist veröffentlicht unter MIT.
    Die API des Testcenters kann sich ändern. Daher müssen Versionen (Releases) geführt werden, die eine schnelle passgenaue Installation ermöglichen.
    Der Start eines Lasttests kann zunächst über die Konsole erfolgen (bash o. ä.). Später (wenn der Schmerz zu groß wird) kann man auch über bequemeren Aufruf nachdenken.
    Konfiguration und Ergebnisspeicherung können simpel bleiben.

Server: Opfer

    Der angegriffene Server muss ebenfalls konstant bleiben in seinen Systemparametern.
    Fremdnutzung ist erlaubt, aber für ein Lasttest muss alles Fremde gestoppt werden.
    Ein Lasttest wird stets mit demselben Content und Stand der Datenbank durchgeführt. D. h. vor einem Test ist der Angegriffene neu aufzusetzen einschl. Content.

Alte Lasttests müssen ggf. neu gefahren werden, wenn sich Rahmenparameter ändern:

    Inhalte können sich strukturell ändern, die zu einer geänderten Ladestrategie führen.
    Die Inhalte der Datenbank, die eigentlich nicht den Lasttest direkt beeinflussen, könnten sich ändern. Beispielsweise haben wir gelernt, dass es wichtig ist, dass die Datenbank viele weitere Logins enthalten muss, um dem real world-Szenario näher zu kommen.
    Betriebssysteme und Virtualisierungslösungen entwickeln sich weiter.

Durchführung
Szenarien

Es werden nur zwei Parameter der Testung variiert:

    gleichzeitige Anzahl der Testpersonen: 100, 1.000, 2.000, 5.000, 10.000, 20.000; hierbei erfolgt real eine Streckung der Login-Anfragen: maximal 100 Anmeldungen pro Sekunde (sonst wird ein Angriffszenario simuliert)
    Gesamtgröße des Content: klein (Simple-Player), mittel (?), groß (entspr. BW-Testung Englisch)
    ein Lasttest-Zyklus wird fünfmal wiederholt. Zwischen den Zyklen liegt eine Pause von 15 min.

Es ergeben sich also 6 x 3 Lasttests, je 5 x ausgeführt.

Die Serverausstattung wird bewusst nicht variiert, um den Aufwand für einen Lasttest nicht zu hoch zu schrauben. Sollten Wege gefunden werden, wie das einfach simuliert werden könnte (z. B. Docker anweisen, nur eine bestimmte Ressourcenausstattung zu nutzen), könnte das in Tests einfließen. Allerdings sind sowieso punktuell spezielle Testläufe empfehlenswert, um Schwachstellen oder kritische Ausstattungsmerkmale zu identifizieren.
Spezifikation

    in der Datenbank sind 20.000 "RUN-HOT-RETURN"-Logins angelegt; diese sind "virgin", wurden also noch nie gestartet
    der Lasttest nutzt jeden Login nur einmal, die Reihenfolge ist zufällig
    es wird nur die anfängliche Ladephase nachgebildet, danach wird der Test beendet
        Login, Ermittlung der möglichen Testhefte
        Laden der Spezifikation des ersten Testheftes
        Sequentielles Laden aller Testinhalte
    ein Request wird fünfmal versucht, ehe er als gescheitert angesehen wird (retry)

Ermittelte Kenngrößen

Die Indikatoren werden pro eines der 18 Lasttest-Szenarios ermittelt. Es werden Durchschnittswerte für alle Zyklen gebildet.

    Dauer des Ladevorganges: kürzester, längster, Median
    Gescheiterte Requests: Anteil % an Gesamtrequests, aufgeschlüsselt nach http-Error

Arbeitsplan
Nächste Schritte

    die vorhandenen Versionen 13 und 14 testen; daran die Nützlichkeit der Indikatoren bewerten
    Version 15 testen
    vorhandene Daten aufbereiten, Handreichung erarbeiten für Serverplanung für Tests
    Verfahren etablieren, vor jeder Freigabe (Release) einen Lasttest durchzuführen, um eventuelle negative Effekte auf das Lastverhalten auszuschließen (Einweisung, Doku, Absprachen).
    Diskussion des Verfahrens mit secuvera

Ausbaustufen

    Automatisierung
    Einbeziehung von Last-Informationen des angegriffenen Systems (Docker stats o. ä.)
    flexible Parameter angegriffenes System und Testinhalte: Dann könnte ein Land uns bitten, die Kapazität eines bestimmten Servers für einen bestimmten Test zu ermitteln.

