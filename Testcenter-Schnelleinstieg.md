<table border=1>
<tr>
<th align=center>

### Führen Sie die erste Testung durch!

</th></tr>
<tr>
<td>

### :heavy_check_mark: Vorweg

</td></tr>
<tr>
<td>

#### Anforderungen an die IT-Systeme

Das Testcenter stellt bestimmte Anforderungen an die Computer auf denen eine Testung durchgeführt wird. Diese Anforderungen können mit der im Testcenter intergrierten Funktion **System-Check** überprüft werden.  [**Hier**](https://github.com/iqb-berlin/iqb-berlin.github.io/wiki/2.7-System-Check) finden Sie mehr Informationen zum **System-Check**. Welche Anforderungen das Testcenter stellt, finden Sie [**hier**](https://github.com/iqb-berlin/iqb-berlin.github.io/wiki/2-Testcenter) unter der Überschrift "Anforderungen".

#### Zugang für die Testpersonen

Im Vorfeld sollte sich die Testleitung Gedanken darüber machen, welcher Personenkreis getestet werden soll und wie die Testpersonen die Zugangsdaten erhalten. Mehr Informationen dazu erhalten Sie [**hier**](https://github.com/iqb-berlin/iqb-berlin.github.io/wiki/Login-Anmeldeverfahren). 

Das IQB stellt eine weitere Anwendung mit dem Namen: **itc-Toolbox** zur Verfügung mit welcher Logins und bspw. QR-Codes für die Testpersonen erzeugt werden können. Mehr dazu finden Sie [**hier**](https://github.com/iqb-berlin/itc-toolbox).

#### Teststeuerung

Die Testleitung kann mittels einer weiteren integrierten Funktion des Testcenters den Ablauf einer Testung steuern. Diese Funktion trägt den Namen **Testleitungskonsole**. Mehr Informationen dazu finden Sie [**hier**](https://github.com/iqb-berlin/iqb-berlin.github.io/wiki/2.8-Testleitungskonsole).

:information_source: Detaillierte Informationen zum **Testcenter** finden Sie im gleichnamigen Kapitel.

</td></tr>
<tr>
<td>

### :heavy_check_mark: Testcenter öffnen

</td></tr>
<tr>
<td>

Eingabe der Adresse in einen Browser.
 
:information_source: Das Testcenter muss dafür auf einem Server installiert sein. Mehr Informationen dazu sind [hier](https://github.com/iqb-berlin/testcenter) zu finden.

Melden Sie sich anschließend mit Ihren Zugangsdaten am Testcenter an. Betätigen Sie nach Eingabe Ihrer Zugangsdaten die Schaltfläche: **Weiter als Admin**. Die Schaltfläche **Weiter** ist für die Anmeldung der Testpersonen gedacht.

:information_source: Die Zugangsdaten erhalten Sie von Ihren Adminstrator\*innen.

</td></tr>
<tr>
<td>

### :heavy_check_mark: Arbeitsbereich wählen

</td></tr>
<tr>
<td>

Wählen Sie Ihren Arbeitsbereich aus. In diesem Beispiel wird der Arbeitsbereich "Sandbox Tobias" geöffnet.

![PictureLoad: TS_AB_Auswahl](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/TC_AB_Auswahl_01.png)

:information_source: Die Administrator\*innen geben die Bereiche für Sie frei.

</td></tr>
<tr>
<td>

### :heavy_check_mark: Laden der Testdateien

</td></tr>
<tr>
<td>

Nun ist es an der Zeit die Testdateien: **Testtakers-xml**, **Booklet-xml**, **MEA-xml** und die zugehörigen Ressourcen: **MEA-voud** und **Player-html** in das **Testcenter** zu laden. Auf diese Weise wird dem **Testcenter** bekannt gegeben wie der Test ablaufen soll, welche Booklets angezeigt werden sollen und welche Testpersonen an der Testung teilnehmen. Das Laden der Dateien findet im Arbeitsbereich unter dem Reiter: **Dateien** statt.

:information_source: Da alle Testdateien in Abhängigkeit zueinander stehen, beachten Sie beim Laden der Testdateien die Reihenfolge in welcher Sie die Dateien in das Testcenter laden. Wird dies nicht beachtet, lehnt das Testcenter die Datei mit einem entsprechendem Hinweis ab.

Wurden alle Dateien in das Testcenter geladen, befinden sich abschließend alle für den Test benötigten Dateien gruppiert im Arbeitsbereich:

![PictureLoad: TC_Laden_Testdateien](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/TC_Laden_Testdateien_01.png)

:information_source: Möchten Sie die Dateien nicht einzeln in das **Testcenter** laden, ist es auch möglich diese in einem Zip-Format zu verpacken und die gesamte Zip-Datei zu laden.

</td></tr>
<tr>
<td>

### :heavy_check_mark: Starten der Testdurchführung

</td></tr>
<tr>
<td>

In der **Testtaker-Xml** sind Zugangsdaten für 6 Testpersonen angelegt. Um die Testung durchzuführen, müssen Sie sich mit den Zugangsdaten einer dieser Testpersonen am **Testcenter** anmelden. Die Testung wird dann in dem festgelegten Modus für diese Person abgespielt. Wie im Schnelleinstieg "Testdateien" aufgezeigt, wurde der Testmodus für die erste Person von `run-review` in `run-hot-return` geändert. In diesem Modus können Sie nach der Testdurchführung auch die gespeicherten Antworten herunterladen. Melden Sie sich nun einmal mit den Zugangsdaten dieser ersten Person an. Dazu öffnen Sie noch einmal die **Testtaker-Xml** und kopieren oder notieren sich die Zugangsdaten für diese Person.

![PictureLoad: Testtaker_Login_kopieren](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/Testtaker_Login_kopieren_02.png)

Melden Sie sich anschließend vom **Testcenter** ab. Klicken Sie dazu auf das IQB-Logo oben links und melden Sie sich mit den notierten Zugangsdaten erneut an. 

:information_source: Testpersonen melden sich über die Schaltfläche "Weiter" am **Testcenter** an. Die Testleitung verwendet für die Anmeldung die Schaltfläche "Weiter als Admin"!

Nach der Anmeldung wird das zu dieser Person angegebene Booklet in der **Testtaker-Xml** mithilfe der eindeutigen Booklet-ID eingebunden und im **Testcenter** zur Auswahl angezeigt. Das Booklet trägt dann den Namen der unter `Label` in der **Booklet-Xml** eingetragen ist.

![PictureLoad: Bookletaufruf](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/Bookletaufruf_02.png)

Nach Auswahl des Booklets muss zuerst das Freigabewort für das Testlet eingegeben werden. Sobald dieses eingegeben wurde, beginnt die Zeit von 10 Minuten abzulaufen und es wird die im Testlet befindliche Aufgabe: **MEA** angezeigt. Nach Ablauf dieser Zeit wird das Testlet gesperrt.

Nachdem das Freigabewort erfolgreich eingegeben wurde, wird Ihnen die erste und einzige Aufgabe in diesem Testlet angezeigt, nämlich unsere Aufgabe "MEA". Der im **Testcenter** angezeigte Name entspricht dem Attribut `label`, welches in der **Booklet-Xml** zur Aufgabe vergeben werden kann.

```xml
<Testlet id="MET" label="Mein erstes Testheft">
      
   <Restrictions>
      <CodeToEnter code="Hase">Bitte gib das Freigabewort ein.</CodeToEnter>
      <TimeMax minutes="10"/>
   </Restrictions>
    
   <Unit id="MEA" label="Aufgabe 1" labelshort="1"/>
            
</Testlet>
```

Wählen Sie nun in der angezeigten Aufgabe "Aufgabe 1" ein Optionsfeld aus und merken Sie sich dieses. In diesem Beispiel wird einmal das erste Optionsfeld gewählt. Anschließend kann der Test beendet werden. Dies kann auf verschiedenen Wegen erfolgen. Entweder betätigen Sie einen der beiden Pfeile (rechts/ links) im Navigationsmenu oben rechts und verlassen damit das zeitbeschränkte Testlet oder Sie klicken einmal auf das IQB-Logo oben links. In beiden Fällen erscheint ein Hinweis, dass ein zeitbeschränkter Bereich verlassen werden soll und das Testlet anschließend gesperrt wird. Bestätigen Sie diesen Hinweis mit "Test beenden". 

:information_source: Es handelt sich an dieser Stelle um ein sehr vereinfachtest Beispiel mit nur einer Aufgabe. Würden sich weitere Aufgaben im Testlet befinden, könnten Sie über das Navigationsmenu oben rechts zur nächsten Aufgabe wechseln und müssten den Test noch nicht an dieser Stelle beenden. Probieren Sie es aus und legen Sie weitere Aufgaben in Ihrem Testlet oder außerhalb des Testlets an. Verwenden Sie dazu auch gerne die aufgeführten Beispiele am Ende des vorherigen Kapitels.

:information_source: Kleiner Tipp: Im Navigationsmenu oben rechts sind zwei Pfeile und eine Aufgabe mit der Bezeichnung "1" zu sehen. Der Bezeichner kommt aus der **Booklet-Xml** und ist der Unit über das Attribut `Labelshort` zugewiesen. An dieser Stelle haben Sie also die Möglichkeit den Bezeichner anzupassen.

```xml
<Unit id="MEA" label="Aufgabe 1" labelshort="1"/>
```

</td></tr>
<tr>
<td>

### :heavy_check_mark: Ausgabe der Antworten

</td></tr>
<tr>
<td>

Wurde eine Testung in einem entsprechenden Modus (nicht jeder Modus speichert Antworten) durchgeführt, werden alle gegebenen Antworten personenspezifisch gespeichert. Sie finden die gegebenen Antworten dann in dem Arbeitsbereich in welchem sich auch die Testdateien befinden. Melden Sie sich dazu wieder als Testleitung (Schaltfläche "Weiter als Admin") an und wechseln Sie in Ihren Arbeitsbereich. Dort gehen Sie zum Reiter "Ergebnisse/Antworten". Dort sollten Sie nun den Namen der hier verwendeten Login-Gruppe finden. Vielleicht erinnern Sie sich noch? Der Name der Login-Gruppe wurde in der **Testtakers-Xml** angegeben. In diesem Beispiel wurde der vom **Studio** automatisch erzeugte Name in **MEG** umbenannt.

![PictureLoad: Testtakers Group-ID](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/Testtakers_Group-ID.png)

![PictureLoad: Download Antworten](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/Download_Antworten.png)


Um die Datei der gespeicherten Antworten zu öffnen, setzen Sie den Haken vor der Login-Gruppe **MEG** und betätigen Sie die Schaltfläche: "Antworten". Die Datei wird dann im angegebenen Verzeichnis gespeichert. Anschließend kann diese Datei mit Excel geöffnet werden.

![PictureLoad: gespeicherte Anworten](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/gespeicherte_Antworten_01.png)

In der Spalte "Responses" befinden sich nun die gespeicherten Zustände der Aufgabenelemente, in diesem Fall des Optionsfelds mit der ID: **. Da das Optionsfeld aus mehreren Teilen besteht, wie bspw. einer Überschrift, mehreren Zeilen für die Optionen, sind auch all diese Teile in dieser Spalte aufgeführt. Damit es nun etwas übersichtlicher wird und nur die Teile des Aufgabenelements angezeigt werden, die in diesem Fall interessant sind, nämlich die eigentlichen Optionsfelder, ist es möglich diese Datei nachträglich zu bearbeiten. Hierfür kann die eingangs schon erwähnte Anwendung **itc-Toolbox** verwendet werden. Wird die Datei mittels dieser Anwendung gewandelt, sieht das Ergebnis wie folgt aus:

![PictureLoad: gespeicherte Anworten Wandlung itc](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/gespeicherte_Antworten_itc.png)

Hier ist nun eindeutig zu sehen, dass in dieser Testung die Option 1 gewählt wurde. Damit ist nun auch die Auswertung abgeschlossen.

:information_source: Jedes Aufgabenelement in einer Aufgabe wird über die Aufgabenelement-ID eindeutig identifiziert. In der Auswertung kann dann über diese ID die Auswertung des entsprechenden Aufgabenelements erfolgen.

Sie haben nun Ihre erste eigene Testung durchgeführt. Da hier nur ein sehr einfaches Bsp. zum Einsatz kam, probieren Sie gerne einmal mehr aus und binden Sie weitere Aufgaben zu Testheften und Booklets zusammen und führen Sie größere Testungen durch.

</td></tr>

</table>

---

<table border=0 >
    <tr>
    <td align="center">
               <!--+++++++++++++++++++++++++++++++++++Backward++++++++++++++++++++++++++++++++++++++++++++++++++++-->
               <a href="https://github.com/iqb-berlin/iqb-berlin.github.io/wiki/Testdateien-Schnelleinstieg">
               <img src="https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/Navileiste_Zurueck_oR_01.png"/>
               </a>
          </td>
          <td align="center">
               <!--+++++++++++++++++++++++++++++++++++Home++++++++++++++++++++++++++++++++++++++++++++++++++++-->
               <a href="https://github.com/iqb-berlin/iqb-berlin.github.io/wiki/Schnelleinstieg">
               <img src="https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/Navileiste_Home_oR_01.png"/>
               </a>
          </td>
          <td align="center">
               <!--+++++++++++++++++++++++++++++++++++Forward++++++++++++++++++++++++++++++++++++++++++++++++++++-->
                <a href="https://github.com/iqb-berlin/iqb-berlin.github.io/wiki/Auswertung-Schnelleinstieg">
               <img src="https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/Navileiste_Vorwaerts_oR_01.png"/>
               </a>
          </td>        
     </tr>
</table>