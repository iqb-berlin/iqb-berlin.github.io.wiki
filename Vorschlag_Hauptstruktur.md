Das Institut zur Qualitätsentwicklung im Bildungswesen nutzt GitHub für die Veröffentlichung von Programmcode. Zusätzlich pflegen wir hier Dokumentationen zu diesen Programmierungen, die es Interessierten erleichtern, mit diesen Anwendungen zu arbeiten und diese zu installieren und anzupassen. Außerdem geben wir an vielen Stellen die Möglichkeit, mit uns in den Dialog zu treten.

Diese Seite bietet einen groben Überblick über das Angebot. Mit einem Klick auf die Links begeben Sie sich in Wikis, Code-Repositorien und Foren oder zu einer Videopräsentation zum jeweiligen Thema.

| :----: | :----: | :----: | :----: | | Computerbasiertes Testen | Metadaten-Kataloge | R-Programmierungen zur Datenanalyse | Übergreifende Programmierungen/ Spezifikationen |
Computerbasiertes Testen
Verstehen und Anwenden

    Einführung: Dieses Wiki gibt einen Überblick über das Instrumentarium zum Online-Testen am IQB. Hier finden sich zahlreiche Verweise auf andere Quellen bzw. zu den Wiki-Seiten der jeweiligen Anwendungen.
    IQB-Testcenter: Diese Webanwendung wird zur Durchführung von Befragungen oder Kompetenztests benutzt.
        Wiki zum IQB-Testcenter: Diese Wiki-Seiten beschreiben im Detail die Bedienung und die Möglichkeiten der Konfiguration dieser Web-Anwendung.
        Testcenter-Forum: Hier finden Sie häufig gestellte Fragen mit Antworten sowie Berichte über Einsätze des IQB-Testcenters.
        itc-Toolbox: Windows-Desktop-Anwendung zur Unterstützung der Nutzung des IQB-Testcenters (vb.net). Man erhält Unterstützung bei der Erstellung von Steuerdateien (Logins, Testheft-Xml) und bei der Aufbereitung der Ergebnisse.
        IQB-Daten-Spezifikationen: Spezifikationen zu den Datenformaten "iqb-scripted" und "iqb-key-value"
    IQB-Teststudio-Lite: Mit dieser Webanwendung erstellt man Aufgaben für die Befragungen bzw. Kompetenztests.
        Wiki zum IQB-Teststudio: Diese Wiki-Seiten beschreiben im Detail die Bedienung und die Möglichkeiten der Konfiguration dieser Web-Anwendung.

Programmieren und Installieren

    IQB-Testcenter:
        Programmcode: Frontend (Angular), Backend (php), Server für Testleitungskonsole (node.js), Docker-Setup
        Installation (Video-Präsentationen auf HU-Box): Einführung in die Architektur, Optionen der Einbindung
    IQB-Teststudio-Lite: Frontend (Angular), Backend (php), Docker-Setup
    itc-Toolbox: Windows-Desktop-Anwendung zur Unterstützung der Nutzung des IQB-Testcenters (vb.net)
    Verona-Player-Testbed: IQB-Anwendung zum schnellen Testen eines Verona-Players bzw. dessen Unit-Definitionen
    IQB-Verona-Player: abi, dan, simple
    IQB-Daten-Spezifikationen: Ergänzende Spezifikationen zu Datenformaten rund um Verona

Konzipieren: Verona-Interfaces

    Video-Präsentationen: Einführung, Player-Modell, Player-API
    Player-Spezifikation
    Editor-Spezifikation
    IQB-Daten-Spezifikationen: Ergänzende Spezifikationen zu Datenformaten rund um Verona

Metadaten-Kataloge

    Spezifikation und Erläuterung
    Aktive Kataloge: Kernkatalog, Copyright-Datenbank, Forschungsdaten
    Kataloge Entwurfsstadium: Bildungsstandards
    vb-metadata: vb.Net-Module zum Auslesen eines Metadatenkatalogs sowie Komponenten zur Darstellung und Änderung von Metadaten in einer Windows-Desktop-Anwendung; außerdem IQB-MD-CatAdmin Windows-Anwendung zum Lesen und Speichern eines Kataloges

R-Programmierungen zur Datenanalyse (GitHub, CRAN)

    eatPrep: Aufbereitung von Datensätzen (Einlesen, Plausibilitätsprüfungen, Zusammenführen von Datensätzen, Missingbehandlung, Rekodieren, Aggregieren, Scoren und Schreiben von gelabelten SPSS-Datensätzen) unter Verwendung von in der IQB-Datenbank hinterlegten Informationen zu den Items und zum Testdesign.
    eatModel: Dient als Interface für die Software ConQuest. Die benötigten Steuerdateien (Skript, Labels, Datensatz im "fixed width"-Format) werden automatisch erzeugt und ConQuest über die Kommandozeile aufgerufen. Die Ergebnisdateien (Showfile, WLEs, PVs, etc.) können wieder nach R importiert und weiterverarbeitet werden. Neuere Versionen von eatModel erlauben auch die Einbindung des R-Pakets tam sowie Parallelisierung.
    eatRep: Berechnet Mittelwerte, Standardabweichungen, Varianzen, Häufigkeitstabellen, Perzentile und lineare (logistische) Regressionen sowie Trends für alle diese Analysen in geclusterten Mehrebenenstrukturen mit imputierten Daten. Das Paket implementiert einen Teil der Funktionsweise der Computersoftware WesVar in R und ist im Wesentlichen für die IQB-Bildungstrendstudien relevant.
    eatGADS: Erlaubt Import und Datenaufbereitungen von SPSS Datensätzen in R. Erzeugt den Gesamtanalysedatensatz (GADS) für IQB-Bildungstrendstudien als SQLite3-Datenbank. Teile des Datensatzes können mithilfe des Pakets dann in R geladen werden. Erlaubt außerdem den Export von SPSS Dateien in und aus R.
    eatTools: verschiedene Hilfsfunktionen, die unter anderem auch von den Paketen eatPrep, eatModel und eatRep benötigt werden.
    eatAnalysis: verschiedene nützliche Hilfsfunktionen, wie zum Speichern von Excel-Datein, Speichern von Analyse-Ergebnissen von lm4 und Simulieren von IRT-Responses
    eatATA: automatisierte Blockbesetzung/automatisierte Testhefterstellung
    eatFDZ: automatisierte Anonymisierung von Datensätzen; Abgleich von pdf-Dokumenten (z. B. Skalenhandbüchern) und Datensätzen

Übergreifende Programmierungen / Spezifikationen

    IQB-Components: Angular-Komponenten zur Verwendung in Web-Anwendungen
    IQB-Dev-Components: Sammlung von Scripten zur Unterstützung der Programmierung bzw. des Deployments von Web-Anwendungen
    eslint-config: TypeScript/JavaScript Syntax-Regeln (linting)
    distpacker: Script zum Packen von Html-, Css- und JavaScript-Dateien zu einer Html-Datei
    vb-lib: Sammlung verschiedener Module zur Programmierung von Windows-Desktop-Anwendungen (vb.Net-Code); diese Module sind auf nuget.org als Package veröffentlicht
    Version-Compare: Kleines Tool (Windows legacy)

Repositories alphabetisch:

{% for repository in site.github.public_repositories %}{% if repository.archived == false %}

    [{{ repository.name }}]({{ repository.html_url }}) {% endif %}{% endfor %}
