# Step 0: Modelling knowledge check
Ensure you're familiar with GSQ's approach to [Formal Modelling](https://github.com/geological-survey-of-queensland/gsq-info-model/wiki/Formal-Modelling).

# Step 1. Copy the GSQ dataset profile template
1. Go to the GSQ dataset profile at https://github.com/geological-survey-of-queensland/gsq-profile-template  
2. Click the **Use this template** green button.  
<p align="center"><img src="https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/create-template.png">
 
3. Use the following settings for the screen below:  
  a. **Owner** = geological-survey-of-queensland  
  b. **Repository name** = the central class of your data profile in the format:  
  "gsq-" + "class" + "-profile" e.g. gsq-industry-report-profile  
  c. **Description** = A short helpful description  
  d. **Public/Private** = Set to Public  
  e. Click the **Create repository from template** button  
<p align="center"><img src="https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/create-repo-from-template.png">

# Step 2. Create dataset profile diagram
1. Use [Lucidchart](https://www.lucidchart.com) to create the dataset profile diagram.  
2. Use the following notation to create the diagram:  
  **owl:Class** - This is a generic class that has been defined outside of GSQ, e.g. national, international  
  **GSQ Class** - this is a GSQ defined class, something specific to GSQ  
  **skos:Concept** - a term from a vocabulary used to further classify objects in the class  
  **dct:Agent** - a person, an organisation, or group  
  **literal** - a measurement or statement of fact, e.g. hole depth, creator, modified date  
<p align="center"><img src="https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/diagram-shapes.svg">

3. Use the following arrows to define relationship between things:  
  **Property** - two things have a relationship, but have their own timelines. The association can be defined with relationship names (e.g. _hasPart_), cardinality, and other properties.  
  **Sub class of** - represents an "is-a" relationship. In our diagram, the car is a _specialisation_ or _sub-type_ of vehicle.  
  **Instance of** - this is a realisation of the parent class, i.e. the child inherits the attributes and behaviours of the parent class. In our diagram the sports car inherits the steering wheel and driver relationships.  
<p align="center">
<img src="https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/diagram-arrows.svg" width="600px">

4. Explain the numerical ratio of the relationships between things using with the following [cardinality](https://en.wikipedia.org/wiki/Cardinality_(data_modeling)) notation:  
```[1]``` - exactly one  
```[0..1]``` - zero or one  
```[0..*]``` - zero or many  
```[*]``` - many  
```[1..*]``` one or many  
```[3..4]``` or ```[6]``` - number range or an exact number
<p align="center">
<img src="https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/cardinality.svg">

# Step 3. Create subclass diagrams (if required)
1. Create a subclass diagram where necessary to educate the reader. e.g. A survey profile shows a seismic survey subclass - a specific type of survey.

# Step 4. Create a [Github branch](https://help.github.com/en/articles/about-branches)
1. In the Github repository you created in **Step 1**, click the **Branch** button.
2. Create a new branch by typing in the form field:  
  'dev-' + your surname, e.g. `dev-trump`  
3. Click **Create branch:...** under the form field.   
<p align="center"><img src="https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/create-github-branch.png">

4. Select the branch you just created from the **Branch** selector drop-down (it should happen automatically).  
> NOTE: We use a branch to work on the model without affecting the master branch.  
> Each repository has one master branch, and can have multiple other "working" branches.  
> We add your surname to the branch name so multiple users can each have their own branch.  
> When you're satisfied with the changes in your development branch, you can open a pull request to merge your branch into the master branch.  

# Step 5. Edit the Github README.md
1. Upload the diagrams to the **model** folder. Replace the URL of the images in the README.md.  
2. Write concise textual descriptions for each of the diagrams.  
3. List the **GSQ classes**.  
4. List the **OWL classes**.  
5. List the **Vocabularies**.  

# Step 6. Request a profile review
1. If you've completed editing the profile, you can request a review.  
  See the instructions at [How to request a profile review](https://github.com/geological-survey-of-queensland/gsq-info-model/wiki/How-to-request-a-profile-review)