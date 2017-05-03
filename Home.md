## Remote Desktop Application
In computing, the term remote desktop refers to a software or operating system feature that allows a personal computer's desktop environment to be run remotely on one system, while being displayed on a separate client device. Remote desktop applications have varying features. Some allow attaching to an existing user's session (i.e., a running desktop) and "remote controlling", either displaying the remote control session or blanking the screen. Taking over a desktop remotely is a form of remote administration.
The approach we have used requires us to follow these steps:
1. Identify the actors:
   * Who is using the system?
   * Or, in case of a new system, who will be using the system?
2. Develop a simple business process model using the UML activity diagram.
3. Develop the use case:
   * What are the users doing with the system?
   * Use cases provide us with comprehensive documentation of the system under study
3. Prepare interaction diagrams:
   * Determine the sequence
4. Classification--develop a static UML class diagram:
   * Identify classes.
   * Identify relationships.
   * Identify attributes.
   * Identify methods
Iterate and refine: If needed repeat the preceding steps.
In the following report we elaborate on these steps.

## Functional Requirements:
The official definition of ‘a functional requirement’ is that it essentially specifies something the system should do. In other words they specify a behaviour or function and the functional requirements of our project are:
1. Prompt for listening port
2. Prompt for server IP and port no.
3. Establish connection
4. Allow remote control
5. Display client desktop
6. Client screen with event handling
7. Prompt for choosing file
8. Provide File Transfer
9. Provide a simple chat system
10. Retain current chat history
11. Allow desktop sharing

## Non Functional Requirements:
The definition for a non-functional requirement is that it essentially specifies how the system should behave and that it is a constraint upon the systems behaviour. One could also think of non-functional requirements as quality attributes for of a system. The non functional requirements of our system are:
1. Home Screen with tabs for different functions
2. Text boxes for entering IP and port
3. Screen frame for displaying client screen
4. Screen frame is resizable
5. Client desktop must be proportionate to client screen window size
6. Elaborate file chooser interface
7. Save transferred files in the Documents folder of client
8. Text area for displaying current chat
9. Good response time in LAN connection
These requirements give an insight into the usability, reliability, performance and supportability of the system.

## Analysis Diagrams
### Use Case Diagram
![alt tag](https://cloud.githubusercontent.com/assets/17472382/25651205/6b47c9d4-2fff-11e7-8aa3-6f63e733862b.png)

### Class Diagrams
1. #### Server End
![alt tag](https://cloud.githubusercontent.com/assets/17472382/25652649/d0d4bb84-3006-11e7-88ef-ff1fd559724b.png)

2. #### Client End
![alt tag](https://cloud.githubusercontent.com/assets/17472382/25651263/bfa2e572-2fff-11e7-89b8-23f35d40e6a8.png)

#### Thank you for taking interest in viewing our project
## Authors:
[@rahul-kumi](https://github.com/rahul-kumi);
[@hafeezali](https://github.com/hafeezali);
[@rahulmudambi](https://github.com/rahulmudambi);
[@revanth-3010](https://github.com/revanth-3010).
