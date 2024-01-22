# Vorüberlegungen

## Ziel

Bei der technischen Vorbereitung einer Lernstandserhebung muss abgeschätzt werden, wieviele Schülerinnen und Schüler mit einer bestimmten Software-/Hardwarekonstellation ggf. verteilt über Tage oder Wochen den fraglichen Test absolvieren können. Diese Abschätzung führt dann in Folge zu Entscheidungen auf institutioneller (welche Abteilungen/Firmen müssen eingebunden werden?), finanzieller (Server kosten Geld!) und administrativen Ebene (wie groß kann/muss das Zeitfenster sein?). Es müssen Verträge geschlossen werden, Schulen frühzeitig informiert und Serversysteme installiert und konfiguriert werden.

Ein Lasttest muss also die Belastbarkeit einer Testcenter-Installation aus Sicht der Verantwortlichen einer Lernstandserhebung ermitteln. Da es keine Standard-Lernstandserhebung gibt, muss ein Lasttest stets konkret bezogen auf die Datenmenge eines bestimmten Leistungstests bzw. einer Befragung sein. Außerdem dienen Lasttests der Verbesserung der Programmierung, denn Performance und Stabilität sind Qualitätsmerkmale einer Software. Hier müssen dann verschiedene Szenarien vorgesehen werden.

## Beschreibung des Ladeverhaltens

Die kritische Phase bei einer Lernstandserhebung mit dem Testcenter ist das Laden der Testinhalte. Um Verzögerungen während des Testablaufens zu verhindern (dies würde die Vergleichbarkeit der Ergebnisse gefährden), müssen die Testinhalte (auch Bilder, Audio-/Videosequenzen) geladen werden, bevor der Testperson etwas präsentiert wird. Das Testcenter kann jedoch auch so konfiguriert werden, dass die ersten Seiten angezeigt werden können, nachdem der erste Block geladen wurde (lazy loading). Diese Ladestrategie muss jedoch mit Bedacht gewählt werden: Es muss genügend Zeit im ersten Block zugebracht werden, damit das Betreten des nächsten Blockes nicht verzögert wird.

Alle Testinhalte sollen also zu Beginn vom Server geladen werden. Vorher muss noch eine Anmeldung am Testsystem erfolgreich sein, damit das richtige Testheft zugewiesen wird und die Antworten der richtigen Person zugeordnet werden. Nach dem Ladevorgang präsentiert der Browser nacheinaner die Aufgaben, wobei die Antworten bzw. der Status der Bearbeitung sofort an den Server geschickt werden. Mit Blick auf den Lasttest stellt jedoch die Phase der Bearbeitung und des Speicherns der Antworten einen relativ geringen Anteil an der Belastung des Servers dar. Im Vergleich zum anfänglichen Laden sind das sehr kleine Datenpakete. Für einen Lasttest wird also die anfängliche Ladephase simuliert: Aufruf der Startseite, Eingeben der Login-Daten, Laden der Testinhalte.

Die Testinhalte bestehen aus mehreren Dateien. Technisch ist jedoch sichergestellt, dass pro Testperson nur eine Datei abgerufen wird - Inhalte werden also nacheinander und nicht parallel abgerufen. Dieses sequentielle Laden verhindert, dass wenige Testpersonen viele parallele Ladevorgänge auslösen und früh alles geladen haben, andere Testpersonen jedoch durch die Begrenzung der Netzverbindungen keine Ladevorgänge auslösen können und sehr lange auf die Testinhalte warten.

## Indikatoren

Die Serverkapazität wird zum Schluss über die Anzahl von Testpersonen ausgedrückt, die gleichzeitig einen Test starten und nach einer zumutbaren Wartezeit mit der Beantwortung beginnen können. Es gibt also zwei relevante und miteinander verbundene Indikatoren: **Anzahl Testpersonen und Ladezeit***. Je mehr Testpersonen einen Test starten, desto größer ist die Ladezeit. Das bedeutet praktisch, dass für mehrere Testpersonen-Szenarien (500, 1.000, 2.000 usw.) die Ladezeiten ermittelt werden und dann in der Gegenüberstellung bewertet wird, bei welcher Anzahl der Testpersonen die Ladezeit noch akzeptabel ist.

Ein Lasttest weist üblicherweise außerdem die **Fehlerrate** aus. Mit steigender Last erhöht sich der Anteil der gescheiterten Datei-Abrufe. Wenn der Server überlastet ist, lehnt er weitere Verbindungen ab. Die Programmierung des Testcenters versucht die Verbindungsaufnahme mehrfach (5 x, retry mit progressiver Verzögerung), und ein Fehler wird erst dann an die Testperson gemeldet, wenn alle Versuche fehlgeschlagen sind. Dann kann die Testperson ggf. nach einer Pause mit einem Neuladen der Webseite den Ladevorgang neu anstoßen. Als Fehler gilt hier, wenn die 5 Ladeversuche gescheitert sind und also die Testperson eine Fehlermeldung bekommt.

Nach der Ermittlung der Werte für viele Testpersonen werden diese dann über den Median zu einem Wert zusammengefasst. Der Median eignet sich besser als der Mittelwert, weil die Wirkung extremer Messwerte (Ausreißer) abgeschwächt wird.

## Warum reicht nicht ein Standard-Test für Webserver?

Man könnte annehmen, dass es sich beim IQB-Testcenter um eine Webseite handelt und einen üblichen Lasttest beauftragen. Auch hier wird berichtet, wieviele Personen gleichzeitig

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

