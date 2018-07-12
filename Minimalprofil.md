# Definition des Minimalprofils
Auf der Basis des Vergleichs der Metadatenprofile von DCAT-AP.de und INSPIRE ist es notwendig, für die automatisierte Metadatenerzeugung im Proof of Concept im Vorfeld ein Profil von Metadatenfeldern zu definieren, welches den kleinsten gemeinsamen Nenner der beiden Metadatenstandards abdeckt. Das im folgenden aufgeführte Metadatenprofil berücksichtigt dabei ausschließlich Felder, die mit den beiden Metadatenstandards ohne Erweiterungen des Datenmodells abbildbar sind. Darüber hinaus...
Die folgende Tabelle zeigt die Metadatenfelder, die mit den beiden betrachteten Metadatenstandards gleichermaßen abbildbar sind.

| Feld DCAT-AP.de  | Beschreibung DCAT-AP.de | Verpflichtungsgrad DCAT-AP.de (P,O) | Feld INSPIRE | Beschreibung INSPIRE | Verpflichtungsgrad INSPIRE (P,O) |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| foaf:Agent/foaf:name | Verantwortliche Stelle | P | gmd:pointOfContact/gmd:CI_ResponsibleParty/gmd:organisationName | Verantwortliche Stelle | P |
| skos:Concept/skos:prefLabel | Kategorie | P | gmd:topicCategory | Thema des Datensates | P |
| dcat:CatalogRecord/dct:modified | Aktualisierungsdatum | P | gmd:MD_Metadata/gmd:dateStamp | Aktualisierungsdatum | P |
| dcat:Dataset/dct:description | Datenstrukturbeschreibung | P | gmd:abstract | Beschreibung der Ressource | P |
| dcat:Dataset/dct:title | Datenstrukturbezeichnung | P | gmd:citation/gmd:CI_Citation/gmd:title | Titel der Ressource | P |
| dcat:Distribution/dcat:accessURL | Distribution | P | gmd:distributionInfo/*/gmd:transferOptions/*/gmd:onLine/gmd:CI_OnlineResource/gmd:linkage/gmd:URL | URL zum Datensatz | P |
| dct:type | Typ der Datenstruktur | O | gmd:hierarchyLevel/gmd:MD_ScopeCode/@codeListValue | Typ der beschriebenen Ressource | P |
| dct:identifier | ID | O | gmd:citation/gmd:CI_Citation/gmd:identifier/*/gmd:code | Identifikator für Datensatz | P |
| dct:language | Sprache des Datensatzes | O | gmd:language/gmd:LanguageCode | Sprache des Datensatzes | P |
| dcat:keyword | Schlagwort | O | gmd:descriptiveKeywords/gmd:MD_Keywords | Schlagwörterzum Datensatz | P |
| dct:spatial | Räumliche Abdeckung | O | gmd:extent/gmd:EX_Extent/gmd:geographicElement/gmd:EX_GeographicBoundingBox | Räumliche Abdeckung des Datensatzes | P |
| dct:format | Datenformat | O | gmd:distributionFormat/gmd:MD_Format | Datenformat | P |
| dct:issued | Veröffentlichungsdatum | O | gmd:citation/gmd:CI_Citation/gmd:date/gmd:CI_Date/gmd:date | Erstellungsdatum / letzte Revision | P |
| dcatde:politicalGeocodingLevelURI | Ebene der geopolitischen Abdeckung | O | gmd:spatialResolution | Räumliche Auflösung | P |
| dct:conformsTo | Application Profile der Daten | O | gmd:dataQualityInfo/gmd:DQ:DataQuality/gmd:report/gmd:DQ_DomainConsistency/gmd:result | Infos zur Datenqualität | P |
| dcatde:qualityProcessURI | Qualitätssicherungsverfahren | O | gmd:lineage/gmd:LI_Lineage/gmd:statement | Qualitätssicherungsverfahren | P |
| dct:rights | Nutzungsbestimmungen | O | gmd:accessConstraints/gmd:MD_RestrictionCode | Zugriffsbedingungen | P |
| dct:rights | Nutzungsbestimmungen | O | gmd:otherConstraints/gmx:Anchor | Detaillierung der Zugriffsbedingungen | P |
| dcat:contactPoint | Kontakt | O | gmd:pointOfContact/gmd:CI_ResponsibleParty/gmd:contactInfo/gmd:CI_Contact/gmd:address/gmd:CI_Address/gmd:electronicMailAddress | Kontakt-E-Mailadresse | P |
| dcat:contactPoint | Kontakt | O | gmd:pointOfContact/gmd:CI_ResponsibleParty/gmd:role/gmd:CI_RoleCode | Festlegung der Rolle der verantwortlichen Stelle | P |
