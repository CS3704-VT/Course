### **[CS3704] Software Engineering** 

Dr. Chris Brown Virginia Tech 9/10/2026 

1 

# **Requirements Analysis and Specification** 

Requirements Analysis Use Cases Requirements Specification User Stories 

#### **Learning Outcomes** 

By the end of the course, students should be able to: 

- **Understand software engineering processes, methods, and tools used in the software development life cycle (SDLC)** 

- **Use techniques and processes to create and analyze requirements for an application** 

- **Use techniques and processes to design a software system** 

- ● **Identify processes, methods, and tools related to phases of the SDLC** 

- **Explain the differences between software engineering processes** 

- ● **Discuss research questions and current topics related to software engineering** 

- **Create and communicate about the requirements and design of a software application** 

3 

#### **Announcements** 

**●HW1 due** **_tomorrow_ at 11:59pm ●PM1.1 due (Wednesday) 9/16 at 11:59pm ○Problem Statement ○Requirements Elicitation ○Project Check-In Survey** 

**●Survey for Greg Wilson guest lecture** 

4 



<!-- Start of picture text -->
WEBINAR<br>THE NEW SHAPE OF CS CAREERS<br>2 e) (eu REGISTER HERE<br>DAN DUNLAP MEG KURDZIOLEK MARK SHAPIRO DAVID SMITH IV eee ore 7 A<br>Moderated by: areca<br>Tuesday, Sept 22 lee<br>7p.m. EST<br>VirtualviaZoom or<br>On-Campus Watch Party<br><!-- End of picture text -->

5 

#### **Requirements** 



**Goal:** Understand customer requirements for the software system 

– The _what_ of the project 

• Very difficult to “get right” the first time and evolve over the course of development – Remember the Top 3 reasons for project failure: 

**(2)** Incomplete and **(3)** Changing Requirements 

• _Software Artifacts:_ use cases, diagrams, requirements specification docs, user stories... 

6 

**Requirements Engineering** The process of defining, understanding, documenting, and maintaining requirements. 



<!-- Start of picture text -->
Requirements  Requirements  Requirements  Requirements<br>Plan-Driven<br>elicitation analysis specification Prioritization<br>Agile<br>Development<br><!-- End of picture text -->

7 

**Running Lecture Example Standup Bot:** A software bot to automatically schedule standup meetings between teammates. ee 

   - _Scrum master_ : Professional to ensure scrum processes for development team 

- **TODO: Complete a stand-up meeting!** ● **What I did.** 

- **What I need to do next.** 

- **What is blocking me.** 

8 

#### **Requirements Analysis** 

**Requirements analysis** involves **_understanding_** the needs and expectations of stakeholders for a system or project. 

- Ensures developers and stakeholders are on the same page. 

- Properly define requirements to reduce the risk of project failure or rework. 

- Improves project planning to more accurately estimate time, cost, and resources. 

- Enhances customer satisfaction by building software that meets the user's needs. 

###### Artifacts 

1. Use cases 

2. Use case diagrams 

3. Sequence diagrams 

9 

#### **Use Cases** 

- ●Use case modeling is the most widely used approach for _requirements analysis_ . 

- **Use Case:** a written description of using the system to fulfill stakeholder goals. 

   - A use case is a collection of related success and failure scenarios that describe the actor using a system to support a goal. 

   - Useful for providing input into many subsequent software engineering activities and artifacts. 

10 

#### **Use Case Terms** 

- **Actor:** something with the behavior 

- Person, computer system, organization 

- **● Scenario (use case instance):** a specific sequence of actions and interactions between actors and the system. 

- ● **Preconditions:** What _must always_ be true 

   - Should be something noteworthy ■ _“The user has power”_ x 

   - _■ “Scrum master is identified and authenticated”_ 



- **Postconditions:** What must be true on successful completion of the use case 

   - Meeting is requested by authorized user, Date is correctly calculated, Bot has access to developer schedules, … 

11 

#### **Example: Stand-Up Bot** 

**Use Case: Create a meeting** 

**1 Preconditions** 

User must have google calendar api tokens in system. 

**2 Main Flow** 

User will request meeting and provide list of attendees [S1]. Bot will provide possible meeting times and user confirms [S2]. Bot creates meeting and posts link [S3]. 

**3 Subflows** 

[S1] User provides /meeting command with @username,@username list. [S2] Bot will return list of meeting times. User will confirm time. 

[S3] Bot will create meeting and post link to google calendar event. 

**4 Alternative Flows** 

[E1] No team members are available. 

12 

#### **Use Case Diagrams** 



<!-- Start of picture text -->
●Graphical depiction of use cases<br>○ Defines a ctors’  interactions with the  system<br>Create use<br><<Include>> <<actor>> case diagram<br><<Extend>><br>Actor<br>Interactions System System Behavior<br>A zalS<br><!-- End of picture text -->

13 

## **Use Case Diagrams (cont.)** Ce **Interactions** 

<<Include>> 



<!-- Start of picture text -->
<<Extend>><br>@---------<br><!-- End of picture text -->

**Association:** relation between an actor and a use case **Includes dependency:** a base use case includes a sub use case as component **Extends dependency:** a use case extends the behavior of a base use case. 



<!-- Start of picture text -->
gcse? acar 7<br>cae ey<br>Clean H<br>windows Clean<br>Ford F-150<br><!-- End of picture text -->

14 



<!-- Start of picture text -->
Example: Stand-Up Bot<br>Receives availability list<br>Find Meeting<br>Times<br>Scrum  Software<br>iC<br>master Engineer k<br>Creates calendar<br>event, sends<br>invite, generates<br>zoom link, etc.<br>aaa<br>Requests meeting<br>Confirms time<br><!-- End of picture text -->

15 

#### **Example: Stand-Up Bot (cont.)** 



<!-- Start of picture text -->
If time is<br>available  Check<br>for all  availability<br><<extends>><br>Search for Meeting  Receives availability list<br>Times<br>Scrum  Software<br>master Generate  Engineer<br>Zoom link <<includes>><br><<includes>> Create Meeting<br>Create<br>calendar<br>invite<br>Requests meeting<br>Confirms time<br><!-- End of picture text -->

16 

#### **Sequence Diagrams** 

- ●A notation to illustrate, for a given use case, actor interactions and operations initiated by them. 

   - Extends use case diagram to describe _how_ and _in what order_ . 

   - ○ Can support more advanced computational interactions (i.e., conditional statements, loops, etc.) 

**Activation box:** Object represents time needed to for object to ko complete a task 

**[** condition **]** 

message/data 

###### Actor 

###### Return message 

17 



<!-- Start of picture text -->
Example: Stand-Up Bot<br>Bot Google API<br>a<br>requestMeeting<br>A_ _|<br>checkAvailability<br>Scrum<br>master response<br>[if true]<br>createZoomLink<br>sendCalendarInvite<br>[else]<br>sendMessage<br><!-- End of picture text -->

18 

**Requirements Specification Requirements specification** involves **_describing_** what the system will do. 

Artifacts: 

1. Software Requirements Specification 2. User Stories 

19 



<!-- Start of picture text -->
Application Domain Machine Domain<br>D - domain propertie: o spec ati, c- computerst<br>ee<br><!-- End of picture text -->



20 

#### **Real-World Example** 

**FBI Virtual Case File (VCF) Project** 

In 2000, the FBI began working on the <u><mark>Virtual Case File (VCF) system</mark></u> as part of a larger Trilogy Project to modernize their IT infrastructure. This project was contracted by Science Applications International Corp (SAIC) and intended to replace paper-based processes for managing investigations and intelligence. **However, by 2005, the project was abandoned after consuming over $170 million.** 



<!-- Start of picture text -->
SENTOPIN<br>TSE Pa oN a<br>i /a/*+ EY<br>bral *\z)<br>Teil Jo!<br>ORs tS<br>‘oo KA<br>shayOK oF GE<br><!-- End of picture text -->

**_What went wrong?_** 

**_●_** 

**[** **<mark>Centre for Public Impact]</mark>** 

21 

#### **Real-World Example** 

###### **FBI Virtual Case File (VCF) Project** 

- **_What went wrong?_** Poorly defined and specified requirements! 

   - The developers/FBI lacked a clear understanding of processes and complex needs, which resulted in a system that was neither functional nor usable. 

      - **_Ambiguity:_** Vague requirements, such as… 

         - “Help FBI agents efficiently share data about cases in progress, especially terrorist investigations” 

         - “Enable agents anywhere in the US quickly to search various documents and allow them to connect possible leads from different sources” 

         - “Provide a case management system, an evidence management system, and a records management system to eliminate the need for FBI employees to scan hard-copy documents into computer files.” 

      - **_Over-specification:_** “stop building a web front end to the FBI's existing systems and instead begin development of a new application to replace the old ACS” 

      - **_Wishful thinking:_** “In January 2002, the FBI requested an additional $70 million from Congress to accelerate the Trilogy project, but received $78 million. SAIC agreed to deliver the VCF system in December 2003 rather than June 2004.” 

      - But, “Trilogy's scope grew by about 80 percent [from the] initiation of the project.” 

      - ■ And many more… 

**[** **<mark>Centre for Public Impact]</mark>** 

22 

##### **Software Requirements Specification (SRS)** 

- ●A formal document that describes what a software system must do and how it behaves. ○ Introduction 

   - Software Description 

   - Functional Requirements 

   - Non-functional Requirements 

   - External Interface Requirements 

   - Constraints and Limitations 

- <u>IEEE Standard</u> 

23 

**Iterative Requirements Specification** Iterative/agile Processes→little/no documentation! 



24 

#### **User Stories** 

●Stakeholder-based scenarios with explicit acceptance criteria 

- Written from the point of view of a stakeholder. 

- ○ Lightweight and iterative requirements specification. 

_“As a_ [stakeholder] _, I want to_ [action] _so that_ [benefit]. _”_ **Given** [initial context] → **When** [action taken] → **Then** [expected result] 

25 

**Example User Story: Stand-Up Bot** As a _Scrum Master_ , I want to _find availability with a list of usernames_ so that I can _schedule team daily stand-ups_ . 

<u>Acceptance criteria:</u> 

**Given** Scrum Master has admin permissions **When** Scrum Master types team member usernames **And** <User can perform multiple actions here> **Then** System finds list of available times between users 

26 

**Req. Analysis vs. Specification** _Analysis leads to Specification_ – they are not the same! 

_“A user story is to a use case as a gazelle is to a gazebo”_ [Cockburn] 

- They sound similar, but are very different. 

27 

**Requirements Prioritization** Prioritization is necessary because all software projects time, budget, and scope constraints. 

###### Artifacts 

1. Backlog 

28 

#### **Review: Sprint Planning** 

●Meeting to review and determine tasks to be completed in the upcoming sprint ○ Entire team (Scrum master, manager, developers, etc.) ●Divide work between team members 

- How do you divide work between software engineers? [Wilson] ■ **Feature decomposition** - by feature aspects 

- ■ **Modular decomposition** - by module (i.e. parts of code) 

- ■ **Functional decomposition** - by set of tasks or skill 

- ■ **Rotating decomposition** - by function, but swapping periodically 

- ■ **Chaotic decomposition** - random 

●Project Estimation ( _Planning Poker_ ) 

29 

**Sprint Planning (cont.) Goals:** 

1. Define the outcomes that matter most. 2. Select _product backlog_ items based on function points, capacity, stakeholders, risk… • **Backlog:** a list of evolving product needs 3. Create a _sprint backlog_ and agree on a definition of _done_ (i.e., acceptance criteria). 

30 

#### **Prioritization Methods** 

●Planning Poker * ●Stakeholder Ranking ○Clients classify features as basic needs, then negotiate scope ➔ compare business value with implementation costs, risk, etc. 

○Examples: 

■Business/Requirements Analyst ■Gap Analysis ■Community Feedback 

31 

#### **Business/Requirements Analysts** 

###### **What do requirements analysts do?** 

- Provide a starting point 

   - Some notion that there is a “problem” that needs solving 

      - e.g. dissatisfaction with the current state of affairs 

      - e.g. a new business opportunity 

      - e.g. a potential saving of cost, time, resource usage, etc. 

- The requirements analyst must: 

   - Identify the “problem”/”opportunity” 

      - Which problem needs to be solved? (identify problem Boundaries) 

      - Where is the problem? (understand the Context/Problem Domain) 

      - Whose problem is it? (identify Stakeholders) 

      - Why does it need solving? (identify the stakeholders’ Goals) 

      - How might a software system help? (collect some Scenarios) 

      - When does it need solving? (identify Development Constraints) 

      - What might prevent us solving it? (identify Feasibility and Risk) 

   - and become an “expert” in the problem domain 

32 

#### **Gap Analysis** 

- ●Evaluate the gaps in a product performance ○ Usually after a working product is available 

   - Used by business analysts to present current state and target state of product 



<!-- Start of picture text -->
Gop Analysis Template<br><!-- End of picture text -->

33 

#### **Community Feedback** 

●Insights from users on most-desired features. ○ Ex) GitHub Issues and Discussions 



<!-- Start of picture text -->
ae oe AweDuen B- +- On @ o@<br><> Code © Issues 273 1) Pullrequests 106 ©) Discussions © Actions [F Projects © Security [x Insights<br>Q istopen category:ideas © Sort by: Latest activity+ Label» Filter: Open<br>‘& Polls<br>A asa i) sobnestated on J n u  28,man2028 inideas a 3<br>Oe eee @o<br><!-- End of picture text -->

#### **Putting it All Together** 

**<mark>Use Case</mark>** 

**Goal:** create a meeting **Preconditions:** user is authenticated and calendar access is available. **Main flow:** request attendees → check availability → show options → confirm time → create event → send invite. **Alternative:** no common time is available. 

**<mark>User Story</mark>** 

As a **Scrum Master** , I want to **find availability for a list of teammates** so that **I can schedule a daily stand-up meeting to track team progress** . 



<!-- Start of picture text -->
a oe<br>— es geo<br>—<br>|<br><!-- End of picture text -->

**Testable Req.** 

**AC: Given** an authorized Scrum Master and valid attendee calendars; **When** the Scrum Master requests availability; **Then** the system displays one or more valid time options or clearly reports that none exist. 

35 

#### **Class Activity** 

Hold a Sprint Planning Meeting: 

**Based on your initial ideas for Project 1:** 

**1. Create a list of general requirements/functionality for your system (can be formal use cases, user stories, or an informal list of ideas—ideally from requirements elicitation results!).** 

**2. Use the MoSCoW method (see below) to rank the initial lists** 



<!-- Start of picture text -->
MM Must-Have<br>initiatives that must not lack in your product. Task<br>Task 1:<br>| Should-Have<br>Essential initiatives but not vital in your product. Task name<br>ca Could-HaveInitiatives that are nice to have in your product. ase: oe<br>5<br>Task3:<br><!-- End of picture text -->

**3. Break requirements into subtasks and create a backlog using GitHub Projects. For the highest priority task(s), estimate the number of function points and start a RACI matrix (see above).** 

**4. Submit backlog screenshot and RACI matrix on Canvas (w/ names and PIDs of team here!).** 

**Due: before the end of class today (submit what you complete, graded for attendance)** 

36 

#### **Next Class…** 

**●Software Architecture and Design** 

**Announcements** 

**●HW1 due** **_tomorrow_ at 11:59pm ●PM1.1 due (Wednesday) 9/16 at 11:59pm** 

37 

#### **References** 

- Asma Yamani, Malak Baslyman, and Moataz Ahmed. "Leveraging LLMs for User Stories in AI Systems: UStAI Dataset." In Proceedings of the 21st International Conference on Predictive Models and Data Analytics in Software Engineering, pp. 21-30. 2025. 

- Aaron Conrardy. “From Image to UML: First Results of Image Based Class Diagram Generation Using LLMs”. Modeling Languages. <u><mark>https://modeling-languages.com/image-to-uml-with-llm/</mark></u> 

- Priya Pedamkar. “Types of UML Diagrams”. <u><mark>https://www.educba.com/types-of-uml-diagrams/</mark></u> 

- Zheying Zhang, Maruf Rayhan, Tomas Herda, Manuel Goisauf, and Pekka Abrahamsson. “LLM-Based Agents for Automating the Enhancement of User Story Quality: An Early Report.” In International Conference on Agile Software Development, 2024. 

- Petre, Marian. "UML in practice." In 2013 35th international conference on software engineering (icse), pp. 722-731. IEEE, 2013. 

- Steve Easterbrook (University of Toronto) 

- Sarah Heckman (NC State) 

- Na Meng and Barbara Ryder (VT) 

38 

