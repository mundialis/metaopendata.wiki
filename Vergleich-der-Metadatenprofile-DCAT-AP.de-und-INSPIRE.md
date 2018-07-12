## Betrachtung verschiedener Metadatenprofile
Metadaten werden seit jeher genutzt, um die Auffindbarkeit von Daten zu verbessern. Bereits in der analogen Welt haben sich Findbücher und Kataloge in Bibliotheken und Archiven etabliert. Nach bestimmten (Meta-)Datenmodellen wurden Bücher und Archivalien auffindbar gemacht indem die Karteikarten mit den entsprechenden Metadaten nach bestimmten Systemen sortiert wurden. Mit der digitalen Welt haben sich hierzu eigene Metadatenmodelle und Metadatenformate etabliert. Über Katalogdienste sind über solche Metadaten erfasste Daten recherchierbar. In den verschiedenen Fachdomänen haben sich hierzu, wie bereits, erwähnt, entsprechende eigene Metadatenmodelle etabliert. Entsprechend vielfältig sind die Modelle und Formate zur Erfassung von Metadaten. Daher ist es erforderlich, diejenigen Profile zu identifizieren, die im Rahmen der Machbarkeitsstudie näher betrachtet werden.
Die Machbarkeitsstudie beschäftigt sich im Schwerpunkt mit Metadaten aus dem Geodatenumfeld. Aber auch das Feld der allgemeinen offenen Daten soll im Betrachtungsfokus liegen. Das schränkt die Auswahl der relevanten Metadatenprofile ein. Zum Thema Metadaten und im speziellen Metadaten zu Geodaten gibt es eine Reihe von Standards der International Standardization Organization (ISO). Dies sind im Einzelnen die Normen ISO 19115, ISO 19119 und ISO 19139. Diese setzen die zur Beschreibung von Geodaten und Geodiensten notwendigen Informationen fest und definieren somit ein Metadatenmodell für Geodaten und -dienste. Gleichfalls definieren die ISO Standards ein Anwendungsschema im XML-Format (Extensible Markup Language) anhand dessen Geo-Metadaten im XML-Format erfasst werden können. Dieses Metadatenmodell besitzt im Umfeld von Geodateninfrastrukturen eine weite Verbreitung. So findet das ISO-Metadatenmodell insbesondere im Rahmen der europäischen INSPIRE-Richtlinie Verwendung. Die entsprechenden Verordnungen der INSPIRE-Richtlinie verpflichten die Mitgliedstaaten rechtsverbindlich zur Nutzung eines speziellen INSPIRE-Profils dieses ISO-Metadatenmodells. Die europäische Geodateninfrastruktur verfügt dadurch über ein ausgereiftes Metadatenmodell. Durch den bereits weit fortgeschrittenen Umsetzungsstand, insbesondere bei der Umsetzung konformer Metadaten, bietet es sich für die Machbarkeitsstudie an, die europäische Geodateninfrastruktur INSPIRE mindestens für die Teilregion Deutschland näher zu betrachten. Vor dem Hintergrund des bereits vorhandenen sehr großen und vor allem auch im Internet verfügbaren Datenbestandes stellt INSPIRE ein optimales Testfeld für die Machbarkeitsstudie dar.
Im Rahmen der Machbarkeitsstudie sollen allgemeine offene Daten neben der Fachdomäne der Geo-IT ebenfalls berücksichtigt werden. In der internationalen Open Data Community hat sich der vom W3C entwickelte Standard Data Catalog Vocabulary (DCAT) etabliert. Auch hier gibt es Initiativen auf europäischer Ebene, die zur Entwicklung des DCAT-Application Profile (DCAT-AP) geführt haben. In Deutschland wurde im Rahmen der Entwicklung des Portals für offene Verwaltungsdaten GovData ein auf DCAT-AP basierendes Profil entwickelt. Dieses Profil mit der Bezeichnung DCAT-AP.de erweitert die europäische Version von DCAT, DCAT-AP um Felder, die speziell in Deutschland zur Beschreibung von Daten notwendig sind. Im Juni 2018 hat der IT-Planungsrat für den bestehenden Standardisierungsbedarf "einheitliche Metadatenstruktur für offene Verwaltungsdaten" den Standard DCAT-AP.de als verbindlich beschlossen. Damit sind in Zukunft sämtliche Verwaltungsdaten mit einem dem Standard DCAT-AP.de entsprechenden Metadatensatz zu beschreiben. Deshalb ist es sinnvoll, das Metadatenprofil DCAT-AP.de im Rahmen der Machbarkeitsstudie zu berücksichtigen. Hier besteht die Möglichkeit das Verwertungspotential der Machbarkeitstudie erheblich zu erhöhen.
Mit der Betrachtung dieser beiden Metadatenprofile kann der Umfang der zu betrachtenden Datendomänen bereits vollständig abgedeckt werden. Daher beschränkt sich die Studie darauf, die beiden beschriebenen Standards miteinander zu vergleichen und im Weiteren für den Proof of Concept zu berücksichtigen.

## Betrachtung des DCAT-AP.de-Metadatenprofils
Das Metadatenprofil DCAT-AP.de dient der Beschreibung von Verwaltungsdaten. Dementsprechend liegt der Fokus nicht in der Abbildung räumlicher Attribute, wie dies beim ISO-basierten Metadatenprofil von INSPIRE der Fall ist. DCAT-AP.de fällt allerdings durch einen schmal gehaltenen Anteil von Pflichtattributen auf und ist dadurch besonders attraktiv für die schnelle Erfassung von Metadaten. Die folgende Tabelle zeigt die verpflichtenden Felder für einen DCAT-AP.de-konformen Metadatensatz. Dabei wurde bereits berücksichtigt, das XML-Encoding für DCAT-AP.de zu betrachten, da so eine bessere Vergleichbarkeit mit dem INSPIRE-Metadatenprofil möglich ist.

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
| dcat:Dataset/dct:description | Datenstrukturbeschreibung |
| dcat:Dataset/dct:title | Datenstrukturbezeichnung |
| dcat:Distribution/dcat:accessURL | Distribution |

## Betrachtung des INSPIRE-Metadatenprofils
Die technischen Richtlinien zur Umsetzung von INSPIRE-Metadaten geben derzeit ausschließlich das XML-Encoding zur Implementierung vor. Daher betrachtet die folgende Tabelle entsprechend die XPath´s der Attribute des XML-Formates für INSPIRE-Metadaten. Im Vergleich zum DCAT-AP.de-Profil fällt auf, dass die Tiefe der Pfade höher ist, wodurch das INSPIRE-Modell sich komplexer darstellt. Auch besitzt dieses Profil fast doppelt so viele Pflichtfelder, als das DCAT-AP.de-Profil, dadurch ist die Metadatenerfassung mittels dieses Formates aufwändiger.

| XPath  | Beschreibung |
| ------------- | ------------- |
| gmd:hierarchyLevel/gmd:MD_ScopeCode/@codeListValue | Typ der beschriebenen Ressource |
| gmd:distributionInfo/*/gmd:transferOptions/*/gmd:onLine/gmd:CI_OnlineResource/gmd:linkage/gmd:URL | URL zum Datensatz |
| gmd:citation/gmd:CI_Citation/gmd:identifier/*/gmd:code | Identifikator für Datensatz |
| gmd:language/gmd:LanguageCode | Sprache des Datensatzes |
| gmd:citation/gmd:CI_Citation/gmd:title | Titel der Ressource |
| gmd:abstract | Beschreibung der Ressource |
| gmd:topicCategory | Thema des Datensates |
| gmd:descriptiveKeywords/gmd:MD_Keywords/gmd:thesaurusName/gmd:CI_Citation | Katalog für Schlagwörter|
| gmd:descriptiveKeywords/gmd:MD_Keywords | Schlagwörter zum Datensatz |
| gmd:extent/gmd:EX_Extent/gmd:geographicElement/gmd:EX_GeographicBoundingBox | Räumliche Abdeckung des Datensatzes |
| gmd:referenceSystemInfo/gmd:MD_ReferenceSystem/gmd:referenceSystemIdentifier/gmd:RS_Identifier | Genutztes Koordinatenreferenzsystem |
| gmd:spatialRepresentationType/gmd:MD_SpatialRepresentationTypeCode | Geodatentyp |
| gmd:referenceSystemInfo/gmd:MD_ReferenceSystem/gmd:referenceSystemIdentifier/gmd:RS_Identifier | Genutztes temporales Referenzsystem |
| gmd:characterSet/gmd:MD_CharacterSetCode | Encoding |
| gmd:distributionFormat/gmd:MD_Format | Datenformat |
| gmd:citation/gmd:CI_Citation/gmd:date/gmd:CI_Date/gmd:date | Erstellungsdatum / letzte Revision |
| gmd:spatialResolution | Räumliche Auflösung |
| gmd:dataQualityInfo/gmd:DQ:DataQuality/gmd:report/gmd:DQ_DomainConsistency/gmd:result | Infos zur Datenqualität |
| gmd:lineage/gmd:LI_Lineage/gmd:statement | Qualitätssicherungsverfahren |
|gmd:accessConstraints/gmd:MD_RestrictionCode | Zugriffsbedingungen |
| gmd:otherConstraints/gmx:Anchor | Detaillierung der Zugriffsbedingungen |
| gmd:pointOfContact/gmd:CI_ResponsibleParty/gmd:organisationName | Verantwortliche Stelle |
| gmd:pointOfContact/gmd:CI_ResponsibleParty/gmd:contactInfo/gmd:CI_Contact/gmd:address/gmd:CI_Address/gmd:electronicMailAddress | Kontakt-E-Mailadresse |
| gmd:pointOfContact/gmd:CI_ResponsibleParty/gmd:role/gmd:CI_RoleCode | Festlegung der Rolle der verantwortlichen Stelle |
| gmd:MD_Metadata/gmd:dateStamp | Aktualisierungsdatum |

## Näherer Vergleich der beiden Profile
Die folgende Tabelle zeigt eine Zusammenschau der Pflichtelementen. Zusätzlich wurden die im jeweils anderen Profil optionalen Entsprechungen zu den Pflichtfeldern hinzugefügt.

| Feld DCAT-AP.de  | Beschreibung DCAT-AP.de | Verpflichtungsgrad DCAT-AP.de (P,O) | Feld INSPIRE | Beschreibung INSPIRE | Verpflichtungsgrad INSPIRE (P,O) |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| foaf:Agent/foaf:name | Verantwortliche Stelle | P | gmd:pointOfContact/gmd:CI_ResponsibleParty/gmd:organisationName | Verantwortliche Stelle | P |
| skos:Concept/skos:prefLabel | Kategorie | P | gmd:topicCategory | Thema des Datensates | P |
| skos:ConceptScheme/dct:title | Kategorieschema | P | - | - | - |
| dcat:Catalog/dct:description | Katalogbeschreibung | P | - | Über den Metadatendienst möglich | - |
| dcat:Catalog/dct:publisher | Katalogbereitsteller | P | - | Über den Metadatendienst möglich | - |
| dcat:Catalog/dct:title | Katalogbezeichnung | P | - | Über den Metadatendienst möglich | - |
| dcat:CatalogRecord/dct:modified | Aktualisierungsdatum | P | gmd:MD_Metadata/gmd:dateStamp | Aktualisierungsdatum | P |
| dcat:CatalogRecord/foaf:primaryTopic | Verknüpfung mit der Datenstruktur | P | - | - | - |
| dcat:Dataset/dct:description | Datenstrukturbeschreibung | P | gmd:abstract | Beschreibung der Ressource | P |
| dcat:Dataset/dct:title | Datenstrukturbezeichnung | P | | gmd:citation/gmd:CI_Citation/gmd:title | Titel der Ressource | P |
| dcat:Distribution/dcat:accessURL | Distribution | P | gmd:distributionInfo/*/gmd:transferOptions/*/gmd:onLine/gmd:CI_OnlineResource/gmd:linkage/gmd:URL | URL zum Datensatz | P |
| dct:type | Typ der Datenstruktur | O | gmd:hierarchyLevel/gmd:MD_ScopeCode/@codeListValue | Typ der beschriebenen Ressource | P |
| dct:identifier | ID | O | gmd:citation/gmd:CI_Citation/gmd:identifier/*/gmd:code | Identifikator für Datensatz | P |
| dct:language | Sprache des Datensatzes | O | gmd:language/gmd:LanguageCode | Sprache des Datensatzes | P |
| - | - | - | gmd:descriptiveKeywords/gmd:MD_Keywords/gmd:thesaurusName/gmd:CI_Citation | Katalog für Schlagwörter| P |
| dcat:keyword | Schlagwort | O | gmd:descriptiveKeywords/gmd:MD_Keywords | Schlagwörterzum Datensatz | P |
| dct:spatial | Räumliche Abdeckung | O | gmd:extent/gmd:EX_Extent/gmd:geographicElement/gmd:EX_GeographicBoundingBox | Räumliche Abdeckung des Datensatzes | P |
| - | - | - | gmd:referenceSystemInfo/gmd:MD_ReferenceSystem/gmd:referenceSystemIdentifier/gmd:RS_Identifier | Genutztes Koordinatenreferenzsystem | P |
| - | - | - | gmd:spatialRepresentationType/gmd:MD_SpatialRepresentationTypeCode | Geodatentyp | P |
| - | - | - | gmd:referenceSystemInfo/gmd:MD_ReferenceSystem/gmd:referenceSystemIdentifier/gmd:RS_Identifier | Genutztes temporales Referenzsystem | P |
| - | - | - | gmd:characterSet/gmd:MD_CharacterSetCode | Encoding | P |
| dct:format | Datenformat | O | gmd:distributionFormat/gmd:MD_Format | Datenformat | P |
| dct:issued | Veröffentlichungsdatum | O | gmd:citation/gmd:CI_Citation/gmd:date/gmd:CI_Date/gmd:date | Erstellungsdatum / letzte Revision | P |
| dcatde:politicalGe
ocodingLevelURI | Ebene der geopolitischen Abdeckung | O | gmd:spatialResolution | Räumliche Auflösung | P |
| dct:conformsTo | Application Profile der Daten | O | gmd:dataQualityInfo/gmd:DQ:DataQuality/gmd:report/gmd:DQ_DomainConsistency/gmd:result | Infos zur Datenqualität | P |
| dcatde:qualityProc
essURI | Qualitätssicherungsverfahren | O | gmd:lineage/gmd:LI_Lineage/gmd:statement | Qualitätssicherungsverfahren | P |
| dct:rights | Nutzungsbestimmungen | O | gmd:accessConstraints/gmd:MD_RestrictionCode | Zugriffsbedingungen | P |
| dct:rights | Nutzungsbestimmungen | O | gmd:otherConstraints/gmx:Anchor | Detaillierung der Zugriffsbedingungen | P |
| dcat:contactPoint | Kontakt | O | gmd:pointOfContact/gmd:CI_ResponsibleParty/gmd:contactInfo/gmd:CI_Contact/gmd:address/gmd:CI_Address/gmd:electronicMailAddress | Kontakt-E-Mailadresse | P |
| dcat:contactPoint | Kontakt | O | gmd:pointOfContact/gmd:CI_ResponsibleParty/gmd:role/gmd:CI_RoleCode | Festlegung der Rolle der verantwortlichen Stelle | P |