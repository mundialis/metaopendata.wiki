# **Logischer Systemkontext**
_[Abb., die auch klare Abgrenzungen vornimmt: was ist „intern“, was „extern“ aus Sicht MetaOpenData, was ist also im Scope und was nicht. - geht nicht bis auf Einzelkomponenten runter, sondern ist eine Stufe abstrakter]_
## **Komponentenüberblick**
_[hier die aktuell in Überarbeitung befindliche Architekturskizze einarbeiten]_

Die Informationen über Daten (Metadaten) können grundsätzlich nach zwei unterschiedlichen Verfahren generiert werden:
1. durch Ableitung aus den Daten selbst, wie dies im unteren Teil der Abbildung zu erkennen ist, und
2. über Deep-Learning-Methoden, wobei für die Erfassung von benötigten „Trainingsdaten“ sogenannte Harvester verwendet werden. Diese beziehen automatisiert Metadaten aus externen Quellen . Dabei nutzen sie standardisierte CSW-Dienste (Catalogue Service for the Web, das ist ein OGC-Standard), dargestellt im rechten Bildbereich.
Die beiden Verfahren können in einem hybriden Ansatz kombiniert werden.

## **Komponentenbeschreibung**
### Data-Interpreter
Beim ersten der genannten Verfahren (der Ableitung der Metadaten aus den Daten selbst) werden bspw. die sog. Header-Dateien aus Rasterdaten (bspw. Sentinel Satellitendaten) ausgelesen. Daraus können bereits relevante Informationen über Datentyp (bspw. Geotiffs), räumliche Auflösung (Pixelgröße), räumliche Abdeckung oder die Projektion der Daten extrahiert werden.
Der sogenannte „Data-Interpreter“ extrahiert deartige Informationen aus den Daten, wobei der Zugriff daraus über Datenbanken, Datenverzeichnisse oder über Geodatendienste wie Web Map Service (WMS), Web Feature Service (WFS) und Web Coverage Service (WCS) geschieht, welche Geodaten und dazugehörige Beschreibungen über das Internet anbieten.

### ActiniaGDI-Harvester
Im zweiten der oben genannten Ansätze, dem Harvesting, werden über den von mundialis entwickelten „ActiniaGDI-Harvester“ (GDI = Geodateninfrastruktur) Metadaten von externen Katalogen (Verzeichnisse von Geodaten, Geodiensten und Metadaten) oder Knoten „geerntet“. In den Katalogen bzw. Knoten sind Metadaten zu gleichen Datentypen in ggf. unterschiedlichen Metadatenprofilen hinterlegt . Als Katalogdienste analysieren CSWs die Inhalte von anderen Katalogen und halten diverse Metadaten für  Geodatendienste und Geodaten vor. Clients befragen CSWs zum Beispiel, um herauszufinden, welche WMS/WFS-Dienste existieren und welche Fähigkeiten bzw. Eigenschaften diese besitzen. Ein CSW liefert Metadatensätze als Abfrageergebnisse (z.B. in XML), die der ActiniaGDI-Harvester parst und dem Deep-Learning-Interpreter als Eingangs-Trainingsdaten zur Verfügung stellt.

### Deep-Learning-Interpreter
Der „Deep-Learning-Interpreter“ ist ein Machine-Learning-Verfahren, das anhand bestehender (Meta-) Daten lernen kann, Objekte (Daten) zu identifizieren bzw. Daten automatisch mit geeigneten Metadaten zu beschreiben, also Metadaten selbstständig – ohne manuelle Eingabe - zu generieren. Dazu wird jedoch eine ausreichend große Menge Trainingsdaten benötigt. Durch das Abrufen mehrerer Kataloge sollen daher einerseits relevante Datenbestände aufgefunden und andererseits ausreichend umfassende Trainingsdaten für den Deep-Learning-Interpreter generiert werden.

### ActiniaGDI-CSW-Writer
Über den „ActiniaGDI-CSW-Writer“ ist es schließlich möglich, mit Hilfe einer Metadaten-Suchmaschine (z. B. der Open Source Software Geonetwork Open Source), die über eine graphische Benutzeroberfläche (Graphical User Interface = GUI) zugänglich ist, auf die Metadatenbank zuzugreifen und eigene Metadaten zu generieren. Somit fungiert der eigene Server wiederum als CSW-Knoten, aus dem von anderen entfernten Katalogen Metadaten bezogen werden können.