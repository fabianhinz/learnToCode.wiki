# Zusammenhang Lerninhalte, Katalog und Plattform

* Lerninhalte werden in **Themen, Technologien und Lektionen** untergliedert. 
* Die Generierung der jeweiligen Routes in der Webanwendung erfolgt dynamisch anhand der zur Verfügung gestellten Markdown Dateien unter Katalog/... .
* Die Pfade zu den Projekten der jeweiligen Lektionen werden ebenfalls automatisch aus der unter Lektionen/... hinterlegten Ordnerstruktur abgeleitet.

#### Beschreibung der Lerninhalte

```
Katalog/
.. Thema/
.. thema.md
.. .. Technologie/
.. .. technologie.md
.. .. .. Lektion/
.. .. .. .. lektion.md


Katalog/                                                      
.. Frontend-Web-Entwicklung/                                  Thema                               
.. frontend-Web-Entwicklung.md                               
.. .. React/                                                  Technologie                                     
.. .. react.md                                               
.. .. .. Props/                                               Lektion
.. .. .. .. props.md                                         
```

#### zugehörige URI

```
https://learn2code-hska.web.app/Thema/Technologie/Lektion

https://learn2code-hska.web.app/Front-End-Webentwicklung/React/Props
```

#### zugehörige Lektion

```
Lektionen/
.. Thema/
.. .. Technologie/
.. .. .. Lektion/
.. .. .. .. Projekt Dateien
.. .. .. .. lecture.zip

Lektionen
.. Frontend-Web-Entwicklung/
.. .. React/
.. .. .. Props/
.. .. .. .. src/
.. .. .. .. lecture.zip
.. .. .. .. package.json
.
.
.
```

# Beschreibung neuer Lerninhalte hinzufügen

[`Speicherort: Katalog/...`](https://github.com/fabianhinz/learnToCode/tree/master/Katalog)

[`Typ: Markdown Datei`](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)

* Beschreibungen und Bilder neuer **Themen** sind in der Root-Ebene und **Technologien** unterhalb des zugehörigen Themas abzulegen.
* Beschreibungen neuer **Lektionen** müssen unterhalb der zugehörigen Technologie in einem Ordner mit dem Namen der Lektion abgelegt werden. 
* Der jeweilige **Dateiname** sollte zur besseren Lesbarkeit identisch mit dem **pathTitle** sein.
* Der **pathTitle** muss identisch mit dem zugehörigen Ordner sein. _z.B. das Thema Datenbanken in der Datei datenbanken.md muss den pathTitle datenbanken haben und die zugehörigen Technologien müssen im Ordner datenbanken liegen._
* Bei Erstellung der Dateien muss sich an das Template, welches im Ordner der jeweiligen Ebene liegt, gehalten werden.
* Die Anleitung für die jeweiligen Lektionen wird unter die Frontmatter Section des Lektionsdokuments geschrieben. Dabei kann ganz normal in Markdown geschrieben und alle zugehörigen Funktionen verwendet werden.
* Zusätzlich zu den Markdown Dateien können für Themen und Technologien Icons in Form von PNG-/JPEG-Dateien hinterlegt werden.

# Code für neue Lektionen hinterlegen

[`Speicherort: Lektionen/{{Thema}}/{{Technologie}}/{{Lektion}}/...`](https://github.com/fabianhinz/learnToCode/tree/master/Lektionen)

`Typ: Projektordner`

* Code für Lektionen muss unter **Lektionen/Thema/Technologie/Lektion** abgelegt werden.
* Im Root-Verzeichnis des Projektes sollte sich eine lecture.zip-Datei welche das gesamte Projekt enthält befinden, damit Studierende die Lektion bei Bedarf auf dem eigenen Rechner ausführen können.
* Lektionen zum Thema **Front-End-Webentwicklung** können in der eingebetteten Stackblitz Instanz bearbeitet werden. Für alle anderen Lektionen muss eine Anleitung wie diese auf dem eigenen Rechner zu bearbeiten ist vorhanden sein. Soll die Lektion online editierbar sein, muss die Property `onlineIDE` in der Frontmatter Sektion der Lektion auf `stackblitz` gesetzt werden.
