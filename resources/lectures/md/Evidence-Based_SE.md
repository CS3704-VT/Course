## **[CS3704] Intermediate Software Design and Engineering** 

Dr. Chris Brown Virginia Tech 11/19/2026 

1 

### **Announcements** 

- **●PM2.3 due tomorrow (11/20) at 11:59pm ○ Progress Report** 

   - **Agentic Verification (see Testing and Debugging workshop)** 

   - **○ CI/CD Configuration** 

- **●HW4 due Friday (12/4) at 11:59pm ●Upcoming Classes** 

- **11/23–11/27: No Class** © 

- **○ Complete Canvas survey for Advanced Topics lecture on 12/4** 

- **●Ut Prosim opportunities** 

   - **Due 12/9** 

2 

# **Evidence-Based SE** 

Why Evidence Evidence-Based SE Metrics Measurements Techniques Activity 

### **Learning Outcomes** 

By the end of the course, students should be able to: 

- **Understand software engineering processes, methods, and tools used in the software development life cycle (SDLC)** 

- **Use techniques and processes to create and analyze requirements for an application** 

- **Use techniques and processes to design a software system** 

- ● **Identify processes, methods, and tools related to phases of the SDLC** 

- ● **Explain the differences between software engineering processes** 

- ● **Discuss research questions and current topics related to software engineering** 

- **Create and communicate about the requirements and design of a software application** 

4 

**Software Development Claims** Much of software engineering practice is built on widely held claims about how to best build software. 

- **1970s (Waterfall):** "Plan everything upfront to prevent defects and project failure." 

- **2001 (Agile):** "Iterate quickly and adapt to change for projects to succeed." 

- ● **2000s (TDD & Reviews):** "Testing first and code reviewing leads to bug-free software." 

- **2010s (CI/CD & Cloud):** "Ship smaller changes faster to maximize speed and reduce failure." 

- **Today (AI Assistants):** "Generate code with AI and 10x developer productivity." 

5 

### **Problem** 



**We don’t actually know which software development practices are effective!** 

- Teams adopt practices based on folklore and hype rather than evidence, which may lead to wasted resources, low quality software, and project failures. [Enoiu, 2026] 

6 

### **Example** 



<!-- Start of picture text -->
Microservices<br>The microservices pattem involves creating multiple<br>applications—or microservices—that work<br>interdependently. Although each microservice can be<br>developed and deployed independently, its functionality is<br>interwoven with other microservices.<br><!-- End of picture text -->



<!-- Start of picture text -->
yas e: oe WA fie<br>onee a ee<br>ei ake SS<br>oe oo S a.<br>ici are<br>—" 2 ee Ge a<br>28<br><!-- End of picture text -->

- **Claim:** _"Microservices improve scalability, deployment speed, and quality."_ ● Inspired by Netflix and Amazon, many small and mid-sized companies broke their codebase into microservices. 

- **However, these companies did not have the team size or operational maturity to support dozens of microservices—leading to months of debugging complex CI/CD pipelines and development latency.** [Bharti, 2025] 

7 

### **Example 2** 

**TODO: Complete a stand-up meeting!** 

● **What I did.** 

- **What I need to do next.** 

- **What is blocking me.** 

_Scrum meetings were widely regarded as a useful and necessary part of development and project management._ 

8 

### **Example 2 (cont.)** 



<!-- Start of picture text -->
Are Daily Stand-up Meetings Valuable?<br>A Survey of Developers in Software Teams<br>Viktoria Stray’, Nils Brede Moe”, and Gunnar R. Bergersen!<br>a<br>University of Oslo, Gaustadalléen 23B, 0374 Oslo, Norway<br>? {stray, gunnab}@ifi. uio. no<br>SINTEF, Strindveien 4, 7465 Trondheim, Norway<br>nils. b.moe@sintef.no<br><!-- End of picture text -->

###### **Do you think (daily) stand-up meetings are valuable?** 



<!-- Start of picture text -->
» MEETINGS<br>qm y<br>ee : %"<br>< s 4<br>™ a. (<br>| yd<br>MEETINGS EVERYWHERE<br><!-- End of picture text -->

Results show that the daily stand-up meeting was used by 87% of those who employ agile methods. We found that even though the respondents on average were neutral towards the practice, the majority were either positive or negative. Junior developers were most positive and senior developers and members of large teams most negative. 

9 

### **SE Research** 

Software engineering research seeks to create, understand, and evaluate the strengths and weaknesses of SE tools and practices, with the goal of improving the lives and evaluating the work of software engineers. **Examples we’ve seen in class so far include…** 

10 

### **SE Research: Costs** 



<!-- Start of picture text -->
“Infant “Wear out” -<br>mortality” 3<br>2 hardware affects of dust, | 2 Cost of change<br>S abuse, temp.,& enviromental 4 using conventional<br>22. & software P processes<br>3 Cost of change<br>3 using agile processes<br>a<br>Increased failure<br>rate due to side ee eee eee eee<br>‘ ime effects SianIdealized cost of<br>using agile process<br>SS . Fi<br>° Development schedule progress<br>6<br>=2Ps ‘Change<br>Actual curve<br>oo<br>introduced<br><!-- End of picture text -->

11 

### **SE Research: Project Failure** 

##### **Top 3 reasons for project failure:** 



##### **Top 3 reasons for project success:** 



**[Standish group, 1995]** 

12 

### **SE Research: Process/Frameworks** 



<!-- Start of picture text -->
ng —<br>= jes<br>TO SFoeTe<br>{ [ ( (mm (mis \ |_|<br>bX A a<br>a |<br>i ipee<br><!-- End of picture text -->



<!-- Start of picture text -->
cxsmtczan exes veuow exvsta onanee cxeeraL nD<br>6 people 20 people<br>160 people more people more people<br>cavstaL Manon crest. puanono caret sarroma<br><!-- End of picture text -->

_“Crystal clear: A Human-powered methodology for small teams”_ [Cockburn, 2004] 

_“A Spiral Model of Software Development and Enhancement”_ [Boehm, 1988] 



<!-- Start of picture text -->
fimeboxed elaose plon \<br>hee =<br>PSSTJodjusiments for subsequent ee  cxcles] oc] ‘components implemented/tested<br>eer at<br><!-- End of picture text -->

_“Adaptive  Software  Development:  An Evolutionary  Approach  to  Managing Complex Systems_ [Highsmith, 2000] 

13 

### **Harms of AI** 



<!-- Start of picture text -->
TF, Seerton<br>Then Comprehension<br>= Humans vs. Al 7 =<br>ChatGPT generates more complex andlonge [Ey saw E3 ee ik Ea<br>“ie errand etanaon ‘haiGPT gen is Tove STO TO<br>programs than humans + =<br>plieeeony ee |<br>; Completion Tine ae eres tq<br>Al Boosts Coders' Output, But Not Their Releases = ==5 5 sialic<br>a a = _ ues -<br>ere=apce ear claaeSas Reeds Baia ol al7 =| Pieee -Sr<br><!-- End of picture text -->

14 

### **SE Research (cont.)** 

But, SE research can also be irrelevant and useless for actual software engineers and their work… 



<!-- Start of picture text -->
Do Developers Discover New Tools On The Toilet?<br>Emerson Murphy-Hill | Edward K. Smith” Caitlin Sadowski Ciera Jaspan. Collin Winter*<br>Google, LLC Bloomberg Google, LLC Google, LLC Waymo<br>emersonm@google.com esmith404@bloomberg.net supertri@google.com cieraQ@google.com collinwinter@waymo.com<br>Matthew Jorde Andrea Knight Andrew Trenk Steve Gross<br>Google, LLC Google, LLC Google, LLC Google, LLC<br>majorde@google.com aknight @google.com atrenk@google.com stevegross@google.com<br><!-- End of picture text -->



_- Yes, they do_ 

15 

### **Lack of Evidence** 

●1.9% of 5,453 software engineering papers (1993-2002) reported controlled experiments. 

●Most studies rely on students instead of software professionals. 

●The results of SE studies are largely inapplicable in industry settings. 

[Winters, 2024] [ESEUR, p. 357] (more details in HW4 reading) 

16 

### **Evidence-Based SE** 

**Evidence-Based Software Engineering** : a systematic approach to software development combining the best available empirical evidence with domain expertise. _“We compared the organisation and technical infrastructure supporting evidence-based medicine (EBM) with the situation in software engineering. We considered the impact that factors peculiar to software engineering (i.e. the skill factor and the lifecycle factor) would have on our ability to practice evidence-based software engineering (EBSE).”_ [Kitchenham, 2004] 

17 

### **Why Should You Care?** 

**1. Your manager will pick tools on some claim. 2. You will be measured based on your performance. 3. You have to effectively use AI and other tools. 4. You will have to make development decisions.** 

18 

### **Software Metrics** 

A quantitative measure of a specific attribute of a software product, development process, or project resource (e.g., lines of code, cyclomatic complexity, etc). 

19 

### **Software Metrics (cont.)** 

#### <mark>Most common software metrics are flawed!</mark> 

|**Metric**|**What We****_Think_ It Measures**|**What It****_Actually_ Measures**|
|---|---|---|
|**Lines of Code (LOC)**|Developer productivity|**Code volume**|
|**Test Coverage (%)**|Software quality & reliability|**Code execution**|
|**Sprint Velocity**|Team delivery speed|**Internal estimation points**|
|**Commit / PR Count**|Developer effort & output|**Granularity**|
|**Bug Count**|Product stability|**Defects found & logged**|
|**PR Review Time**|Review thoroughness|**Time to merge**|
|**AI Acceptance Rate**|AI productivity gains|**Accepted suggestions**(ignores rework, etc.)|



20 

### **Goodhart’s Law** 

_“When a measure becomes a target, it ceases to be a good measure.”_ 

21 

### **Empirical Measurement Techniques** 

**Researchers and engineering teams use several empirical techniques (based on direct observation) to gather evidence of SE practices.** 

- **Benchmarks:** Standardized sets of tasks, datasets, or workloads used to evaluate and compare the performance, accuracy, or speed of tools, algorithms, or AI models under identical conditions (e.g., SWE-bench). 

- ● **Mining Software Repositories:** Extracting and analyzing historical data from software artifacts—such as Git commit logs, pull requests, issue trackers, and CI/CD pipelines—to observe real-world development patterns. 

- ● **Controlled Experiments:** Studies where participants are randomly assigned to treatment and control groups (e.g., coding with vs. without an AI assistant) under uniform conditions to isolate cause-and-effect relationships. 

- ● **Case Studies:** In-depth empirical investigations of a practice, tool, or phenomenon within a real-world industrial context over time. 

- **Surveys:** Structured questionnaires to collect self-reported data from large populations of developers. 

- **Interviews:** Open-ended questions to gain insights from a smaller population of developers. 

- **Program Analysis:** Automated measurement techniques applied directly to code— _Reminder:_ **static analysis** inspects source code without running it, while **dynamic analysis** measures behavior during execution 

- **etc…** 

22 



23 

### **Discussion** 

**_What are potential issues with these results?_** 

24 

**Benchmark Challenges** 1. LLMs are probabilistic (running multiple times will give different outcomes) 

2. Lack of real-world context and generalizability. 3. Overfitting (models prioritizing benchmark performance instead of real-world performance) 4. Data leakage 

5. Small sample size (66 tasks) 6. Cost tradeoffs 

7. … 

25 

### **Class Activity** 

Work individually or with a group to complete the evidence-based SE activity: **https://github.com/CS3704-VT/Course/resources/activities/mining.md Benchmark an LLM** 

- Requires ARC API Key 

- Run ARC models on five small Python tasks; observe the results 

**Mine GitHub Repositories** 

- Requires GitHub token 

- What is an API? 

- Overview of GitHub API 

- Project 2 Repository application 

Submit results on Canvas for attendance today. 

26 

### **References** 

- Eduard Paul Enoiu, Jean Malm, and Gregory Gay. 2026. Folklore in Software Engineering: A Definition and Conceptual Foundations. In Proceedings of the 19th International Conference on Cooperative and Human Aspects of Software Engineering (CHASE'26). Association for Computing Machinery, New York, NY, USA, 166–176. <u><mark>https://doi.org/10.1145/3794860.3794897</mark></u> 

- Prince Bharti. “Why Microservices Badly Fail in 6 Out of 10 Companies?”. Medium, 2025. <u><mark>https://medium.com/javaguides/why-microservices-badly-fail-in-6-out-of-10-companies-20102e01fc61</mark></u> 

- Kitchenham, Barbara A., Tore Dyba, and Magne Jorgensen. "Evidence-based software engineering." Proceedings. 26th International Conference on Software Engineering. IEEE, 2004. 

- Sida Peng, Eirini Kalliamvakou, Peter Cihon, Mert Demirer. “The Impact of AI on Developer Productivity: Evidence from GitHub Copilot”. <u><mark>https://arxiv.org/pdf/2302.06590</mark></u> 

- Winters, Titus. "Thoughts on applicability." Journal of Systems and Software 215 (2024): 112086. 

- Derek Jones. "Evidence-based Software Engineering." (2020). 

27 

