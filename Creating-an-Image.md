This example describes the creation of the image <http://data.globalchange.gov/image/26fc56f4-b4e0-425b-adc8-14c6d961d558>.
![](http://data.globalchange.gov/assets/22/05/f91f3e0f9de762a469592dc44804/.thumb-fca6de6f-6e79-4937-9aff-984939354c79.png)

```
@prefix bibo: <http://purl.org/ontology/bibo/> . 
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix dcmitype: <http://purl.org/dc/dcmitype/> .
@prefix gcis: <http://data.globalchange.gov/gcis.owl#> .
@prefix org: <http://www.w3.org/ns/org#> .
@prefix prov: <http://www.w3.org/ns/prov#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix dwc: <http://rs.tdwg.org/dwc/terms/> .
@prefix geo: <http://www.w3.org/2003/01/geo/wgs84_pos#> .
@prefix : <http://data.globalchange.gov/image> .

:26fc56f4-b4e0-425b-adc8-14c6d961d558
   a prov:Entity; a gcis:Image; a bibo:Image; a gcis:Publication; a dcmitype:Image;
   gcis:isImageOf <http://data.globalchange.gov/report/nca3/chapter/our-changing-climate/figure/global-temperature-and-carbon-dioxide>;
   dcterms:isPartOf <http://data.globalchange.gov/report/nca3/chapter/our-changing-climate/figure/global-temperature-and-carbon-dioxide>;
   dcterms:created "2013-07-31T14:30:05"^^xsd:dateTime;
   gcis:description "Carbon dioxide impacts temperatures"^^xsd:string;
   dcterms:identifier :26fc56f4-b4e0-425b-adc8-14c6d961d558;
   gcis:northBoundLatitude "90.00"^^xsd:float;
   dwc:decimalLatitude "90.00";
   geo:lat "90.00";
   gcis:southBoundLatitude "-90.00^^"xsd:float;
   dwc:decimalLatitude "-90.00";
   geo:lat "-90.00";
   gcis:westBoundLongitude "180.00"^^xsd:float;
   dwc:decimalLongitude "180.00";
   geo:long "180.00";
   gcis:eastBoundLongitude "-180.00"^^xsd:float;
   dwc:decimalLongitude "-180.00";
   geo:long "-180.00";
   gcis:atLocation "upper left"^^xsd:string;
   prov:atLocation "upper left"^^xsd:string;
   dcterms:dateSubmitted ""^^xsd:date;
   gcis:endedAt "2012-12-31T23:59:59"^^xsd:dateTime;
   gcis:startedAt "1880-01-01T00:00:00"^^xsd:dateTime;
   dcterms:title "Global Temperature and Carbon Dioxide"^^xsd:string;      
   rdf:label "Global Temperature and Carbon Dioxide"^^xsd:string;
   prov:label "Global Temperature and Carbon Dioxide"^^xsd:string;
   dcterms:subject "temperature, carbon dioxide, global, observed"^^xsd:string.

:826fc56f4-b4e0-425b-adc8-14c6d961d558
        prov:wasDerivedFrom <http://data.globalchange.gov/dataset/nca3-ncdc-gst-anomalies-r201307>;
        prov:wasDerivedFrom <http://data.globalchange.gov/dataset/nca3-epi-co2-r201307>.

<http://data.globalchange.gov/report/nca3/chapter/our-changing-climate/figure/global-temperature-and-carbon-dioxide> a prov:Entity, a gcis:figure.

<http://data.globalchange.gov/report/nca3/chapter/our-changing-climate/figure/global-temperature-and-carbon-dioxide> a prov:Entity, a gcis:figure.

<http://data.globalchange.gov/dataset/nca3-ncdc-gst-anomalies-r201307> a dcmitype:dataset; a   
        gcis:dataset.
```