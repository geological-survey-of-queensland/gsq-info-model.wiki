### Contents
* Intro
* Objectives
* Formal data modelling
  * Ontology Example
  * Classes & Properties
  * Classification vs Categorisation
  * A full modelling example - Cars 
  * What is the difference between Class, Object, Instance, Item, Thing?
  * What do the arrows mean?
  * What is cardinality?
  * Shapes and shades in diagrams
* What is SKOS?
  * SKOS term use in ontologies
* References

## Intro
In GSQ, we use **dataset profiles** -- specialised data models about datasets' metadata -- to create common understanding about types of *datasets*. We also use other kinds of profiles to model other things such as a Boreholes profiles to model boreholes, wellbores etc.

Our profiles consists of:
1. Model diagrams  
  -- to show parts of the profile graphically
2. Textual descriptions and guidance information  
  -- to formally define the model and describe how to use it
3. Machine-readable specifications  
  -- to allow for the validation of dataset metadata instances against the profile
4. Associated vocabularies and other information objects  
  -- list terms used within profiles and so on

All GSQ *dataset profiles* are based on the generic [DCAT dataset's metadata standard](https://www.w3.org/TR/vocab-dcat-2/) in the way they characterise a dataset in general.

Other profiles are based on international standards for particular types of things, e.g. our models for spatial objects (geological features) are based on the [GeoSPARQL](https://www.opengeospatial.org/standards/geosparql) standard.

Whatever the specifics, our modelling always has the same objectives.

## Objectives
Our modelling has the following objectives:
1. Create a shared understanding of a thing in both human- and machine-readable forms.
2. Manage the controlled vocabularies required to describe the thing.
3. Serve as the key input for more systems design
  -- e.g. implementation of data according to the profile in a database/catalogue.

## Formal data modelling
The dataset profiles we use are all formal data models. *formal* here means they are characterised using precisely defined terms and this is needed for machine readability.

An *ontology* is a type of formal data model used to describe data in a particular domain using particular modelling techniques such as object classes and defined relationship. All ontology work stems from the philosophy of the same name which is all about classifying things. See [Aristotle's Classification of living things](https://en.wikipedia.org/wiki/Aristotle#Classification_of_living_things), the method for which we extend to classifying all things.

All of GSQ's ontologies use the modern, mathematical set theory-based, [Web Ontology Language known as OWL](https://www.w3.org/OWL/) for modelling.

### Ontology Example
In the domain of "animals" you might define a type of thing (a *class*) called `Animal` and more specific types of `Animal` such as `Cats` and `Dogs` (*subclasses*). You might go further and define specific types of dogs (further *subclasses*) and the properties of them, e.g. fur length.

So, ontologies are a classification system that contain types of things and expected properties for them.

### Classes & Properties
We use the term _class_ within the words _classification_ or _classify_ as these actions are all about putting things in classes.

A class is a collection of things characterised by common properties. To establish a class we can ask: what are the features that distinguish a set of individuals (members of the class) from other individuals (non-members).

For example, what defines the class of mammals? The [Merriam-Webster dictionary says](https://www.merriam-webster.com/dictionary/mammal):

> warm-blooded higher vertebrates (such as placentals, marsupials, or monotremes) that nourish their young with milk secreted by mammary glands, have the skin usually more or less covered with hair

So, using this definition, my goldfish Nemo is not a mammal, but my dog Fido is and I am.

Some properties are essential for things to have in order to be considered part of a particular class, like young nourishment by mammary gland milk for "mammals", others are peripheral (accidental) and not class-specific, e.g. both mammal and non-mammal animals might have a weight of between 2 and 5kg, perhaps a dog and a tortoise.

### Classification vs Categorisation
In general English, we don't have a hard distinction between the words *classification* & *categorisation*. In GSQ modelling, we will use the terms to mean slightly different things:

* *categorisation* is the general process in which ideas and objects are recognised, differentiated and understood.  
* *classification* is the operation of distributing objects (individual things) into classes. It is a specific form of categorisation.


### A full modelling example - Vehicles 
Of all the things in the world, we commonly call some of them "vehicles". Of all the vehicles, some we commonly call "cars" and others "trucks".

Imagine an alien lands and asks you "what is that shiny thing with four wheels you are driving"? You would say "It is a car". When the alien points to a larger shiny thing with 16 wheels, you would say "It is a truck". The alien is confused because the two things seem so similar. You could then say "They are both vehicles - one is a truck vehicle, the other is a car vehicle".

We have classified a car and classified a truck **based on similar features or behaviours**. In this instance, we have classified cars as having four wheels, for passenger transit, and under 2.5 tonnes in weight.

<p align="center">
<img src="https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/class-diagram.svg"><br>
Figure 1: Classes and their relationships</p>

`Vehicle` is a class of thing  
`Car` & `Truck` are subclasses of `Vehicle`

It may be, by our definitions, that no single `Vehicle` can be further classified as both a `Car` & a `Truck`. Such a requirement can be defined in a formal model.

### What is the difference between Class, Object, Instance, Item, Thing?

* Classes define sets of things (e.g. Cars)
* Objects/instances are specific things - individuals as they are also called - within classes 
  * e.g. My 2017 VW Golf registration number ABC123 is an *instance of* Car

In GSQ we can then create an *object model* to prove a *class model* by showing instances of things classified according to the classes. From this, we can create databases or other data systems to hold the data.

<p align="center">
<img src="https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/class-v-object.svg"><br>
Figure 2: Class diagrams and object diagrams</p>

### What do the arrows mean?
We use arrows to define relationship between things. The three arrow types are:
* **Property** - two things have a relationship, but have their own timelines. The association can be defined with relationship names (e.g. _hasPart_), cardinality, and other properties.  
* **Sub class of** - represents an "is-a" relationship. In our diagram, the car is a _specialisation_ or _sub-type_ of vehicle.  
* **Instance of** - this is a realisation of the parent class, i.e. the child inherits the attributes and behaviours of the parent class. In our diagram the sports car inherits the steering wheel and driver relationships.  

<p align="center">
<img src="https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/diagram-arrows.svg"><br>
Figure 3: Diagram arrows</p>

In the diagram above, `Car` is a class of thing that is a *sub class of* (specialised type of) `Vehicle`. `Sports Car` is a further subclass` of `Car`. `Car`s have *one-and-only-one* `Driver` (perhaps only at any particular point in time!).

The `2017 VW Golf Rego # ABC123` is an *instance of* `Car`,  that is, it is a particular type of *thing* that we classify as a `Car` based on some of its properties. Here too, this VW Golf is not a `Truck` again, based on particular properties.

### What is cardinality?
We explain the numerical ratio of the relationships between things using with the following [cardinality](https://en.wikipedia.org/wiki/Cardinality_(data_modeling)) notation:  
```[1]``` - exactly one  
```[0..1]``` - zero or one  
```[0..*]``` - zero or many  
```[*]``` - many  
```[1..*]``` one or many  
```[3..4]``` or ```[6]``` - number range or an exact number

For example, in the diagram below, the car has exactly one driver and has one or more seats.

<p align="center">
<img src="https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/cardinality.svg"><br>
Figure 4: Cardinality</p>

### Shapes and shades in diagrams
The shapes and shading that we use in our profile modelling diagrams are:  

<p align="center">
<img src="https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/diagram-shapes.svg"><br>
Figure 5: Diagram shapes</p>

* `owl:Class` - This is a generic class that has been defined outside of GSQ, e.g. in a national or international model
* GSQ Class - this is a GSQ-defined class, something specific to GSQ. We usually define specialised versions of generic things (subclasses)   
* `skos:Concept` - a term from a vocabulary used for categorisation (see the definition above)
* `dct:Agent` - specifically shaped diagram elements represent particularly interesting types of class. Here the 'house' symbol is a dct:Agent - a Dublin Core Agent - and any other 'house' shaped elements would represent specialised forms of dct:Agent.
* Literal - a simple data element like a string (text), a number, date etc.

NOTE: all these xxx:Xxxx style names, like dct:Agent, indicate some particular well-known OWL model that gives us a particular definition. A [dct:Agent class is defined in the Dublin Core Terms model](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#terms-Agent) to be:

> A resource that acts or has the power to act.

So this includes people, organisations, systems etc. Things that have agency, whether free or directed.


## What is SKOS
SKOS is a formal data model - Simple Knowledge Organization System - "for expressing the basic structure and content of concept schemes such as thesauri, classification schemes, subject heading lists, taxonomies, 'folksonomies', other types of controlled vocabulary" - [SKOS Core Guide](https://www.w3.org/TR/swbp-skos-core-guide/).

At GSQ, we use SKOS to characterise various scientific and management controlled lists of terms. Examples:

* [CGI Contact Type](https://vocabs.gsq.digital/vocabulary/rva-52)     
  * used by GSQ for categorising rock contact types - a geological sciences concepts
* [Data Access Rights](https://vocabs.gsq.digital/vocabulary/data-access)
  * used for listing all the types of access to data that our catalogues provide - a management set of concepts

The full list of GSQs SKOS vocabularies is: https://vocabs.gsq.digital/vocabulary/

Note that this includes vocabularies that are made by GSQ and those made by others (e.g. intenrational geoscience organisations) that GSQ uses.

### SKOS term use in ontologies
Often we want to indicate categorisation properties for things but without declaring more classes. E.g., we might have a class of things called `Sample` but we don't want a sub class of it for `Rock Sample`, `Mud Sample`, `Gravel Sample` etc. as there are just too many types. So we have a single class, `Sample` and indicate a property like *material type* with a value from a vocabulary such as `sand`, `gravel` etc.

We don't have to do this and it may be important to have `Sample` and `Rock Sample` etc as subclasses - this is a modelling choice based on how we think we will be using the modelled information.

## References
<a href="ref-1"></a>[1] Atkinson, Coyle, Isaac & Car (2019) *Profile Guidance*. W3C Editor's Draft. <https://w3c.github.io/dxwg/profiles/>  

<a href="ref-2"></a>[2] Atkinson & Car (2019), "The Profiles Ontology", W3C Recommendation - First Public Working Draft. World Wide Web Consortium. <https://www.w3.org/TR/dx-prof>