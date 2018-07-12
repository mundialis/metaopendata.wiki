## Betrachtung verschiedener Metadatenprofile
Metadaten werden seit jeher genutzt, um die Auffindbarkeit von Daten zu verbessern. Bereits in der analogen Welt haben sich Findbücher und Kataloge in Bibliotheken und Archiven etabliert. Nach bestimmten (Meta-)Datenmodellen wurden Bücher und Archivalien auffindbar gemacht indem die Karteikarten mit den entsprechenden Metadaten nach bestimmten Systemen sortiert wurden. Mit der digitalen Welt haben sich hierzu eigene Metadatenmodelle und Metadatenformate etabliert. Über Katalogdienste sind über solche Metadaten erfasste Daten recherchierbar. In den verschiedenen Fachdomänen haben sich hierzu, wie bereits, erwähnt, entsprechende eigene Metadatenmodelle etabliert. Entsprechend vielfältig sind die Modelle und Formate zur Erfassung von Metadaten. Daher ist es erforderlich, diejenigen Profile zu identifizieren, die im Rahmen der Machbarkeitsstudie näher betrachtet werden.
Die Machbarkeitsstudie beschäftigt sich im Schwerpunkt mit Metadaten aus dem Geodatenumfeld. Aber auch das Feld der allgemeinen offenen Daten soll im Betrachtungsfokus liegen. Das schränkt die Auswahl der relevanten Metadatenprofile ein. Zum Thema Metadaten und im speziellen Metadaten zu Geodaten gibt es eine Reihe von Standards der International Standardization Organization (ISO). Dies sind im Einzelnen die Normen ISO 19115, ISO 19119 und ISO 19139. Diese setzen die zur Beschreibung von Geodaten und Geodiensten notwendigen Informationen fest und definieren somit ein Metadatenmodell für Geodaten und -dienste. Gleichfalls definieren die ISO Standards ein Anwendungsschema im XML-Format (Extensible Markup Language) anhand dessen Geo-Metadaten im XML-Format erfasst werden können. Dieses Metadatenmodell besitzt im Umfeld von Geodateninfrastrukturen eine weite Verbreitung. So findet das ISO-Metadatenmodell insbesondere im Rahmen der europäischen INSPIRE-Richtlinie Verwendung. Die entsprechenden Verordnungen der INSPIRE-Richtlinie verpflichten die Mitgliedstaaten rechtsverbindlich zur Nutzung eines speziellen INSPIRE-Profils dieses ISO-Metadatenmodells. Die europäische Geodateninfrastruktur verfügt dadurch über ein ausgereiftes Metadatenmodell. Durch den bereits weit fortgeschrittenen Umsetzungsstand, insbesondere bei der Umsetzung konformer Metadaten, bietet es sich für die Machbarkeitsstudie an, die europäische Geodateninfrastruktur INSPIRE mindestens für die Teilregion Deutschland näher zu betrachten. Vor dem Hintergrund des bereits vorhandenen sehr großen und vor allem auch im Internet verfügbaren Datenbestandes stellt INSPIRE ein optimales Testfeld für die Machbarkeitsstudie dar.


## Pflichtfelder DCAT-AP.de

| XPath  | Beschreibung |
| ------------- | ------------- |
| foaf:Agent/foaf:name | Verantwortliche Stelle |
| skos:Concept/skos:prefLabel | Kategorie |
| skos:ConceptScheme/dct:title | Kategorieschema |
| dcat:Catalog/dct:description | Katalogbeschreibung |
| dcat:Catalog/dct:publisher | Katalogbereitsteller |
| dcat:Catalog/dct:title | Katalogbezeichnung |
| dcat:CatalogRecord/dct:modified | Aktualisierungsdatum |
| dcat:CatalogRecord/foaf:primaryTopic | Verknüpfung mit der Datenstruktur |
| spdx:Checksum/spdx:checksumValue | Prüfsumme |
| spdx:Checksum/spdx:algorithm | Prüfsummenalgorithmus |
| dcat:Dataset/dct:description | Datenstrukturbeschreibung |
| dcat:Dataset/dct:title | Datenstrukturbezeichnung |
| dcat:Distribution/dcat:accessURL | Distribution |

## Pflichtfelder INSPIRE

| XPath  | Beschreibung |
| ------------- | ------------- |
| gmd:hierarchyLevel/gmd:MD_ScopeCode/@codeListValue | Typ der beschriebenen Ressource |
| gmd:distributionInfo/*/gmd:transferOptions/*/gmd:onLine/* | URL zum Datensatz |
| gmd:identificationInfo[1]/*/gmd:citation/*/gmd:identifier | Identifikator für Datensatz |
| gmd:identificationInfo[1]/*/gmd:language/gmd:LanguageCode | Sprache des Datensatzes |
| ./gmd:identificationInfo[1]/*/gmd:topicCategory | Thema des Datensates |
| gmd:identificationInfo[1]/*/gmd:descriptiveKeywords/*/gmd:keyword | Schlüsselwörter zum Datensatz |
| gmd:identificationInfo[1]/*/gmd:extent/*/gmd:geographicElement/gmd:EX_GeographicBoundingBox | Räumliche Abdeckung des Datensatzes |
| gmd:identificationInfo[1]/*/gmd:extent/*/gmd:temporalElement/*/gmd:extent/gml:TimePeriod | Gültigkeitszeitraum |
| ./gmd:identificationInfo[1]/*/gmd:citation/gmd:CI_Citation/gmd:date/gmd:CI_Date[gmd:dateType/gmd:CI_DateTypeCode/(@codeList='http://www.isotc211.org/2005/resources/codeList.xml#CI_DateTypeCode' and (@codeListValue='creation'))]/gmd:date/gco:Date | Erstellungsdatum |
| gmd:dataQualityInfo/*/gmd:lineage/*/gmd:statement | Info zur Datenqualität |
|./gmd:identificationInfo/*/gmd:MD_DataIdentification/*/gmd:spatialResolution | Räumliche Auflösung |
| gmd:dataQualityInfo/*/gmd:report/*/gmd:result | Konformität zu Interoperabilitätsanforderungen |
|./gmd:identificationInfo/*/gmd:MD_DataIdentification/*/gmd:resourceConstraints/* | Zugriffsbedingungen |
| ./gmd:identificationInfo/*/gmd:resourceConstraints/*/gmd:useLimitation |  Limitierungen beim Zugriff |
| ./gmd:organisationName | Verantwortliche Stelle |
| ./gmd:contactInfo//gmd:address//gmd:electronicMailAddress | Kontakt-E-Mailadresse |
| gmd:language | Sprache des Metadatensatzes |
