### **[CS3704] Software Engineering** 

Dr. Chris Brown Virginia Tech 9/17/2026 

1 

#### **Announcements** 

**●PM1.2.1 due Thursday (9/24) at 9:30am ●Midterm Exam (10/1) on Canvas** ○Timed 1-hour exam (start before 10:59pm!) **●PM1.2.2 due Monday (10/5) at 11:59pm ●HW2 due Wednesday (10/7) at 11:59pm ●More Ut Prosim opportunities posted** 

2 

#### **Class Updates: Dr. Brown Travel** 

**Tues, 9/22:** Project Workday **Thurs, 9/24:** Project 1 Demos 

**Tues, 9/29:** Exam Review [No Class, dcbrown travel] **Tues, 10/1:** Exam [No Class, dcbrown travel] 

●No instructor office hours during 9/28-10/2, but please feel free message me on Mattermost or email with any questions. 

3 

#### **Project Update: Lightning Talks How to create an effective pitch?** 

A pitch deck is a presentation that provides a brief but informative overview of your business (project). It should cover the key points of your business (project) plan, the products and services you (propose to) provide, ~~<mark>high-level financial projections, and funding needs.</mark>~~ [LivePlan] 

###### <u>(Modified, for this class) The Only 10 Slides You Need in a Pitch</u> 

1. Title (project name plus team name and names of team members) 

2. Problem/Opportunity 

3. Value Proposition (how does your project alleviate the problem) 

4. Underlying Magic (novelty compared to existing methods) 

5. Competitive Analysis (requirements elicitation techniques and results) 

4 

#### **Project Updates:Lightning Talk Rubric** 



<!-- Start of picture text -->
[Proseits<br>s<br>s<br>5<br>1s<br>15<br>10<br>s<br>25<br>s<br>10<br>100<br><!-- End of picture text -->

9/24 in class! 

5 

**Project Update: Lightning Talk (Misc.)** ●Presentation slides due 9/24 _before class!_ ●All team members must present. ●Order will be selected randomly right before class. ●Please try to arrive on time ●Please stick to the designated time 

6 

#### **Project Updates: Proposal Rubric** 



<!-- Start of picture text -->
femSSSis<br>:<br>5<br>s<br>7<br>7<br>7<br>10<br>10<br>10<br>10<br>10<br>4<br>5<br>100<br><!-- End of picture text -->

Due 10/5 

7 

# **UI Design** 

User Interfaces UI Design Processes Design Heuristics 

#### **Learning Outcomes** 

By the end of the course, students should be able to: 

- **Understand software engineering processes, methods, and tools used in the software development life cycle (SDLC)** 

- **Use techniques and processes to create and analyze requirements for an application** 

- **Use techniques and processes to design a software system** 

- ● **Identify processes, methods, and tools related to phases of the SDLC** 

- **Explain the differences between software engineering processes** 

- **Discuss research questions and current topics related to software engineering** 

- **Create and communicate about the requirements and design of a software application** 

9 

#### **Warm-Up** 

**Which software application do you find has the most user-friendly interface, and why? What about the least user-friendly interface?** 

10 

#### **Design** 



**Goal:** decide the structure of the software and the hardware configurations that support it. 

– The _how_ of the project 

• How individual classes and software components work together in the software system. 

– **_User interfaces_** , _structural elements,_ and _data_ 

• _Software Artifacts:_ wireframes, prototypes, storyboards, task flow analysis, etc. 

11 

#### **Review: High-Level Design** 

**●Goal:** Design the overall shape and structure of the program to _reduce risks_ and _meet requirements_ . 

- ●Common program structures: 1. Pipe and Filter 2. Event-based 

   3. Layered 

      - a. Client-Server b. Data-Centric 

c. Model-View-Controller (MVC) d. Microservices 

12 

#### **Review: Database Design** 

A relational database is a collection of tables. ●Each table contains rows and columns, with a unique key for each row 

●Each entity described in a database has its own table ●Each row represents an instance of the entity ●Each column represents an attribute 

●Entity-Relationship (ER) Diagrams model database designs 



<!-- Start of picture text -->
Employee Details<br>John Newman New York<br>2| Michael Clarke Melbourne<br>3|Steve Smith Los Angeles<br><!-- End of picture text -->



<!-- Start of picture text -->
‘CourseTd<br>‘Nome TL!Studentld |}Staines<br><!-- End of picture text -->



<!-- Start of picture text -->
LN LN<br>ae<br><!-- End of picture text -->

13 

**Review: Low-Level Design Goal:** To decompose subsystems into modules ●Object-Oriented vs Functional Design Principles ○ Class diagrams ●Design Patterns ○ Working solutions to identify classes and instances, their roles and collaborations, and responsibilities i a particular context. 

○ Pattern Families: i. Creational ii. Structural iii. Behavioral 

14 

#### **User Interfaces (UIs)** 

Software engineering is about meeting user needs. ● UIs define the way users interact with the system **_○ All software has a user interface!_** 

**_“Design is about leveraging principles about humans (psychology) to build interactions people can use”_ [Coblenz]** 

15 

#### **Why Focus on UIs?** 



<!-- Start of picture text -->
Interface<br>|<br>Design<br><!-- End of picture text -->

16 

#### **Plan-Driven UI Design** 



●Waterfall processes are generally poor for user interface design! ○Plan-driven processes: rigid, comprehensive, slow ○UI design is _risky_ ■Often will not get it right the first time ○Users are often not involved ■No feedback until the end ○UI flaws cause requirements changes! 

17 

**Iterative UI Design Iterative Design the Wrong Way:** ●Feedback (complaints) from users inform the next version design for the next iteration. 



<!-- Start of picture text -->
Ze<br><!-- End of picture text -->



<!-- Start of picture text -->
De<br><!-- End of picture text -->

18 

#### **Iterative UI Design (cont.)** 



<!-- Start of picture text -->
Prototyping<br>Update petrisel<br>IntegrationTesting & Implementation<br>Maintenance<br><!-- End of picture text -->



<!-- Start of picture text -->
Evaluate Implement<br>NY<br><!-- End of picture text -->

- **Dual Track:** UI design runs 1–2 sprints ahead of development. ○ Early prototypes can detect usability/UI issues 

- ○ Often with dedicated UI/UX teams 

- **User-Centered Design:** Early focus on users and tasks 

- **●** More iterations ➜ Better UI 

○ Constant evaluation and iterative improvement 

19 

#### **Universal Design** 

●A school of thought that seeks to design for **_all_** users, as much as possible 

○As opposed to designing for the _typical_ user. ●Should not involve “dumbing down” interfaces, but make design better for everyone. ●Guidelines for Universal/Accesible Design ○Section 508 rules: <u><mark>https://www.section508.gov/</mark></u> 

- World Wide Web Content (WC3) Accessibility Initiative: <u>https://www.w3.org/TR/WAI-WEBCONTENT/</u> 

20 

#### **UI Design Processes** 

###### **DISCOVER** 

- **Bodystorming** 

- **● Cognitive walkthrough** 

- **● Contextual inquiry** 

- **● Design studio** 

- **● Dot voting** 

- **Heuristic analysis** 

- **KJ method** 

- **Metrics definition** 

- **Stakeholder and user interviews** 

###### **DECIDE** 

- **Affinity diagramming** 

- **● Comparative analysis** 

- **● Content audit** 

   - **Design principles** 

- 

- **Journey mapping** 

- **Mental modeling** 

- **Personas*** 

- **Site mapping** 

- **Storyboarding*** 

- **Style tiles** 

- **● Task flow analysis*** 

###### **MAKE** 

- **Design pattern library** 

- **● Prototyping*** 

- **● Wireframing*** 

###### **VALIDATE** 

      - **Card sorting** 

   - 

   - **Multivariate testing** 

   - **Usability testing** 

      - **Visual preference testing** 

   - 

- **User scenarios** 

21 

**Decide: Personas** A **persona** is arch-user type which represents a segment of a user population, and allows role-play during task planning and UX design. 



<!-- Start of picture text -->
+a ‘The Busy Mum<br>—<br>4 oc, “Sees Sriccccass<br>4 reer eaieimateteran | sasecriea<br><!-- End of picture text -->



<!-- Start of picture text -->
a—— ee is avy Masi yea<br>SS<br>SS ff<br><!-- End of picture text -->

22 

## **Decide: Storyboarding** ES A **storyboard** illustrates the _timeline_ of user performing a task as a sequence of frames. 



<!-- Start of picture text -->
Zen: Multiple Courses Storyboard<br>Rm@ Sa)= “@-<br>Sit & Order Beverages Delivered Apps Delivered<br>FlasExtinceorentonatioyan rer san petaweiner Tatraca oh “reaper bout aba<br>><br>(y \ae)\ OO dehy yw<br>CS Wai! fecal Wy aggeguass iP”<br>Second Dinner is Served Swipe & Done<br>Noe wp oros Te water bing out beert. soarnoncancer<br><!-- End of picture text -->

###### <u>Useful tools:</u> 

- Storyboarder 

- Plot 

- FrameForge 

- Miro 

- Canva 

- StoryboardThat 

- 

23 

#### **Decide: Task Flow Analysis** 

A **flow map** describes the _wayfinding_ activity of a user and transitions between UI states. 



<!-- Start of picture text -->
‘Om’= O= o O= ° Om<br>=<br>-) oo = © O. -)<br>== ‘ == O-O-= aes<br>=-O &<br><!-- End of picture text -->

24 

#### **Make: Prototyping** 



<!-- Start of picture text -->
Prototyping<br>i |_Design | Evaluation<br>Review &<br>Update satisfied<br>Pecan be Implementation<br><!-- End of picture text -->

<u>Useful tools:</u> ~~———_—~~ 

- Figma 

- ● Miro ● App Builder 

- ● Adobe XD ● Balsamic ● Usability Hub 

- ... 

Prototype involves clients, design quickly and iteratively before implementation. 

25 

#### **Make: Prototyping (cont.)** 

●In the past, companies adopted a process known as “paper prototyping”. 



<!-- Start of picture text -->
2 Con lewith Facilitator, quiding user,<br>Observer(s) oe in order, for trough tel, opting ) :<br>| AERO RN . ‘<br>[eee OS “ase<br>© Se ae -<br><!-- End of picture text -->

26 

#### **Make: Wireframes** 

A **wireframe** is a view schematic that captures all layout and content decisions of that view. ●How will you allocate space for particular content? ●Where will content live? 



<!-- Start of picture text -->
Profile Name ‘categories<br>——<br>= Se<br>pay | Sa Ba] SEES<br><!-- End of picture text -->

●What actions can you do? 



<!-- Start of picture text -->
fx SS<br>Vag<br>Nee pS<br><!-- End of picture text -->

27 

#### **Usability** 

**_●Usability:_** a quality attribute that measures how easy a user interface is to learn and use ●Dimensions of usability 

- Learnability: is it easy to learn? 

- Efficiency: once learned, is it fast to use? 

- Visibility: is the state of the system visible? 

- Errors: are errors few and recoverable? 

- Satisfaction: is it enjoyable to use? 

   - … 



<!-- Start of picture text -->
MENTS jr von roe JWITH THAT LEVEL OF “EASY TO USE”<br>HUNDRED FEF |COMPLEXITY? ‘TO THE LIST.<br>Se AES aa<br><!-- End of picture text -->

28 

#### **Ten Usability Heuristics** 

   1. Visibility of system status 

   2. Match between system and the real world 3. User control and freedom 

   4. Consistency and standards 

   5. Error prevention 

   6. Recognition rather than recall 

   7. Flexibility and efficiency of use 

   8. Aesthetic and minimalist design 

9. Help users recognize, diagnose, and recover from errors 

10. Help and documentation [Nielsen] 

[Nielsen] 

29 

#### **1. Visibility of System Status** 

**The design should always keep users informed about what is going on, through appropriate feedback within a reasonable amount of time.** 



<!-- Start of picture text -->
ANY<br>Preparing files<br>\Adobe CS6\Photoshop\Adobe CS6\payloads\AdobeBridgeS-mul\Assets1_1.zip<br><!-- End of picture text -->



<!-- Start of picture text -->
4 2 3 4<br>.<br>nad |<br>[| re.comrmursoonne | “ =<br><<<br><!-- End of picture text -->

30 

##### **2. Match Between System and Real World** 

**The design should speak the users' language. Use words, phrases, and concepts familiar to the user, rather than internal jargon. Follow real-world conventions, making information appear in a natural and logical order.** 



<!-- Start of picture text -->
S E by<br>Mas 2” 20/) 40,<br>N % or<br>} a] sé "1jWf &XS 4% NE “7% \<br>i] —S-Be! av nseZe WW\\l<br>Up, s §=-"@)* =<br>00 My 20 eam © ~#.25|<br>a Ztoeakead ia¢ 3NE.RS<br>Ue theA®” Z<br>See<br>940 ft Elevation<br><!-- End of picture text -->



Commonly used for save functionality, however floppy disks have been obsolete since 2001! 4 

31 

#### **3. User Control and Freedom** 

**Users often perform actions by mistake. They need a clearly marked "emergency exit" to leave the unwanted action without having to go through an extended process.** 



<!-- Start of picture text -->
Greist Pe<br>DOGS 0 | | DEPRESSION 0 | NeW MUSIC<br>Slee Diy v seCATSBehv A Ng eet<br>EMOTIONSv<br>EUROPE TRAVEL ©] [ COMMODITIES<br>HOME IMPROVEMENT © | (EUTE<br>AFRICA TRAVEL 6 | [MARKETS<br>SELF-HELP ©] QFURMITURE<br>MENTAL HEALTH 0 | [SOCIAL JUSTICE<br>oe ce"<br>‘MINDFULNESSIBIPRMRCHENS<br>NATURE PHOTOGRAPHY | | Asia<br><!-- End of picture text -->



<!-- Start of picture text -->
@ Bozo.eth<br>TIL: Crazy dark pattern for Google Workspace - it WILL not let me select<br>the cheaper pricing plan when I'm signing up.<br>After some research,| found out you have to signup for the expensive<br>free trial and then search for the optionto downgrade to the cheaper<br>pricing plan.<br><=»<br>P<br>3,564<br><!-- End of picture text -->

32 

#### **4. Consistency and Standards** 

**Users should not have to wonder whether different words, situations, or actions mean the same thing. Follow platform and industry conventions.** 



<!-- Start of picture text -->
ff s- ‘onlygo tdocx - Word<br>File [ZR Insert Design Layout References Mailings Review View Jj<br>eI<br>Caio yg -[t =] hae<br>Pg, : Pe = See<br>—<br>PasteSeg l|b Ly . xx |A-2Z-Af\- 7 ~ hpSIL eeO--|ti 4 ltwe.mehr paBbccod‘LNormal<br>Clipboard pnt 5 Paragraph 5%<br>Microsoft Office only saves 100 undoable actions or Change.<br>Redo command is the opposite or reverse of Undo. It restores what you have just<br>if you formatted a text string and r that with an Undo commonad. But later if you<br>the formatting, you can use the Redo command to accompalise that. Similarto th<br><!-- End of picture text -->



<!-- Start of picture text -->
cher choceonene Vv 1, Domed Pont Seid Shere tna<br>rm ‘oc 2Budnon 28 Bon ge 7485 F<br>is=itaa -<br>pr Fo canst wars<br>i|<br>a|i i 5<br>Cs | ial 5<br>thtoiOe T] P<br>a<br>ase=  sunt rer roo _—<br>sans<br>“— 8<br><!-- End of picture text -->

33 

#### **5. Error Prevention** 

**Good error messages are important, but the best designs carefully prevent problems from occurring in the first place. Either eliminate error-prone conditions, or check for them and present users with a confirmation option before they commit to the action.** 



<!-- Start of picture text -->
set at |<br>< 5 6 7 8 9 10 14 > i]<br>}<br>29 30 «31 26 27 «28<br>|<br><!-- End of picture text -->

“Upgrades cannot be refunded…” 

34 

#### **6. Recognition Rather than Recall** 

**Minimize the user's memory load by making elements, actions, and options visible. The user should not have to remember information from one part of the interface to another. Information required to use the design (e.g. field labels or menu items) should be visible or easily retrievable when needed.** 



<!-- Start of picture text -->
><br>_<br><!-- End of picture text -->



<!-- Start of picture text -->
SSSee)<br>—_——— ALE<br>ES<br>nanan<br><!-- End of picture text -->

35 

#### **7. Flexibility and Efficiency of Use** 

**Shortcuts — hidden from novice users — may speed up the interaction for the expert user so that the design can cater to both inexperienced and experienced users. Allow users to tailor frequent actions.** 

**Make text bold:** 

**● Ctrl-B** 



<!-- Start of picture text -->
Normal text + Arial 3s |= ( n|+ IU A oa<br><!-- End of picture text -->



<!-- Start of picture text -->
a UntitledFile Edit documentView Insert Format) Tools Extensions Help BQ ase - +¢@<br>Q 5 2 6}8 Text *  B Bold creeL | @ GQ e-t s-s-e-3Ek o- 7 Kditing <A B<br>= Paragraph styles - ond CH Lt<br>4 BE Align<br>= & indent *Y Undertine cueu a<br>5 Uontpmosticpees ~ & strikethrough ——_Alteshittes -<br>2 Columns "X* Superscript Cirle.<br>‘= Bullets<br>& numbering *X% Subseript Ctrlt, (& Emaildraft. @ More :<br>j 5 Headers & footers size :<br>|<br>|<br># Page numbers Capitalization -<br><!-- End of picture text -->

36 

#### **8. Aesthetic and Minimalist Design** 

TT eee ee 

UEEEEEEEEEEEd 

**Interfaces should not contain information that is irrelevant or rarely needed. Every extra unit of information in an interface competes with the relevant units of information and diminishes their relative visibility.** 



<!-- Start of picture text -->
‘About tore coat mes @<br>a a<br>ey<br>|<br>/ VA<br>| we<br><!-- End of picture text -->

37 

###### **9. Help Users Recognize, Diagnose, and Recover from Errors** 

**Error messages should be expressed in plain language (no error codes), precisely indicate the problem, and constructively suggest a solution.** 



<!-- Start of picture text -->
amazon Checkout (amd *<br>——- seerconrerstonnmante<br>ent<br>=<br>: ates<br><!-- End of picture text -->



<!-- Start of picture text -->
When system dialog prompts, click Open Zoom Meetings.<br>Zoom x<br>An unknown error occurred<br>Error code: 28<br>Privacy & Legal Policies<br><!-- End of picture text -->

38 

#### **10. Help and Documentation** 

**It’s best if the system doesn’t need any additional explanation. However, it may be necessary to provide documentation to help users understand how to complete their tasks.** 

- **Proactive (i.e., tutorials, documentation) and reactive (i.e., FAQ, troubleshooting) help** 



<!-- Start of picture text -->
er<br>Edit text layerseae —oo<br>bi emeatenicanni moma<br>Select<br>text layers<br>Solacta single layer<br>Select multipltext lay rs e<br>7<br><!-- End of picture text -->



<!-- Start of picture text -->
e O8 & = comer ll 5<br>rat aBry +a Workingon a resume? TrRd<br>9 ‘See suggestions trom Linkedin to help you updste this resume. roe<br>Linvertyot  of eta  Ramyand Ort PianSomanPA apt CntesionAnge 300<br><!-- End of picture text -->



39 

#### **The User Interface is Important** 

●UIs strongly affect the perception of software ○Usable software sells better ○Unusable software is abandoned ●Costly to get the user interface wrong ○Users’ time is not cheap ○Design it correctly now, or pay for it later 

40 

#### **But User Interface Design is Hard…** 



<!-- Start of picture text -->
UI Hall of Fame or Shame?<br>It looks like you're<br>writing a letter. Clippy is sad,<br>a Are you sure you want to<br>isste lotr kill off the Clippy?<br>© Just type the<br>letter without Yes No<br>help <<br>I Don't show me<br>this tip again 4<br>4<br>(a<br>”<br>. © Microsoft. All rights reserved.<br><!-- End of picture text -->

41 

#### **Class Activity** 

- Work in a your Project 1 group to design a UI for your project: **1. Use paper prototyping to brainstorm ideas for how at least one of the features of your system would look.** 

**2. [If AI] Use an AI tool to generate a UI design (prototype, wireframe, or storyboard). Provide the prompt(s) provided and which AI tool.** 

**[If !AI] Use an online tool to generate a digital design (prototype, wireframe, or storyboard) or refine your paper prototype.** 

**3. Swap with another group/classmate to get feedback on the UI design (in particular based on the ten usability heuristics).** 

**4. Submit the following on Canvas:** 

   - a. Digital UI design(s) and summary of feedback 

   - b. Turn in paper prototype in class 

**Due: before the end of class today (submit whatever you complete)** 

42 

#### **Next Time…** 

●Project Workday 

**●PM1.2.1 due Thursday (9/24) at 9:30am ○Lightning Talks during this class!!! ●Midterm Exam (10/1) on Canvas** 

43 

#### **References** 

- RS Pressman. _“Software engineering: a practitioner's approach”._ 

- _●_ Cast Software _“What is Software Architecture?”_ . < <mark>https://www.castsoftware.com/glossary/what-is-software-architecture-tools-d esign-definition-explanation-best></mark> 

- K.D. Cooper, L. Torczon, _“Engineering a Compiler”._ Theo Mandel. _“Golden Rules of User Interface Design”._ 

- < <mark>https://theomandel.com/resources/golden-rules-of-user-interface-design/></mark> 

- ● <https://medium.com/swlh/ordering-food-and-the-mvc-architecture-d5cbf3859 d60> 

- Na Meng and Barbara Ryder 

- ● Chris Parnin 

- Sarah Heckman 

44 

