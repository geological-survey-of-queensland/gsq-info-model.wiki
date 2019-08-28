In GSQ, we use **dataset profiles** to create a common understanding of types of datasets - their properties, attributes, and relationship to other things (classes).

This data profile consists of:
1. A dataset model diagram using the RDF Schema (Resource Description Framework Schema).
2. Textual descriptions and guidance information.
3. Hyperlinks to associated information and vocabularies.

All dataset profiles are based on the generic [DCAT dataset standard](https://www.w3.org/TR/vocab-dcat-2/).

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
A class is a collection of things characterised by common properties. Put another way: what are the features that distinguish the category's members from nonmembers.

For example, what defines the class of mammals? A biologist would say "They have hair and mammary glands."
My goldfish Nemo is not a mammal, but my dog Fido is.

You use the term _class_ when you say the words _classification_ or _classify_.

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

* Classes define sets things (Cars)
* Objects represent instances of things within classes. (My 2017 VW Golf registration number ABC123)

In GSQ, we model using classes. However, you may want to create an *object model* to prove a *class model*.

<p align="center">
<img src="https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/class-v-object.svg"><br>
Figure 2: Class vs object</p>

## What is SKOS

[SKOS Core Guide](https://www.w3.org/TR/2005/WD-swbp-skos-core-guide-20051102)

## What do the arrows mean?
We use arrows to define relationship between things. The four arrows are:
* **Inheritance** - represents an "is-a" relationship. In our diagram, the car is a _specialisation_ or _type_ of vehicle.  
* **Association** - the two classes have a relationship, but have their own timelines. The association can be defined with relationship names (e.g. _has a_), cardinality, and other properties. In our diagram, the driver can go and drive a truck if the car is destroyed. NOTE: We call this 
* **Implementation** - this is a realisation of the parent class, i.e. the child inherits the attributes and behaviours of the parent class. In our diagram the sports car inherits the steering wheel and driver relationships.
* **Dependency** - one class depends on the other. In our diagram, the car depends on the steering wheel.  

<p align="center">
<img src="https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/diagram-arrows.svg"><br>
Figure 3: Diagram arrows</p>

## What is cardinality?
We explain the relationship between one thing and another thing using with the following [cardinality](https://en.wikipedia.org/wiki/Cardinality_(data_modeling)) notation:  
```[1]``` - exactly one  
```[0..1]``` - zero or one  
```[0..*]``` - zero or many  
```[*]``` - many  
```[1..*]``` one or many  
```[e.g. 3..4]``` or ```[6]``` - exact number

For example, in the diagram below, the car has exactly one driver and has one or more seats.

<p align="center">
<img src="https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/cardinality.svg"><br>
Figure 4: Cardinality</p>

Where necessary, we can express the cardinality relationship in both directions. In the diagram below, we state that the car must have 4 tyres. We also state that a tyre can belong to either no cars or only one car.

<p align="center">
<img src="https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/multi-cardinality.svg"><br>
Figure 5: Cardinality for both relationships</p>

## What are the different shapes?

Where necessary, we can express the cardinality relationship in both directions. In the diagram below, we state that the car must have 4 tyres. We also state that a tyre can belong to either no cars or only one car.

<p align="center">
<img src="https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/diagram-shapes.svg"><br>
Figure 6: Diagram shapes</p>

## What are triples?

Where necessary, we can express the cardinality relationship in both directions. In the diagram below, we state that the car must have 4 tyres. We also state that a tyre can belong to either no cars or only one car.

<p align="center">
<img src="https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/diagram-shapes.svg"><br>
Figure 7: Triples</p>