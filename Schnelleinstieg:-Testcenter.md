```yaml
Dokumentstatus: In Bearbeitung (THuste)
Stand: 13.06.22
todo: - weitere Inhalte

```
<table border=1>
<tr>
<th align=center>

### Führen Sie die erste Testung durch!

</th>

</tr>
<tr>
<td>

### :heavy_check_mark: Testcenter öffnen

</td></tr>
<tr>
<td>

Eingabe der Adresse des Teststudios in einem Browser: **www.iqb-testcenter.de**
 
:heavy_exclamation_mark: Das Testcenter muss dazu auf Ihrem Server installiert sein.

Melden Sie sich anschließend mit Ihren Zugangsdaten am Testcenter an.

:heavy_exclamation_mark: Die Zugangsdaten erhalten Sie von Ihren Adminstrator\*innen.

</td></tr>
<tr>
<td>

### :heavy_check_mark: Arbeitsbereich wählen

</td></tr>
<tr>
<td>

Wählen Sie Ihren Arbeitsbereich aus. In diesem Beispiel werde ich meinen Arbeitsbreich: *Sandbox Tobias* öffnen.

:heavy_exclamation_mark: Die Administrator\*innen geben die Bereiche für Sie frei.

![TS_AB_Auswahl](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/TC_AB_Auswahl_01.png)


</td></tr>
<tr>
<td>

### :heavy_check_mark: Laden der Testdateien

</td></tr>
<tr>
<td>

Nun ist es an der Zeit die Testdateien: **Testtakers.xml**,**Booklet.xml**, **MEA01.xml** und die zugehörigen Ressourcen: **MEA01.voud** und die **Player.html** in das **Testcenter** zu laden. Auf diese Weise geben wir dem **Testcenter** bekannt wie unser Test ablaufen soll, welche Booklets angezeigt werden sollen und welche Testpersonen an der Testung teilnehmen sollen. Das Laden der Dateien findet im Arbeitsbereich unter dem Reiter: **Dateien** statt.

:heavy_exclamation_mark: Es bestehen folgende Anhängigkeiten zwischen den Testdateien: Die **Testtaker-Xml** bindet die **Booklet-Xml** ein. Die **Booklet-Xml** bindet die **Aufgaben-Xml** ein. Die **Aufgaben-Xml** wiederum bindet die **Ressourcen-Dateien** ein. Das **Testcenter** prüft diese Abhängigkeiten beim Laden der Testdateien. Fehlt die einzubindende Datei, lehnt das **Testcenter** die entsprechende Datei ab. Es ist also bspw. nicht möglich die **Testtaker-Xml** vor der **Booklet-Xml** zu laden, da beim Laden der **Testtaker-Xml** sich die **Booklet-Xml** noch nicht im Arbeitsbereich befindet. Laden Sie daher die Dateien immer von unten nach oben, beginnen Sie also mit den **Ressourcen-Dateien**, der **Aufgaben-Xml**, der **Booklet-Xml** und abschließend die **Testtaker-Xml**.   

Wurden alle Dateien in das Testcenter geladen, sieht das Ergebnis so aus:

![TC_Laden_Testdateien](https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/TC_Laden_Testdateien_01.png)

:information_source: Möchten Sie die Dateien nicht einzeln in das **Testcenter** laden, ist es auch möglich diese in einem Zip-Format zu verpacken und die gesamte Zip-Datei zu laden.


</td></tr>
</table>

<!--+++++++++++++++++++++++++++++++++++++++++++++++++++++++++backward++++++++++++++++++++++++++++++++++++++++++++++++++++++++-->
<a href="https://github.com/iqb-berlin/iqb-berlin.github.io/wiki/Schnelleinstieg">
<img src="https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/assets/Bw_Button_final.png" align="left">
</a>
</div>