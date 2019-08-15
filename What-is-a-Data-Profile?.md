In GSQ, we use **data profiles** to create a common understanding of a thing - its properties, its attributes, and its relationship to other things.

This data profile consists of:
1. A data model diagram using the [UML class diagram notation](https://en.wikipedia.org/wiki/Class_diagram)
2. Textual descriptions and guidance information
3. Hyperlinks to associated information and vocabularies

## Objectives
The data profile has the following objectives:
1. Create a shared understanding of a thing in both diagrammatic and written forms.
2. Identify the controlled vocabularies required to describe the thing.
3. Serve as the key input for more detailed design, e.g. implementation design for a database.

## What on earth is a class?
A class is a concept - an idea of how something is, or how something should be done.

#### An example  
A car is a concept, an idea conceived in the mind. Imagine an alien lands and asks you "what is that shiny thing with four wheels you are driving"? You would say "It is a car". When the alien points to a larger shiny thing with 16 wheels, you would say "It is a truck". The alien is confused because the two things seem so similar. 

In your mind, you have a concept of a car and a concept of a truck **based on similar features or behaviours**.

<p align="center">
<img src="https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/class-diagram.svg"><br>
Figure 1: Classes and their relationships</p>

## What is the difference between a class and an object?
* Classes represent a concept of a thing - we model using classes
* Objects represent instances of things - you may want to create an object model to prove a class model

<p align="center">
<img src="https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/class-v-object.svg"><br>
Figure 2: Class vs object</p>

## What do the arrows mean?
We use arrows to define relationship between things. The four arrows are:
* **Inheritance** - represents an "is-a" relationship. In our diagram, the car is a _specialisation_ or _type_ of vehicle.  
* **Association** - the two classes have a relationship, but have their own timelines. The association can be defined with relationship names (e.g. _has a_), cardinality, and other properties. In our diagram, the driver can go and drive a truck if the car is destroyed.  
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
