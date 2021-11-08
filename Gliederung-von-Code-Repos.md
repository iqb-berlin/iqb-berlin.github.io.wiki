# Angular

## UI-Componenten

### Aufspaltung Dateien, separate Folder?
* Es gibt mindestens zwei Dateien: *.ts und *.spec.ts
* Wenn mehr als zwei Dateien, dann in extra Folder
* wenn *.ts größer als 100 Zeilen, dann Template *.html und/oder Styles *.sass/*.css in extra Dateien
* da wir hier nur eine Class pro Datei erlauben, müssen zur Component gehörige Classes separat in Dateien gespeichert sein

### Benennungen
* Wenn eine Componente mit gleichem Namen in der Anwendung/im Modul, dann kurzen Prefix setzen
* Wenn später eine weitere Componente so einen Namen braucht, dann beide umbenennen; Standard also erstmal die Annahme, dass es nur eine Componente diesen Namens gibt.
* Um ggf. bei Fehlermeldungen durch Tests die Component besser finden zu können, sollte in der *.spec.ts der Pfad mit im describe aufgenommen werden, also z. B. `describe('TestViewComponent', () => {`