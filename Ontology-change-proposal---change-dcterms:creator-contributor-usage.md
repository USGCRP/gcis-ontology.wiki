
| Change Proposal | change dcterms:creator/contributor usage |
| :-------------- |:-----:|
| Point of Contact | Stephan Zednik (zednis2@rpi.edu) |
| Date | 2015-05-05 |

## Proposal
Change usage of dcterms:creator and dcterms:contributor properties to be as object-properties.

## Background

Currently the ontology is treating dcterms:creator and dcterms:contributor properties as datatype properties.

from [gcis.ttl](https://github.com/USGCRP/gcis-ontology/blob/master/gcis.ttl):
```
dcterms:creator "Xiaogang Ma <max7@rpi.edu>; Curt Tilmes <curt.tilmes@nasa.gov>; Peter Fox <foxp@rpi.edu>" ;
dcterms:contributor "Jin Guang Zheng <zhengj3@rpi.edu>; Justin Goldstein <jgoldstein@usgcrp.gov>; Linyun Fu <ful2@rpi.edu>; Brian Duggan <bduggan@ucar.edu>; Patrick West <westp@rpi.edu>; Steve Aulenbach <saulenbach@usgcrp.gov>; Chengcong Du <duc2@rpi.edu>; Jun Xu <xuj6@rpi.edu>; Anusha Akkiraju <akkira@rpi.edu>" ;
```

From my understanding these properties are object-properties (dc:creator/dc:contributor are the corresponding datatype properties)

example from http://dublincore.org/documents/dc-rdf/

```
<dcterms:creator>
   <foaf:Person rdf:about="http://example.org/person45">
    <rdf:value>John Smith</rdf:value>
    <foaf:phone rdf:resource="tel:+358-555-1234567"/>
   </foaf:Person>
  </dcterms:creator>
```

## Does this change affect the semantics of the ontology?
NO, but using these properties as datatype properties may affect the inferred profile of the ontology.  Using string values for these properties may put the ontology into OWL FULL, but I have yet to check if that is the current case.  

## Describe in detail the change being requested
Change usage of dcterms:creator and dcterms:contributor properties to be used as object-properties.  Create foaf:Person instances for each of the people referenced and add a name and email property for each.

The current modeling would become
```
dcterms:creator [ 
  a foaf:Person ;
  foaf:name "Xiaogang Ma" ;
  foaf:mbox <mailto:max7@rpi.edu>  
  ] .
```

## Describe the reason for the change
- dcterms:creator and dcterms:contributor should be used as object properties.  
- The ontology might be OWL FULL with the current usage.

## What are the anticipated impacts
- clients that expect to read and unpack the creator and contributor names from the string value will have to be updated

## What are the risks of not performing the change?
- The ontology profile may currently be OWL FULL

## What is the expected technical effort to support the change?
- low effort on ontology changes
- low effort to document the changes for users
- low effort to update clients that use these properties in their current usage

## Describe alternatives considered
- change usage of dcterms:creator and dcterms:contributor to dc:creator and dc:contributor, respectively.  The dublin core elements properties are intended to be used as datatype properties.

## Related change proposals
none

## Notes
none