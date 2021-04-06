```yaml
Dokumentstatus: Standby
Stand: 6.4.2021
```
In Deutschland gibt es für internationale (z. B. PISA) und einheitliche nationale 
Erhebungen (z. B. Bildungstrend) jeweils zentrale Einrichtungen oder Firmen zur 
Durchführung. Da für die Bildungspolitik aber jedes Bundesland einzeln zuständig ist, 
werden Kompetenzerhebungen oft in Länderregie durchgeführt. Entsprechend ist die 
Vielfalt an Anforderungen an ein technisches System zum computerbasierten Testen.    

Erhebungen zum Bildungsmonitoring erfordern nicht nur die eigentliche 
Computeranwendung zur unmittelbaren Durchführung des Tests, sondern auch komplexe Portale 
zur Vorbereitung (Eingabe der Daten der Testgruppen bzw. -personen, Festlegungen zum 
Inhalt und Ablauf der Tests) und zur Auswertung (anschauliche Präsentation der 
Ergebnisse, Anregungen zur Interpretation und zur Weiterarbeit). Die erhebliche Vielfalt 
und Komplexität der Anwendungen führt dazu, dass es keine einheitliche Software geben 
kann, die von allen genutzt wird. Statt dessen entwickeln die Länder gemeinsam eine 
offene und schrittweise wachsende Landschaft von Software-Modulen, die über 
wohldefinierte Schnittstellen durch alle Beteiligten genutzt werden können.

Lernstandserhebungen in den Ländern gibt es papierbasiert seit 2003. Diese 
Vergleichsarbeiten werden mit der Abkürzung VERA bezeichnet. Aus der Verbindung mit 
"Online" wurde dann die Bezeichnung "Verona" für VERA Online. Die nötigen Schnittstellen 
(engl. Interfaces) sind in diesem Dokumenten- bzw. Codeverwaltungssystem GitHub 
beschrieben.

Da die Testsysteme eine Anpassung erfahren müssten, wenn Aufgabenformate geändert werden, kommt ein Player mit einer definierten Schnittstelle zum Einsatz. Der zu verwendende Player wird in der jeweiligen Unit definiert und mit der Unit geladen. Dieser spielt dann die in der Unit definierten Aufgabenformate ab. Die dazu gehörige Schnittstelle des Players gewährleistet eine Kompatibilität zu den Anwendungen, die bereits für die Vera Papierstudien genutzt wurden und weiterhin werden. Der Player wird daher auch Verona-Player und die Schnittstelle auch Verona-Schnittstelle genannt. Ändert sich ein Aufgabenformat, muss somit nur noch ein dazu passender Player geladen werden, der dieses Format auch abspielen kann. Durch den modularen Aufbau des Testcenters entfällt somit eine Anpassung der gesamten Testumgebung, wenn sich Aufgabenformate ändern. Stattdessen wird einfach der entsprechende Player für das Format geladen und in die Oberfläche des Testcenters intergriert.

Nachfolgend finden Sie einige Videos zum Thema:

* [Verona-Interfaces: 1.Einführung](https://box.hu-berlin.de/f/a6de8bd03626451a93d0/)
* [Verona-Interfaces: 2.Player-Model](https://box.hu-berlin.de/f/8f4b50975e9645af803b/)
* [Verona-Interfaces: 3.Player-API](https://box.hu-berlin.de/f/6c71fcdb9d7944d69dec/)


