This example describes the creation of the image <http://data.globalchange.gov/image/26fc56f4-b4e0-425b-adc8-14c6d961d558>.
![](http://data.globalchange.gov/assets/22/05/f91f3e0f9de762a469592dc44804/.thumb-fca6de6f-6e79-4937-9aff-984939354c79.png)

{{{{{{
  alice->bob: Test
  bob->alice: Test response
}}}}}}

```
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix gcis: <http://data.globalchange.gov/gcis.owl#> .
@prefix prov: <http://www.w3.org/ns/prov#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix : <http://data.globalchange.gov> .
@prefix nca3 : <http://data.globalchange.gov/report/nca3>

:26fc56f4-b4e0-425b-adc8-14c6d961d558
   a prov:Entity; a gcis:Image;

# An identifier, title and description of the image.
   dcterms:identifier :26fc56f4-b4e0-425b-adc8-14c6d961d558;
   gcis:description "Carbon dioxide impacts temperatures"^^xsd:string;
   dcterms:title "Global Temperature and Carbon Dioxide"^^xsd:string;      

# This image is part of a figure
   dcterms:isPartOf nca3:/figure/global-temperature-and-carbon-dioxide;
nca3:/figure/global-temperature-and-carbon-dioxide a prov:Entity, a gcis:figure.

# It was created on July 31, 2013 at 14:30:05
:26fc56f4-b4e0-425b-adc8-14c6d961d558
   dcterms:created "2013-07-31T14:30:05"^^xsd:dateTime;

# Lat/longs
   gcis:northBoundLatitude "90.00"^^xsd:float;
   gcis:southBoundLatitude "-90.00^^"xsd:float;
   gcis:westBoundLongitude "180.00"^^xsd:float;
   gcis:eastBoundLongitude "-180.00"^^xsd:float;

# The timerange represented by the data in the image.
   gcis:startedAt "1880-01-01T00:00:00"^^xsd:dateTime;
   gcis:endedAt "2012-12-31T23:59:59"^^xsd:dateTime;

# This image was derived from two datasets
:826fc56f4-b4e0-425b-adc8-14c6d961d558
        prov:wasDerivedFrom :/dataset/nca3-ncdc-gst-anomalies-r201307;
        prov:wasDerivedFrom :/dataset/nca3-epi-co2-r201307.
nca3:/dataset/nca3-ncdc-gst-anomalies-r201307 a gcis:dataset.
nca3:/dataset/nca3-epi-co2-r201307 a gcis:dataset.
```