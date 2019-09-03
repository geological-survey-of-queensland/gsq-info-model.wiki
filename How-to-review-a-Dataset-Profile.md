# Dataset Profile Review Process

<p align="center">
<img src="https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/profile-review-process.svg"><br>
Figure 1: Dataset profile review process</p>

# Dataset Profile Review Checklist

## 1. Validate Classes
1. Validate that the central thing in the Profile is a `Class`, not an `Object`.
2. Check if a you class can be replaced with an already-defined class from an existing ontology.
3. Check that the name of the class uses simple language and clearly articulates its meaning.  
4. Ensure that a textual definition of the Class is present of the form "Class_X is a Class (that|is|...)..." which defines the class by indicating its necessary properties.
5. Check that the important Class-to-Class relationships are defined, e.g. `Survey` class is related to `Sample` class.
6. Check for [provenance](https://www.w3.org/TR/prov-o/) relationships between classes, especially `prov:wasGeneratedBy` and `prov:wasDerivedFrom`. It's important to know how things come into being.

## 2. Validate Level 0, 1, 2 Diagram Breakdown
1. Validate that the core data model (level 0) focuses on the key classes and properties.  
2. Check that the level 0 model is not overly-complex as it will be difficult for the new reader to understand.  
3. Evaluate if level 1 and level 2 data models should be created to communicate complex ideas.

## 3. Validate Properties
1. Check that the essential properties are shown, i.e. if you took the property away, the class would be "destroyed", i.e. the thing is no longer the thing.  
2. Check that the property describes the [essence](https://en.wikipedia.org/wiki/Essence), not the [accident](https://en.wikipedia.org/wiki/Accident_(philosophy)) of the class. See also [Essential vs Accidental Properties](https://plato.stanford.edu/entries/essential-accidental/).  There may be exceptions where the property is essential for GSQ as a legislative or management function.
3. Check that the predicate is labeled on the arrow between the class and the property.  
4. If the property is an OWL class, the predicate must be come from those defined in the OWL class. 
5. If the property is a `Dataset` property, validate that the properties are based on the generic [DCAT dataset's metadata standard](https://www.w3.org/TR/vocab-dcat-2/).  

## 4. Validate Vocabularies
1. Check that properties (other than literals) are shown as vocabularies.  
2. Check if a vocabulary could be based on an international or national standard instead of using a custom GSQ vocabulary.  
3. Check that vocabulary names are specific to their function. e.g. `Cat type` is bad. `Cat species` is good.  
4. For diagram readability, not all vocabularies need to be shown in the diagram. However, verify that all of the vocabularies used in the profile are listed in the textual vocabulary list.  

## 5. Validate Cardinality
1. Test the cardinality between classes and the cardinality between classes and their properties.  
_NOTE: Be careful about obscure cardinality cases. Sure, you might know of a particular cat has three legs but 99.99% of cats have four legs. If there are cardinality cases that are important, call these out in the textual description instead of the diagram._

## 6. Validate Sub-Classes
1. Where required, data profiles can include diagrams of sub-class of the main class.  
  e.g. For the `Survey` class diagram, we show a diagram for the sub-class`Seismic survey` and `Aerial geophysical survey` to help explain their unique properties.  
2. Evaluate if sub-class diagrams and definitions are required for the main class.  

## 7. Validate Temporal States
1. Some class relationships and class properties are temporal. Where this temporal nature is important at a conceptual level, this must be shown in the diagram. _NOTE: Temporal states are typically modelled at the logical modelling stage, not the conceptual modelling stage_  
2. Check if temporal states are defined using [state machine diagrams](https://www.lucidchart.com/pages/uml-state-machine-diagram) or [sequence diagrams](https://www.lucidchart.com/pages/uml-sequence-diagram).  


# Technical Review Checklist

## 1. Validate Literals
1. Check that literals are defined to an international standard, e.g.  
    a. Time ontology: https://www.w3.org/TR/owl-time/  
    b. Quantities, Units, Dimensions and Data Types: http://www.qudt.org/2.1/catalog/qudt-catalog.html  
    c. Geospatial: http://www.opengeospatial.org/standards/geosparql  

## 2. Validate Prefix
1. Check that OWL classes and literals have the correct prefix defined  
  e.g. `geo:className`. Use http://prefix.cc/ to validate the prefix. 

## 3. Validate Arrows
1. Check that the arrow types are shown in the diagram are correct.
2. Check that the direction of the arrows are correct.

## 4. Validate Notation
1. Check that the correct symbology is used in the diagram.

## 5. Validate Github Dataset Profile Template
1. Validate that the profile uses the template structure, i.e.  
  a. Profile model with textual description.  
  b. Sub-classes models with textual description (optional).  
  c. Profile contents (links to Github folders).  
  d. GSQ classes.  
  e. OWL classes.  
  f. Vocabularies.  
  g. Licence.  
  h. Contacts.  
  i. References (optional).  

# Using Github workflow for your review

[Github](https://github.com/geological-survey-of-queensland) provides workflow functionality for reviews of profiles.

Instead of repeating the Github user guides, please read the following Github guides:  
* [Understanding the GitHub flow](https://guides.github.com/introduction/flow/)   
* [Creating a pull request](https://help.github.com/en/articles/creating-a-pull-request)  
* [Requesting a pull request review](https://help.github.com/en/articles/requesting-a-pull-request-review)  
* [Reviewing proposed changes in a pull request](https://help.github.com/en/articles/reviewing-proposed-changes-in-a-pull-request)  
* [Commenting on a pull request](https://help.github.com/en/articles/commenting-on-a-pull-request)
* [Approving a pull request with required reviews](https://help.github.com/en/articles/approving-a-pull-request-with-required-reviews)  
* [Merging a pull request](https://help.github.com/en/articles/merging-a-pull-request)  
* [Closing a pull request](https://help.github.com/en/articles/closing-a-pull-request)  
* [Deleting and restoring branches in a pull request](https://help.github.com/en/articles/deleting-and-restoring-branches-in-a-pull-request)
* [Reverting a pull request](https://help.github.com/en/articles/reverting-a-pull-request)  