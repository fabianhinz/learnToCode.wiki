# Beschreibung neuer Lerninhalte hinzufügen

`Speicherort: Katalog/...`

`Typ: Markdown Datei`

* Beschreibungen neuer Themen, Technologien und Lektionen müssen entsprechend in der Root-Ebene, unterhalb des zugehörigen Themas bzw. unterhalb der zugehörigen Technologie in einem Ordner mit dem Namen der Lektion abgelegt werden. 
* Der **Dateiname** sollte zur besseren Lesbarkeit identisch mit dem **pathTitle** sein.
* Bei Erstellung der Dateien muss sich an das Template der jeweiligen Ebene gehalten werden. Die Templates liegen im Katalog unter der jeweiligen Ebene und haben die Dateiendung .tmpl
* Es ist darauf zu achten, dass der **pathTitle** der Dateien identisch mit dem **Ordnernamen **des jeweiligen Themas, der Lektion oder Technologie ist. Hintergrund ist die automatische Generierung von Routes anhand der zugrunde liegenden Ordnerstruktur durch Gatsby. Der **title** eines Dokuments kann frei gewählt werden, dieser ist nur zur Anzeige gedacht.
* Die Anleitung für die jeweiligen Lektionen wird unter die Frontmatter Section des Lektionsdokuments geschrieben. Dabei kann ganz normal in Markdown geschrieben und alle zugehörigen Funktionen verwendet werden. Dazu gehört zum Beispiel die Interpretation von HTML und CSS und die farblich hervorgehobene Anzeige von Code Snippets. Zur Inspiration können sich auch die Beschreibungsdateien anderer Lektionen angeschaut werden.

# Code für neue Lektionen hinterlegen

`Speicherort Lektionen/{{Thema}}/{{Technologie}}/{{Lektion}}/...`

`Typ: Projektordner`

* Code für Lektionen muss unter Lektionen/Thema/Technologie/Lektion abgelegt werden. Hintergrund ist die automatische Generierung des Links, um die Lektion zu laden
* Im Root-Verzeichnis des Projektes sollte sich eine zip-Datei welche das gesamte Projekt enthält befinden, damit studierende die Lektion bei Bedarf auf dem eigenen Rechner ausführen können.
* Lektionen zum Thema **Front-End-Webentwicklung** können in der eingebetteten Stackblitz Instanz bearbeitet werden. Für alle anderen Lektionen muss eine Anleitung wie diese auf dem eigenen Rechner zu bearbeiten ist vorhanden sein.
