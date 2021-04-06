```yaml
Dokumentstatus: Interim, noch einzubinden
Stand: 6.4.2021
```
[![Back Home](https://img.shields.io/badge/Zurück--KapTestStudioLite-blue)](https://github.com/iqb-berlin/iqb-berlin.github.io/wiki/1.3-Teststudio-Lite-Frontend)

![Back Home](https://img.shields.io/badge/Haupt--Kapitel-TeststudioLite-brightgreen)

---

Das aktuelle IQB-Teststudio wurde zwar bereits für diverse Studien verwendet, befindet sich aber noch im Entwicklungsstadium "Prototyp". Es ist völlig klar, dass viele Funktionen fehlen oder nicht die erwarteten Ergebnisse liefern. Im Projektzeitraum 2021-2023 wird diese Web-Anwendung grundlegend überarbeitet und die aktuelle Version "IQB-Teststudio-Lite" nur bei dringendem Bedarf geändert.

In der Zwischenzeit ist es punktuell erforderlich, Mängel manuell auszugleichen. 

Die folgenden Workarounds beschreiben dies:

### Metadaten reduzieren

Die aktuelle Version des Teststudios erzeugt Unit-Xmls, die nicht vom aktuellen Testcenter akzeptiert werden. Das liegt daran, dass die zulässigen Metadaten auf das Nötigste reduziert wurden. Die Elemente Lastchange, Owner und Project müssen entfernt werden:

**Vorher**

    <Unit>\
      \<Metadata>
      <Id>Yoyo</Id>
       <Label>Geobrettfigur auslegen</Label>
       <Lastchange>2020-07-02T00:41:16+02:00</Lastchange>
       <Owner>Institut zur Qualit&#xE4;tsentwicklung im Bildungswesen IQB</Owner>
       <Project>Demo-Aufgaben f&#xFC;r die &#xD6;ffentlichkeit</Project>
     </Metadata>
    <DefinitionRef player="IQBVisualUnitPlayerV2">Yoyo.voud</DefinitionRef>
    </Unit>

**Nachher**

    <Unit>
     <Metadata>
      <Id>Yoyo</Id>
      <Label>Geobrettfigur auslegen</Label>
     </Metadata>
     <DefinitionRef player="IQBVisualUnitPlayerV2">Yoyo.voud</DefinitionRef>
    </Unit>

### Empfehlung: Verweis zur Validierung

Nach dem Hochladen in das Testcenter erhält man noch eine Warnung "File has no link to XSD-Schema...". Diese Warnung bedeutet, dass die Xml-Datei keinen expliziten Verweis auf eine Xsd-Datei enthält. Eine solche Xsd-Datei definiert die möglichen Elemente und Attribute einer Xml-Datei und kann daher zur Prüfung der Xml-Datei auf Korrektheit verwendet werden. Das IQB stellt solche Xsd-Dateien bereit.

Die Deklaration der Xsd-Datei erfolgt im Haupt-Element einer Xml-Datei. Für die Unit-Xml heißt das Hauptelement Unit und muss folgendermaßen geändert werden:

    <Unit>
     xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
     xsi:noNamespaceSchemaLocation="https://raw.githubusercontent.com/iqb-berlin/testcenter-backend/9.1.1/definitions/vo_Unit.xsd">

Ein nützlicher Nebeneffekt hierbei ist, dass auch Editoren zur Bearbeitung von Xml-Dateien (z. B. Notepad++, Sublime) nun eine Validierung vornehmen können. Man kann also vor dem Hochladen eine Validierung bereits beim Schreiben einer Xml-Datei vornehmen lassen.