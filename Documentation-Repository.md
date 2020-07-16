# Iteration I
This document provides an overview of the system, using a number of different architectural views to depict aspects of the system from descriptive information to diagrams. It is intended to convey important decisions that have been made in the analysis and design process. At the start of this elaboration phase, an [Inception Report](https://github.com/hetpatel14/YQGDataPortal/blob/master/Project%20Phase%20I.pdf) has been completed to understand the key requirements. The result of the first iteration was to set up basic visualization for a dataset, which has been modified.

## Scope 
This document provides an overview of an open-source data portal. YQGDataPortal is being developed by Het Patel and Nandini Patel to support visuals for datasets and dynamic access of data.

## Modified Phase Plan
Elaboration phase needed to be revised as setting up a portal with basic functionalities and adding visualization for every dataset had to be broken down into multiple iterations. Upon realizing that the first iteration is subsets of the complete requirements, the plan was revised to focus on visualizing a given dataset and have it updated. In addition, 2-3 days were spent learning GitHub, which was a setback as training time was not accounted for in phase one. By the end, it was discovered that almost all tools can be done on GitHub. For testing strategy, JUnit was used. 

The following needs to be accomplished in the two-week frame:
* Back-end: Java
* Data visualization tool: Swing (Java) 

## Architectural Representation 
This document presents the architecture as a [series of views](https://github.com/patel23l/YQGDataPortal/blob/master/README.md): class diagram, design model, use case diagram, data model, sequence diagram

## Goals and Constraints
* Implement a basic, key scenario of the visualization option: having a dataset and visualizing it in 1-2 forms
* Other necessary changes to support the initialization
* No collaboration with external services yet such as HTML, CSS for the website or SQLite to store datasets
* No strict constraints are applied to how data is accessed

## Use-Case
* Scope: Open Data Portal
* Primary Actor: User (Residents, Researchers)
* Interests: To display a graph of a given dataset
* Preconditions: User must have their desired dataset downloaded, basic knowledge of how to run Java, must have access to City of Windsor's [datasets](https://opendata.citywindsor.ca/)
* Success Guarantee: The visual representation of the data will appear helping as users get an insight of the data set at the first sight
* Main Success Scenario: user will download a dataset of their choice, run visualize.java, choose how they want to visualize the graph (bar, dot), the option selected will display the data accordingly

## Architectural Prototype
The [system](https://github.com/hetpatel14/YQGDataPortal) developed in this phase is used to describe the partial system, which is only to display data graphically. 

## Outcome
The system successfully displays a graph for the user when they run visualize class. Initially, there were two classes, Main and visualize. After a few revisions, the team decided to combine them into one since createGui() is a static method and was being called in another class. 

## Planning the Next Iteration
The plan for elaboration iteration two is to work further with the current code. Currently, the system takes in a sample input file, reads its data, and displays a graph for it. Due to the modification in the first plan, visualization was not entirely done. There will be an option for the user to choose from a bar or dot graph. Along with that, the program will be able to read from a .csv file. Lastly, another goal, carried from this phase, will be to update visuals as data is updated. 

### Risk
* It can be easier to implement bar graph in another language hence, make it challenging and time-consuming to transform the current code
* The code needs to be dynamic on a site where visuals are automatically created
### Coverage
* In this phase, there was a strong attempt made to display a dot graph hence showing that, a bar graph is also possible 
* Since Java is able to read a text file, with some configuration, time, and research, how to retrieve .csv file can also be understood 
### Criticality 
* Having two options for a graph will be useful for users as they will be able to perceive data differently and more importantly, according to their choice