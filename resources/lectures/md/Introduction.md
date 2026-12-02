## **[CS3704] Intermediate Software Design and Engineering** 

Dr. Chris Brown Virginia Tech 8/25/2026 

1 

# **Introduction** 

What is software and its engineering? Course Overview Responsibilities Software Development Lifecycle 

### **What is software?** 

●Software is a set of instructions, data, or programs used to operate a computer and execute specific tasks. In simpler terms, software tells a computer how to function. [Braden] 

●Software encompasses: 

- Executable programs 

- Data associated with these programs 

- Documents: user requirements, design documents, user/programmer guides, etc. 

[Pressman] 

3 

### **Hardware vs. Software** 

_<u>Hardware</u>_ 

_<u>Software</u>_ 

●Manufactured ●Developed ●Built using components ●Custom built? ●Relatively simple ●Complex ●Difficult or impossible to ●Routinely modified and modify updated ●Hiring more people = ●More people **_!=_** more more work done productivity ●… ●… 

4 

### **Hardware “wears out” over time** 



<!-- Start of picture text -->
Failure rates early<br>in its life<br>“Infant “Wear out”<br>mortality”<br>$ hardware affects of dust, |<br>a abuse, temp., & enviromental<br>2<br>‘3<br>rg<br>Time<br><!-- End of picture text -->

5 

### **So does software!** 



<!-- Start of picture text -->
Increased failure<br>rate due to side<br>oe<br>22<br>o<br>ZL2 Change N<br>Actual curve<br>Due to change, errors are Idealized curve<br>introduced<br>Time<br><!-- End of picture text -->

6 

### **Why is software important?** 

**Software is eating the world!** [Andreessen, 2011] 

**_“More and more major businesses and industries are being run on software and delivered as online services…”_** 



<!-- Start of picture text -->
4 5<br><!-- End of picture text -->

7 

### **Example** 

**_“The only thing you can do with an F-22 that does not require software is take a picture of it.” – Air Force Lt. General_** 



[Ferguson, 2021] 

8 

**What is software engineering? Software engineering** is the collection of activities performed by those directly involved in the production and maintenance of software. [Jones, p. 7] 

**“Software engineering is creating things someone else is willing [and able] to maintain.”** [Menzies] 

9 



### **What is SE? (cont.)** 

●The majority of software engineering is _not_ writing code. 

- The dominant activities are **comprehension** and **maintenance** . 



<!-- Start of picture text -->
f Change Code<br>Read Code<br><!-- End of picture text -->

- **_“Understanding code is by far the activity at which professional developers spend most of their time.” – Peter Hallam, Microsoft_** [2006] 

10 



<!-- Start of picture text -->
itll<br><!-- End of picture text -->

<mark>of</mark> Software Engineering 

11 



<!-- Start of picture text -->
ty =il ao: sang<br>paaro cohen RT} e—, i<br>—_— q "i Stee<br>ee oa | =<br>Sie " et Bees ee<br>4 aint See ye a<br>a ee,<br>oe y a) :<br>Manasi Mishra recently graduated from Purdue<br>University with<br>Hordinski for The Newa degreeYork Timesin computer science fade Adam| believe<br>Goodbye, $165, 000 TK asof the<br>done.<br>Jobs. Student Coders<br>Seek Work at Chipotle. theSoon,<br><!-- End of picture text -->



<!-- Start of picture text -->
ChatGPT Will Replace<br>Programmers Withinae  10 Years<br>Predicting The End of Manmade Software<br><!-- End of picture text -->



<!-- Start of picture text -->
These jobs are at risk of disappearing<br>in the next 20 years, Al experts say<br><!-- End of picture text -->



<!-- Start of picture text -->
The Endof the Coder? —<br>“yr<br>1 ORS<br>=<br><!-- End of picture text -->



<!-- Start of picture text -->
When considering where Al is likelyto lead to fewer jobs, experts said<br>* Journalists (60%)<br>© SORWGTEIRGINETS(50%)<br><!-- End of picture text -->

12 

### **Example** 



<!-- Start of picture text -->
(= “Coding Is Solved”<br><!-- End of picture text -->

<mark>[Baltes]</mark> 

13 

### **Example: Claude Code (cont.)** 



<!-- Start of picture text -->
fn<br><!-- End of picture text -->

14 

### **Example (cont.)** 



<!-- Start of picture text -->
CS3704 Enrollment<br>100<br>7 96<br>75 81<br>i 50<br>&<br>a<br>25 32<br>oO Fall 2023 Fall 2024 Fall 2025 Fall 2026<br><!-- End of picture text -->

15 

**Discussion Activity TODO:** Discuss the following in a small group with the people around you: 

- Name 

- Is software engineering done (becoming irrelevant)? 

- - Why or why not? 

16 

### **<mark>Why study Software Engineering?</mark>** 



17 

#### What is wrong with this picture? 



<!-- Start of picture text -->
003/45/7844<br>aes % *<br>‘ ><br>af y hawt Maras sens<br>TSAT GeoStar 45 Oa Case<br>23:15 EST 14 Aug. 2003 Fe<br><!-- End of picture text -->

18 



<!-- Start of picture text -->
003/45/7844<br>:<br>, i<br>See<br>est b Ae > “<br>i ee he A cdi “<br>De s my? : wee Bie Awe oe<br>he eet a tems<br>i SZ eA * ‘ es fi - ch "or<br>ae ae ¥ “4 rks pee : Sen .<br>& fee 1 Rug Ae eae ae pay<br>3 Teak f ae"ie<br>an Me 2 Lps AR a eae<br>a ey St Ne a amie,<br>. &, y = ¥<br>Pee a<br>od as yt a > we,<br>t ; :<br><!-- End of picture text -->



<!-- Start of picture text -->
The Northeast blackout of 2003 was a widespread power outage that<br>occurred throughout parts of the Northeastern and Midwestern United States<br>and the Canadian province of Ontario on Thursday, August 14, 2003, just after<br>4:10 p.m. EDT"!<br>Some power was restored by 11 p.m. Most did not get their power back until two<br>days later. In other areas it took nearly a week or two for power to be restored.<br>At the time, it was the world's second most widespread blackout in history, after<br>the 1999 Southern Brazil blackout lll] The outage, which was much more<br>widespread than the Northeast Blackout of 1965, affected an estimated 10<br>million people in Ontario and 45 million people in eight U.S. states.<br>The blackout's primary cause was a programming error or "bug" in the alarm<br>system at the control room of FirstEnergy Corporation, an Akron, Ohio-based<br>company. The lack of an alarm left operators unaware of the need to re-<br>distribute power after overloaded transmission lines hit unpruned foliage.<br>affecting the order of operations in the system. What would have been a<br>manageable local blackout cascaded into massive widespread distress on the<br>electric grid.<br><!-- End of picture text -->

19 



- The European Space Agency's Ariane 5 Flight 501 was destroyed 40 seconds after takeoff (June 4, 1996). The US $1 billion prototype rocket self-destructed due to a bugin the on-board guidance software. 

- ● (The bug? Bad conversion of double to short, leading to an overflow.) 

20 

###### **July 2024** 

###### **In simple terms, what happened?** 



The outage that started July 19 was caused by a malformed update that was sent to a piece of security software called “CrowdStrike Falcon”... 

The update that was sent to CrowdStrike software on Friday was malformed, which caused the software to crash every time it started and tried to parse the update. Now, usually, when an application like Google Chrome or Microsoft Word crashes, only that one application crashes. However, a lot of security software – including CrowdStrike Falcon – is special in this regard. Because CrowdStrike needs to detect malicious activity on the whole computer, it runs _as part of_ the Windows operating system instead of on top of it. Unfortunately, this also meant that when it crashed, it caused the Windows OS to also crash. [Kubota, 2024] 

_“While we’re getting better at software development as a field, we are still a long way from being able to guarantee that complex systems won’t have bugs like this. Infrastructure providers need to be thinking about how they’re architecting [i.e., designing] their systems to be resilient against system failures and how they’re going to recover when a system does fail, because this undoubtedly won’t be the last time we see a bug like this.”_ 

21 

###### **May 2026** 



<!-- Start of picture text -->
A WARNIN<br>Instructure still has until £00 12 May 2026<br><!-- End of picture text -->

22 

###### **August 17, 2026** 



<!-- Start of picture text -->
® By)yeeS<br>fp !<br>No server is currently available to service your request.<br><!-- End of picture text -->

_“If you were trying to ship software that day, we let you down.”_ [Federov] 

23 

### **Is software engineering done?** No 

24 

### **Why Not?** 

“ **Software ecosystems have been continually disrupted** by improvements to their host, the electronic computer…[this shift] created new problem-solving opportunities.” [Jones, p. 1] 

**Generative AI is the next abstraction of programming:** 





Binary 

Assembly 

Compiled Languages 

Interpreted Languages 

Generative AI… 

**Abstraction:** Hardware-level **Abstraction:** Assembler **Interface:** Machine code **Interface:** Machine-specific (01010110 01010100 ) instructions (MOV, ADD, etc.) 

**Abstraction:** Compiler **Interface:** Structured text (C, <mark>C++,</mark> etc.) 

**Abstraction:** Interpreter **Abstraction:** LLMs **Interface:** More human-like **Interface:** Natural Language text (Python, <mark>Java,</mark> etc.) 

25 

### **Why Not? (cont.)** 



<!-- Start of picture text -->
(= “Coding Is Solved”<br><!-- End of picture text -->

<mark>[Baltes]</mark> 

26 

#### **…but Software Engineering is not!** 



<!-- Start of picture text -->
akdin -p build-Logic/sre/main/kotLin/de/seund..)<br>© Classifier flaked again (it's intermittent - the read-only grep went through between failures). Retrying the same operation<br>quickly<br>akdir -p build-Logic/src/main/kotlin/de/seuhd..)<br>= build —<br>BUILD SUCCESSFUL in 45s<br><!-- End of picture text -->

<mark>[Baltes]</mark> 

27 

### **Why Study Software Engineering?** 

**“Software is a product of human cognitive labor, applying the skills and know-how acquired through personal practical experience; it is a craft activity. The expensive and error prone process of learning through personal experience needs to be replaced by an engineering approach derived from the successes and mistakes of others; evidence is the basis for creating an engineering approach to building and maintaining software systems.”** [Jones, p. 1] 

28 

### **What is this class?** 

● CS3704: Intermediate Software Design and Engineering (Undergraduate SE course) 

_Explores the principles of software design in detail, with an emphasis on software engineering aspects. Includes exposure of software lifecycle activities including design, coding, testing, debugging, and maintenance, highlighting how design affects these activities. Peer reviews, designing for software reuse, CASE tools, and writing software to specifications are also covered._ 

29 

### **Course Goals** 

1. Intellectual development – Knowledge of processes, methods, and tools to assist software development 

   - Understand current techniques and problems in software engineering 

2. Practical development 

   - Improve development, communication, and writing skills 

   - Practice various software engineering skills and processes 

30 

### **Course Goals (cont.)** 

“Software developers begin a transition from novice to expert at least twice in their careers – once in their first year of university computer science, and second when they start their first industrial job. Novice computer scientists in university learn to program, to design, and to test software. Novices in industry learn to edit, debug, and create code on a deadline while learning to communicate and interact appropriately with a large team of colleagues”. [Begel] 

**●This class should help make the second transition smoother!** 

31 

### **Course Overview** 

●Teaching Staff ●Course Materials 

●Learning Outcomes ●Class Activities 

32 

### **About Me** 



###### **Education:** 



<!-- Start of picture text -->
Duke<br><!-- End of picture text -->

**B.S. 2009-2013** 



<!-- Start of picture text -->
NC STATE<br><!-- End of picture text -->

**M.S. 2015-2017** 



<!-- Start of picture text -->
NC STATE<br><!-- End of picture text -->

**Ph.D. 2015-2021** 

**Industry:** 



<!-- Start of picture text -->
blackbaud<br><!-- End of picture text -->



<!-- Start of picture text -->
~ Red  Hat<br><!-- End of picture text -->



<!-- Start of picture text -->
Bankof America7<br><!-- End of picture text -->

**Intern 2017, 2018** 

**Python Developer 2013-2015 Intern 2016 Contact:** **<u><mark>dcbrown@vt.edu</mark></u> Office: 4105 Gilbert Office Hours: Tu/Wed 11:00am-12:00pm, or by appointment** 

33 

### **Research** 



<!-- Start of picture text -->
8<br><!-- End of picture text -->

My research seeks to find ways to improve the **_behavior_** , **_productivity_** , and **_decision-making_** of software engineers. 



<!-- Start of picture text -->
CDE<br>WSRLD<br><!-- End of picture text -->

34 

### **About the GTA: Minhyuk Ko** 

- **PhD Candidate in Computer Science** 

- **• Undergraduate at George Mason University** 

- **• Graduated from Centreville High School** 









**Contact: minhyukko@vt.edu Office Hours: Mondays 9 ~ 11am** 

35 

### **About the UTA: Jai Sundaram** 

- **Junior in Computer Science** 

- **● Graduated from Briar Woods High School** 



<!-- Start of picture text -->
ee Cea = |<br>aap,<br><!-- End of picture text -->





**Contact: jsundaram@vt.edu Office Hours: Thursdays 4 ~ 6 PM on Zoom** 

36 

### **Course Materials** 

●Textbook 

- Evidence-Based Software Engineering [Jones] ■ Available in Course GitHub repo: <mark>/resources/ESEUR.pdf</mark> 

- FYI, lecture content will also use: 

   - Software Engineering: A Practitioner's Approach [Pressman] 

   - - Building Software Together [Wilson] 

   - Software Engineering [Somerville] 

   - Agentic Software Engineering: A Practical Guide for the AI-Native Engineer [Tantithamthavorn] 

37 

### **Course Materials (cont.)** 







● Course materials will primarily be on GitHub [https://github.com/CS3704-VT/Course] ● Mattermost will be the primary mode of communication [https://meet.cs.vt.edu/cs-3704] ○ Class updates, contact students/teaching staff, questions, etc. ● Canvas will be mostly used for submitting assignments [ <u><mark>https://canvas.vt.edu/courses/234343]</mark></u> ➔ _Misc. (more details in later):_ 

●Docker will be used for some workshops ●Baker RY will be used to configure environments 

38 

### **Learning Outcomes** 

By the end of the course, students should be able to: 

- **Compare different software engineering processes and explain when to use them;** 

- **Gather, analyze, and specify software requirements for an application;** 

- ● **Design a software system and user interface that meets requirements;** 

- ● **Understand common software engineering tools and practices to maintain, develop, and verify software;** 

- **Discuss current and emerging trends in software engineering;** 

- ● **Use AI tools to generate code, unit tests, and test suites; evaluate the quality and accuracy of AI-generated artifacts; and refine outputs to meet functional, performance, and quality requirements; and** 

- **Create and communicate (via demo and writing) about the requirements and design of a software application.** 

39 

**Learning Approach:** Class Activities How to achieve the learning outcomes: Ea 1. [Instructor and Guest] Lectures 2. Workshops 

_Generally, the course will be structured to include a lecture and activity for each class._ 

40 

### **Lectures** 



 

**Why Lecture?** To convey software engineering-related concepts and information to students. 

41 

### **Guest Lectures** 

 

**Industry Insights** Representatives from industry discussing various topics related to software development and maintenance. 

 

**Why Guest Lectures?** 

To gain practical insights into current real-world SE workflows and environments. 

42 

### **Workshops** 

###  

##### **Overview & Format** 

Interactive tutorials, labs, mini-projects, and discussions on SE-related topics. 

- Some individual and some in small groups 

- In-class **and in-person!** 

###  

##### **Why Workshops?** 

To practice and discuss practical software development skills, tools, and concepts. 

- Graded on completion / attendance 

43 

**Learning Evaluation:** Course Work How you will be evaluated on the learning outcomes: 🖉 

1. Homework 2. Exams 3. Projects 

44 

### **Homework** 

● Mix of textbook reading, lecture review, application, and reflection questions. ● Always due at 11:59pm on the assigned deadline 

○see Course Schedule 

ys **HW0 due 11:59pm next Friday (9/4)!** 

45 

### **Exams** 

● The exams will cover all course materials (lectures, workshops, and homework) except for guest lectures. 

● Details 

○Exam Review: 9/29 

○Midterm Exam: 10/1 

○Final Exam: 12/14, 7:45am 

46 

### **Projects** 

**There will be** **_<u><mark>two</mark></u>_ class projects this semester!** Project grades will primarily determined by meeting deliverable deadlines and your mastery of SE concepts discussed in class. 

● Project 1: Sept 3 – Oct 5 (Details on next few slides) ● Project 2: Oct 8 – Dec 14 (Details released later this semester) 

**Project 1 Guidelines For Project 1, you have ~one month to build whatever you want. For this assignment, you:** 

- Must implement a software system solving a real-world problem; 

- ● Must use a (public) GitHub repository; 

- Must complete assigned requirements and design activities (see Project Deliverables in the Course repository); 

- Must complete a demo presentation of the implemented system; 

- ● Must work in a group (2+, choose your own team); 

- ● _May_ use Generative AI tools to support implementation (adhering to the class AI policy, more details later). 

### **Project 1 Milestones** 

There will be two major milestones for Project 1: Pre-survey (optional): Group Survey (due 9/2) - If you need help forming Project 1 group, or use Mattermost PM1.0:  Project Introduction (due 9/4) **PM1.1:** Requirements (due 9/24) **PM1.2:** Pitch (lightning talk due 9/24*; final project due 10/5) 

- _assignment due_ _<u><mark>before class</mark></u> (9:30am) on deadline date!_ 

49 

### **Grading** 

|**Assignment**|**Percentage**|
|---|---|
|Project|36%|
|Exams|30%|
|Homework|24%|
|Ut Prosim|5%|
|Attendance/Participation|5%|



50 

### **Participation Grade** 

Attendance is _highly encouraged!_ All students are expected to attend and participate in class. There will be in-class activities to complete for attendance purposes that will go toward attendance/participation grade that consists of 5% of your final grade. There will be two “free passes” for the semester. 

51 

### **Ut Prosim** 

The Virginia Tech motto is Ut Prosim which means _“That I May Serve”._ To embody this in our course, a portion of your grade will be determined by completing **<u><mark>five</mark></u>** service activities to the department, university, or VT community. 

- Ex.) participating in a research study, attending a department seminar, volunteer project, etc. 

- Submit form for _each activity_ . Opportunities will be shared on Mattermost. 

- **Due:** 12/9 (last day of classes) at 11:59pm 

52 





_Fall 2026 CS@VT Career Fair ribbon; Booklet shared with employers; Present at other CS@VT events!_ 





53 

### **Responsibilities** 

CS3704: Intermediate Software Design and Engineering 

Adapted from slides by Dr. Brittany Johnson (GMU) 

54 

**Fostering an inclusive, safe space** A classroom consists of **<u><mark>instructors</mark></u>** and **<u><mark>students</mark></u>** <u><mark>.</mark></u> We _all_ play a role in creating a **<u><mark>safe learning space</mark></u>** <u><mark>.</mark></u> Everyone should feel comfortable and supported by: - instructors (and TAs) 

- fellow classmates 

There is **<u><mark>ZERO TOLERANCE</mark></u>** for: - sexism, racism, etc. 

- bullying 

- inappropriate comments 

55 

**Responsibilities of the Professor** Prepare **useful** and **interesting knowledge** for you Prepare materials **before** class Come to class **prepared** to teach Offer **challenging but reasonable** homework and tests Grade **fairly** without bias **Return graded work promptly** with **helpful** comments 

**Goals:** 

- Support discussion and knowledge sharing of important concepts - Make the class fun and engaging for everyone 

56 

### **Responsibilities of the Student** 

**Come to class** 

If you miss or opt-out of class, **learn material** on your own **Pay attention** to all instructions Turn in assignments **on time Ask for help** when you’re confused If you disagree with me, **disagree politely Contribute** to group discussions and assignments **Goals:** 

- Actively participate in your academic growth 

- Engage with course materials and project 

57 

### **AI Policy** 

_Open / Integrated Use_ 

Generative AI tools may be used in this course as part of the normal workflow for learning, design, development, writing, and project work, unless otherwise stated for a specific assessment. In some assignments, the use of AI tools may be expected. 

Students must disclose meaningful AI use in submitted work. At minimum, documentation should identify: 

- the tool(s) used, 

- the purpose of use, 

- the prompts or interaction style used when relevant, 

- the portions of the work shaped by AI, and 

- a reflection of the student’s own contributions, revisions, verification, and final <mark>responsibility.</mark> 

58 

### **AI Policy (cont.)** 



<!-- Start of picture text -->
oOpencode<br><!-- End of picture text -->

**AI Tools:** <mark>Students are required to use O</mark> <u>pencode</u> <mark>with provided models and agents for all course assignments. The use of other AI tools must be disclosed and may be restricted for specific assignments. Details for setting up the course agentic AI configuration will be provided in class next week.</mark> **Why?** <mark>Generative AI coding assistants are rapidly changing how software is developed in practice, and employers increasingly expect students to have these skills.</mark> 

- A **Please do not enter private, sensitive, or restricted information into AI systems!** h **Sharing your API key is a violation of university policy!** N **Please note:** **_Violating this policy will be treated as an_** ~~a~~ **_<u>honor code violation!</u>_** 

59 

### **Academic Integrity** 

●Adhere to university academic integrity and honesty policies. ●All violations will be reported to student conduct as an honor code violation. 

○Students will receive a **_-50%_** on the assignment ●Assignments will describe individual or collaborative work, AI usage or not, etc. ● **Ask the instructor for clarification, any questions, or concerns before submitting an assignment.** 

60 

### **Other Class Policies** 

●Late submissions will receive -25% per day (up to four days to submit). ●Be respectful of teaching staff and students. ●Let me know if you need accommodations. ●Attendance is **_strongly encouraged_** . ●But… **<u><mark>do not</mark></u>** come to class if you are sick! ●There will be several opportunities to provide course feedback throughout the semester. 

61 

### **Questions?** 

62 

# **Software Development Lifecycle** 

SE Overview Software Development Lifecycle (SDLC) SDLC Artifacts Great Software Engineers 

### **Learning Outcomes** 

By the end of the course, students should be able to: 

- **Compare different software engineering processes and explain when to use them;** 

- **Gather, analyze, and specify software requirements for an application;** 

- ● **Design a software system and user interface that meets requirements;** 

- ● **Understand common software engineering tools and practices to maintain, develop, and verify software;** 

- **Discuss current and emerging trends in software engineering;** 

- **Use AI tools to generate code, unit tests, and test suites; evaluate the quality and accuracy of AI-generated artifacts; and refine outputs to meet functional, performance, and quality requirements; and** 

- **Create and communicate (via demo and writing) about the requirements and design of a software application.** 

64 

**Warm-Up Discuss: What is your experience with software engineering (i.e. class project, full-time, or internship setting)?** 

65 

**What is software engineering? Software engineering** is the collection of activities performed by those directly involved in the production and maintenance of software… 

Traditionally, software development activities have included: _obtaining requirements_ , _creating specifications_ , _design_ at all levels, _writing and maintaining code_ , writing manuals _fixing problems and providing user support_ .. [Jones, p. 7] 

66 



### **Software Development Life Cycle** 

1. Requirements 

2. Design 

3. Implementation 

4. Testing 

5. Deployment/Maintenance 

➔ _As defined in this class. Specific terms to describe phases will vary based on company, team, process, etc., but basic ideas will apply._ 

67 

### **Software Artifacts** 

<u>Artifact: a tangible work product created, modified, or used</u> during one or more phases of software development (i.e., document, diagram, code, configuration file, etc.) • Traditionally, this class primarily focuses on artifacts related to **Requirements** and **Design. * A single artifact can support multiple phases! For example, a requirements artifact may connect requirements to design elements, implementation tasks, and test cases.** 

68 

### **Requirements** 



**Goal:** Understand customer requirements for the software system 

   - The _what_ of the project 

- Very difficult to “get right” the first time, and often evolve over the course of development. 

- • _Software Artifacts:_ Requirements document, software requirements specification (SRS), user stories, use cases, acceptance criteria, product backlog, survey/interview results, etc… 

69 

### **Design** 



**Goal:** decide the software structure and enable programmers to implement requirements by designating projected parts of the implementation – The _how_ of the project 

- <u>design: a representation or model of the software</u> to be built 

- _Software Artifacts:_ System architecture diagram, UML diagrams, database (ER) diagrams, storyboards, prototype, wireframes, UI mockups, etc… 

70 

### **Implementation** 



<!-- Start of picture text -->
im]<br><!-- End of picture text -->

**Goal:** translating design into a concrete system (i.e. code) 

• Can use any language, but some languages are better suited to certain types of programs than others 

• _Software Artifacts_ : Source code, configuration files, database scripts, issue trackers, code comments, documentation, pull requests, etc… 

71 

### **Testing** 





**Goal:** Execute software with intent of finding errors • While you cannot test the system until there is code to run, you can start planning tests as soon as you start the project. 

• Includes Unit (Ut) and System (St) testing. • _Software Artifacts_ : Test plan, test cases, test scripts, automated test suites, test data, bug reports, test results, coverage reports, etc… 

72 

### **Deployment/Maintenance** 



**Goal:** release, upgrade, and fix the software • _Just because you tested your software doesn’t mean you’re done with it_ : Software must be **_maintained_** such that user problems are addressed after operation (next version, debugging, increased testing, refactoring, updates to requirements, etc.) and **_deployed_** to users. 

- _Software Artifacts:_ Installation packages, release notes, 

- deployment scripts, CI/CD pipeline configuration, environment configuration, pull requests, documentation, maintenance logs, refactored code, performance reports, security updates, incident reports, etc… 

73 

### **The First Law** 

_“No matter where you are in the system life cycle,_ **_the system will change_** _, and_ **_the desire to change it will persist throughout the life cycle._** _”_ [Bersoff, 1980] 

74 

### **Software Crisis** 

- “ _The major cause of the software crisis is that the machines have become several orders of magnitude more powerful! To put it quite bluntly: as long as there were no machines, programming was no problem at all; when we had a few weak computers, programming became a mild problem, and now we have gigantic computers, programming has become an equally gigantic problem._ ” [Dijkstra] 

75 

### **Software Engineering?** 

**“ ‘It’s Engineering... but not as we know it’… Software Engineering - solution to the software crisis, or part of the problem? ”** 

**[Bryant]** 

76 

**Software Engineers** _A person who applies a systematic engineering approach to the design, development, testing, and maintenance of computer software._ 



77 

**What Makes a Great Software Engineer?** Authors: Paul Luo Li, Amy J. Ko, and Jiamin Zhu _International Conference on Software Engineering (ICSE) 2015_ Good software engineers are essential for developing high-quality software… 

○Companies want to hire them ○Universities want to train them 

○Students/Novices want to be them 

**But difficult to evaluate!** 

**○** Technical skills, and beyond 

78 

### **Great Software Engineer (cont.)** 

●Interviewed 59 software engineers at Microsoft. 

○Questions were mostly reflective 

- (i.e. _“Think back to someone you’ve worked with that you that was a great software engineer. What were some attributes that made the person ‘great’ in your mind?”_ ) 

●Analyzed responses to derive 53 attributes of great software engineers. 

79 

### **Great Software Engineer Results** 

80 

81 



<!-- Start of picture text -->
Personal Characteristics Teammates<br>Improving.  (IV.A.1) Perseverant Self-Aware Internal ‘} External Creates shared context (IV.C.1) Raisesi  challenges<br>Passionate (IV.A.2) Hardworking Aligned ' Creates shared success (IV.C.2) Walking-the-walk<br>Open-minded (IV.A.3) Curious Executing ' Creates a safe haven (IV.C.3) | Manages expectations<br>i<br>Data-driven (IV.A.4) — Risk-taking —_Prideful ' Honest (IV.C.4) Has a good reputation<br>Systematic Adaptable Creating 't Integrates contexts Stands their ground<br>Productive Self-Reliant Focused ' Well-mannered Trading favors<br>Decision Making ' Acquires context Personable<br>andKnowledgeable the organization about(IV.B.1) people technicalKnowledgeabledomainabout their '': Teammates Not making it personal Asks for help<br>' Mentoring<br>Updates their mental models Knowledgeable about 7 =<br>(IV.B.2) customers and business H ejiware roe<br>Sees the forest andthe trees Knowledgeable about tools GreatThe Hi 1010100100010 Elegant (IV.D.1) Attentive to details<br>(Iv.B.3) and building materials fe (soos Creative (IV.D.2) Fitted<br>Software 0101001010101 ae .<br>Handles complexity (IV.B.4) | Knowledgeable about ; ' 0101010100101 Anticipates needs (IV.D.3) Evolving<br>engineering processes eateLete ' nBEES Makes tradeoffs Long-term<br>Models states and outcomes ' Software Product Carefully constructed<br><!-- End of picture text -->

**_TODO:_** 

**_Discuss: What stands out to you? What do you agree/disagree with? What is missing?_** 

### **Next Class** 

●SE Processes and Project Management **Announcements** 

●HW0 due 9/4 before midnight 

- Course questions, Mattermost Introductions, Course Setup 

- ●Pre-PM0 survey due 9/2 before midnight ○ Group preferences for course project 

- ●PM1.0 due 9/4 before midnight ○ Project groups, questions, brainstorm project ideas, and team policies 

- ○ Project workday in class on 9/3 

82 

### **References** 

- Andrew Begel and Beth Simon. 2008. Novice software developers, all over again. In Proceedings of the fourth international workshop on computing education research. 3–14. 

- Abby Braden. “What is Software?”. Webopedia, 2024. <u><mark>https://www.webopedia.com/definitions/software/</mark></u> 

- Crouching Dragon, Hidden Software: Software in DOD Weapon Systems (Ferguson, IEEE Software, 2001) 

- • Yu Huang, “Course Introduction”, “Software Engineering: Research Overview, Papers, Proposals and Presentations”, CS 8395: Advanced Topics in Software Engineering. Vanderbilt University, Fall 2023. 

- • Bogdan Vasilescu, “Introduction”, 17-803: Empirical Methods. Carnegie Mellon University, Fall 2022. 

- Marc Andreessen, “Software is eating the world”. Wall Street Journal, 2011. 

- Taylor Kubota, “A computer scientist’s take on the CrowdStrike crash”, 2024. <u><mark>https://news.stanford.edu/stories/2024/07/an-expert-s-overview-of-the-crowdstrike-outage</mark></u> 

- Vlad Fedorov. “The August 17 outage, and the work ahead”. GitHub Blog, August 20 2026. <u><mark>https://github.blog/news-insights/company-news/the-august-17-outage-and-the-work-ahead/</mark></u> 

- • Peter Hallam, “What do programmers really do anyway”. Microsoft Developer Network, 2006. 

- Zachary P. Fry, et al., “Leveraging Light-Weight Analyses to Aid Software Maintenance”. 2014. 

- • Brittany Johnson, George Mason University. 

- Derek M. Jones. “Evidence-based Software Engineering”. Knowledge Software, 2020. 

83 

