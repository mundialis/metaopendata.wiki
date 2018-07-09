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
| 
 ./gmd:identificationInfo[1]/*/gmd:citation/gmd:CI_Citation/gmd:date/gmd:CI_Date[gmd:dateType/gmd:CI_DateTypeCode/(@codeList='http://www.isotc211.org/2005/resources/codeList.xml#CI_DateTypeCode' and (@codeListValue='creation'))]/gmd:date/gco:Date | Erstellungsdatum |
| gmd:dataQualityInfo/*/gmd:lineage/*/gmd:statement | Info zur Datenqualität |
|./gmd:identificationInfo/*/gmd:MD_DataIdentification/*/gmd:spatialResolution | Räumliche Auflösung |
| gmd:dataQualityInfo/*/gmd:report/*/gmd:result | Konformität zu Interoperabilitätsanforderungen |
|./gmd:identificationInfo/*/gmd:MD_DataIdentification/*/gmd:resourceConstraints/* | Zugriffsbedingungen |
| ./gmd:identificationInfo/*/gmd:resourceConstraints/*/gmd:useLimitation |  Limitierungen beim Zugriff |
| ./gmd:organisationName | Verantwortliche Stelle |
| ./gmd:contactInfo//gmd:address//gmd:electronicMailAddress | Kontakt-E-Mailadresse |
| gmd:language | Sprache des Metadatensatzes |
