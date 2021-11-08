```yaml
Dokumentstatus: Draft (MM)
Stand: 8.11.2021     
```
# Angular

## UI-Componenten

### Aufspaltung Dateien, separate Folder?
* Es gibt mindestens zwei Dateien: *.ts und *.spec.ts
* Wenn mehr als zwei Dateien, dann in extra Folder
* wenn *.ts größer als 100 Zeilen, dann Template *.html und/oder Styles *.sass/*.css in extra Dateien
* da wir hier nur eine Class pro Datei erlauben, müssen zur Component gehörige Classes separat in Dateien gespeichert sein

### Benennungen
* Standard also erstmal die Annahme, dass es nur eine Componente diesen Namens gibt, dann kein Präfix
* Wenn eine Componente mit gleichem Namen in der Anwendung/im Modul, dann kurzen Präfix setzen
* Wenn später eine weitere Componente so einen Namen braucht, dann beide umbenennen!
* Um ggf. bei Fehlermeldungen durch Tests die Component besser finden zu können, sollte in der *.spec.ts der Pfad mit im describe aufgenommen werden, also z. B. `describe('group-monitor test-session TestViewComponent', () => {`

## Module

* Hauptzweige der UI (entspr. Routing) sollten in extra Module gelegt und (ggf. später) lazy geloaded werden
* Die Struktur der Module sollte soweit möglich dem Routing folgen, also Sub-Navigation liegt unterhalb.
* Gemeinsam genutzte Services/Guards/Dialoge usw. sollten von der Root des Moduls abgehen, ggf. in separaten Foldern `services`, `routing`, `dialogs`, `shared-components` usw.