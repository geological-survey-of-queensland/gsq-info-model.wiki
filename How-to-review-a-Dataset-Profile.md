# Dataset Profile Review Checklist

## Diagram Level 0,1,2 breakdown
1. Validate that the core data model (level 0) focuses on the key classes and attributes.  
2. Check that the level 0 model is not overly-complex as it will be difficult for the new reader to understand.  
3. Evaluate if level 1 and level 2 data models should be created to communicate complex ideas.

## Classes
1. Validate that the central class is 
2. Check if a GSQ class could be replaced with an OWL class instead.
3. Class Relationships

## Properties
1. 

## Cardinality
1. Test the cardinality between classes and the cardinality between classes and their properties.  
_NOTE: Be careful about obscure cardinality cases. Sure, you might know of a particular cat has three legs but 99.99% of cats have four legs. If there are cardinality cases that are important, call these out in the textual description instead of the diagram._

## Vocabularies
1. Check that properties (other than literals) are shown as vocabularies.  
2. Check if a vocabulary could be based on an international or national standard instead of using a custom GSQ vocabulary.  
3. Check that vocabulary names are specific to their function. e.g. `Cat type` is bad. `Cat species` is good.  
4. For diagram readability, not all vocabularies need to be shown in the diagram. However, verify that all of the vocabularies used in the profile are listed in the textual vocabulary list.  

## Literals
1. Check that literals are defined to an international standard, e.g.  
    a. Time ontology: https://www.w3.org/TR/owl-time/  
    b. Quantities, Units, Dimensions and Data Types: http://www.qudt.org/2.1/catalog/qudt-catalog.html  
    c. Geospatial: http://www.opengeospatial.org/standards/geosparql  
    d. Friend Of A Friend: http://xmlns.com/foaf/spec/  
    e. DCAT: https://www.w3.org/TR/vocab-dcat-2/  

## Prefix
1. Check that OWL classes and literals have the correct prefix defined  
  e.g. `geo:className`. Use http://prefix.cc/ to validate the prefix.  

## Sub-types
1. Where required, data profiles can include diagrams of sub-types of the main class.  
  e.g. For the `Survey` class diagram, we show a diagram for the sub-types `Seismic survey` and `Aerial geophysical survey` to help explain their unique properties.  
2. Evaluate if sub-type diagrams and definitions are required for the main class.  

## Temporal states
1. Some class relationships and class properties are temporal. Where this temporal nature is important at a conceptual level, this must be shown in the diagram. _NOTE: Temporal states are typically modelled at the logical modelling stage, not the conceptual modelling stage_  
2. Check if temporal states are defined using [state machine diagrams](https://www.lucidchart.com/pages/uml-state-machine-diagram) or [sequence diagrams](https://www.lucidchart.com/pages/uml-sequence-diagram).  