# Dataset Profile Review Checklist

## Classes
1. Validate that the class is ???
2. Check if a GSQ class could be replaced with an OWL class instead.
3. Class Relationships

## Attributes
1. 

## Cardinality
1. Test the cardinality between classes and between classes and their attributes.  
_NOTE: Be careful about obscure cardinality cases. Sure, you might know of a particular cat has only two leg but 99.9999% of the time cats have four legs._

## Vocabularies
1. Check that properties (other than literals) are shown as vocabularies.
2. Check if a vocabulary could be based on an international or national standard instead of a custom GSQ vocabulary.
3. Verify that all of the vocabularies used in the profile are listed in the vocabulary list. NOTE: For diagram readability, not all vocabularies need to be shown in the diagram.

## Literals
1. Check that literals are defined to an international standard, e.g.  
    a. Time ontology: https://www.w3.org/TR/owl-time/  
    b. Quantities, Units, Dimensions and Data Types: http://www.qudt.org/2.1/catalog/qudt-catalog.html  
    c. Geospatial: http://www.opengeospatial.org/standards/geosparql  
    d. Friend Of A Friend: http://xmlns.com/foaf/spec/  
    e. DCAT: https://www.w3.org/TR/vocab-dcat-2/

## Diagram Level 0,1,2 breakdown
1. Validate that the core data model (level 0) focuses on the key classes and attributes. Check that the level 0 model is not overly-complex as it will be difficult for the new reader to understand.
2. Where necessary, e.g. where complex ideas need to communicated, level 1 and level 2 data models should be created.
