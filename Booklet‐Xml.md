<table>
  <tr>
    <td><a href="#Attr_Daten">Attribute und Daten</a></td>    
	<td><a href="#Konfiguration">Booklet Konfiguration</a></td>
  </tr>
</table>

Die Testheft-Definition besteht aus einer XML-Datei. Hinweise zur Bearbeitung von XML-Dateien erhalten Sie [hier](Arbeiten-mit-Xml‐Dateien).

> **Die in der Xml-Datei angelegten Attribute und Elemente sind nicht frei wählbar, sondern orientieren sich an einer Schema-Definition. Diese gibt vor, welche Elemente und Attribute verwendet werden dürfen. Die Schema Definition für die Booklet.xml ist [hier](https://github.com/iqb-berlin/testcenter/blob/master/definitions/vo_Booklet.xsd) ersichtlich.**

:information_source: Die Schemadefinition legt fest, welche Elemente und welche Attribute für diese Elemente verwendet werden dürfen.

### <a name="Attr_Daten"></a>Attribute und Daten

Die Struktur der Elemente einer **Booklet-Xml** sieht wie folgt aus:

```xml
<Booklet xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="Ort der Schemadefinition">

<?xml version="1.0" encoding="utf-8"?>

<Metadata>

</Metadata>

<BookletConfig>

</BookletConfig>

    <Units>

        <Testlet>
            
            <Restrictions>

            </Restrictions>
            
            <Unit>

            </Unit>

        </Testlet>

    </Units>

</Booklet>

```
Allen hier aufgeführten Elementen können weitere Attribute und Werte hinzugefügt werden.

Bsp: Das Element **Testlet** kann die Attribute **id** und **label** enthalten. Diesen Attributen können dann bestimmte Werte zugewiesen werden:

```xml
<Testlet id="TSL01" label="Testlet01">

```

:information_source: Elemente, die nicht benötigt werden, können einfach weggelassen werden. Wird bspw. kein **Testlet** benötigt, weil die Aufgaben (Units) einfach hintereinander weg im Element `<Units>` aufgeführt werden sollen, kann das entsprechende Elemente einfach weggelassen werden.

:information_source: Jedes Element verfügt über eine festgelegte Anzahl von möglichen Attributen. Diese möglichen Attribute sind in der Schemadefinition festgelegt. Werden ein oder mehrere Attribute nicht explizit aufgeführt und mit einem Wert versehen, werden für dieses Attribute Standardwerte verwendet.  

Nachfolgend werden die oben gezeigten Elemente und deren mögliche Attribute, Attributwerte und Daten aufgeführt.

---

`METADATA`

<table>

<tr>
    <td>Id:</td>
    <td>>xxx<</td>
    <td>Datum</td>
    <td>Frei wählbarer Wert. Der Name muss in gleicher Schreibweise auch in der Testtakers.xml aufgeführt sein damit dieses Booklet aufgerufen werden kann!</td>
</tr>
<tr>
    <td>Label:</td>
    <td>>xxx<</td>
    <td>Datum</td>
    <td>Frei wählbarer Wert zur Bezeichnung des Booklets.</td>
</tr>
<tr>
    <td>Description:</td>
    <td>>xxx<</td>
    <td>Datum</td>
    <td>Frei wählbarer Wert zur weiteren Beschreibung dieses Booklets.</td>
</tr>

</table>

```xml
<Metadata>
  <Id>Booklet1</Id>
  <Label>Sekundarstufe I Englisch Ansichtsaufgaben</Label>
  <Description>Sekundarstufe I Englisch Ansichtsaufgaben</Description>
</Metadata>
```

---

`UNITS`

<table>

<tr>
    <td>Unit:</td>
    <td>ID</td>
    <td>Attribut</td>
    <td>Frei wählbarer Wert. Wert muss in gleicher Schreibweise auch in der entsprechenden Unit unter ID aufgeführt sein!</td>
</tr>
<tr>
    <td>Unit:</td>
    <td>Label</td>
    <td>Attribut</td>
    <td>Frei wählbarer Wert zur Bezeichnung der Unit.</td>
</tr>
<tr>
    <td>Unit:</td>
    <td>labelshort</td>
    <td>Attribut</td>
    <td>Frei wählbarer Wert zur Bezeichnung der Navigationsleiste im Testcenter.</td>
</tr>
<tr>
    <td>Unit:</td>
    <td>alias</td>
    <td>Attribut</td>
    <td>Eindeutiger frei wählbarer Alias</td>
</tr>

</table>

```xml
<Unit id="Unit_Start" label="Beispielhafte Startseite" labelshort="1" alias=""/>
```

<table>

<tr>
    <td>Testlet:</td>
    <td>ID</td>
    <td>Attribut</td>
    <td>Frei wählbarer Wert.</td>
</tr>
<tr>
    <td>Testlet:</td>
    <td>Label</td>
    <td>Attribut</td>
    <td>Frei wählbarer Wert zur Bezeichnung des Testlets.</td>
</tr>

</table>

```xml
<Testlet id="Examples" label="Beispiele">
	
</Testlet>
```

Ein _Testlet_ ist eine Gruppe von Units mit gemeinsamen Restriktionen, beispielsweise einer gemeinsamen Zeitbegrenzung. _Testlets_ können auch rekursiv geschachtelt werden, mit anderen Worten: Ein Testlet kann weitere Testlets enthalten. 

Die Testlets der obersten Ebene werden auch Test_blöcke_ genannt.

Zeitbegrenzungen (Restrictions/TimeMax) in geschachtelten Testlets werden ignoriert, sofern diese ebenfalls eine Zeitbegrezung haben.

<table>

<tr>
	<td>Restrictions:</td>
    <td>CodeToEnter:</td>
    <td>code</td>
    <td>Attribut</td>
    <td>Frei wählbarer Code.</td>
</tr>
<tr>
	<td>Restrictions:</td>
    <td>CodeToEnter:</td>
    <td>>xxx<</td>
    <td>Datum</td>
    <td>Frei wählbarer Text. Wird als Text zur Codeeingabe angegeben.</td>
</tr>
<tr>
    <td>Restrictions:</td>
    <td>TimeMax:</td>
    <td>minutes</td>
    <td>Attribut</td>
    <td>Frei wählbarer Wert in Minuten.</td>
</tr>
<tr>
    <td>Restrictions:</td>
    <td>DenyNavigationOnIncomplete:</td>
    <td>presentation</td>
    <td>Attribut</td>
    <td>ON/OFF</td>
</tr>
<tr>
    <td>Restrictions:</td>
    <td>DenyNavigationOnIncomplete:</td>
    <td>response</td>
    <td>Attribut</td>
    <td>ON/OFF</td>
</tr>

</table>

```xml
<Restrictions>
    <CodeToEnter code="Hase">Bitte 1. Freigabewort eingeben!</CodeToEnter>
    <TimeMax minutes="20"/>
    <DenyNavigationOnIncomplete presentation="ON" response="ON"/>
</Restrictions>
```
---

`BOOKLETCONFIG`

<table>

<tr>
    <td>Config:</td>
    <td>key</td>
    <td>Attribut</td>
    <td>Vordefinierter Wert. Ermöglicht eine Booklet Konfiguration. Die möglichen zu verwendenden Werte sind im nächsten Abschnitt zu finden.</td>
</tr>
<tr>
    <td>Config:</td>
    <td>>xxx<</td>
    <td>Datum</td>
    <td>Vordefinierter Wert. Die möglichen zu verwendenden Werte sind im nächsten Abschnitt zu finden.</td>
</tr>

</table>


```xml
<BookletConfig>
  <Config key="force_response_complete">OFF</Config>
</BookletConfig>
```

---

### <a name="Konfiguration"></a>Booklet Konfiguration

Es ist möglich Booklets zu konfigurieren. Hierfür stehen einige Parameter (Attribute) zur Verfügung, die in der Booklet.xml 
angegeben werden können. Alle verwendbaren Parameter befinden sich in einer separaten Konfiguraionsdatei 
(booklet-config.json) auf die das Testcenter zugreifen kann. Möchten Sie die Bookletkonfiguration bzgl. spezifisches Eigenschaften ändern, 
müssen Sie den gewünschten Parameter mit dem gewünschten Wert in der Booklet.xml unter `BookletConfig` angeben. Ein Parameter setzt sich zusammen aus einem Attribut, einem Attributwert und einem entsprechenden Datum. Wie am nachfolgenden Bsp. zu sehen ist, ist `key` das Attribut. Als Attribuwerte können nur vordefinierte Werte verwendet werden. Diese sind der weiter unten aufgeführten Tabelle zu entnehmen. Im nachfolgenden Code wäre der Attributwert bspw. `force_response_complete`. Das Datum ist in diesem Fall `OFF`. Auch das mögliche Datum für den jeweiligen Attributwert, ist der unten aufgeführten Tabelle zu entnehmen. Alle Parameter werden global in der Booklet.xml angelegt. Sie gelten dann für jedes in der Booklet.xml definierte Testlet. Eine Ausnahme stellen die beiden Parameter: `force_response_complete` und `force_presentation_complete` dar. Diese können auch Testletspezifisch angelegt werden. 

Nachfolgend ist eine Bookletkonfiguration zu sehen, die global für das gesamte Booklet und damit für alle Testlets gilt:

```xml
<Booklet>
  <Metadata>
      ...
  </Metadata>

  `<BookletConfig>`
      <Config key="force_response_complete">OFF</Config>
      <Config key="unit_navibuttons">ARROWS_ONLY</Config>
      ...
  </BookletConfig>

	<Units>
  
		<Unit id="Startunit" label="Startunit" />
		
		<Testlet id="Examples" label="Beispiele">
			<Restrictions>
				<CodeToEnter code="Hase">Bitte 1. Freigabewort eingeben!</CodeToEnter>
			</Restrictions>
			<Unit id="Unit_Allg_Anweisung" label="Platzhalter Allgemeine Anweisungen" />
		</Testlet>
	
	</Units>

</Booklet>
```
Nachfolgend ist zu sehen wie die Parameter: `force_response_complete` und `force_presentation_complete` Testletspezifisch angelegt werden können:

```xml
	
    <Testlet id="Examples" label="Beispiele">
		<Restrictions>
			<CodeToEnter code="Hase">Bitte 1. Freigabewort eingeben!</CodeToEnter>
			<DenyNavigationOnIncomplete presentation="ON" response="OFF" />
		</Restrictions>
		<Unit id="Unit_Allg_Anweisung" label="Platzhalter Allgemeine Anweisungen" />
	</Testlet>
	
```

** Werden Parameter nicht in der Bookelt.xml angegeben, gelten die Default-Werte (siehe Tabelle unten)!**

---

**[Hier](https://pages.cms.hu-berlin.de/iqb/testcenter/pages/booklet-config.html) finden Sie eine Übersicht über die verwendbaren Parameter (Attribute) und deren Bedeutung.**

**Achten Sie bei der Verwendung dieser Parameter auf die richtige Schreibweise (Groß-/Kleinschreibung)!**