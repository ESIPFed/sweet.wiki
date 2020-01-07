# Introduction
This page contains information relating to SWEET Class-level annotations. In laymans speak, this simply provides guidance for how one would provide annotations for contributions in SWEET.

This is useful for a few reasons,
1. It enables people to be [nano-credited](https://github.com/ESIPFed/sweet/wiki/Recognition-of-SWEET-Contributors#nano-crediting) for their contributions.
2. It facilitates richer provenance tracking for all contributions, this is to say it answers the 'how' and 'why' questions behind the knowledge resource being what it is.
3. It provides historical context to future SWEET developers in that they will better understand who did what when and for what reasons.

# Proposed annotation solution
```
#@prefix dcterms: <http://purl.org/dc/terms/> .
#@prefix owl: <http://www.w3.org/2002/07/owl#> .
#@prefix prov: <http://www.w3.org/ns/prov#> .
#@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
#@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
#@prefix skos: <http://www.w3.org/2004/02/skos/core#> .
#@prefix sorepdp: <http://sweetontology.net/reprDataProduct/Dataset/> .
#@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

###  http://sweetontology.net/reprDataProduct/Dataset
sorepdp:Dataset rdf:type owl:Class ;
               rdfs:subClassOf sorepdp:DataProduct ;
               rdfs:label "dataset"@en ;
               skos:definition  [ 
                   rdfs:comment  "A  data set (or dataset, although this ..."@en ;
                   dcterms:source <http://dbpedia.org/resource/Data_set> ;
                   dcterms:created "2019-08-16T11:35:21.06Z"^^xsd:dateTimeStamp ;
                   dcterms:modified "2019-08-17T11:35:21.06Z"^^xsd:dateTimeStamp ;
                   dcterms:creator <http://orcid> ;
                   # //prov:wasDerivedFrom below is optional
                   prov:wasDerivedFrom <URI>
             ] .
```
* We need to clarify how to support multiple definitions e.g. one from DBPedia and one from Wikidata