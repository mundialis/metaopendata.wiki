# Copernicus Marine Environment Monitoring Service
Die Fachkoordination in DEU für den **Copernicus Marine Environment Monitoring Service** (CMEMS, http://marine.copernicus.eu/) ist beim Bundesamt für Seeschifffahrt und Hydrographie (BSH, siehe: http://www.d-copernicus.de/programm/netzwerk/nationale-fachkoordinatoren/), und damit im Geschäftsbereich des BMVI.

Vollständige Liste mit Datensätzen: [CMEMS Online-Katalog](http://marine.copernicus.eu/wp-content/uploads/catalogue-cmems.pdf)

Thematisch umfasst das Portfolio:
* Strömungsgeschwindigkeit
* Temperatur
* Salzgehalt
* Seegang und Wind
* Wasserfärbung/Trübung
* Chlorophyll
* Plankton
* Sauerstoff
* Nährstoffe
* Primärproduktion
* Reflektanz
* Meereisbedeckung 
* Meereisdrift
* Meeresspiegelhöhe
* Mixed layer thickness

Datentypen/Zugriff:
* WMS
* Datendownload

Metadaten im CMEMS Portal (ISO_19139):
* Beispiel Metadaten als *.XML: http://cmems-resources.cls.fr/?option=com_csw&view=details&tab=info&product_id=GLOBAL_ANALYSIS_FORECAST_PHYS_001_015&format=xml 
* Beispiel Dateninformationsblatt als *.pdf: http://cmems-resources.cls.fr/?option=com_csw&view=details&tab=info&product_id=GLOBAL_ANALYSIS_FORECAST_PHYS_001_015&format=docpdf  Hier sind folgende Attribute bzw. "Metadaten" hinterlegt:

* PRODUCT IDENTIFIER
* GEOGRAPHICAL COVERAGE
* VARIABLES
* OBSERVATION/MODELS
* PRODUCT TYPE
* PROCESSING LEVEL
* DATA ASSIMILATION
* SPATIAL RESOLUTION
* VERTICAL COVERAGE (m)
* COORDINATE REFERENCE SYSTEM
* FEATURE TYPE
* TEMPORAL COVERAGE
* TEMPORAL RESOLUTION
* UPDATE FREQUENCY
* PRODUCTION UNIT
* Short description
* Detailed description
* Processing information
* References

***
Auf dem Portal **mCLOUD** (https://www.mcloud.de/) befindet sich ein Überblick zu Daten (z.Zt. 652 Datensätze bzw. Verweise auf Datenbanken, bspw. Sentinel Hub oder GeoSeaPortal des BSH) aus dem BMVI Geschäftsbereich. 

Thematisch umfasst das Portfolio:
* Klima und Wetter
* Straßen
* Wasserstraßen und Gewässer
* Bahn
* Infrastruktur
* Luft- und Raumfahrt

Datentypen/Zugriff:
* WMS
* WFS
* atomfeed
* portal
* FTP
* api
* sos
* wmts
* dateidownload

"Metadaten" i.d. mCLOUD:
* Bereitgestellt durch / Datenanbieter
* Nutzungsbestimmung/Lizenz
* Downloads
* Kategorien

Datenhaltende Stellen, auf die in mCLOUD verwiesen wird:
* Geoportal der BfG (https://geoportal.bafg.de/portal/Start.do)
* GeoSeaPortal BSH (https://www.geoseaportal.de/mapapps/?lang=de   (ISO 19115, 19199, ggf. weitere) und   https://gdiwiki.bsh.de/wiki/index.php/%C3%9Cberblick_GDI-BSH)
* marine.daten.infrastruktur.deutschland - MDI-DE (http://projekt.mdi-de.org/services/nokis.html), Metadaten in der MDI_DE: https://izw.baw.de/die-kueste/0/k082105.pdf
* Wasserstraßen- und Schifffahrtsverwaltung des Bundes (https://www.portaltideelbe.de/Funktionen/Liste_der_vorhandenen_Daten/index.php.html)
* DB (https://data.deutschebahn.com/)

Zu Sentinel Daten (beziehen sich auf mCLOUD auf das jew. Sensorsystem, NICHT auf einzelne Datensätze):
* Sensor
* Repeat rate
* Launch date
* Archiving start date
* Mission Status


***

Weitere Informationen zu den Sentinel-2 (optical) und 1 (radar) metadata *.xml files:

_[Wird noch aufbereitet]_

Downlaod von Sentinel-XML Dateien: https://pypi.org/project/sentinelsat/

https://sentinel.esa.int/documents/247904/349490/S2_MSI_Product_Specification.pdf
und

https://sentinel.esa.int/documents/247904/349449/Sentinel-1_Product_Specification.pdf
https://sentinel.esa.int/web/sentinel/user-guides/sentinel-1-sar/data-formats/safe-specification
