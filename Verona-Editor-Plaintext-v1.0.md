```yaml
Dokumentstatus: Review (THuste)
Stand: 18.06.2021
todo: - Weiter mit Leben füllen! Wo finde ich Informationen bzgl. Syntax Scriptsprache???
      
```

[Hier](https://github.com/iqb-berlin/verona-editor-plaintext) der Link zum GitHub Repository. Hier sind der aktuelle Versionsstand und weitere Informationen zu finden.

## Erstellung der Aufgabenelemente

 > Vorab: Dieser Editor verwendet eine Scriptsprache zur Erstellung von Elementen. Für die Aufgabengestaltung mit diesem Editor sind also zwingend Kenntnisse bzgl. Aufbau und Struktur dieser Scriptsprache erforderlich.

Bei der Unit-Definition handelt es sich um eine normale Text-Datei. Jede Zeile enthält die Definition eines Eingabeelementes, eines Textes oder eines Elementes zur Strukturierung.

### Grundsätzlicher Aufbau einer Zeile

Jede Zeile enthält als Erstes ein Schlüsselwort und kann dahinter weitere Parameter enthalten, jeweils getrennt mit ::.

* Die erste Zeile MUSS lauten iqb-scripted::1.0.
* Am Ende einer Definitionszeile kann nach ?? noch weiterer Text angefügt werden, der als Hilfe-/Hinweistext verwendet wird (mouse-over).
* Eine leere Zeile erzeugt einen Abstand im Formular in der Höhe eines Text-Elementes.
* Vor dem Schlüsselwort können Leer- oder Tabzeichen eingefügt werden, um die Lesbarkeit des Scriptes zu erhöhen. Sie werden bei der Auswertung ignoriert.

### Statische Texte, Linien, Kommentare

<table>
  <thead>
    <tr>
      <th>Schlüsselwort</th>
      <th>Bedeutung</th>
      <th>Parameter</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>title</td>
      <td>eine Zeile Text als oberste Gliederungsüberschrift</td>
      <td>Text des Titels (optional)</td>
    </tr>
    <tr>
      <td>header</td>
      <td>eine Zeile Text als zweite Gliederungsüberschrift</td>
      <td>Text der Überschrift (optional)</td>
    </tr>
	<tr>
      <td>text</td>
      <td>Standard-Text</td>
      <td>Text (optional)</td>
    </tr>
	<tr>
      <td>html</td>
      <td>wird genau so in das Formular übernommen; dient der Lösung besonderer Layout-Probleme; Achtung: unsichere Inhalte wie Links werden herausgefiltert</td>
      <td>Html-Text (optional)</td>
    </tr>
	<tr>
      <td>hr</td>
      <td>stellt eine horizontale Linie dar</td>
      <td>keine</td>
    </tr>
	<tr>
      <td>rem</td>
      <td>leitet einen Kommentar ein, der bei der Verarbeitung ignoriert wird</td>
      <td></td>
    </tr>
  </tbody>
</table>


**Beispiele:**

```
title::na sowas!
html::And now <strong>this text here is bolded</strong>
hr
text::Einfach nur so mal Text, der aber - wenn zu wenig Platz ist - auch mal umgebrochen wird.??Aber nicht vergessen: Ab und zu mit der Maus drüber!
rem::ab hier noch Nummern der Fragen prüfen!!!!!
header::Abschnitt 223
```
### Eingabe von Text oder Zahl

<table>
  <thead>
    <tr>
      <th>Schlüsselwort</th>
      <th>Parameter</th>
      <th>Standardwert</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>`input-text`</td>
      <td>1. Name der Variablen, in die die Eingabe gespeichert werden soll</td>
      <td>Angabe ist erforderlich</td>
    </tr>
    <tr>
      <td></td>
      <td>2. Pflichtfeld: 0=nein, 1=ja</td>
      <td>kein Text</td>
    </tr>
	<tr>
      <td></td>
      <td>3. Text vor dem Eingabefeld (Eingabeaufforderung)</td>
      <td>kein Text</td>
    </tr>
	<tr>
      <td></td>
      <td>4. Text nach dem Eingabefeld</td>
      <td>kein Text</td>
    </tr>
	<tr>
      <td></td>
      <td>5. Anzahl von Zeilen (>1 bedeutet mehrzeiliges Eingabefeld)</td>
      <td>1</td>
    </tr>
	<tr>
      <td></td>
      <td>6. maximale Anzahl von Zeichen bei der Eingabe</td>
      <td>unbegrenzt</td>
    </tr>
  </tbody>
</table>
### Wiedergabe der Inhalte

Die mit diesem Editor erstellten Aufgabenelemente können sowohl in einer Vorschau, als auch im finalen System zur Testdurchführung wiedergegeben werden. Damit die Inhalte dargestellt werden können, bedarf es eines bestimmten Players. Dieser muss zwingend zu diesem Editor passen. Für den Dan Editor muss der Player **Verona Abi Player** verwendet werden. Detailierte Informationen zu diesem Player finden Sie im gleichnamigen [Einzeldokument](https://github.com/iqb-berlin/iqb-berlin.github.io/wiki/Verona-Player-Abi-v3.3).