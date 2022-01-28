<table>
  <tr>
    <td><a href="#Attr_Daten">Attribute und Daten</a></td>    
	<td><a href="#Konfiguration">Booklet Konfiguration</a></td>
  </tr>
</table>

Die Testheft-Definition besteht aus einer XML-Datei. Hinweise zur Bearbeitung von XML-Dateien erhalten Sie [hier](Arbeiten-mit-Xml‐Dateien).

> **Die in der Xml-Datei angelegten Attribute und Elemente sind nicht frei wählbar, sondern orientieren sich an einer Schema-Definition. Diese gibt vor, welche Elemente und Attribute verwendet werden dürfen. Die Schema Definition für die Booklet.xml ist [hier](https://github.com/iqb-berlin/testcenter-backend/blob/master/definitions/vo_Booklet.xsd) ersichtlich.**

Nachfolgend werden die Attribute und deren Bedeutung beschrieben. Die Zuordnung der Attribute erfolgt nach Element.

### <a name="Attr_Daten"></a>Attribute und Daten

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
    <td></td>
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

</table>

```xml
<Restrictions>
	<CodeToEnter code="Hase">Bitte 1. Freigabewort eingeben!</CodeToEnter>
	<TimeMax minutes="20"/>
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

Nachfolgend finden Sie eine Übersicht über die verwendbaren Parameter (Attribute) und deren Bedeutung. 
**Achten Sie bei der Verwendung dieser Parameter auf die richtige Schreibweise (Groß-/Kleinschreibung)!**

|Attribut &nbsp; &nbsp;| Bedeutung     | Wert (Datum)    |
| :----------------| :----------| :--------|
|`loading_mode`|Ladeverhalten beim Start| **LAZY(default):** Start sobald wie möglich, Laden im Hintergrund fortsetzen;<br>**EAGER:** Testheft erst dann starten, wenn alle Inhalte geladen sind |
|`logPolicy`|Erfassen und Speichern von Log-Daten| **disabled:** Ausgeschaltet;<br>**lean:** Nur wichtige Meldungen;<br>**rich(default):** Alles außer debug-informationen;<br>**debug:** Auch debug-informationen |
|`pagingMode`|pagingMode (https://verona-interfaces.github.io/player/#operation-publish-vopStartCommand)|**separate(default):** pages are separated;<br>**concat-scroll:** concat-scroll;<br>**concat-scroll-snap:** concat-scroll-snap |
|`stateReportPolicy`|stateReportPolicy (https://verona-interfaces.github.io/player/#operation-publish-vopStartCommand)|**none:** pages are separated;<br>**eager(default):** concat-scroll;<br>**on-demand:** concat-scroll-snap|
|`page_navibuttons`|Navigationsbuttons für die Seitennavigation (innerhalb einer Aufgabe)|**OFF:** Keine Seitennavigation unterstützen (übernimmt ggf. die Aufgabe selbst);<br>**SEPARATE_BOTTOM (default):** Seitennavigation über getrennte Button-Leiste unten|
|`unit_navibuttons`|Navigationsbuttons für die Navigation zwischen den Aufgaben|**OFF:** Keine Buttons für Aufgabennavigation anzeigen (übernimmt ggf. die Aufgabe selbst); <br>**ARROWS_ONLY:** Nur die Buttons für 'Weiter' und 'Zurück' anzeigen;<br>**FULL(default):** Buttons für 'Weiter' und 'Zurück' und dazwischen kleine Buttons für jede Aufgabe anzeigen|
|`unit_menu`|Navigationsbutton für die Navigation zwischen Aufgaben|**OFF (default):** Nein; <br>**FULL:** Eingeschaltet - auch die Aufgaben anzeigen, die nicht mehr freigegeben sind (gegraut)|
|`force_presentation_complete`|Legt fest, ob eine eine Aufgabe verlassen werden darf, die noch nicht vollständig angezeigt wurde.|**OFF(default):** Das Verlassen der unvollständig betrachteten Aufgabe wird nicht verhindert;<br>**ON:** Das Verlassen der unvollständig betrachteten Aufgabe wird verhindert, wenn vorwärts geblättert werden soll;<br> **ALWAYS:** Das Verlassen der unvollständig betrachteten Aufgabe wird verhindert, wenn rückwärts geblättert werden soll;|
|`force_response_complete`|Legt fest, ob eine eine Aufgabe verlassen werden darf, die noch nicht beantwortet wurde.|**OFF(default):** Das Verlassen der unvollständig beantworteten Aufgabe wird nicht verhindert;<br>**ON:** Vorwärtsblättern ist erst möglich, wenn Pflichtfelder ausgefüllt wurden; <br>**ALWAYS:** Rückwärtsblättern ist erst möglich, wenn Pflichtfelder ausgefüllt wurden;|
|`controller_design`|Über diesen Parameter können verschiedene Design-Einstellungen gemeinsam festgelegt werden. |**2018:** Runde Schalter für die Unit-Navigation<br>**2022 (default):** Eckige Schalter für die Unit-Navigation|
|`unit_screenheader`|Legt fest, ob im obersten Seitenbereich Platz für Logo, Navigations-Buttons u. ä. gelassen wird.|**OFF:** Kein Seitenkopf. Achtung: Logo bleibt sichtbar (überlappt);<br>**WITH_UNIT_TITLE:** Seitenkopf wird angezeigt mit Titel der Unit (s. Booklet-XML);<br>**WITH_BOOKLET_TITLE:** Seitenkopf wird angezeigt mit Titel des Booklets (s. Booklet-XML);<br> **WITH_BLOCK_TITLE:** Seitenkopf wird angezeigt mit Titel des Aufgabenbloks (s.Booklet-XML)<br>**EMPTY (default):** Seitenkopf wird angezeigt (leer)|
|`unit_title`|Festlegung, ob oberhalb des Unitbereiches eine Zeile mit dem Unit-Titel gezeigt werden soll| **OFF:** Keine Titelzeile;<br> **ON(default):** Eine Zeile wird eingeblendet mit dem Unit-Titel (s. Booklet-XML)|
|`unit_show_time_left`|Festlegung, ob im obersten Seitenbereich bei einer festgelegten Maximalzeit für einen Testbereich die verbleibende Zeit angezeigt wird.| **OFF(default):** Die verbleibende Zeit wird nicht angezeigt;<br>**ON:** Die verbleibende Zeit wird angezeigt|
|`show_end_button_in_player`|Manche Player können einen Test-Beenden anzeigen, wenn es es ihnen vom Testcenter erlaubt wird. Diese Einstellung legt fest, wann das der Fall ist.| **OFF(default):** Den Test-Beenden-Button im Player nie anzeigen; <br> **ALWAYS:** Den Test-Beenden-Button im Player immer anzeigen; <br> **ONLY_LAST_UNIT:** Den Test-Beenden-Button im Player nur in der letzten Unit anzeigen.|
|`restore_current_page_on_return`|Legt fest, ob, wenn (z. B.) nach einem Neuladen eine Unit wieder geöffnet wird, zur letzten geöffneten Seite gesprungen werden soll.| **OFF(default):** Beim Zurückkehren zur Unit auf Seite 1 beginnen; <br> **ON:** Beim Zurückkehren zur Unit auf der letzten gesehenen Seite beginnen|
|`allow_player_to_terminate_test`|Legt fest, ob der Player des laufenden Test beenden darf, in dem er z. B. einen entsprechenden Navigationsknopf zeigt.| **OFF:** Der Player darf den laufenden Test nicht beenden;<br> **LAST_UNIT:** Der Player darf den laufenden Test nur Beenden, wenn die letzte Unit erreicht ist;<br>**ON(default):** Der Player darf den laufenden Test immer beenden. (`force_presentation_complete` und `force_response_complete` gelten trotzdem!)|
|`lock_test_on_termination`|Legt fest, ob der Test gesperrt werden soll, wenn er beendet wird. Dies ist mit Vorsicht zu benutzen.| **ON:** Ja, der Test soll gesperrt werden, wenn er beendet wird. Dies ist mit Vorsicht zu benutzen;<br> **OFF(default):** Nein, der Test kann nach dem Beenden wieder aufgerufen werden, so lange der account aktiv ist|