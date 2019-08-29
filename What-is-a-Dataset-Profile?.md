In GSQ, we use **dataset profiles**, specialised data models about datasets' metadata, to create common understanding about types of *datasets*.

Out dataset profiles consists of:
1. Model diagrams  
  -- to show parts of the profile graphically
2. Textual descriptions and guidance information  
  -- to formally define the model and describe how to use it
3. Associated vocabularies and other information objects  
  -- list terms used within profiles and so on

All GSQ *dataset profiles* are based on the generic [DCAT dataset's metadata standard](https://www.w3.org/TR/vocab-dcat-2/).

## Objectives
The dataset profile has the following objectives:
1. Create a shared understanding of a thing in both diagrammatic and written forms.
2. Form the basis of an ontology, expressing subject > predicate > object triples.
2. Identify the controlled vocabularies required to describe the thing.
3. Serve as the key input for more detailed design, e.g. implementation design for a database.

## What is an ontology?
An ontology is a formal way to describe data in a domain (formal data model).

For example, in the domain of "animals" you might define a type of thing called `Animal` and more specific types of `Animal` such as `Cats` and `Dogs`. You might go further and define the types of dogs and properties of them, e.g. number of legs.

So, ontologies are a classification system that contain types of things and expected properties for them.

## What on earth is a class?
A class is a collection of things characterised by common properties. Put another way: what are the features that distinguish the class' members from nonmembers.

For example, what defines the class of mammals? A biologist would say "They have hair and mammary glands."
My goldfish Nemo is not a mammal, but my dog Fido is.

You use the term _class_ when you use the words _classification_ or _classify_.

### Classification vs Categorisation
* Categorisation is the process in which ideas and objects are recognised, differentiated and understood.  
* Classification is the operation of distributing objects into classes or groups. It is related to categorisation.


### A full example  
Of all the things in the world, we commonly call some of them "vehicles". Within vehicles, we commonly call some "cars" and some "trucks".

Imagine an alien lands and asks you "what is that shiny thing with four wheels you are driving"? You would say "It is a car". When the alien points to a larger shiny thing with 16 wheels, you would say "It is a truck". The alien is confused because the two things seem so similar. You could then say "They are both vehicles - one is a truck vehicle, the other is a car vehicle".

We have classified a car and classified a truck **based on similar features or behaviours**. In this instance, we have classified cars as having four wheels, for passenger transit, and under 2.5 tonnes in weight.

<p align="center">
<img src="https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/class-diagram.svg"><br>
Figure 1: Classes and their relationships</p>

### What is the difference between a Class and an Object?

* Classes define sets of things (e.g. Cars)
* Objects represent instances of things within classes (e.g. My 2017 VW Golf registration number ABC123)

In GSQ, we model using classes. We can then create an *object model* to prove a *class model*.
From this, we can create databases or other data systems to hold the data.

<p align="center">
<img src="https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/class-v-object.svg"><br>
Figure 2: Class diagrams and object diagrams</p>

## What do the arrows mean?
We use arrows to define relationship between things. The four arrows are:
* **Property** - two things have a relationship, but have their own timelines. The association can be defined with relationship names (e.g. _hasPart_), cardinality, and other properties.  
* **Sub class of** - represents an "is-a" relationship. In our diagram, the car is a _specialisation_ or _sub-type_ of vehicle.  
* **Instance of** - this is a realisation of the parent class, i.e. the child inherits the attributes and behaviours of the parent class. In our diagram the sports car inherits the steering wheel and driver relationships.  

<p align="center">
<img src="https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/diagram-arrows.svg"><br>
Figure 3: Diagram arrows</p>

In the diagram above, `Car` is a class of thing that is a `sub class of` (specialised type of) `Vehicle`. `Sports Car` is a further `sub class` of `Car`. `Car`s have *one-and-only-one* `Driver`.

The `2017 VW Golf Rego # ABC123` is an `instance of` `Car`, as in, it is a particular type of *thing* that is a `Car`.

## What is cardinality?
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

## Shapes used in a class diagram
The shapes and shading that we use in our class diagram model are:  
* owl:Class - This is a generic class that has been defined outside of GSQ, e.g. national, international   
* GSQ Class - this is a GSQ defined class, something specific to GSQ   
* skos:Concept - a term from a vocabulary used to further classify objects in the class

<p align="center">
<img src="https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/diagram-shapes.svg"><br>
Figure 5: Diagram shapes</p>

## What is SKOS
[SKOS Core Guide](https://www.w3.org/TR/2005/WD-swbp-skos-core-guide-20051102)

## References
<a href="ref-1"></a>[1] Atkinson, Coyle, Isaac & Car (2019) *Profile Guidance*. W3C Editor's Draft. <https://w3c.github.io/dxwg/profiles/>  

<a href="ref-2"></a>[2] Atkinson & Car (2019), "The Profiles Ontology", W3C Recommendation - First Public Working Draft. World Wide Web Consortium. <https://www.w3.org/TR/dx-prof>