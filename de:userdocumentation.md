# RegExTractor Benutzerdokumentation
## Einleitung
RegExTractor durchsucht Dateien in einem Verzeichnis nach Vorkommen ein oder mehrerer regulärer Ausdrücke. Das Suchergebnis wird strukturiert in einer XML Datei ausgegeben. 

Die regulären Ausdrücke müssen in einer separaten Textdatei erfasst werden. Dabei wird ein regulärer Ausdruck pro Zeile erwartet.

Das generisch generierte XML kann durch geeignete XSL Stylesheets mit geeigneten XSLT Prozessoren (nicht enthalten) in ein gewünschtes Format transformiert werden. 
## Parameter
Dem Benutzer von RegExTractor müssen die folgenden Parameter bekannt sein:

### Zu durchsuchendes Verzeichnis
* Die Dateien in diesem Verzeichnis werden nach dem Vorkommen der Suchbegriffe durchsucht.
* Rekursiver Modus
* Gibt an, ob auch Dateien in Unterverzeichnissen des zuvor genannten Hauptverzeichnisses durchsucht werden sollen.

### Filter
* Gibt an, ob auf die Dateinamen ein Filter angewendet werden soll.
* "\*" oder "\*.*" durchsucht alle Dateien (Standard)
* "\*.txt" durchsucht nur Textdateien
* "error\*.\*" durchsucht nur Dateien, in deren Namen mit "error" beginnt.

### SearchTermFile
* Gibt den Namen der Textdatei an, die die Suchausdrücke enthält, nach denen das zuvor genannten Verzeichnis unter Berücksichtigung des genannten Filters durchsucht werden soll.

### Ausgabedatei
* Bezeichnet den Namen und den Pfad der XML Datei, in die die Suchresultate geschrieben werden

### Benutzung

### Verwendung der grafischen Oberfläche
### Verwendung der Kommandozeilenversion
### Verwendung in Notepad++ (Plugin)

## Grafische Darstellung der Funktionsweise
![](https://github.com/viper3400/RegExTractor/blob/master/doc/conceptwork/userdoc_mainusecase.png?raw=true)