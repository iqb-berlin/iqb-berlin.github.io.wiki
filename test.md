### List of possible replacements
|Parameter &nbsp; &nbsp;| Bedeutung     | Wert     |
| :----------------| :----------| :--------|
|`loading_mode`|Ladeverhalten beim Start| **LAZY(default):** Start sobald wie möglich, Laden im Hintergrund fortsetzen;                                                                **EAGER:** Testheft erst dann starten, wenn alle Inhalte geladen sind |
|`logPolicy`|Erfassen und Speichern von Log-Daten| **disabled:** Ausgeschaltet; **lean:** Nur wichtige Meldungen; **rich(default):** Alles außer debug-informationen; **debug:** Auch debug-informationen |
|`pagingMode`|pagingMode (https://verona-interfaces.github.io/player/#operation-publish-vopStartCommand)|**separate(default):** pages are separated; **concat-scroll:** concat-scroll; **concat-scroll-snap:** concat-scroll-snap |
|`stateReportPolicy`|stateReportPolicy (https://verona-interfaces.github.io/player/#operation-publish-vopStartCommand)|**none:** pages are separated; **eager(default):** concat-scroll; **on-demand:** concat-scroll-snap|
|`page_navibuttons`|Navigationsbuttons für die Seitennavigation (innerhalb einer Aufgabe)|**OFF:** Keine Seitennavigation unterstützen (übernimmt ggf. die Aufgabe selbst); **MERGED:** Die Seitennavigation wird durch die Aufgabennavigation mit übernommen; **SEPARATE_TOP:** Seitennavigation über getrennte Button-Leiste - oben; **SEPARATE_BOTTOM(default):** Seitennavigation über getrennte Button-Leiste - unten|
|



