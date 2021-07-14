**Testdatei werden in das Testcenter geladen, aber mit einem orangefarbenen Ausrufezeichen versehen. Was bedeutet das?**
> **Es gibt mehrere Ursachen für eine solche Kennzeichnung einer Datei:**
>
> Es erscheint ein orangefarbenes Ausrufezeichen mit dem Vermerk: File has no link to XSD-Schema
> * In Ihrer Testdatei ist kein Verweis auf die zugehörige Schema-Definition gesetzt.
> Es erscheint ein orangefarbenes Ausrufezeichen mit dem Vermerk: never used
> * Ihre Testdatei wird noch von keiner anderen Testdatei aufgerufen bzw. eingebunden.

>tttt
> * iiioi
> jhjhjh
> * ttz

**Meine Testdateien werden beim Laden in das Testcenter abgelehnt. Was kann ich tun?**
> **Testdateien können aus verschiedenen Gründen abgelehnt werden:**
>
> Es erscheint ein rotes Ausrufezeichen und der Vermerk eines nicht gefundenen Bestandteils.
> * Beachten Sie: Alle Dateien stehen zueinander in Abhängigkeiten. Wenn Sie eine Datei laden in welcher auf eine andere Datei verwiesen wird, diese aber noch nicht im Testcenter ist, wird eine entsprechende Fehlermeldung erzeugt. Beachten Sie dazu auch das folgende [Kapitel](https://github.com/iqb-berlin/iqb-berlin.github.io/wiki/2.4-Testinhalte-hochladen).
> Es erscheint ein rotes Ausrufezeichen mit dem Vermerk: Error [xxx].
> * Es wurde ein Syntaxfehler (Validierung) in Ihrer Datei gefunden. Es ist nicht möglich wahllos Daten und Attribute in Ihrer Testdatei zu verwenden! Jede Testdatei muss sich nach bestimmten Vorgaben richten. Diese Vorgaben werden in der sogenannten **Schema-Definitionen** festgelegt. Mehr zu diesem Thema finden Sie auch [hier](https://github.com/iqb-berlin/iqb-berlin.github.io/wiki/Arbeiten-mit-Xml%E2%80%90Dateien).
>