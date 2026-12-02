# Implementation-Maintenance

**[CS3704] Intermediate Software Design and Engineering** 

Dr. Chris Brown Virginia Tech 10/13/2026 

## **Announcements** 

**●HW2 due tomorrow (10/14) before midnight ○Requirements and Design Activities ●PM2.1 due (Development Sprint I) due 10/23 before midnight ●Ut Prosim opportunities ●Feedback survey ○Please complete by end of this week. ●Dr. Brown office hour change ○Wednesday (11-12) -> Thursday (11-12)** 

2 

## **Project 2 Questions** 

- **How substantial do the changes to the original project have to be?/How complex should each of the three required enhancements be? [Team decision]** 

- **Are there any requirements for tests coverage for our unit tests? [TBD, team will set own requirements]** 

- **● Can all three enhancements we complete be ideas from the original team? [Yes]** 

- **Can enhancements build upon each other in each sprint? Or do we need three different ideas before we start the sprints? [Team decision]** 

- **What do you mean by Pipeline in PM2.3, is this referring to the pipes in Github? [CI/CD pipeline (11/3 lecture)]** 

3 

## **Project 2 Questions (cont.)** 

- **Are there any restrictions on what types of enhancements we can make to the existing application? [Not really]** 

- **● Are we expected to maintain all existing functionality while adding new features? [Yes]** 

- **How will individual contributions be evaluated within the group? [Contributions to milestones, GitHub repository, team-reported]** 

4 

# **Implementation and Maintenance** 

Implementation Overview Code Quality and Analysis Maintenance Project 2 Install-Fest 

## **Learning Outcomes** 

By the end of the course, students should be able to: 

- **Understand software engineering processes, methods, and tools used in the software development life cycle (SDLC)** 

- **Use techniques and processes to create and analyze requirements for an application** 

- **Use techniques and processes to design a software system** 

- ● **Identify processes, methods, and tools related to phases of the SDLC** 

- **Explain the differences between software engineering processes** 

- **Discuss research questions and current topics related to software engineering** 

- **Create and communicate about the requirements and design of a software application** 

6 

## **Warm-Up (5 minutes)** 



1. Open <u><mark>https://pydle.net/</mark></u> 

2. Complete the coding challenge individually or in pairs. 

   - Requires basic Python knowledge 

3. Discuss the following: 

- a. How did you determine your approach was good or bad? 

- b. If applicable, what evidence helped you revise your approach? 

- c. What would make the code easier to maintain or improve? 

- d. Is number of characters a good or bad coding metric? 

7 

## **Implementation** 



<!-- Start of picture text -->
im]<br><!-- End of picture text -->

**Goal:** translate software design into a concrete system (i.e. write code) 

• Can use any programming language, but some languages are better suited to certain types of programs than others 

- SE/implementation is a _team_ activity! 

• _Software Artifacts_ : source code, documentation, configuration files, media, executables, bug database, source code repository, issue trackers… 

8 

## **Design to Implementation** 



<!-- Start of picture text -->
What OOP users claim<br>/\<br>{ \<br><!-- End of picture text -->

9 

## **Code Quality** 

Software metrics provide a systematic way to characterize the quality of software based on a set of clearly defined rules. 

**_Why study code quality?_** 

- Assists in the evaluation and analysis of _design_ ; 

- ● Provides an indication of the complexity of _code_ ; 

- ● Enhances development and _maintenance_ ; 

   - Predicting errors, optimizing programs, enforce consistent coding styles, evaluating team and process productivity,... 

- Facilitates more effective _testing_ . 

10 

## **Code Metrics** 

●Lines of Code ●Cyclomatic Complexity ●Halstead Complexity ●Weighted Methods per Class ( _object-oriented_ ) ●Inheritance Tree Depth ( _object-oriented_ ) ●Number of Children ( _object-oriented_ ) **Maintainability Index** (MI): is a composite metric that incorporates a number of traditional source code metrics into a single number that indicates relative **maintainability** . 

11 

## **Lines of Code** 

**_The number of lines of code in a program._** ○More lines of code = more maintenance **●LOC is difficult to measure.** ○How do we actually count lines of code? ■ i.e. comments, multi-line statements, blanks,… **Example: How many lines of code is this?** 



<!-- Start of picture text -->
lef hello():<br>print("t } 4")<br>hello()<br><!-- End of picture text -->

“ wc -l sloc test.py 

**5** 

cloc test.py 



<!-- Start of picture text -->
python 2 1 ° 4<br><!-- End of picture text -->

12 

**Cyclomatic Complexity** **_The number of independent paths in a program._** 

●Measures the number of linear segments in a method (branches) 

●Useful for measuring the _minimum_ number of test cases for comprehensive testing ●Calculation: 

<mark>○ Number of decisions + 1</mark> 

13 

## **Cyclomatic Complexity Examples** 

public static String evenOdd(int num) { if (num == 0) { return "Even"; } else if (num == 2) { **6** return "Even"; } else if (num == 4) { return "Even"; } else if (num == 6) { return "Even"; } else if (num == 8) { return "Even"; 

} else { return "Odd"; 

} 

} 

14 

## **Cyclomatic Complexity Examples…** 

public static String evenOdd(int num) { if (num == 0 || num == 2 || num == 4 || num == 6 || num == 8) { return "Even"; } **6** return "Odd"; } 

public static String evenOdd(int num) { if (num % 2 == 0) { return "Even"; } return "Odd"; 

**2** 

} 

15 

**Halstead’s Metrics** Ce ●Metrics of the software should reflect the programming language. ●Calculations: main() 

**_Ƞ_** _= Ƞ_ 1log2 _Ƞ_ 1 + _Ƞ_ 2log2 _Ƞ_ 2 **Length:** _N_ = _N_ 1 + _N_ 2 **Volume:** _V_ = _N_ * log2 _Ƞ_ **Difficulty:** _D_ = _Ƞ_ 1 / 2 * _N_ 2 / _Ƞ_ 2 **Effort:** _E_ = _D * V_ 



<!-- Start of picture text -->
m = the number of distinct operators<br>2 = the number of distinct operands<br>NN, = the total number of operators<br>No = the total number of operands<br><!-- End of picture text -->

**Potential Final Exam Question:** For the same program written in C and Python, explain why the cyclomatic complexity of the code will most likely be the same but Halstead’s metric will be different? 

- The C programming language has more operators/operands, conditions and branches will remain the same. 

The distinct _operators_ (what action to perform) are: main, (), {}, int, scanf, &, =, +, /, printf, ,, ; (n1 = 12) 

The distinct _operands_ (what to apply actions to) are: a, b, c, avg, "%d %d %d", 3, "avg = %d" (n2 = 7) 

16 

## **Object-Oriented Metrics** 

● **Weighted Methods per Class:** Weighted sum of complexities of methods defined in a class. 

- **Inheritance Tree Depth:** Maximum length from node to a root in class hierarchy tree. 

● **Number of Children:** Number of direct descendants (subclasses) for each class. 

17 

## **Object-Oriented Metrics (Example)** 



<!-- Start of picture text -->
|<br>Depth: 0; Children: 2<br>«abstract»<br>Animal<br>Depth: 1; ilealoO Wc =1 Depth: 1; SShiinls oO<br>Cat<br>WMC = 2<br>WMC =1<br>+bark()<br>+fetch() +purr()<br><!-- End of picture text -->

18 

## **Depth/Children: Design Tradeoffs** 

●Objects with a large number of children (depth and direct) are: 

○Difficult to modify 

○Require more testing 

○More complex and error-prone 

- **BUT,** have greater reuse of defined methods and make overall program easier to modify! 

19 

## **Which Metric?** 

- Lots of code metrics have been proposed “The impossible holy grail” **[Fenton]** 

- **_But nothing works better (predicting effort and errors) than counting lines of code (LOC)!_** 

   - <u>El Emam: "Confounding Effects of Class Size on the Validity of</u> Object-Oriented Metrics" [2001] 

   - <u>Herraiz: "Beyond Lines of Code: Do We Need More Complexity</u> Metrics?" [2010] 

20 



<!-- Start of picture text -->
‘complexity (CC)<br>methods per. inl<br>ait<br>toad 18.52%<br>Booth of 20.37%<br>“sercent i “ae<br>a<br><!-- End of picture text -->

And a survey of 78 software engineers found… 

**[Sharma]** 

21 

## **Code Analysis** 

●Manual analysis of code is very valuable, but also inefficient. ●Many automated tools can programmatically analyze large software systems. ○Static Analysis ○Dynamic Analysis 

22 

## **Static Analysis** 

The process of automatically examining source code _without executing the application_ . 

- analysis tools, code metrics, linters, code clone detection, etc. 

- **How to do static analysis?** Convert code into a program representation 

- Text matching (typically ineffective for code) 

- ● Abstract Syntax Tree (AST)* 

- ● Call Graphs 

- ● Control Flow Graphs (CFG) 

- ● Program Dependency Graph 

- ● Tokenization* 

23 

## **Abstract Syntax Trees** 



●Tree representation of source code structure Module ├── Assign (r = range(5)) │   ├── target: Name(id='r') ○Node: construct (i.e. statement or loop) │   └── value: Call │       ├── func: Name(id='range') │       └── args: Constant(5) │ ├── Assign (c = "white") ○Edge: construct relationship │   ├── target: Name(id='c') 

- │   └── value: Constant(value='white') 

- │ ├── For (for x in r:) 

- │   ├── target: Name(id='x') 

- │   ├── iter: Name(id='r') 

- │   └── body: 

- │       └── For (for y in r:) 

- │           ├── target: Name(id='y') 

- │           ├── iter: Name(id='r') 

- │           └── body: 

- │               └── If (outer condition) 

- │                   ├── test: BoolOp(Or) 

- │                   │   ├── x + y == 4 

1  r = range(5) 2  c = "white" 3  for x in r: 4 for y in r: 5 if x + y == 4 or x + y == 3 or x + y == 5: 6 if x < 2 and y > 2: 7 c = "yellow" 8 elif (x == 1 and y == 2) or (x == 2 and y == 3): 9 c = "orange" 10 elif x == 4 and y == 0: 11 c = "blue" 12 else: 13          c = "white" 14 pydle(x, y, "", c) <mark>a</mark> 

- │                   │   ├── x + y == 3 

- │                   │   └── x + y == 5 

- │                   │ 

- │                   └── body: 

- │                       └── If (nested if-elif-else chain) 

- │                           │ 

- │                           ├── if: x < 2 and y > 2 

- │                           │   └── Assign(c = 'yellow') │                           │ 

- │                           └── elif: (BoolOp Or) 

- │                               ├── (x == 1 and y == 2) 

- │                               ├── (x == 2 and y == 3) 

- │                               │   └── Assign(c = 'orange') 

- │                               │ 

- │                               └── elif: x == 4 and y == 0 

- │                                   ├── body: Assign(c = 'blue') 

│                                   └── else: Assign(c = 'white') │ └── Expr (function call) 

└── Call: pydle(x, y, "", c) ├── func: Name(id='pydle') └── args: [Name(x), Name(y), Constant(""), Name(c)] 

24 

## **Call Graphs** 

●A directed graph representing caller-callee relationship between methods/functions ○Node: methods/functions ○Edges: calls 

●Facilitates program comprehension and optimization. 

- Program crash context 

- Detect anomalies of program execution… 

25 

## **Tokenization** 



<!-- Start of picture text -->
int main(){<br>inti =0;<br>Static int j=5;<br>while(i<20){<br>i=i+j;<br>}<br>std::cout<<"Hello World"<<i<<std::endl;<br>return 0;<br>}<br><!-- End of picture text -->

26 

## **Tokenization (cont.)** 



<!-- Start of picture text -->
int main(){<br>while(i<20){<br>i=i+j;<br>}<br><<"Hello World"<<i<<<br>return 0;<br>}<br><!-- End of picture text -->

27 

## **Tokenization (cont.)** 



<!-- Start of picture text -->
hasan ({ Tokenize literals, and<br>me identifiers of types,<br>while (i 20){ methods, and variables.<br>Gout << |HeISWOrIG” <i <<|endl;<br>return@;<br>}<br><!-- End of picture text -->

28 

## **Tokenization** 



<!-- Start of picture text -->
Sp Sp(){<br>Sp Sp = Sp;<br>Sp Sp = Sp;<br>while(Sp < Sp ){<br>Sp = Sp + Sp;<br>}<br>Sp << Sp << Sp << Sp;<br>return Sp;<br>}<br><!-- End of picture text -->

29 

**Dynamic Analysis** The investigation of the properties of a _running_ software system. 

●Loggers, debuggers, etc. **How to do dynamic analysis?** _Instrumentation:_ Modify code or runtime to monitor specific components in a system and collect data 

●Instrumentation approaches: 

○Source code modification* 

○Byte code modification 

○VM modification 

30 

## **Source Code Instrumentation** 

public class Test { public static void main(String[] args) { if (args.length == 0) return; if (args.length % 2 == 0) printEven(); else printOdd(); } 

public static void printEven() {System.out.println(“Even”);} public static void printOdd() {System.out.println(“Odd”);} 

} 

31 

} 

## **Source Code Instrumentation (cont.)** 

● Call site instrumentation: Insert _before_ each method call ● Method entry instrumentation: Insert _at entry_ of each method 

public class Test { 

public static void main(String[] args) { if (args.length == 0) return; if (args.length % 2 == 0) { 

System.out.println(“printEven() is called”); printEven(); 

} else { 

System.out.println(“printOdd() is called”); printOdd(); 

} 

} 

public static void printEven() {System.out.println(“Even”);} public static void printOdd() {System.out.println(“Odd”);} 

public class Test { 

public static void main(String[] args) { if (args.length == 0) return; if (args.length % 2 == 0) printEven(); else printOdd(); 

} 

public static void printEven() { System.out.println(“printEven() is called”); System.out.println(“Even”); 

} 

public static void printOdd() { System.out.println(“printOdd() is called”); System.out.println(“Odd”); 

} 

} 

32 

## **Software Maintenance** 

**Maintenance:** the process of changing, modifying, and updating software to keep up with customer needs. – The goal of software maintenance is to keep the software system working correctly, efficiently, and securely, and to ensure that it continues to meet the needs of the users. 



## **Review: What is SE?** 

●The majority of software engineering is _not_ writing code. 

- The dominant activities are **comprehension** and **maintenance** . 



<!-- Start of picture text -->
Development<br>75%<br>Maintenance<br><!-- End of picture text -->



<!-- Start of picture text -->
Change Code<br>Read Code ;<br><!-- End of picture text -->

###### **Maintenance in Practice** 

- ●IBM: 50-75% of costs 

- ●Standish: 3-4x original cost 

- ●Gartner: 55-80% of budget 

- **_“Understanding code is by far the activity at which professional developers spend most of their time.” – Peter Hallam, Microsoft_** [2006] 



<!-- Start of picture text -->
[Zelkowitz]<br><!-- End of picture text -->

- **[Jurkėnas]** 

34 

## **Case Studies** 



<!-- Start of picture text -->
6<br>5<br>4<br>2 — Dev.CostsEst (b llions i mated<br>F USD)<br>0 i Maintenance<br>Costs (billions<br>SF<br>SKaeo a 2SI POSOV SSov ov SSEot& uso)<br>LK KK Ss<br>developmentFigure 5. Evolutionand maintenanceof Debiancosts.Linux operatingsystem and estimated<br><!-- End of picture text -->



<!-- Start of picture text -->
250<br>200<br>150<br>w00 —#Dev. Estimated Costs<br>50 (billion USD)<br>o —_ yao. 9 os Maint. Estimated Costs<br>PS PP PS # Ss oS & (Billion USD)<br>of WFP<br>tiPS OSE<br>eFFFs oFPEesFP LMS<br>sf<br>faadFi  Gresimmesensne3. Evolution staofWindows Tena reeves<br><!-- End of picture text -->





**[Ogheneovo]** 

## **Types of Software Maintenance** 

**1. Corrective 2. Preventative** 

**3. Perfective 4. Adaptive** 

**[Thales]** 

## **Corrective Software Maintenance** 

●Fixing something that goes wrong in a piece of software. 

○Ex.) Finding faults and errors 

_* This is the most common form of software maintenance!_ 

## **Preventative Software Maintenance** 

●Predicting changes to keep software working for as long as possible. 

○Ex.) Upgrades, bug prevention, security updates, latent faults 

## **Perfective Software Maintenance** 

●Improving software to adjust to user needs and stay relevant on the market. ○Ex.) Adding new features, removing less effective features 

## **Adaptive Software Maintenance** 

●Changing non-functional aspects of the system related to your software. ○Ex.) Compatibility on new operating systems, cloud storage, hardware, policies and rules for usage 

## **Common Maintenance Activities** 

1. Refactoring 2. Code Reviews 

**Refactoring The process of modifying code for improvement** **_without_ changing the underlying functionality and behavior of the program.** ●Refactoring is not just modifying code ●There are many different types of refactoring 



<!-- Start of picture text -->
Change Function Declaration Remove Dead Code<br>‘Add Parameter * Change Signature * Remove<br>Parameter «z Rename Function + Rename Method Remove Flag Argument<br>Change Reference to Value Replace Parameter with Explicit Methods<br>Remove .<br>Changehi Value to Reference Middle Man<br>@qeolinarsin Remove Setting Method<br>Combine Functions into Class Remove Subclass<br>(Ep aes SHG ELIE<br>Rename Field<br>Combine Functions into Transform<br>Consolidate Conditional Expression6 inlename Vane<br>i<br>Decompose Conditional Replace Command with Function<br>Encapsulate Collection Replace Conditional with<br>Polymorphism<br>Encapsulate Record Replace Constructor with Factory<br>Replace Record with Data Class Function<br>Encapsulate Variable Replace Constructor with Factory Method<br>Encapsulate Field « Self-Encapsulate Field Replace Control Flag with Break<br>Extract Class Remove Control Flaj, 3<br>. . .<br>Replace Derived Variable with Query<br>Extract Function<br>Extract Method Replace Error Code with Exception<br><!-- End of picture text -->



<!-- Start of picture text -->
Extract Superclass Replace Exception with Precheck<br>Extract Variable Ses<br>Introduce Explaining Variable eeReplace Function with Command<br>Hide Delegate replace Method with Method Object<br>RESTS ANS CEINSEN POCO CT<br>Inline Class<br>Inline Function Liat, Ppa lle)<br>ITUNES place Magic Number with Symbolic Constan<br>= eae uae ieee nance<br>Inne Temp Replace Nested Conditional with Guard<br>heyy Clauses<br>IntroducennParameter Object ReplaceSees lace PereneeParameter Parameterwith  witheeMetho Query<br>Replace Primitive with Object<br>Introduce Null Object fave poets<br>Introduce Special Case Replace Data Value with Object Replace Type<br>ree a<br>Move Function<br>paar Replace Subclass with Delegate<br>Move Statements into Function Replace Superclass with Delegate<br>pee heieres ter aageel<br>Move Statements to Callers Replace Temp with Query<br>Parameterize Function Replace Type Code with Subclasses:<br>eaoeaus Mette ‘Extract Subclass + Replace Type Code with<br>statestateay<br>Evecare Witcle Overt) Return Modified Value<br>SIL SESE<br>Separate Query from Modifier<br>Balun Cele<br>Pull Up Method SlideConsolidate StatementsDuplicate Conditional Fragments<br>ERTS<br>Push Down Field<br>split Phase<br><!-- End of picture text -->



<!-- Start of picture text -->
SiMeRemove Asignmensto ParametersSpit Temp<br>Substitute Algorithm<br><!-- End of picture text -->

72 refactorings 

introduced ed :: : by <u><mark>Fowler et al.</mark></u> : ~~<mark>qc“;</mark>~~ : 

## **Refactoring Example** 

class Gorilla { INTRODUCE EXPLAINING class Gorilla{ int paws() { VARIABLE int paws(){ return 4; int pawCount = 4; } return pawCount; EXTRACT } } INTERFACE } class Gorilla implements Primate { class Gorilla implements Primate{ int paws() { <mark>-_</mark> int feet() { int pawCount = 4; int pawCount = 4; return pawCount; return pawCount; } <mark>RENAME METHOD</mark> } } } … interface Primate { … interface Primate { abstract int paws(); abstract int feet(); } } 

## **Why Refactor?** 

●The idea behind refactoring is to acknowledge that _it will be difficult to get a design right the first time!_ ●As a program’s requirements change, the design may also need to change. 

●Refactoring provides techniques for evolving the design in small incremental steps. **Benefits** 

●Often code size is reduced after refactoring 

●Confusing structures are transformed into simpler structures **_○Which are easier to maintain and understand_** 

**Floss vs. Root Canal Refactoring** Describes when refactoring is done and why. **Root Canal:** Large changes to software code. **●** Painful, expensive, the result of long periods of neglect **●** Not considered best practice ✘ 

**Floss:** Smaller and more frequent code changes software engineers know they should do. 

●Achieves an immediate goal ●As often as “every few minutes” ●Considered best practice 

## **Code Reviews** 

●The process of manually inspecting source code changes. 

○Human code analysis (also known as peer code reviews) 

○Usually performed by a developer other than the author 

●Goal: Inspect code before integration to improve software quality. 

## **Why Code Reviews?** 



<!-- Start of picture text -->
Ranked Motivations From Developers<br>Top (_]_— Second Gs Third<br>Finding defects) ("a<br>Code improvement |[a<br>Alternative Solutions | [____<br>Knowledge Transfer na — «|<br>Team Awareness Za §€8§=6—6|<br>Improving Dev Process ns (|<br>Share Code Ownership Sa<br>Avoid Build Breaks | [Jn<br>Track Rationale == CC<br>Team Assessment im<br>0 200 400 600<br>Responses<br><!-- End of picture text -->

[Bacchelli] 

#### Code Reviews at Google 

¢ "All code that gets submitted needs to be reviewed by at least one other person, and either the code writer or the reviewer needs to have readability in that language. Most people use Mondrian to do code reviews, and obviously, we spend a good chunk of our time reviewing code." 

-- Amanda Camp, Software Engineer, Google 

### Code reviews at Yelp 

* “At Yelp we use review-board. An engineer works on a branch and commits the code to their own branch. The reviewer then goes through the diff, adds inline comments on review board and sends them back. The reviews are meant to be a dialogue, so typically comment threads result from the feedback. Once the reviewer's questions and concerns are all addressed they'll click "Ship It!" and the author will merge it with the main branch for deployment the same day.” 

-- Alan Fineberg, Software Engineer, Yelp 

#### Code reviews at WotC 

* “At Wizards we use Perforce for SCM. | work with stuff that manages rules and content, so we try to commit changes at the granularity of one bug at a time or one card at a time. Our team is small enough that you can designate one other person on team as a code reviewer. Usually you look at code sometime that week, but it depends on priority. It’s impossible to write sufficient test harnesses for the bulk of our game code, so code reviews are absolutely critical.” 

-- Jake Englund, Software Engineer, MtGO 

##### Code reviews at Facebook 

* "At Facebook, we have an internally-developed web-based tool to aid the code review process. Once an engineer has prepared a change, she submits it to this tool, which will notify the person or people she has asked to review the change, along with others that may be interested in the change -- such as people who have worked on a function that got changed. 

At this point, the reviewers can make comments, ask questions, request changes, or accept the changes. If changes are requested, the submitter must submit a new version of the change to be reviewed. All versions submitted are retained, so reviewers can compare the change to the original, or just changes from the last version they reviewed. Once a change has been submitted, the engineer can merge her change into the main source tree for deployment to the site during the next weekly push, or earlier if the change warrants quicker release." 

- Ryan McElroy, Software Engineer, Facebook 

## **Project 2 Install-Fest** 

**Goal:** Team set up for Project 2. 

**Activities:** 

**https://github.com/CS3704-VT/Course/tree/main/Projects/Project2/install-fest** 1. Fork Project 2 repository (one team member) 

2. Clone forked repository 

3. Agent-template and dependency setup 

   - Baker 

   - Manual 

4. Run /orient and /learning-goal skills 

5. Submit orientation and team learning goals on Canvas 

53 

## **Next Class** 

**10/15:** Guest Lecture 

○Matt McHugh (Excella) **10/20:** AI Coding Overview and Workshop 

**Announcements** 

● HW2 due tomorrow (10/14) before midnight ● PM2.1 due 10/23 before midnight 

54 

## **References** 

- RS Pressman. _“Software engineering: a practitioner's approach”._ 

- Tushar Sharma, et al. “ _Do We Need Improved Code Quality Metrics?_ ”, 2020 

- Rachel Potvin, et al. _“Why Google Stores Billions of Lines of Code in a Single Repository”_ . 2016 

- Welker, Kurt D. "The software maintainability index revisited." CrossTalk 14 (2001): 18-21. 

- Vukelja, Ljiljana, Lothar Müller, and Klaus Opwis. "Are engineers condemned to design? A survey on software engineering and UI design in Switzerland." _Human-Computer Interaction–INTERACT 2007: 11th IFIP TC 13 International Conference, Rio de Janeiro, Brazil, September 10-14, 2007, Proceedings, Part II 11_ . Springer Berlin Heidelberg, 2007. 

- Zhang, Cheng, and David Budgen. "What do we know about the effectiveness of software design patterns?." _IEEE Transactions on Software Engineering_ 38.5 (2011): 1213-1231. 

- ● Na Meng and Barbara Ryder 

- Chris Parnin 

- Sarah Heckman 

55 

