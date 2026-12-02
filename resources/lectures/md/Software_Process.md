### **[CS3704] Intermediate Software Design and Engineering** 

Dr. Chris Brown Virginia Tech 8/27/2026 

1 

# **SE Process + Install-Fest** 

SE Processes SE History Plan-Driven and Iterative Process Models Agile Development Install-Fest! 

#### **Learning Outcomes** 

By the end of the course, students should be able to: 

- **Compare different software engineering processes and explain when to use them;** 

- **Gather, analyze, and specify software requirements for an application;** 

- ● **Design a software system and user interface that meets requirements;** 

- ● **Understand common software engineering tools and practices to maintain, develop, and verify software;** 

- **Discuss current and emerging trends in software engineering;** 

- **Use AI tools to generate code, unit tests, and test suites; evaluate the quality and accuracy of AI-generated artifacts; and refine outputs to meet functional, performance, and quality requirements; and** 

- **Create and communicate (via demo and writing) about the requirements and design of a software application.** 

3 

#### **Announcements** 

**●Schedule Change!!! ○ Today:** SE Processes ~~<mark>+ Project Management</mark>~~ **+ CS3704 Install-Fest ○ Tuesday (9/8): Project Management +** Requirements Elicitation 

- **●HW0 due next Friday (9/4) before midnight ○ Syllabus Survey** 

- **○ Mattermost Introduction** 

   - **Software Configuration** 

**●Brainstorm Project 1 ideas/groups ●Ut Prosim points** 

4 





_Fall 2026 CS@VT Career Fair ribbon; Booklet shared with employers; Present at other CS@VT events!_ 





5 

#### **What is a SE process?** 

– a framework for the tasks that are required to build high-quality software to provide stability, control and organization to an otherwise chaotic activity [Pressman] 

– a software development process defines **_who_** does **_what_** , **_when_** , in order to build a piece of software. [Wilson] 

6 

#### **Elements of SE Processes** 



<!-- Start of picture text -->
Ds|<br><!-- End of picture text -->



<!-- Start of picture text -->
Raq]<br><!-- End of picture text -->



<!-- Start of picture text -->
Im |<br><!-- End of picture text -->



<!-- Start of picture text -->
 Ut |<br><!-- End of picture text -->



<!-- Start of picture text -->
Dp]<br><!-- End of picture text -->



<!-- Start of picture text -->
Mn]<br><!-- End of picture text -->



<!-- Start of picture text -->
Definition phase &=<br>a}<br>cal<br>Development phase =an<br>Support phase =a<br><!-- End of picture text -->

7 

#### **Umbrella Activity Examples** 

- Project management 

- Tracking and control of people, process, cost, etc. 

- Quality assurance (QA) 

- Formal reviews of work products and artifacts 

- Keeping docs consistent with codebase 

- Configuration management 

- Controlling and tracking changes to work products using _version control_ 

8 

#### **SE History** 

- ●Why study software engineering history? 

   - To learn what has been done before and how we got here. 

   - CS/SE is not that old, compared to other disciplines. 

**“Software is a product of human cognitive labor, applying the skills and know-how acquired through personal practical experience; it is a craft activity. The expensive and error prone process of learning through personal experience needs to be replaced by an engineering approach derived from the successes and mistakes of others; evidence is the basis for creating an engineering approach to building and maintaining software systems.”** [Jones, p. 1] 

_“Those who cannot remember the past are condemned to repeat it.”_ [Santayana] 

9 

#### **History of Computer Programming** 

● **1843:** Sequence of steps from Ada Lovelace to Charles Babbage considered first computer program **●1889:** Hollerith tabulating machine 



<!-- Start of picture text -->
jep00c00000| | ;<br>setejoseooooee’aosecsses| "|e<br>SA |||)<br><!-- End of picture text -->

● **1940s:** First electronic computers 

● **1956:** First programming language - FORTRAN 

10 

**History of Software Engineering 1950s: Engineer software like hardware** 

●First programming languages ○ **1956:** FORTRAN (Formula Translation); ○ **1958:** LISP (List Processor); ○ **1959:** COBOL (Common Business Oriented iia Language); 

●Punch cards ●No formal SE processes 

11 

**History of SE (cont.) 1960s: Software is NOT like hardware** ●Different properties: ○ invisible, complex, difficult to change, unconstrained by physical laws of nature,… ●Demand for programmers exceeded supply ●First college CS departments formed ○ **1962:** Purdue University ●Better infrastructure, but still problems… ●First use of the term _“_ **_software engineering_** _”_ ! 

12 

#### **_“Software Engineering”_** 

**1963/1964:** “While developing the guidance and navigations systems for the Apollo missions, computer scientist and systems engineer Margaret Hamilton coins the term ‘ _software engineering_ ’. Hamilton felt that software developers earned the right to be called engineers.” [Juhasz] 



<!-- Start of picture text -->
j fe,<br>if {a<br>7 =<br><!-- End of picture text -->

13 

#### **History of SE (cont.) 1970s: Software costs surpass hardware** 



<!-- Start of picture text -->
100<br>80<br>%ot 6<br>total cost<br>40<br>20<br>0<br>1955 1970 1985<br>Year<br><!-- End of picture text -->

14 

**History of SE (cont.) 1970s: Software costs surpass hardware** ● Structural programming processes ●Formal approaches begin to form ○Specification ○Development ○Verification 

●Punch cards becoming obsolete… ● **Plan-Driven process models** 

15 

#### **Plan-Driven SE Processes** 

●Software development is divided into workable increments. Each succeeding increment builds on the work completed in the previous increment. 



<!-- Start of picture text -->
CR<br><!-- End of picture text -->

16 

#### **Waterfall Model** 



<!-- Start of picture text -->
A linear and sequential approach to software development.<br>o REQUIREMENTS<br>“Q Collect and analyze document what the system should do.<br>hl Gy) deinmescranse ted dete ts srctie<br>\ C3] IMPLEMENTATION ‘© Develop the software according<br>HIM </> wefo sotns to the design<br>Oa resme cases. erty thatthe<br>ToL Test the software<br>Flow moves WY\ s Ee aonfor ‘as required. syst works<br>eer \s Yee tee bea<br>be completed i BE wteprtcin<br>eS the next © | ranrenance | 9 Fixisses improve, and<br>+ N\\ Fa aapeucenct ‘adaptto changes<br>© veercraractrstesvactri | spar tmaraseeunatSequent | [Z] Wel-definedWosemes Gy stagesshowerare Completedcx ieeestrong Documentation leesestfor Stable<br><!-- End of picture text -->

[Tantithamthavorn] 

17 

#### **Waterfall Pros and Cons** 



<!-- Start of picture text -->
a<br>£[Tmplementation 4<br>“Testing & Integration|)<br>toy Maintenance<br><!-- End of picture text -->

**Pros:** 

– Widely used and systematic – Good for projects with well-defined requirements – Development cost minimized by up front planning 

– Fits needs for managers, accountants, lawyers, etc. (i.e. not developers) 

**Cons:** 

– Assumes all requirements are known at the start – Cannot predict risk and design – Working programs are not available early – Assumes everything will fit together during integration 

– Expensive and time-consuming 

18 

#### **V-Model** 

●Extension of the waterfall model ●Greater emphasis on design and testing! 

19 

**When to use plan-driven models?** ●Working for big clients that enforce formal approaches (i.e., government) ●Working on fixed-scope, fixed-price contracts without many rapid changes ●For safety- and mission-critical systems ●Work in an experienced team 

20 

**Success Story: Apollo Space Mission** _As the 120-ton space shuttle sits surrounded by almost 4 million pounds of rocket fuel, exhaling noxious fumes, visibly impatient to defy gravity, its on-board computers take command._ Charles Fishman, 1996 

21 

#### **Success Story (cont.)** 

**“This software is bug-free”** 

**•** Some impressive statistics 

- The last 3 versions of the program (~420,000 lines of code) had just 1 error each 

– The last 11 versions of the code had 17 errors total – Commercial programs of equivalent complexity today would expect to have 5,000+ errors 

22 

#### **How did they get it right?** 

- 1/3 of the process completed before coding 

- NASA and Lockheed Martin agreed in the most minute details about everything 

- Specs were almost pseudo-code 

- Nothing in the specs was changed without agreement and understanding 

Ex.) Task to upgrade software to add GPS navigation – 1.5% changes in program/6366 LOC 

– 2,500-page specification outlining the change 

23 

#### **But, how much did it cost?** 

- 260 people 

• >40,000 pages of specifications 

- 20 years 

- $35 million Annual budget 

- $700 million overall budget 

• $700 million/420k = $1,600/line of code! 

24 

**History of SE (cont.) 1980s: More Productivity, Less Plan-Driven** ● Major productivity enhancements – Working faster: tools and environments – Working smarter: processes and methods – Work avoidance: code reuse, simplicity, objects 

**● Iterative process models** ● Other trends: Code reuse libraries, codes of ethics, licenses, Object oriented… ○Smalltalk, Eiffel, Ada, C++ 

25 

#### **Iterative SE Processes** 

●Software is developed through repeated cycles ( _iterations_ ). 



<!-- Start of picture text -->
@)<br><!-- End of picture text -->

26 

#### **Iterations** 

●Iterations should be short (2-6 weeks) 

   - Small steps, rapid feedback and adaptation 

   - Lots of communication between team 

- ●Iterations should be time-boxed (fixed length) 

   - Integrate, test and deliver the system by a scheduled date 

   - If not possible: move tasks to the next iteration 

   - Improves programmer productivity with deadlines 

   - ○ Encourages prioritization and decisiveness 

27 

#### **Incremental Model** 

●An iterative sequence of waterfall models 



<!-- Start of picture text -->
;<br>Implementation<br>=we ee|  =aeFon ss\ ImplementationTesting5 & Integration: . |-~.<br>Release n Release ie}<br><!-- End of picture text -->

28 

#### **Prototyping Model** 



<!-- Start of picture text -->
Prototyping<br>Customer<br>; -<br>Evaluation<br>Update satisfied<br>+ %<br>Intearation Implementation<br><!-- End of picture text -->

29 

#### **Spiral Model** 



<!-- Start of picture text -->
Determine‘ objectives, Evaluate alternatives,r<br>alternativesplentyand de identify,identi resolve riskshig.<br>analysis<br>Risk i<br>analysis —<br>ndeRisk : > aaPrototype 3 \_ tional0pera-<br>analysisral eetype Prototype1 " 2 Protoype<br>Requirements plan = Simulations, models, benchmarks<br>Life-cycle plan —_| Concept of ar<br>Operation s/w5 ora us= —<br>requirements / ‘design // Detailed<br>Development | Requirement design<br>plan validation Code<br>Plan next phase andIntegration test plan DesignvavA ‘Acceptance Integrationtest"iUnit .  test<br>Service test Develop, verify<br>next-level product<br><!-- End of picture text -->

30 

#### **Spiral Model (cont.)** 

●What is risk? 

- _<u>Anything that can go wrong!</u>_ **Ex.)** bugs, new features, budget, changing requirements, new technologies, team member absences/departures, deadlines,... 

31 

#### **Incremental vs Prototyping vs Spiral** 



●All are iterative models 

1. Incremental: Release-driven - Get product out to users quickly! 

2. Prototyping: Client-driven - Get feedback from users/clients! 

3. Spiral: Risk-driven 

- Prevent and minimize risk! 

32 

#### **Iterative vs. Plan-Driven** 



[Zanini] 

[Zanini <mark>]</mark> 33 

**History of SE (cont.) 1990s: More Iterative** ●Growing divide between **_plan-driven_** and **_iterative_** models **●Standish Group CHAOS Report** ●Other trends: Open source software, reverse engineering, computer viruses, etc. ●Modern programming languages ○Java, Python, JavaScript, Ruby, etc. ○End-user programming: HTML, CSS, R, etc. 

34 

#### **Data by the Standish Group (1995)** 

- $81B on canceled projects, $59B budget overruns ➔ Only 1/6 projects were completed on time and within budget ➔ Nearly 1/3 projects were canceled 

   - ➔ Over half projects were considered “challenged” 

- Among canceled and challenged projects – Budget overrun: 189% of original estimate 

   - Time overrun: 222% of original estimate 

   - Only 61% of the originally specified features 

35 

#### **The CHAOS Report 1995** 

_“In the United States, we spend more than $250 billion each year on IT application development…A great many of these projects will fail._ **_Software development projects are in chaos, and we can no longer imitate the three monkeys -- hear no failures, see no failures, speak no failures._** _The Standish Group research shows a staggering 31.1% of projects will be canceled before they ever get completed. Further results indicate 52.7% of projects will cost 189% of their original estimates. The cost of these failures and overruns are just the tip of the proverbial iceberg.”_ 

**[Standish Group]** 

36 

#### **The CHAOS Report 1995** 

##### **Top 3 reasons for project failure:** 



##### **Top 3 reasons for project success:** 



[Standish Group] 

37 

**History of SE (cont.) 2000s-2010s: Process Synthesis** 

**●2001:** Agile manifesto **●2004:** Software Engineering Body of Knowledge <u>(SWEBOK)</u> 

●Model, feature, and test-driven development ●Service-oriented software ●Hybrid agile/plan-driven processes ●… 

38 

#### **Roots of Agile** 

- Direct response to waterfall and plan-driven processes 

   - Requirements will change 

   - ○ Initial design will be inaccurate 

   - ○ Implementation will need to be flexible 

   - ○ Risks are inevitable 

   - Desire for more _lightweight_ approaches with less planning and process artifacts. 

39 

#### **Roots of Agile (cont.)** 

● **_Remember:_** plan-driven methods work great for government, lawyers, managers, etc. ●Agile focuses on <u><mark>developers:</mark></u> the talents and skills of _individuals_ , needs of the _team_ . 

“ _Agile development practices are almost as old as programming, but they came into their own with the rise of the web in the late 1990s._ ” [Wilson] 

40 

#### **The Agile Manifesto** 

We are uncovering better ways of developing software by doing it and helping others do it. Through this work we have come to value: 

   - **Individuals and interactions** over processes and tools **Working software** over comprehensive documentation **Customer collaboration** over contract negotiation **Responding to change** over following a plan 

- That is, while there is value in the items on the right, we value the items on the left more. 

[Kent Beck et al, 2001] 

41 

#### **What is Agile?** 

●Time-boxed, iterative, and evolutionary development framework. 

○Diagrams/models are typically thrown away, if used at all. ○ Keep it simple 

■ Avoid unnecessary artifacts ■ Only high-level plans/models 

○Plans/Models are inaccurate 

■ **_Only tested code demonstrates true design!_** 

➔ **_Any iterative process can be applied with an agile spirit!_** 

42 

**Agile Planning** Ce _“Agile methods derive much of their agility relying on tacit knowledge embodied in the team, rather than writing the knowledge down in plans.”_ [Boehm] 



<!-- Start of picture text -->
4 “Everybody hag a Xd<br>= plan until they get ~<br>punched in digcoce.”<br>=; Mike Tyson/> on A<br>‘=e Ce, y<br><!-- End of picture text -->

43 

#### **Agile Development** 

●Agile is **_not_** a software engineering process model, but has led to the creation of several models… ○Extreme Programming ○Adaptive Software Development… 

● In addition to contributing other development strategies and frameworks. 

○Kanban & Scrum 

○Lean Software Development 

○Crystal Agile Framework 

○CI/CD and DevOps (later this semester)... 

44 

#### **Extreme Programming (XP)** 



<!-- Start of picture text -->
simple design spike solutions<br>CRC cards prototypes<br>user stories<br>values<br>acceptance test criteria<br>iteration plan desig”<br>Janning i<br>\? coding<br>refactoring<br>Release ae S pair programming<br>software increment unit: test . .<br>project velocity computed continuous integration<br>acceptance testing<br><!-- End of picture text -->

[Pressman] 

45 

#### **Adaptive Software Development (ASD)** 

- More focus on human collaboration, team organization. 

[Pressman] 



<!-- Start of picture text -->
adaptive cycle planning Requirements gathering<br>mission statement JAD<br>project constraints mini-specs<br>basic requirements<br>time-boxed release plan<br>(oe =<br>Release |!<br>adjustments for subsequent cycles components implemented/tested<br>fo rmalcus groupstechnicalfor feedbackreviews<br>postmortems<br><!-- End of picture text -->

46 

#### **Kanban and Scrum** 

●Two different strategies for implementing agile development practices 

- Can be combined with other processes, strategies, etc. (i.e. _Scrumban_ ) 



<!-- Start of picture text -->
Raa 6) ae<br>=<br>;<br>= . eS one<br>Ca.oa 5 . eedDe<br>mal SFYeo.<br><!-- End of picture text -->



<!-- Start of picture text -->
- . 2 . a<br>Sl) Sjapeaewee iebe<br>neoa=eeSe ee<br>— = Fe!<br><!-- End of picture text -->

**Japanese for** **_Sign_ or** **_Billboard_** 

47 

#### **Kanban** 

**Key Kanban concepts:** ●Visualize workflow ○Kanban boards ●Prioritize work ; ○Limit work In Progress ○Measure and manage flow ●Cards ○Tasks to be assigned and completed during an iteration 

48 

#### **Scrum** 



<!-- Start of picture text -->
flow ~<br>8.<br>Scrum process CO)every 24 ag? an Q<br>{y ¥<br>hours if (Lis EJ)<br>y !> TeamScrum:PSmembers15 minuterespond daily meeting.to basics:<br>LY 2)1) Whatmeeting?Do you didhave youany do sinceobstacles?last Scrum<br>Sprint Backlog: Backlog 3) What will you do before next<br>Feature(s) items 30 days meeting?<br>assigned expanded<br>New functionality<br>pea | Bree ou | ZF<br>is demonstrated<br>at end of sprint<br>Product Backlog:<br>Prioritized product features desired by the customer<br><!-- End of picture text -->

[Pressman] 

49 

#### **Scrum Meeting** 

**TODO: Find 1 or 2 other students in class to complete another stand-up meeting!** 

● **What I did.** 

● **What I need to do next.** 

● **What is blocking me.** 

**_* Standing is optional_** 

50 



<!-- Start of picture text -->
Lean Software Development<br>Ce<br>●Agile-based framework focused on<br>optimizing development time and resources<br>Enterprise Level<br>7 Principles<br>1. Eliminate Waste<br>2. Build Quality In<br>3. Create Knowledge<br>4. Defer Commitment<br>5. Deliver Fast<br>6. Respect People<br>o Agile Factory/Fl o r Level<br>[Poppendieck]<br>7. Optimize the Whole<br><!-- End of picture text -->

51 

**Crystal Agile Framework** ee ●Human-powered, adaptive, and ultra-light (little to no documentation) agile framework 

- **<u>7 Principles</u> 1. Frequent Delivery 2. Reflective Improvement 3. Osmotic Communication 4. Personal Safety 5. Focus (on Work)** 



<!-- Start of picture text -->
— = Ee c=<br>160 people more people more people<br><!-- End of picture text -->

**6. Easy Access to Expert Users** 

**7. Technical Environment** 

**[Cockburn]** 

52 

## **Caution!** <mark>⚠ N</mark> 

There is no perfect SE process… _●Agile development is not the silver bullet!_ 

**<u>The First Law</u>** 

_“No matter where you are in the system life cycle,_ **_the system will change_** _, and_ **_the desire to change it will persist throughout the life cycle._** _”_ [Bersoff, 1980] 

53 



54 **[Pressman]** 



<!-- Start of picture text -->
Alexander Rechevskiy * Following ees<br># Land Your Dream Product Role | Grow Your PM Skills & Career | Practical...<br>5Sd°®<br>| was a Group PM at Google for 4 years.<br>5 truly bizarre things | didn’t expect to see at a top tech company:<br>1. No processes<br>There are no project management tools.<br>Projects are tracked and managed in manual spreadsheets and non-synchronized<br>docs.<br>There are no standalone planning tools.<br>Most (if not all) processes are created from scratch by each team as they see fit.<br>Often, this means there are no processes at all.<br>Every new PM/PgM/lead suggests a different way of doing things and takes a few<br>months to align with the cross-functional team before rolling it out.<br>Then, a new way is suggested and the cycle repeats.<br><!-- End of picture text -->

55 

#### **How Does AI Fit In?** 

●There are mixed perceptions of how generative AI impacts SE processes. 



56 



<!-- Start of picture text -->
Agile development can unlock the power of<br>generative Al - here's how<br>Rapid development techniques are a good fit for business<br>explorations into the fast-moving world of artificial<br>intelligence.<br><!-- End of picture text -->



<!-- Start of picture text -->
Al development and agile don't mix well,<br>study shows<br>Technical specialists must communicate regularly and<br>openly with business peers to avoid Al failures.<br><!-- End of picture text -->

57 

#### **AI + Agile** 

**The Root Causes of Failure for Artificial Intelligence Projects and How They Can Succeed** James Ryseff, Brandon De Bruhl, Sydne J. Newberry i 

Interviewed participants (5+ years of experience) **Key Finding:** _“Interestingly, several AI specialists see formal agile software development practices as a roadblock to successful AI.”_ [McKendrick] 

58 

#### **AI + Agile (cont.)** 

_“_ **_While the agile software movement never intended to develop rigid processes_** _…[an interviewee said] work items repeatedly had to either be reopened in the following sprint or made ridiculously small and meaningless to fit into a one-week or two-week sprint._ **_In particular, AI projects require an initial phase of data exploration and experimentation with an unpredictable duration. Interviewees recommended that instead of adopting established software engineering processes—which often amount to nothing more than fancy to-do lists—the technical team should communicate frequently with their business partners about the state of the project_** _…Ultimately, organizations will need to rediscover how to make the agile software development process be adaptive and—truly—agile”._ 

59 

#### **Software Engineering?** 

**“ ‘It’s Engineering... but not as we know it’… Software Engineering - solution to the software crisis, or part of the problem? ”** 

**[Bryant]** 

60 

**CS3704 Install-Fest! Goal:** Get students set up with configurations for agentic development. **Activities:** 

●Project 0: 

- Baker installation 

- ARC API key setup 

- ○ agent-template test 

●Spend the rest of the time working on HW0 

●Docker setup needed for class on Tuesday! 

61 

#### **Configuration Management** 

- “...is a set of **tracking and control activities** that are initiated when a software engineering projects begins and terminates when software is taken out of operation…” [Pressman] 



<!-- Start of picture text -->
AMYS<br>IT WORKS<br>ON MY MACHINE<br><!-- End of picture text -->

62 

**Baker** <mark>eS</mark> Course tool to automatically setup and configure environments for assignments. 

**Basic commands:** 

- baker check verify your environment is setup 

- b <mark>aker bake</mark> run setup/installation scripts 

- baker cleanup removes installed software and configs 

63 

#### **Agent Template** 

The course agent-template is _required_ for agentic coding assignments for class. 

Agents: AI actors to complete tasks 

- **Plan** <mark>(default in Opencode): read-only agent for planning and brainstorming.</mark> 

- ● **Build** <mark>(default in Opencode): editing agent to write code and tests.</mark> 

- **@dcbrown:** <mark>subagent for course questions, concept checks, and quizzes.</mark> 

- ● **@assignment:** <mark>subagent to analyze and verify assignment requirements and package submissions.</mark> 

Skills: modules invoked by agent or user 

   - **quiz** <mark>: design learning assessments for users “@dcbrown quiz me” or as a</mark> _<mark>p</mark> o_ _<mark>p</mark>_ <mark>quiz.</mark> 

   - **concept-explain** <mark>: defines course concept with brief knowledge check</mark> 

   - **learning-goal:** <mark>set goals for student learning</mark> 

   - ● **learning-opportunity:** <mark>facilitate learning after significant AI coding work</mark> 

   - **submit:** <mark>packages assignment and collects AI disclosure summary</mark> 

- More coming soon… 

64 

#### **Agent Template Disclaimers** 



● Do not share your ARC API key! ●Must be used on campus (or VT VPN) ● Do not use with other models/harnesses! 

● Do not provide private or sensitive information! 

● Do not procrastinate! 

- Do not expect frontier-quality output! 

- Do not assume all output is correct! 

- Do not ask non-course-related questions! 

●More details in the student guide: https://github.com/CS3704-VT/agent-template/blob/main/ <mark>docs/STUDENT_GUIDE.md</mark> 

65 

**CS3704 Install-Fest! Goal:** Get students set up with installations for HW0 and agentic development template. **Activities:** 

●Project 0: 

○Baker installation ○ARC API key setup 

○agent-template test 

●Spend the rest of the time working on HW0 

66 

#### **Next Class** 

**9/1:** Software Engineering Basics Workshop ○Requires git, Docker Labspace (see HW0) **9/3:** Project Workday 

○Project groups, questions, brainstorm project ideas, and team policies 

**Announcements** 

- HW0 due 9/4 before midnight 

- ● PM1.0 due 9/4 before midnight 

● Pre-PM1.0 survey due 9/2 before midnight 

67 

#### **References** 

- Joe McKendrick. “ <u><mark>AI development and agile don't mix well, study shows”</mark></u> . ZDNet, 2024. 

- Mark Samuels. “ <u><mark>Agile development can unlock the power of generative AI - here's how”</mark></u> . ZDNet, 2024. 

- Brad Appleton, Steve Berczuk, Ralph Cabrera, and Robert Orenstein. "Streamed lines: Branching patterns for parallel software development." In Proceedings of PloP, vol. 98, p. 14. 1998. 

- Emad Shihab, Christian Bird, and Thomas Zimmermann. "The effect of branching strategies on software quality." In Proceedings of the ACM-IEEE international symposium on Empirical software engineering and measurement, pp. 301-310. 2012. 

- Computer Hope, " <u><mark>Computer Programming History"</mark></u> . 

- An extract from the entry on software engineering, a subsection of the entry on Computer Science: Software, in the CDROM version of the Encyclopaedia Britannica, as quoted by: A Bryant, "'It's Engineering Jim ... but not as we know it' Software Engineering -solution to the software crisis, or part of the problem?", ACM. 

- James Ryseff, Brandon De Bruhl, Sydne J. Newberry. “The Root Cause of Failure for Artificial Intelligence Projects and How They Can Succeed: Avoiding the Anti-Patterns of AI”. Rand, 2024 

- Mary Poppendieck and Tom Poppendieck. “Lean Software Development: An Agile Toolkit”. 2003 

- Roger Pressman. “Software Engineering: A Practitioner’s Approach”. McGraw Hill. 

- Kevin Juhasz. “ <u><mark>The history of coding and software engineering”</mark></u> . Hack Reactor, 2020. 

- Tom Coshow and Arnold Gao. “ <u><mark>Top Strategic Technology Trends for 2025: Agentic AI”</mark></u> . Gartner, IBM, 2024. 

- Valerio Zanini. “Incremental vs. Iterative”. 5DVision. <u><mark>https://www.5dvision.com/post/incremental-vs-iterative/</mark></u> 

- Na Meng and Barbara Ryder, Virginia Tech 

- Chris Parnin, NC State 

- Sarah Heckman, NC State 

68 

#### **References** 

- Akshay Srivatsan, Ayelet Drazen, Jonathan Kula. “CS 45, Lecture 9 Version Control I”. Stanford. 

- Aaron Perley. “98-174 F17 Modern Version Control with Git”. Carnegie Mellon University. 

- Josh Ervin and Hunter Schafer. “Version Control and Git”. University of Iowa 

- Gustavo Pinto, Clarice Ferreira, Cleice Souza, Igor Steinmacher, Paulo Meirelles. “Training Software Engineers using Open-Source Software: The Students’ Perspective”. International Conference on Software Engineering, Software Engineering Education and Training track (ICSE-SEET). 2019 

- Fabio Santos and Bianca Trinkenreich. “Beyond the Job Posting: What Hiring Managers Seek in Entry-Level Software Engineering Candidates”. Empirical Software Engineering and Measurement (ESEM) Industry, Government, and Community track, 2025. 

- Helene G. Kershner. “Open Source Software”. University of Buffalo, 2008. 

- Open Source Initiative (OSI). <u><mark>http://www.opensource.org/</mark></u> 

- Synopsys. “Open Source Security and Risk Analysis Report”. 2023 <u><mark>https://www.pwc.com/us/en/services/consulting/library/gdpr-readiness.html</mark></u> 

- David A. Wheeler. “Why Free-Libre / Open Source Software (FLOSS)? Look at the Numbers!”. 2015. <u><mark>https://dwheeler.com/oss_fs_why.html</mark></u> 

- History Repeating”. ECHO | The Voices of Virginia Tech's College of Liberal Arts and Human Sciences. <u><mark>https://liberalarts.vt.edu/magazine/2017/history-repeating.html</mark></u> 

- Derek M. Jones. “Evidence-based Software Engineering”. Knowledge Software, 2020. 

- Kla Tantithamthavorn. “Agentic Software Engineering: A Practical Guide for the AI-Native Engineer”. <u><mark>https://book.agentic-swe.dev/about.html</mark></u> 

69 

