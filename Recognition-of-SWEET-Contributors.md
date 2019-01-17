This page describes how, if you so wish, you can be recognized for your contributions to SWEET.

Put simply, for anything you contribute, please populate the ontology metadata with the following Turtle snippet editing it with your own details.

```
  dcterms:creator [
      rdf:type foaf:Person ;
      organization:hasMembership [
          rdf:type organization:Membership ;
          organization:memberDuring [
              rdf:type time:Interval ;
              time:hasBeginning [
                  rdf:type time:Instant ;
                  time:inXSDDateTimeStamp "2012-12-01T00:00:00+08:00"^^xsd:dateTimeStamp ;
                ] ;
            ] ;
          organization:organization <http://csiro.au> ;
          organization:organization <http://dbpedia.org/resource/CSIRO> ;
          organization:role [
              rdf:type organization:Role ;
              rdfs:label "Research Scientist" ;
            ] ;
        ] ;
      foaf:family_name "Cox" ;
      foaf:firstName "Simon J D" ;
      foaf:mbox <mailto:simon.cox@csiro.au> ;
      foaf:name "Simon J D COX" ;
      foaf:publications <http://orcid.org/0000-0002-3884-3420> ;
      foaf:workInfoHomepage <http://people.csiro.au/Simon-Cox> ;
] ;
```
An example of how this has been done can be found in the [SWEET SSN Alignment Graph](https://github.com/ESIPFed/sweet/blob/master/alignments/sweet-ssn-mapping.ttl).