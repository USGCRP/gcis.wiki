    @prefix dcterms: <http://purl.org/dc/terms/> .
    @prefix dcmitype: <http://purl.org/dc/dcmitype/> .
    @prefix foaf: <http://xmlns.com/foaf/0.1/> .
    @prefix gcis: <http://data.globalchange.gov/gcis.owl#> .
    @prefix prov: <http://www.w3.org/ns/prov#> .
    @prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
    @prefix ext: <http://http://sweet.jpl.nasa.gov/2.3/propTime.owl#> .
    @prefix meth: <http://sweet.jpl.nasa.gov/2.3/reprSciMethodology.owl#> .
    @prefix fabio: <http://purl.org/spar/fabio/> .
    @prefix : <http://data.globalchange.gov/> .

    :/activity/testactivity
       a prov:Activity, :/activity/testactivity;
       dcterms:identifier :/activity/006264b2-nca3-cmip3-r201205-process;
       prov:startedAtTime "2012-04-15T13:00:00-04:00"^^xsd:dateTime;
       ext:StartTime "2012-04-15T13:00:00-04:00"^^xsd:dateTime;
       prov:endedAtTime "2012-04-15T14:30:00-04:00"^^xsd:dateTime;
       ext:EndTime "2012-04-15T14:30:00-04:00"^^xsd:dateTime;
       dcterms:SizeOrDuration "100 hours"^^xsd:string;
       fabio:DataFile "pr_sresa2";
       prov:generated "pr_sresa2";
       dcmitype:software "linux";
       gcis:Software "linux";
       meth:Methodology "1. For each model at each grid point, the mean winter precipitation under the higher emissions scenario"^^xsd:string;
    .

    pr_sresa2 a prov:Entity;
      foaf:name "pr_sresa2_2071-2099_percent_change.nc".

    linux a prov:Entity;
       foaf:name "Red Hat Enterprise Linux Server release 6.4".
