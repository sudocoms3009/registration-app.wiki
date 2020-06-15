# Software Architecture and Design

The software architecture which has been identified to be best suited for the
Wits Registration App is the 2-tier Architecture hybrid.

This architecture includes the Presentation Tier which has been identified as
the User Interface of the application, and the data tier which has been
identified as the data which is stored in the SQL database.

## Wits Registration App

![Wits Registration App Architecture](https://github.com/1395505/sudocoms3009-registration-app/blob/master/Untitled%20Diagram.png)

### COMPONENT VIEW: Wits Registration App Component View.
The following diagram provides a representation of the component view of the
Wits Registration App. It provides a depiction of the components which work
together to realise the functionalities offered by the Wits Registration
Application as well as the interfaces which offer interaction pathways between
said components.

![Wits Registration App Component View](https://github.com/1395505/sudocoms3009-registration-app/blob/master/Component%20View%20diagram)
![Wits registration App Component View](https://github.com/1395505/sudocoms3009-registration-app/blob/master/Component%20View.png)

### STATE DIAGRAM: Wits Registration App State Diagram View
The following state diagram shows the state of the course from when a
Student enrolled into the state of the class size. It specifically depict the Analysis of Algorithm (COMS2015A) states from the initial state to the final state. This Course was randomly chosen as the state of other diagrams will look similar. 

![Wits Registration App State Diagram For A Course](https://github.com/1395505/sudocoms3009-registration-app/blob/master/state%20diagram.png)


### CLASS DIAGRAM: Wits Registration App Class Diagram View
The following diagram provides a depiction of the various entities which have
been identified within the Wits Registration Application domain as well as the
relationships between these entities.

![Wits Registration App Class Diagram](https://github.com/1395505/sudocoms3009-registration-app/blob/master/class%20diagram.png)


### PHYSICAL VIEW: Wits Registration App Deployment Diagram
The following diagram provides a depiction of the hardware devices active in
the implementation of the Wits Registration App as well as the components
which are present on each of these devices.

![Wits Registration App Deployment Diagram](https://github.com/1395505/sudocoms3009-registration-app/blob/master/deployment%20diagram.png)



### LOGICAL VIEW: Wits Registration App Logical Diagram
The following diagram provides a high-level overview of the flow on control
between actors (in this case a User, the wits registration application itself and
the SQL database) as well as the flow of data between these actors. This
diagram follows the typical processes involved with the usage of the Wits
Registration Application. Also the assumption is that if the further user action is no, the user closes the app, meaning He/She doesn't do anything, otherwise the user will continue to use the app until He/She gets the information He/she needs.

![Wits Registration App Logical View Diagram](https://github.com/1395505/sudocoms3009-registration-app/blob/master/Logical%20View.png)


### USE CASE DIAGRAM: Wits Registration App Use Case Diagram.
The following diagram provides a representation of the functionality the Wits
Registration App may offer users. It provides a brief overview of how an actor
may interact with the system. Use Cases are further subdivided by Sprint in
order to show which use cases were completed in which sprint cycle.

![Wits registration use case diagram](https://github.com/1395505/sudocoms3009-registration-app/blob/master/Use%20Case%20Diagram.png)