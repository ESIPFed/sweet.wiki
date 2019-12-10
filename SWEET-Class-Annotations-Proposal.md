# Introduction
....

# Proposed annotation solution
```
###  http://sweetontology.net/reprDataProduct/Dataset
dprepr:Dataset rdf:type owl:Class ;
               rdfs:subClassOf dprepr:DataProduct ;
               rdfs:label "dataset"@en ;
               skos:definition  [ 
                   rdfs:comment  "A  data set (or dataset, although this ..."@en ;
                   dct:source <http://dbpedia.org/resource/Data_set> ;
                   dct:created "2019-08-16T11:35:21.06Z"^^xsd:dateTimeStamp ;
                   dct:modified "2019-08-17T11:35:21.06Z"^^xsd:dateTimeStamp ;
                   dct:creator <http://orcid> ;
             ] .
```
* We need to clarify how to support multiple definitions e.g. one from DBPedia and one from Wikidata