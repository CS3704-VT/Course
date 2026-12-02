## **[CS3704] Intermediate Software Design and Engineering** 

Dr. Chris Brown Virginia Tech 9/15/2026 

1 

# **Software Design and Architecture** 

Design Overview UML Diagrams High-Level Design Low-Level Design 

### **Learning Outcomes** 

By the end of the course, students should be able to: 

- **Understand software engineering processes, methods, and tools used in the software development life cycle (SDLC)** 

- **Use techniques and processes to create and analyze requirements for an application** 

- **Use techniques and processes to design a software system** 

- ● **Identify processes, methods, and tools related to phases of the SDLC** 

- ● **Explain the differences between software engineering processes** 

- ● **Discuss research questions and current topics related to software engineering** 

- **Create and communicate about the requirements and design of a software application** 

3 

### **Announcements** 

- **●PM1.1 due tomorrow (9/16) before midnight! ●PM1.2.1 due Thursday (9/24)** **_before class_ !!!** ○ Lightning talk demo slides 

- ○ Project 1 demos in class on 9/24 

- ●Submit preference for 10/6 guest lecture ●Ut Prosim opportunities 

   - More added to <mark>#Ut Prosim</mark> Mattermost channel 

4 

### **Warm-Up: Review** 

●What software engineering process would you use to re-implement the Blacksburg Transit App. Pick one and explain… Why? 

●Which git command pushes code changes to your local repository? git commit ●What is the difference between requirements analysis and requirements specification? Analysis: understanding requirements (what the system must achieve) Specification: describing requirements (how system meets reqs. _from user’s perspective_ ) **TODO:** Discuss with a partner and _submit responses on Canvas for attendance_ ! 

5 

### **Design** 



**Goal:** decide the structure of the software and the hardware configurations that support it. 

– The _how_ of the project 

• How individual classes and software components work together in the software system. 

– _User interfaces_ , **_structural elements,_ and** **_data_** 

• _Software Artifacts:_ UML (i.e. class diagrams, ER diagrams), Architecture Decision Records, etc. 

6 

**Running Lecture Example Standup Bot:** A software bot to automatically schedule standup meetings between teammates. ee 

   - _Scrum master_ : Professional to ensure scrum processes for development team 

- **TODO: Complete a stand-up meeting!** ● **What I did.** 

- **What I need to do next.** 

- **What is blocking me.** 

7 

### **Diagrams** 

●Diagrams are essential in software development… 

Understanding existing code Design review Explain to external members 

Ad-hoc meetings (whiteboard) Onboarding Hallway art 

Refactoring plans Explain to colleagues & newcomers Documentation 







<!-- Start of picture text -->
rae =<br>BR — eer<br>c4 es) =<br>ee<br><!-- End of picture text -->

8 

### **Types of Diagrams** 

###### **Software Requirements & Design** 

   - _Class Diagrams*_ 

   - _- ER Diagrams*_ 

   - Sequence Diagrams 

   - - Use Case Diagrams 

   - … 

- **Interface Design** (next class) - Wireframes 

   - Flow Maps/Navigation Maps 

   - - Storyboards 

   - … _and many more!_ 

9 

### **UML** 

●Unified Modeling Language (UML) is the standard for modeling object-oriented software. 

○Currently on version 2.0 ○Typically depicted with two types of diagrams ■Structural (i.e. class diagrams) ■Behavioral (i.e. use case and sequence diagrams) 

10 

**How is UML Really Used?** —— 

_“UML has been described by some as ‘the lingua franca of software engineering’. Evidence from industry does not necessarily support such endorsements. How exactly is UML being used in industry…”_ [Petre] 



<!-- Start of picture text -->
NONE! 70%<br>SELECTIVE 22%<br>AUTOMATIC 6%<br>CODE GEN<br>RETROFIT 2%<br>WHOLE 0%<br><!-- End of picture text -->

###### Of those that reported using it… 



<!-- Start of picture text -->
requirements<br>[[Use Statecase machinediagramsdiagrams[1[3[7| represent<br><!-- End of picture text -->

**_<mark>TODO: How do you design coding projects?</mark> What is your experience with UML?_** 

11 

### **Review: Use Case Diagram** 



<!-- Start of picture text -->
If time is<br>available  Check<br>for all  availability<br><<extends>><br>Search for Meeting  Receives availability list<br>Times<br>Scrum  Software<br>master Generate  Engineer<br>Zoom link <<includes>><br><<includes>> Create Meeting<br>Create<br>calendar<br>invite<br>Requests meeting<br>Confirms time<br><!-- End of picture text -->

12 



<!-- Start of picture text -->
Review: Sequence Diagram<br>Bot Google API<br>a<br>requestMeeting<br>A_ _|<br>checkAvailability<br>Scrum<br>master response<br>[if true]<br>createZoomLink<br>sendCalendarInvite<br>[else]<br>sendMessage<br><!-- End of picture text -->

13 

### **Class Diagram** 

A visual representation of main objects and their relations for a system. 



<!-- Start of picture text -->
Store<br>String address<br>String name<br>void processSale()<br>void handleReturns<br>Grocery Le<br>OF a0 GrocerySto |<br><!-- End of picture text -->

**Class name** : abstract concept **Attributes:** properties relevant to the use case **Operation (Method signatures):** behaviors of the class **Generalization:** “is-a” relationship. A sub-class inherits all attributes and operations of its super class. 

**Aggregation:** “has-a” relationship. The container and elements can exist independently from each other 

14 

### **Class Diagram Example** 



<!-- Start of picture text -->
— me+ location: String b> + name: String<br>+ name: String + email: String<br>+ email: String p| + calendar: Calendar<br>+ calendar: Calendar<br>+ getAvailabilty(): List<DateTime><br>+ scheduleMeeting(List<Calendar>):<br>ScrumMeeting<br>+ team: List<TeamMember><br>+ field2: Type<br>+ scheduleMeeting(List<DateTime>):<br>ScrumMeeting<br>+ generateEvent(ScrumMeeting): void<br><!-- End of picture text -->

15 

#### **Database Design Modern software is collecting and processing increasing amounts of data.** 

- What is a database? 

- A system that stores data, and lets you create, read, update, and delete the data 

- ● Why use databases? 

   - Databases plays a critical role in applications 

      - Corrupted data => execution failure 

      - Poor data organization => poor performance 

   - A poorly designed database allows developers and users to put in arbitrary data _or access data without authorization!_ 

16 

### **Relational Databases** 

A digital database with a collection of tables. 

- Each table contains rows and columns, with a unique key for each row 

   - [103 | CharlieDev | chartie@dev.com | UTC-8 (PST) |= 

- Each entity type described in a database has its own table 

Table: TEAMS 

- Each row represents an instance of the entity 

- ● Each column represents an attribute 

**Primary Key/Unique Key:** to uniquely specify a tuple in a table **Foreign Key:** an attribute in a relational table that matches the primary key column of another table. It can be used to cross-reference tables. 

17 

**Entity-Relationship Diagram** en EE el ●Entity-relationship (ER) diagrams are similar to semantic object modelings (i.e., class diagrams) ○Focus is more on data and less on code structure 



<!-- Start of picture text -->
ScrummanagedBy | ~- userid: name: String int (PK)<br>7» | email: String<br>"| “timezone: String<br>+ updateProfileQ: void<br>) 1<br>~ teamid: int (PK) contains Developers | - Id: int<br>=~teanNanescrumMasterld:Sngint k>7 re. casei)<br>+ addMember(developer: Developer):void cet vality(slot:TimeSIot):slot Tinesict) avalvoid<br>1<br>‘Scheduledhosts Meetings0.__ ||| --meetingld:- scheduledTime:teamid:int int{FK} (PK)DateTime.<br>= status: String<br>+ confirmMeeting0): void<br><!-- End of picture text -->

18 

### **Software Design** 

● **High-level: Architecture design** ○Define major components and their relationship ● **Low-level: Detailed design** ○Decide classes, interfaces, and implementation algorithms for each component 

19 

**Architectural (High-Level) Design** ●Design overall shape & structure of system ○the components ○their externally visible properties ○their relationships 

● **Goal:** choose architecture to reduce risks in software construction and meet requirements. 

20 

### **Common Architecture Patterns** 

- 1) Pipe & Filter Architecture 

- 2) Event-based Architecture 

- 3) Layered Architecture 

- 4) Microservices 

21 

### **Pipe and Filter** 

●A pipeline contains a chain of data processing elements –The output of each element is the input of the next element 



<!-- Start of picture text -->
: pipe<br><!-- End of picture text -->

22 

### **Event-Based Architecture** 

●Promotes the production, detection, consumption of, and reaction to events _●Event-driven programming_ 



<!-- Start of picture text -->
EventEmitter — event<br>--» subscription<br>EventDispatcher<br>4 eec BS x s<br>ee * 1 N .<br>EventConsumer | | EventConsumer | | EventConsumer<br><!-- End of picture text -->

23 

### **Layered/Tiered Architecture** 

●Multiple layers are defined to allocate responsibilities of a software product ●The communication between layers is hierarchical. 

24 



**Layered/Tiered (cont.) Variants:** 2-layer architecture ●Client-Server Architecture ○Multiple hardwares ○Partition tasks or workloads between providers and consumer 



<!-- Start of picture text -->
yN \<br>L] — C internet )<br>Clients 7<br>Li / Server<br><!-- End of picture text -->

●Data-centric Architecture ○Data accessed frequently ○Notifications to subscribers **Ex)** _most web-based applications, version control system, etc._ 



<!-- Start of picture text -->
aon<br>blackboard<br>data)<br><!-- End of picture text -->

25 

**Layered/Tiered (cont.)** SS **Variants:** 3-layer architecture ●Model-View-Controller ○UI to interact with users ○Store and retrieve information as needed 



<!-- Start of picture text -->
ome<br><!-- End of picture text -->



<!-- Start of picture text -->
( MODEL ><br>UPDATES MANIPULATES<br>VIEW CONTROLLER<br>\ 7<br>Ny% £<br>Ss Sy<br>\ 7<br>USER<br><!-- End of picture text -->

26 

### **Microservices** 

The microservices pattern involves creating multiple applications—or _microservices_ —that work interdependently. Although each microservice can be developed and deployed independently, its functionality is interwoven with other microservices. 



<!-- Start of picture text -->
Glient Requests Glient Requests Client Requests<br>User Interface Layer<br>Service Component Service Component Service Component<br><!-- End of picture text -->

27 



<!-- Start of picture text -->
Uber Netflix<br>Amazon<br><!-- End of picture text -->

28 

### **Low-Level Design** 

**Goal:** To decompose subsystems into modules Two main approaches: 

1. Procedural: 

   - System is decomposed into functional modules which accept input data and transform it to output data 

2. Object-oriented 

   - System is decomposed into a set of communicating objects (achieves procedural + data abstractions) 

29 

### **S.O.L.I.D. Principles of OOD** 

• **S** – Single-responsibility principle • **O** – Open-closed principle 

• **L** – Liskov substitution principle 

• **I** – Interface segregation principle 

• **D** – Dependency Inversion Principle 

**_More details in 10/15 guest lecture!_** 

30 

### **Example** 

& Creating software for a Pizza Store “eS 







<!-- Start of picture text -->
/\<br>PepperoniPizza<br><!-- End of picture text -->

**Discuss:** What is wrong with this design? 

31 

### **Example** 

##### **Problems…** 

- Client (PizzaStore) invokes different pizza constructors among 

- other responsibilities 



<!-- Start of picture text -->
NyYStyleCheesePizza ChicagoStyleCheesePizza<br>NyStylePepperoniPizza ChicagoStylePepperoniPizza<br>NyStyleVeggiePizza’ ChicagoStyleVeggiePizza<br><!-- End of picture text -->

- New pizza types may be added 

- Clam, Veggie, etc. 

- New order types may be added 

- In Store, Delivery, etc. 

- Original pizza types may be removed 

- Greek, etc. 

- Different styles of pizza 

- Chicago, NY, Stuffed crust, etc. 

– … 

32 

**Design Patterns (i.e. Low-Level Design) Design patterns are descriptions of** **_communicating objects and classes_ that are** **<u><mark>customized</mark></u> to solve a general design problem in a particular context. The design pattern identifies the participating classes and instances, their roles and collaborations, and the distribution of responsibilities.** 

33 

**Design Patterns (cont.)** el **_Why design patterns?_** ●Appy working solutions to approaches ●Based on the implementations of many systems ●Capture and pass on the knowledge o <mark>f</mark> Gang of Four experienced designers Design Patterns ○Useful for inexperienced Koh ee ey ○Communicating about design ie 

**Design Pattern Families Creational** 

**Concerned with the process of object creation** ● Increases flexibility and reuse of code 

###### **Structural** 

**Deal with the composition of classes or objects** ● Organizing different classes and modules to form larger structures or add new functionality 

**Behavioral Characterize the ways in which classes or objects interact and distribute responsibility** 

● Algorithms and assignment of responsibilities between objects 

35 

###### **Creation Patterns** 

- **Abstract Factory** : Creates an instance of several families of classes 

- ● **Builder** : Separates object construction from its representation 

- ● **Factory Method** : Creates an instance of several derived classes 

- **Object Pool** : Avoid expensive acquisition and release of resources by recycling objects that are no longer in use 

- **Prototype** : A fully initialized instance to be copied or cloned 

- **Singleton** A class of which only a single instance can exist 

###### **Structural Patterns** 

- **Adapter** : Match interfaces of different classes 

- ● **Bridge** : Separates an object’s interface from its implementation 

   - **Composite** : A tree structure of simple and composite objects **Decorator** : Add responsibilities to objects dynamically 

- 

- 

**Facade** : A single class that represents an entire subsystem 

- 

- **Flyweight** : A fine-grained instance used for efficient sharing 

- ● **Private Class Data** : Restricts accessor/mutator access 

- ● **Proxy** : An object representing another object 

###### **Behavioral Patterns** 

- **Chain of responsibility** : A way of passing a request between a chain of objects 

- ● **Command** : Encapsulate a command request as an object 

- **Interpreter** : A way to include language elements in a program 

- ● **Iterator** : Sequentially access the elements of a collection 

- ● **Mediator** : Defines simplified communication between classes 

- ● **Memento** : Capture and restore an object's internal state 

- **Null Object** : Designed to act as a default value of an object 

- ● **Observer** : A way of notifying change to a number of classes 

- ● **State** : Alter an object's behavior when its state changes 

- ● **Strategy** : Encapsulates an algorithm inside a class 

- **Template method** : Defer the exact steps of an algorithm to a subclass 

- ● **Visitor** : Defines a new operation to a class without change 

36 

### **Example Solution: Pizza Factory** 

●Encapsulate object creation 



<!-- Start of picture text -->
HomeDelivery<br>SimplePizzaFactory<br>|_createPizza(type)|<br>Pizza<br>prepare”)<br>bakeQ<br>cutQ)<br>box()<br>L\<br>PepperoniPizza<br><!-- End of picture text -->

**Discuss:** What is wrong with this design? 

- Increased maintenance effort 

- ● Pizza class violates Single Responsibility Principle 

- ● The cut and box methods do not depend on Pizza type 

- 

- … 

37 

#### **Design Disclaimer** 

- The design of your program will differ based on project goals, team, and domain. 

●Examples: 



<!-- Start of picture text -->
GHaHaHa<br>EHEHaHal<br>FSC Ie]<br><!-- End of picture text -->

- Web app 

_■ “There are essentially two basic approaches to [web] design: the artistic ideal of expressing yourself and the engineering ideal of solving a problem for a customer”_ [Nielsen] ■ Aesthetics, layout, graphic design, content, navigation,... ○ Mobile app 



<!-- Start of picture text -->
|<br>ape<br>RO<br>Hagel<br>ia<br><!-- End of picture text -->



<!-- Start of picture text -->
Za, te) Sia. Ee<br><!-- End of picture text -->

■ Still concerned with aesthetics…along with device type (smartphone, tablet, etc.), more complex interactions, different power and storage capabilities, etc. 

[Pressman] 

38 

### **Putting it All Together** 



<!-- Start of picture text -->
[acnreoe [encom [mmo]<br>==<br>_—_ Be<br>SS Ee Ee<br><!-- End of picture text -->

**Plan-Driven** 

●Diagrams and Modeling (i.e., Class Diagrams) ●Software Architecture Document (SAD) 

**Iterative** 

●Design-while-coding ●Architecture Decision Records (ADRs) 

- **Architecture Decision Records (ADRs)** 

- Ce A short document capturing critical software design choices. - Captures _why_ behind design decisions, not just _how_ 

   - Typically kept alongside source code 

   - Needs to be reviewed and approved by the team 

   - - Helps provide understanding for why code is built a certain way 



<!-- Start of picture text -->
Architecture Decision Record (ADR) Template<br>[Date [Datewhen the deciion wasmade |<br>a Explanation of the problem<br>considered<br>Implications of the decision, positive or negative<br>The current status of the decision, such as<br>SS"superseded."<br><!-- End of picture text -->

### **LLMs in Software Design** 

###### **Software Architecture** 

- ●LLMs are primarily used for four main tasks: ○ Reference architectures ○ Classification and Detection ○ Extraction and Generation ○ Assistants 

“We found that most of them [articles on LLMs for software architecture] propose automated approaches that use LLMs end-to-end, suggesting that **LLMs are capable of addressing complete architectural tasks** .” [Schmid] 

41 

**LLMs in Software Design (cont.)** Sy **Low-Level Design** [Pan] ●LLMs are less reliable for low-level design tasks. 

42 

**LLMs in Software Design (cont.)** SS **LLMs are terrible at generating UML diagrams** 



<!-- Start of picture text -->
@animai|<br>.<br>O©rorse] [©puck) |©Fisn<br>Orman @©solarisn<br><!-- End of picture text -->



<!-- Start of picture text -->
[Conardy]<br><!-- End of picture text -->



<!-- Start of picture text -->
ChatGPT4: 2 mistakes<br>(Osu<br>rents<br>(oxa (o=| Howe] rinaa<br>: :<br>cone ie rn<br>@animai<br><!-- End of picture text -->



<!-- Start of picture text -->
Microsoft Copilot: 3 mistakes<br>(xan<br>waiSe  RA<br>(@rcsvactanima (Gromer, (Gout) (Grai| |@vone] |@ooerar|<br><!-- End of picture text -->



<!-- Start of picture text -->
cogviat 10 mistakes<br>@xinal @ouck) | ©rish<br>o Fish 0 Goldfish<br>@rorse) F—©colarish<br>© Duck [o Horse<br><!-- End of picture text -->



<!-- Start of picture text -->
Bard: 3 mistakes<br>@ainal<br>AI.<br>©wiman| (Gom’ (Orn Orne<br>fjry<br>[Gover]<br><!-- End of picture text -->

43 

### **Next Class…** 

**No Class Activity UI Design** 

**Announcements** 

**●PM1.1 due tomorrow before midnight! ●PM1.2.1 due Thursday (9/24) before class!!!** 

44 

### **Warm-Up: Review** 

●What software engineering process would you use to re-implement the Blacksburg Transit App. Pick one and explain… Why? 

●Which git command pushes code changes to your local repository? git commit ●What is the difference between requirements analysis and requirements specification? Analysis: understanding requirements (what the system must achieve) Specification: describing requirements (how system meets reqs. _from user’s perspective_ ) **TODO:** Discuss with a partner and _submit responses on Canvas for attendance_ ! 

45 

### **References** 

- RS Pressman. _“Software engineering: a practitioner's approach”._ 

- Anand Butani. _“5 essential patterns of software architecture”._ Red Hat, 2020. <https://www.redhat.com/en/blog/5-essential-patterns-software-architecture#client-server> 

- Cast Software _“What is Software Architecture?”_ . < <u><mark>https://www.castsoftware.com/glossary/what-is-software-architecture-tools-design-definition-explanation-best></mark></u> 

- K.D. Cooper, L. Torczon, _“Engineering a Compiler”._ Theo Mandel. _“Golden Rules of User Interface Design”._ < <u><mark>https://theomandel.com/resources/golden-rules-of-user-interface-design/></mark></u> 

- <https://medium.com/swlh/ordering-food-and-the-mvc-architecture-d5cbf3859d60> 

- Simon Foucher. “Introduction to Software Engineering: Unit 9 – Architectural Design Approaches”. McGill, ECSE-321. 

- https://refactoring.guru/design-patterns 

- Ian Sommerville. “Software Engineering”. 

- Emil Vassev, Joey Paquet. “Java Design Patterns”. 2006-2012. Concordia University 

- Ashish raap Singh. “S.O.L.I.D. Principles Explained with Code.” AlgoMaster Blog, 2024. https://blog.algomaster.io/p/solid-principles-explained-with-code 

- Guy Kawasaki. “The Only 10 Slides You Need in a Pitch”. 2020 https://guykawasaki.com/the-only-10-slides-you-need-in-your-pitch/ 

- Noah Parsons. “The 11 Slides You Need to Have in Your Pitch Deck for 2025”. LivePlan, 2025. https://www.liveplan.com/blog/funding/slides-you-need 

- Yoonsuck Choe. “SOLID Principles for Object-Oriented Design”. CSCE 315, Texas A&M. 2020. 

- ● Robert Martin. “Principles of OOD”. http://butunclebob.com/ArticleS.UncleBob.PrinciplesOfOod 

46 

### **References (cont.)** 

- Aaron Conrardy. “From Image to UML: First Results of Image Based Class Diagram Generation Using LLMs”. Modeling Languages. <u><mark>https://modeling-languages.com/image-to-uml-with-llm/</mark></u> 

- Larissa Schmid, Tobias Hey, Martin Armbruster, Sophie Corallo, Dominik Fuchß, Jan Keim, Haoyu Liu, Anne Koziolek. “Software Architecture Meets LLMs: A Systematic Literature Review”. Arxiv:2505.16697, 2025. 

- Zhenyu Pan, Xuefeng Song, Yunkun Wang, Rongyu Cao, Binhua Li, Yongbin Li, Han Liu. “Do Code LLMs Understand Design Patterns”. Arxiv:2501.04835, 2025. 

- Modern Analyst. “What is an Architecture Decision Record (ADR)?” <u><mark>https://www.modernanalyst.com/Careers/InterviewQuestions/tabid/128/ID/6594/What-is-an-Architecture-Decisio n-Record-ADR</mark></u> 

- Jasmin Jahic, Ashkan Sami. “State of Practice: LLMs in Software Engineering and Software Architecture”. International Conference on Software Architecture Companion (ICSA-C), 2024. 

- Na Meng and Barbara Ryder 

- Chris Parnin 

- Sarah Heckman 

