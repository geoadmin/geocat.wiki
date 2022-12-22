Important changes for the end users due to the migration of geocat.ch from the geonetwork version 3.x to 4.x.
# Links:
**API**
| V3.10   | V4.2 |
| ----------- | ----------- |
|```https://www.geocat.ch/geonetwork/srv/api/0.1/records/{uuid} ``` | ```https://www.geocat.ch/geonetwork/srv/api/records/{uuid} ```|   

**csw-endpoint**
| V3.10   | V4.2 |
| ----------- | ----------- |
| ```https://www.geocat.ch/geonetwork/srv/fre/csw-{ORG-Name}```| ```https://www.geocat.ch/geonetwork/{ORG-Name}/ger/csw)```|       

**xml.metadata.get**
| V3.10   | V4.2 |
| ----------- | ----------- |
| ```https://www.geocat.ch/geonetwork/srv/ger/xml.metadata.get?uuid={uuid} ```| ```https://www.geocat.ch/geonetwork/srv/api/records/{uuid}/formatters/xml ```|   

**Permalink**
| V3.10   | V4.2 |
| ----------- | ----------- |
| ```https://www.geocat.ch/geonetwork/srv/{lang}/md.viewer#/full_view/{uuid}```| ```https://www.geocat.ch/geonetwork/srv/{lang}/md.viewer#/full_view/{uuid}```  |     


**XSL-Formatter**
| V3.10   | V4.2 |
| ----------- | ----------- |
| ```https://www.geocat.ch/geonetwork/srv/{lang}/md.format.html?uuid={uuid}&xsl={formatter_id}```| ```https://geocat.ch/geonetwork/srv/api/records/{uuid}/formatters/{formatter_id}?language={lang}```| 


    
