### Metadata model figure
```json
{
  "organisation":{
  "name":"name",
  "facility": "facility",
  "department": "department",
  "address": {
    "location":{
      "street": "street",
      "city": "city",
      "code": "code",
      "country": "country"
    }
  }
}
```

***

### ShEx

Organisation

``` ShEx
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix sh: <http://www.w3.org/ns/shacl#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix ejp-s: <http://purl.org/ejp-rd/metadata/shapes/> .
@prefix ejp: <http://purl.org/ejp-rd/vocabulary/> .
@prefix dct: <http://purl.org/dc/terms#> .
@prefix dcat: <http://www.w3.org/ns/dcat#> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .

ejp-s:OrganisationShape
a rdfs:Class, sh:NodeShape ;
sh:nodeKind sh:IRI;
sh:targetClass ejp:Organisation ;
rdfs:label "Organisation" ;
rdfs:subClassOf rdfs:Resource ;

sh:property [
    sh:path dct:spatial ;
    sh:name "Location" ;
    sh:description "The country where the organisation is situated." ;
    sh:class ejp:Location;
    sh:node ejp-s:LocationShape ;
    sh:maxCount 1 ;
    sh:minCount 1 ;
] .
```



***

### Example turtle

An example rdf of Organisation

```ttl

ejp:ErdriDOR  a      ejp:Organisation ;
        dct:spatial  ejp:ErdriDOR_Location ;
        foaf:page    "https://eu-rd-platform.jrc.ec.europa.eu/erdridor/" .

```
