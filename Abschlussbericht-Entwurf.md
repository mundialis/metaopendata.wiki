**# Inhalt**

* Einleitung	
  * Über dieses Dokument	
* Aufgabenstellung und Rahmenbedingungen	
  * Ausgangssituation	
  * Innovationsbezug & Gesamtziel des Vorhabens	
* Software-Architektur	
  * Logischer Systemkontext	
  * Komponentenüberblick
  * Komponentenbeschreibung	
    * Data-Interpreter
    * ActiniaGDI-Harvester	
    * Deep-Learning-Interpreter	
    * ActiniaGDI-CSW-Writer
    * GeoNetwork OpenSource	
* Schnittstellenarchitektur	
  * Schnittstelle XY	
    * Datensicht der Schnittstelle	
    * Schnittstellenfunktionalität	
      * Schnittstellenlogik
      * Schnittstellenprotokoll	
      * Fehlererkennung und -behandlung	
      * Zuordnung von Prozessen, Anwendungsfällen, Komponenten	
* Datenarchitektur	
  * Logisches Datenmodell	
  * Physisches Datenmodell	
  * Datenbank	
  * Mengengerüst	

## Einleitung
### Über dieses Dokument
Die Beschreibung der Architektur soll aufzeigen, wie das Projektziel, die automatisierte Erfassung von Metadaten, technisch umgesetzt werden kann. 
Sie dient gleichzeitig als Architekturdokument für den im Projektumfang enthaltenen Proof of Concepts (Prototypen).

## Aufgabenstellung und Rahmenbedingungen
### Ausgangssituation
Der freie und unbeschränkte Zugang zu Daten ist das zentrale Element des Open Data Gedankens. Dieses Ziel ist durch alleinige Bereitstellung von Daten nicht zu erreichen, denn die bereitgestellten Daten müssen für Interessierte Nutzer auch auffindbar sein. Gerade im Kontext des Bundesministeriums für Verkehr und Digitale Infrastruktur ist dies eine zentrale Anforderung in Bezug auf die riesigen Datenschätze des Geschäftsbereiches.
Die beiden Unternehmen mundialis GmbH & Co KG und Sopra Steria Consulting haben ihre Expertise in den Bereichen Geo-IT, Open Data, Big Data und Deep Learning gebündelt und im Zuge des Vorhabens „MetaOpenData“ im Rahmen des Modernitätsfonds mFUND die Machbarkeit von Maßnahmen zur Verbesserung der Auffindbarkeit von Daten untersucht.
Im Fokus stand hierbei die Erarbeitung von Lösungsansätzen zur Metadatenautomatisierung, die durch Deep Learning Verfahren angereichert zur Verbesserung der Datenauffindbarkeit auch hinsichtlich unterschiedlicher Suchkontexte führen soll. 
Für diese Maßnahmen sehen die Projektbeteiligten insgesamt ein sehr großes Einsparpotential hinsichtlich der bisher für Metadatenerstellung und -pflege notwendigen personellen, finanziellen und zeitlichen Aufwände. Ebenfalls erwarten die Beteiligten von den erarbeiteten Lösungsansätzen, dass sie geeignet sind, die Hürden für die Datenbereitstellung auf der Anbieterseite zu senken und resultierend die öffentlich zur Verfügung stehende Datenbasis quantitativ wie auch qualitativ aufzuwerten.
Insbesondere der Einsatz von Deep-Learning Verfahren, welche bislang in den Bereichen Geo-IT und Open Data keine große Bedeutung besitzen, verfügen über das Potential, auf disruptive Art und Weise dazu beizutragen, bisherige Verfahren der Metadatenbereitstellung auf den Kopf zu stellen und neue Möglichkeiten der Datenrecherche zu ermöglichen.

### Innovationsbezug & Gesamtziel des Vorhabens
Das Gesamtziel des Vorhabens im Rahmen einer Machbarkeitsstudie ist die Verbesserung der Auffindbarkeit von Daten aus dem Geschäftsbereich des Bundesministeriums für Verkehr und Digitale Infrastruktur (BMVI). Dieses lässt sich in die folgenden Teilziele untergliedern:
* Vereinfachung und Verbesserung des Zugriffs auf Freie Daten und Freie Geodaten  durch automatisierte Anreicherung mit Metadaten und damit Vereinfachung und Optimierung der Metadatenerfassung,–pflege und -bereitstellung.
* Verbesserung der Auffindbarkeit von Daten hinsichtlich ihres Zeitbezuges 
* Optimierung der Metadatenzuordnung durch Verfahren des Deep Learnings
* Evaluation der Machbarkeit möglicher Ansätze zur Metadatenautomatisierung mittels Proof of Concept
* Nachnutzung der Ergebnisse durch Entwicklung einer standardisierten Open Source Lösung zur Metadatenautomatisierung in einer 2. Projektphase

## Software-Architektur
### Logischer Systemkontext
[Abb., die auch klare Abgrenzungen vornimmt: was ist „intern“, was „extern“ aus Sicht MetaOpenData, was ist also im Scope und was nicht. - geht nicht bis auf Einzelkomponenten runter, sondern ist eine Stufe abstrakter]

### Komponentenüberblick
_[hier die aktuell in Überarbeitung befindliche Architekturskizze einarbeiten]_
Die Informationen über Daten (Metadaten) können grundsätzlich nach zwei unterschiedlichen Verfahren generiert werden:
1. durch Ableitung aus den Daten selbst, wie dies im unteren Teil der Abbildung zu erkennen ist, und
2. über Deep-Learning-Methoden, wobei für die Erfassung von benötigten „Trainingsdaten“ sogenannte Harvester verwendet werden. Diese beziehen automatisiert Metadaten aus externen Quellen . Dabei nutzen sie standardisierte CSW-Dienste (Catalogue Service for the Web, das ist ein OGC-Standard), dargestellt im rechten Bildbereich.

Die beiden Verfahren können in einem hybriden Ansatz kombiniert werden.

### Komponentenbeschreibung
...

## Data-Interpreter
Beim ersten der genannten Verfahren (der Ableitung der Metadaten aus den Daten selbst) werden bspw. die sog. Header-Dateien aus Rasterdaten (bspw. Sentinel Satellitendaten) ausgelesen. Daraus können bereits relevante Informationen über Datentyp (bspw. Geotiffs), räumliche Auflösung (Pixelgröße), räumliche Abdeckung oder die Projektion der Daten extrahiert werden.
Der sogenannte „Data-Interpreter“ extrahiert deartige Informationen aus den Daten, wobei der Zugriff daraus über Datenbanken, Datenverzeichnisse oder über Geodatendienste wie Web Map Service (WMS), Web Feature Service (WFS) und Web Coverage Service (WCS) geschieht, welche Geodaten und dazugehörige Beschreibungen über das Internet anbieten.

## ActiniaGDI-Harvester
Im zweiten der oben genannten Ansätze, dem Harvesting, werden über den von mundialis entwickelten „ActiniaGDI-Harvester“ (GDI = Geodateninfrastruktur) Metadaten von externen Katalogen (Verzeichnisse von Geodaten, Geodiensten und Metadaten) oder Knoten „geerntet“. In den Katalogen bzw. Knoten sind Metadaten zu gleichen Datentypen in ggf. unterschiedlichen Metadatenprofilen hinterlegt . Als Katalogdienste analysieren CSWs die Inhalte von anderen Katalogen und halten diverse Metadaten für  Geodatendienste und Geodaten vor. Clients befragen CSWs zum Beispiel, um herauszufinden, welche WMS/WFS-Dienste existieren und welche Fähigkeiten bzw. Eigenschaften diese besitzen. Ein CSW liefert Metadatensätze als Abfrageergebnisse (z.B. in XML), die der ActiniaGDI-Harvester parst und dem Deep-Learning-Interpreter als Eingangs-Trainingsdaten zur Verfügung stellt.

## Deep-Learning-Interpreter
Der „Deep-Learning-Interpreter“ ist ein Machine-Learning-Verfahren, das anhand bestehender (Meta-) Daten lernen kann, Objekte (Daten) zu identifizieren bzw. Daten automatisch mit geeigneten Metadaten zu beschreiben, also Metadaten selbstständig – ohne manuelle Eingabe - zu generieren. Dazu wird jedoch eine ausreichend große Menge Trainingsdaten benötigt. Durch das Abrufen mehrerer Kataloge sollen daher einerseits relevante Datenbestände aufgefunden und andererseits ausreichend umfassende Trainingsdaten für den Deep-Learning-Interpreter generiert werden.

## ActiniaGDI-CSW-Writer
Über den „ActiniaGDI-CSW-Writer“ ist es schließlich möglich, mit Hilfe einer Metadaten-Suchmaschine (z. B. der Open Source Software Geonetwork Open Source), die über eine graphische Benutzeroberfläche (Graphical User Interface = GUI) zugänglich ist, auf die Metadatenbank zuzugreifen und eigene Metadaten zu generieren. Somit fungiert der eigene Server wiederum als CSW-Knoten, aus dem von anderen entfernten Katalogen Metadaten bezogen werden können.

## GNOS
...

## Schnittstellenarchitektur
### Schnittstelle XY

| Eigenschaft  | Ausprägung |
| ------------- | ------------- |
| Art der Kopplung  | □ datei-basiert □ datenbank-basiert □ service-basiert □ Programmierschnittstelle |  
| Aufruf-Antwort-Verhalten  | □ synchron □ asynchron  |               
| Verarbeitungsmodus  | □ online □ Batch  |
| Richtung  | □ eingehend □ ausgehend  |
| Auslöser  | □ Benutzerinteraktion □ Geschäftsereignis □ Technisches Ereignis □ Zeitereignis  |

* Art der Kopplung
tbd.
* Aufruf-Antwort-Verhalten
tbd.
* Verarbeitungsmodus
tbd.
* Richtung
tbd.
* Auslöser
tbd.   

## Datensicht der Schnittstelle
tbd. - hier ggf. das Informations-/Datenmodell innerhalb der Schnittstellenkommunikation beschreiben bzw. benennen (z.B. bei Verwendung von XÖV-Standards oder anderen Schemata)

## Schnittstellenfunktionalität
### Schnittstellenlogik          
tbd. - hier ggf. Berechnungs-/Mapping-Vorschriften und Vor-/Nachearbeitungslogik beschreiben.              
              
### Schnittstellenprotokoll
tbd. - Protokoll(e) benennen und ggf. beschreiben.

### Fehlererkennung und -behandlung
tbd. - hier Prüfungen / Validierungen / Plausilitäten, Fehlercodes, deren Bedeutung und Fehlerbehandlung beschreiben.

### Zuordnung von Prozessen, Anwendungsfällen, Komponenten
tbd. - hier die Use Cases / Anwendungsfälle / Komponenten benennen, die die Schnittstelle nutzen.


## Datenarchitektur
### Logisches Datenmodell
tbd. - das / die logische(n) Datenmodell(e) der Lösung

### Physisches Datenmodell
tbd. - das / die physische(n) Datenmodell(e) der Lösung

### Datenbank
tbd. - Benennung des DBMS und Beschreibung dessen Konfiguration.

### Mengengerüst
tbd. - Angaben zum Datenvolumen und Beschreibung der berücksichtigten / angenommenen Entwicklung der Mengen.