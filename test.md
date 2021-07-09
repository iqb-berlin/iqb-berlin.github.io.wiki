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
      <td><code>title</code></td>
      <td>eine Zeile Text als oberste Gliederungsüberschrift</td>
      <td><I>Text des Titels (optional)</I></td>
    </tr>
    <tr>
      <td><code>header</code></td>
      <td>eine Zeile Text als zweite Gliederungsüberschrift</td>
      <td><I>Text der Überschrift (optional)</I></td>
    </tr>
	<tr>
      <td><code>text</code></td>
      <td>Standard-Text</td>
      <td><I>Text (optional)</I></td>
    </tr>
	<tr>
      <td><code>html</code></td>
      <td>wird genau so in das Formular übernommen; dient der Lösung besonderer Layout-Probleme; Achtung: unsichere Inhalte wie Links werden herausgefiltert</td>
      <td><I>Html-Text (optional)</I></td>
    </tr>
	<tr>
      <td><code>hr</code></td>
      <td>stellt eine horizontale Linie dar</td>
      <td><I>keine</I></td>
    </tr>
	<tr>
      <td><code>rem</code></td>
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
      <td><code>input-text</code></td>
      <td>1. Name der Variablen, in die die Eingabe gespeichert werden soll</td>
      <td><I>Angabe ist erforderlich</I></td>
    </tr>
    <tr>
      <td></td>
      <td>2. Pflichtfeld: 0=nein, 1=ja</td>
      <td><I>kein Text</I></td>
    </tr>
	<tr>
      <td></td>
      <td>3. Text vor dem Eingabefeld (Eingabeaufforderung)</td>
      <td><I>kein Text</I></td>
    </tr>
	<tr>
      <td></td>
      <td>4. Text nach dem Eingabefeld</td>
      <td><I>kein Text</I></td>
    </tr>
	<tr>
      <td></td>
      <td>5. Anzahl von Zeilen (>1 bedeutet mehrzeiliges Eingabefeld)</td>
      <td><I>1</I></td>
    </tr>
	<tr>
      <td></td>
      <td>6. maximale Anzahl von Zeichen bei der Eingabe</td>
      <td><I>unbegrenzt</I></td>
    </tr>
  </tbody>
</table>
