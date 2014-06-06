![](http://data.globalchange.gov/assets/22/05/f91f3e0f9de762a469592dc44804/.thumb-fca6de6f-6e79-4937-9aff-984939354c79.png)

On July 31, 2013, [Kenneth Kunkel](http://data.globalchange.gov/person/1025), a scientist at [CICS-NC](http://data.globalchange.gov/organization/cooperative-institute-climate-satellites-nc), created an [image](http://data.globalchange.gov/image/26fc56f4-b4e0-425b-adc8-14c6d961d558) entitled "Global Temperature and Carbon Dioxide", which appears in the ["Global Temperature and Carbon Dioxide" figure](http://data.globalchange.gov/report/nca3/chapter/our-changing-climate/figure/global-temperature-and-carbon-dioxide), which is Figure 2.2 in the [National Climate Assessment (NCA)] (http://data.globalchange.gov/report/nca3), called "Our Changing Climate."  This figure is found in [Chapter 2](http://data.globalchange.gov/report/nca3/chapter/our-changing-climate) of the [Third National Climate Assessment (NCA)](http://data.globalchange.gov/report/nca3).  [Chapter 2] (http://data.globalchange.gov/report/nca3/chapter/our-changing-climate) of the NCA was written in-part by [John Walsh] (http://data.globalchange.gov/person/1009) and [Donald Wuebbles] (http://data.globalchange.gov/person/1008), both of whom work at the [University of Illinois] (http://data.globalchange.gov/organization/university-illinois). The image covers the entire globe, from the years 1880-2012. 

The image was created from a [NOAA dataset](http://data.globalchange.gov/dataset/nca3-ncdc-gst-anomalies-r201307) and a [dataset from the Earth Policy Institute](http://data.globalchange.gov/dataset/nca3-epi-co2-r201307).  The images were created by [plotting a time series](http://data.globalchange.gov/activity/26fc56f4-nca3-ncdc-gst-anomalies-r201307-process) and [plotting another time series](http://data.globalchange.gov/activity/26fc56f4-nca3-epi-co2-r201307-process), respectively.  These activities were performed in a Mac OS/X environment and each took 6 hours to perform.  


```
@prefix bibo: <http://purl.org/ontology/bibo/> .
@prefix cito: <http://purl.org/spar/cito/> . 
@prefix dbpedia: <http://dbpedia.org/resource> .
@prefix dcat: <http://www.w3.org/TR/vocab-dcat/#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix dcmitype: <http://purl.org/dc/dcmitype/> .
@prefix dwc: <http://rs.tdwg.org/dwc/terms/> .
@prefix fabio: <http://purl.org/spar/fabio> .
@prefix faogeopolitical: <http://www.fao.org/countryprofiles/geoinfo/geopolitical/resource/> .
@prefix foaf: <http://xmlns.com/foaf/0.1/> .
@prefix gcis: <http://data.globalchange.gov/gcis.owl#> .
@prefix org: <http://www.w3.org/ns/org#> .
@prefix places: <http://purl.org/ontology/places#> .
@prefix prov: <http://www.w3.org/ns/prov#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix vivo: <http://vivoweb.org/ontology/core#> .
@base <http://data.globalchange.gov/> .

<image/26fc56f4-b4e0-425b-adc8-14c6d961d558>
   a prov:Entity, gcis:Image, bibo:Image, fabio:Image, gcis:Publication, dcmitype:Image;
   dcterms:identifier "26fc56f4-b4e0-425b-adc8-14c6d961d55";
   dcterms:title "Global Temperature and Carbon Dioxide"^^xsd:string;      
   gcis:isImageOf <report/nca3/chapter/our-changing-climate/figure/global-temperature-and-carbon-dioxide>;
   gcis:isImageOf <report/nca3/chapter/our-changing-climate>;  ## chapter housing image
   gcis:isImageOf <report/nca3>;                               ## report (having chapter) housing image
   dcterms:created "2013-07-31T14:30:05"^^xsd:dateTime;
   gcis:description "Carbon dioxide impacts temperatures"^^xsd:string;  
   prov:wasDerivedFrom <dataset/nca3-ncdc-gst-anomalies-r201307>;  ## image derived from a dataset
   prov:wasDerivedFrom <dataset/nca3-epi-co2-r201307>;          ## image derived from a second dataset
   gcis:northBoundLatitude "90.00"^^xsd:float;    ## max and min. coordinates for area represented by image
   gcis:southBoundLatitude "-90.00"^^xsd:float;
   gcis:westBoundLongitude "180.00"^^xsd:float;
   gcis:eastBoundLongitude "-180.00"^^xsd:float;
   gcis:startedAt "1880-01-01T00:00:00"^^xsd:dateTime; ## temporal domain for contents in image
   gcis:endedAt "2012-12-31T23:59:59"^^xsd:dateTime;
   dcterms:subject "temperature, carbon dioxide, global, observed"^^xsd:string.  ## attributes

<report/nca3/chapter/our-changing-climate/figure/global-temperature-and-carbon-dioxide> ##The aforementioned
                                                                                 ## figure housing the image
   a prov:Entity, fabio:Figure, gcis:figure; 
   dcterms:identifier "global-temperature-and-carbon-dioxide";
   dcterms:title "Global Temperature and Carbon Dioxide"^^xsd:string;
   gcis:isFigureOf <report/nca3/chapter/our-changing-climate>;
   gcis:isFigureOf <report/nca3>;
   gcis:hasImage <image/26fc56f4-b4e0-425b-adc8-14c6d961d558>;
   rdf:value "2.2"^^xsd:float;
   gcis:hasCaption "Global annual average temperature (as measured over both land and oceans) has increased by more than 1.5°F (0.8°C) since 1880 (through 2012). Red bars show temperatures above the long-term average, and blue bars indicate temperatures below the long-term average. The black line shows atmospheric carbon dioxide (CO&lt;sub&gt;2&lt;/sub&gt;) concentration in parts per million (ppm). While there is a clear long-term global warming trend, some years do not show a temperature increase relative to the previous year, and some years show greater changes than others. These year-to-year fluctuations in temperature are due to natural processes, such as the effects of El Niños, La Niñas, and volcanic eruptions. (Figure source: updated from Karl et al. 2009&lt;tbib&gt;e251f590-177e-4ba6-8ed1-6f68b5e54c8a&lt;/tbib&gt;)."^^xsd:string;                  
   dcterms:created "2013-11-06T09:53:23"^^xsd:dateTime;                                    
   cito:cites "updated from Karl et al. 2009&lt;tbib&gt;e251f590-177e-4ba6-8ed1-6f68b5e54c8a&lt;/tbib&gt;".                   
    
<report/nca3/chapter/our-changing-climate>  ## the chapter in the NCA3 report in which the image is located
   a prov:Entity, gcis:Chapter, bibo:Chapter, gcis:Publication;
   dcterms:identifier "our-changing-climate";
   gcis:chapterNumber "2"^^xsd:integer;
   dcterms:title "Our Changing Climate"^^xsd:string;
   gcis:ischapterOf <report/nca3>;
   gcis:hasURL "http://nca2014.globalchange.gov/report/our-changing-climate/introduction";
   prov:wasAttributedTo <person/1009>;
   prov:wasAttributedTo <person/1008>;
              prov:qualifiedAttribution [
                 a prov:Attribution;
                 prov:agent <person/1009>;
                 prov:hadRole "Convening Lead Author"^^xsd:string;
              ];
              prov:qualifiedAttribution [
                 a prov:Attribution;
                 prov:agent <person/1008>;
                 prov:hadRole "Convening Lead Author"^^xsd:string;
              ];
   gcis:hasFinding <finding/global-climate-is-changing>^^xsd:string.

<report/nca3>    ## The NCA3 report described in first large batch of turtle above
   a prov:Entity, gcis:Report, bibo:Report, gcis:Publication;
   dcterms:identifier "nca3";    
   dcterms:title "Climate Change Impacts in the United States: The Third National Climate Assessment"^^xsd:string;
   dcterms:description "The National Climate Assessment summarizes the impacts of climate change on the United States, now and in the future. A team of more than 300 experts guided by a 60-member Federal Advisory Committee produced the report, which was extensively reviewed by the public and experts, including federal agencies and a panel of the National Academy of Sciences."^^xsd:string;
   dwc:year "2014"^^xsd:gYear;
   gcis:hasURL "http://nca2014.globalchange.gov";
   dcterms:type "assessment";
   gcis:hasChapter <report/nca3/chapter/our-changing-climate> .

<finding/global-climate-is-changing>  ## the finding related to the chapter listed above
   a prov:Entity, gcis:finding; 
   dcterms:identifier "global-climate-is-changing"; 
   rdfs:label "Global climate is changing and this change is apparent across a wide range of observations.  The global warming of the past 50 years is primarily due to human activities."^^xsd:string;   
   gcis:isFindingOf <report/chapter/our-changing-climate>;
   gcis:confidence "high"^^xsd:string;
   gcis:descriptionOfEvidenceBase "The Key Message and Supporting Text Summaries..."^^xsd:string;
   rdf:rest "1";
   gcis:findingProcess "Development of the Key Messages..."^^xsd:string;
   gcis:newInformationAndRemainingUncertainties "Key Remaining Uncertainties Relate"^^xsd:string.
                    
<dataset/nca3-ncdc-gst-anomalies-r201307>      ##dataset 1 from which the image was derived.
   a dcat:dataset, dcmitype:dataset, gcis:dataset, prov:Entity;
   dcterms:title "NCDC Global Surface Temperature Anomalies";
   dcterms:issued "2013"^^xsd:gYear;
   gcis:accessURL "https://www.ncdc.noaa.gov/ersst/merge.php"^^xsd:anyURI;
   dcterms:description "The global time series is produced from the Smith and Reynolds blended land and ocean data set (Smith et al., 2008). Global-average anomalies are calculated on an annual time scale. The global anomalies are provided with respect to the period 1901-2000, the 20th century average.\r\n\r\nLand surface temperatures are from the Global Historical Climate Network-Monthly (GHCN-M). Sea surface temperatures are determined using the extended reconstructed sea surface temperature (ERSST) analysis. ERSST uses the most recently available International Comprehensive Ocean-Atmosphere Data Set (ICOADS) and statistical methods that allow stable reconstruction using sparse data. Due to very sparse data, no global averages are computed before 1880. With more observations after 1880, the signal is stronger and more consistent over time.\r\n\r\nhttps://www.ncdc.noaa.gov/monitoring-references/faq/anomalies.php";
   gcis:hasSpatialExtent "maximum_latitude: 90.00; minimum_latitude: -90.00; maximum_longitude: 180.00; minimum_longitude: -180.00;";
   gcis:hasTemporalExtents "1880-01-01T00:00:00 2012-12-31T23:59:59".

<dataset/nca3-epi-co2-r201307>  ## dataset 2 from which the image was derived
   a dcat:dataset, dcmitype:dataset, gcis:dataset, prov:Entity;
   dcterms:title "Earth Policy Institute Atmospheric Carbon Dioxide Concentration, 1000-2012";
   gcis:accessURL "http://www.earth-policy.org/data_center/C23/"^^xsd:anyURI;
   dcterms:description "Atmospheric carbon dioxide concentration for the years 1000-2012.  Source: Compiled by Earth Policy Institute, with long term historical data from Worldwatch Institute, based on Thomas A. Boden et al., Trends '93: A Compendium of Data on Global Change (Oak Ridge, TN: Oak Ridge National Laboratory, September 1994), and J.T. Houghton et al., eds., Climate Change 1995: The Science of Climate Change, Contribution of Working Group I to the Second Assessment Report of the Intergovernmental Panel on Climate Change (New York: Cambridge University Press, 1996); 1959 to 2012 from National Oceanic and Atmospheric Administration Earth System Research Laboratory,"; 
   dcterms:issued "2013"^^xsd:gYear; 
   gcis:hasSpatialExtent "maximum_latitude: 90.00; minimum_latitude: -90.00; maximum_longitude: 180.00; minimum_longitude: -180.00;";
   gcis:hasTemporalExtents "1000-01-01T00:00:00 2012-12-31T23:59:59".
   
<activity/26fc56f4-nca3-ncdc-gst-anomalies-r201307-process>   ## Activity 1, the activity by 
                                                        ## which the image was created using dataset 1
   a gcis:activity;                                                            
   dcterms:identifier "26fc56f4-nca3-ncdc-gst-anomalies-r201307-process";    
   dcterms:SizeOrDuration "6 hours"^^xsd:string;   
   fabio:ComputerFile <Atmos_CO2_conc_1000-2012.xlsx\r\n1880-2012.csv\r\nCS_global temp and co2_1880-2012_original.xlsx\r\nCS_global temp and co2 1880-2012 V3.png>; ## names of output datafiles
   dcmitype:InteractiveResource <MAC_OS_X_(darwin_x86_64_m64)>"^^xsd:string;
   gcis:software <Microsoft_Excel_for_Mac_2011_Version_14.3.9>^^xsd:string;
   meth:Methodology "No additional methods were applied.";
   prov:wasAttributedTo: <person/1025>;
   prov:used :dataset/nca3-epi-co2-r201307
            prov:qualifiedAttribution [
              a prov:attribution;
              prov:agent <person/1025>;
              prov:hadRole "scientist";
              ] .
   
<activity/26fc56f4-nca3-ncdc-gst-anomalies-r201307-process>     ## Activity 2, the activity
                                                          ## by which the image was created using dataset 2
   a gcis:activity;
   dcterms:identifier "26fc56f4-nca3-epi-co2-r201307-process";
   dcterms:SizeOrDuration "6 hours"^^xsd:string;   
   fabio:ComputerFile"Atmos_CO2_conc_1000-2012.xlsx\r\n1880-2012.csv\r\nCS_global temp and co2_1880-2012_original.xlsx\r\nCS_global temp and co2 1880-2012 V3.png"; ## names of output datafiles
   dcmitype:InteractiveResource "MAC OS X (darwin x86_64 m64)"^^xsd:string;
   gcis:software <Microsoft_Excel_for_Mac_2011_Version_14.3.9>^^xsd:string;
   meth:Methodology "No additional methods were applied." ;
   prov:wasAttributedTo: <person/1025>;
   prov:used <dataset/nca3-epi-co2-r201307>;
            prov:qualifiedAttribution [
              a prov:attribution;
              prov:agent <person1025;
              prov:hadRole "scientist";
              ] .

<person/1025>      ## Description of the person, Ken Kunkel, behind the activity.
   a prov:Person, foaf:Person, gcis:Agent;
   dcterms:identifier "1025";
   foaf:firstName "Kenneth";
   foaf:lastName "Kunkel";
   vivo:orcidId "0000-0001-6667-7047";
   gcis:hasURL "http://cicsnc.org/people/kenneth-kunkel/"^^xsd:anyURI;
   gcis:worksAt <organization/cooperative-institute-climate-satellites-nc>. 

<organization/cooperative-institute-climate-satellites-nc>  ## Ken. Kunkel's organization
   a gcis:Organization, org:Organization, prov:Organization, foaf:Organization, gcis:Agent;
   dcterms:identifier "cics-nc";
   skos:prefLabel "Cooperative Institute for Climate and Satellites - NC";
   gcis:hasURL "http://www.cicsnc.org/"^^xsd:anyURI;
   dwc:countryCode "US".

<person/1009>                       ## Information about John Walsh, a co-author of NCA Chapter 2
   a prov:Person, foaf:Person, gcis:Agent;   
   dcterms:identifier "1009";
   foaf:firstName "John";
   foaf:lastName "Walsh";
   vivo:orcidId "0000-0003-2424-5208";
   gcis:hasURL "http://www.iarc.uaf.edu/people/jwalsh"^^xsd:anyURI;
   gcis:worksAt <organization/university-illinois>. 

<organization/university-illinois>  ## person/1009 (John Walsh's) organizations
   a gcis:Organization, org:Organization, prov:Organization, foaf:Organization, gcis:Agent;
   dcterms:identifier "university-illinois";
   skos:prefLabel "University of Illinois";
   gcis:hasURL "http://illinois.edu"^^xsd:anyURI;
   dwc:countryCode "US".

<person/1008>                      ## Information about Don Wuebbles, a co-author of NCA Chapter 2
   a prov:Person, foaf:Person, gcis:Agent;   
   dcterms:identifier "1008";
   foaf:firstName "Donald";
   foaf:lastName "Wuebbles";
   gcis:hasURL "http://www.atmos.illinois.edu/people/wuebbles.htm"^^xsd:anyURI;
   gcis:worksAt <organization/university-illinois>. 

<organization/cooperative-institute-climate-satellites-nc> ## Like J. Walsh, D. Wuebbles works at the Univ. of 
                                                           ## Illinois
   a gcis:Organization, org:Organization, prov:Organization, foaf:Organization, gcis:Agent;
   dcterms:identifier "university-illinois";
   skos:prefLabel "University of Illinois";
   gcis:hasURL "http://illinois.edu"^^xsd:anyURI;
   dwc:countryCode "US".

<output_files/Atmos_CO2_conc_1000-2012.xlsx\r\n1880-2012.csv\r\nCS_global temp and co2_1880-2012_original.xlsx\r\nCS_global temp and co2 1880-2012 V3.png>  ## data files that were outputted from the
                                                                ## activity
   a prov:Entity.  

<computing_env/Mac_OSX (darwin_x86_64_m64)> ## computing environment in which the activity was performed
   a dcmitype:InteractiveResource.

<software/Microsoft_Excel_for_Mac_2011_Version_14.3.9> ## software used in the two activities
   a prov:Entity, gcis:software, dbpedia:software.

<country/US>                                           ## the US, where the University of Illinois is 
                                                       ## situated.  
   a dwc:countryCode, prov:Entity, dbpedia:Country, places:country;
   faogeopolitical:nameList "the United States of America"^^xsd:string.
