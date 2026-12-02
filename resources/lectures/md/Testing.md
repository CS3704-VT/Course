### **[CS3704] Intermediate Software Design and Engineering** 

Minhyuk Ko Virginia Tech 10/29/2026 

1 

##### **Announcements** 

**●HW3 due Friday (10/30) at 11:59pm ○Reading Questions ○Code Review Reflection + Activity ○Code Contribution** **_○Please start as soon as possible!_ ●PM2.2 due next Friday (11/6) at 11:59pm ○Progress Report ○Black Box Test Plan** 

**●Ut Prosim opportunities** 

2 



<!-- Start of picture text -->
o.<br>PLEASE JOIN US FORA<br>SGaVeHlebe\  Hang<br>Se ARE YOU UP FoR #<br>‘ HE CHALLENGE,<br>rg ’ 0.X44<br>t f OCTOBER 30<br>Voyes © 2:00 PM - 4:00 PM<br>-Ge<br>+ “Se Gy FREE FOOD, FUN & MORE<br>~~<br>‘| eo) ; 9 ROOM 2304 GILBERT PLACE,<br>a) of)!<br>Eee bl, BLACKSBURG VA 24060<br>faeSyla! 4 Be \ SelaKA =; c Po<br>BIT.LY/4DGPKSP eeal Tee A<br><!-- End of picture text -->

**< This counts for Ut Prosim points!** 



<!-- Start of picture text -->
SPEND A WEEK IN EGYPT! 4 a<br>SOFTWARE ENGINEERING %)<br>\<br>IN A GLOBAL CONTEXT Me E il:<br>Complete the CS 4094 Computer Science Capstone Py =<br>withglobal a studyand culturalabroadfactors componentaffectingin Egypt!the Software Study odupPs<br>Engineering industry alongside Egyptian students. ae | »<br>March 13-20, 2027 << ra 1<br>Alexandria, Cairo, and Alamein City « 2) ag<br>Apply by Nov.<br>———___(Priority Review: 1, Oct.  20261) wae:<br>: =4 | , |; = 1<br>* & aS #.Lt Peas 4 es<br>eaeee pee CollegeScan the of QR Engineering, code or visit  DepartmentProgram of Computer Leader  Science<br>TaTy="{M  enrvvbniesvancgymizaz? oF. Mohammed Seyam<br>seyam@vtedu<br><!-- End of picture text -->



<!-- Start of picture text -->
sd<br>_—<br>J 4<br>7<br>tn >a<br>\ . , :<br>i<br><!-- End of picture text -->

**< This does not count for Ut Prosim points!** 

# **Testing** 

Types of Testing Test Cases LLMs for Testing 

##### **Testing** 





**Goal:** Execute software with intent of finding errors • While you can’t test until there is code to run, you can start planning testing when you’re analyzing the requirements 

- Includes Unit (Ut) and System (St) tests to verify code and functionality 

• _Software Artifacts_ : test code, bug database, test database, test inputs and outputs, documentation 

##### **What is Testing?** 

●Testing is the process of exercising a program with the specific intent of finding errors prior to delivery to the end user. ○ **Discovery** _: Executing a program or system with the intent of finding errors_ . <u><mark>[Myers].</mark></u> 

○ **Verify** : _Any activity aimed at evaluating an attribute or capability of a program or system and determining that it meets its required results_ . <u><mark>[Hetzel]</mark></u> 



<!-- Start of picture text -->
Write program Write test cases<br>No<br>Write more test cases<br>Run test on program<br>Actual == Deadline?<br>Failure: Expected? Pass<br>Yes<br><!-- End of picture text -->

**Testing Process** 



<!-- Start of picture text -->
withArtemis Microsoftll runs inteOutlooktreuble<br>ea,<br>thet wrk & rere<br><!-- End of picture text -->

**<u>Artemis II Outlook Failure</u>** 

**Testing Software is Hard Hardware:** If you are testing a bridge’s ability to sustain weight and you test it with 1000 tons, you can infer that it will sustain 1000 tons 

_●However, this kind of reasoning does not work for software systems_ 

- software systems are not linear nor continuous 

- ○ testing all possible input/output combinations is too expensive 

- the number of test cases increases exponentially with the number of input/output variables 

##### **Testing Software is Hard (cont.)** 

●Exhaustive testing Number of possible test cases (assuming 32 bit integers) -2<sup>32</sup> * 2<sup>32</sup> = **_2_**<sup>**_64_**</sup> 

int max(int x, int y) { if (x > y) return x; else return y; } 

●Random testing Coverage is problematic 

- i.e., If we pick test cases randomly it is unlikely that we will pick a case where x = y 

- - Non-uniform distribution 

- When to stop? 



<!-- Start of picture text -->
When a Developer ™ Whena Tester<br>Finds a Bug Finds a Bug<br>Who should test software?<br>i |<br><!-- End of picture text -->



<!-- Start of picture text -->
deve: BLS bidaee, | Ms=, mS Ideally, both<br>Understands t  ¥ . es iy©<br>but, will test ¥ Ww wy<br>anid, iexciven " V6 ©<br>Sok ey 4 a =<br><!-- End of picture text -->

##### **Types of Testing** 

1. **Black Box Testing:** ignores the internals of the program and focuses on functionality. 



2. **White Box Testing:** uses code to guide testing. 

##### **Black Box Testing** 

●Focus on I/O behavior ○If for any given input, we can predict the output, then the component passes the test. 

○Requires a test oracle 

●Reduce test cases by using _equivalence classes_ and _boundary value analysis_ **■** **_Define a partition of the input domain_** 

##### **Equivalence Classes** 

Minimize the number of test cases while choosing representatives from class tomorrow, and wanted to make sure that | am teaching different equivalence classes. the right thing **Ex) Given a program that checks if a number is even or** yes **odd, example equivalence classes could include:** 

**D1 = {x is even}, D** bc it's **2 = {x is odd}, D** divisible by 2 **3 = {x < 0}, D4={x > 0}** 

On one extreme, you can make each equivalence class one element which turns into exhaustive testing. On the other hand, choosing a Delivered whole input domain as an equivalence class will use only one test case! + iMessage nO) **Ex) Test set: {x=48, x=-23} covers all classes!** 

**Boundary Value Analysis** ●Similar concept to equivalence classes. ●Testing values around boundaries with conditional statements. 

… 

Scanner console = new Scanner(System.in); System.out.print("Enter a month: "); int num = console.nextInt(); if (num >= 1 && num <= 12) { 

... **Ex) possible test set: {0, 1, 2, 11, 12, 13}** 

##### **White Box Testing** 

●Use code to motivate testing ●Most popular: _unit testing_ **○Unit:** individual functions or methods **●Assert Statements:** Used to programmatically verify the _expected_ output matches the _actual_ output ○Assertion libraries differ based on testing framework, programming language, etc. 

##### **Assert Statements Example** 

public static String evenOdd(int num) { if (num == 0 || num == 2 || num == 4 || num == 6 || num == 8) { return "Even"; } else { return "Odd"; } **Given the code above, will the following (JUnit) test cases pass or fail?** } 1. assertEquals("The expected output is Even", "Even", evenOdd(6)); 2. assertEquals("The expected output is Odd", "Odd", evenOdd(1)); 3. assertEquals("The expected output is Even", "Even", evenOdd(10)); 4. assertTrue("The expected output is Odd", "Odd".equals(evenOdd(99)); 5. assertFalse("The expected output is Even", evenOdd(8).equals("Even")); 

**// PASS // PASS // FAIL // PASS // FAIL** 

**White Box Testing (cont.) Measure for minimum number of unit tests… Cyclomatic Complexity!** 

● <u>Reminder: Number of independent paths in a</u> program 

Cyclomatic Complexity = #decisions + 1 

##### **Review: Cyclomatic Complexity** 

public static String evenOdd(int num) { if (num == 0) { return "Even"; } else if (num == 2) { return "Even"; } else if (num == 4) { return "Even"; } else if (num == 6) { return "Even"; } else if (num == 8) { return "Even"; } else { return "Odd"; } 

**= +1** 

**6** 

} 

##### **Testing Metrics** 

The best case would be to execute all paths through the code, but there are some problems with this: 

- the number of paths increases fast with the number of branches in the program 

- the number of executions of a loop may depend on the input variables and hence may not be possible to determine 

- most of the paths can be infeasible 

##### **Coverage Metrics** 

● **_Statement coverage:_** all statements in the programs should be executed at least once ● **_Branch coverage:_** all branches in the program should be executed at least once ● **_Path coverage:_** all execution paths in the program should be executed at least once 

##### **Example** 

areTheyPositive(int x, int y) { if (x >= 0) print(“x is positive”); else print(“x is negative”); if (y >= 0) print(“y is positive”); else print(“y is negative”); } 

The following test set will give us statement and branch coverage: T1={(x=12,y=5), (x= -1,y=35), (x=115,y=-13),(x=-91,y=-2)} 

The following test set will give us statement and branch coverage with less test cases: T2 = {(x=12,y=-5), (x= -1,y=35)} 

What about path coverage? 

##### **Example (cont.)** 

areTheyPositive(int x, int y) { if (x >= 0) print(“x is positive”); else print(“x is negative”); if (y >= 0) print(“y is positive”); else print(“y is negative”); } 

What about path coverage? Path set: true false _[(B0,B1,B3,B4,B6);_ B2 _(B0,B1,B3,B5,B6);_ print(“x is p”)| |print(“x is n”) _(B0,B2,B3,B4,B6); (B0,B2,B3,B4,B6)]_ 

T2 {(x = 12, y = -5), (x = -1, y = 35)} only executes paths: (B0,B1,B3,B5,B6) and (B0,B2,B3,B4,B6). **_T1 executes all paths, statements, and branches._** 

##### **Example 2** 

absoluteValue(int x) { if (x < 0) x = -x return x; } 



<!-- Start of picture text -->
BO<br>false<br>Bl<br>B2<br><!-- End of picture text -->

T1 = {x=-1} will give statement coverage. **_What about branch/path coverage?_** T1 only executes one branch and path (B0, B1, B2). **_Path (B0, B2) is missing!_** 

**How about T2 = {(x=-1), (x=35)}?** This covers all paths, branches, and statements! 

**Moral:** Minimizing test cases reduces time, but also potentially reduces coverage! 

##### **Writing Test Cases** 

● **Test case:** _<u><mark>Specific</mark></u>_ functionality or feature to test 

**●Required test case information for all test cases:** 

1. Unique Identifier 2. Input 

3. Expected Output 

4. Actual Results 



<!-- Start of picture text -->
ID Description Expected Actual Results<br>Results<br>TestName Preconditions: Test Outputs Actual Outputs<br>Steps:<br>Type Test Inputs<br><!-- End of picture text -->

**Black Box Test Cases** 



<!-- Start of picture text -->
l void testEvenOddZero() {<br>int num = 0;<br>assertEquals("Exp a itpu r-Q315+E ", "Ever Even0Or0dd.evenOdd(num!<br>}<br><!-- End of picture text -->

**White Box Test Cases** 

##### **Testing Strategies** 

Begin by “ _testing-in-the-small_ ” and move toward “ _testing-in-the-large_ ”: 

1. Unit Testing 2. Integration Testing 3. Validation Testing 4. System Testing 



<!-- Start of picture text -->
Requirements Analysis<br>System Design System Test<br>Architecture Design Integration Test<br>Component Design Component Test<br>Implementation<br><!-- End of picture text -->

##### **Strategy 1: Unit Testing** 

● **What are you testing:** Individual components on the smallest unit of software design (function, class, or subsystem) ● **Who?:** Carried out by developers ● **<u>Goal:</u>** Confirm that units are correctly coded and information flows in and out of modules properly. 

##### **Strategy 2: Integration Testing** 

● **What are you testing?:** Groups of subsystems, and eventually the entire system 

● **Who?:** Carried out by developers (mostly, could also be testers) 

● **<u>Goal:</u>** To construct tests to uncover errors associated with interfacing between units 

##### **Strategy 3: Validation Testing** 

●Also known as _acceptance testing_ **●What are you testing?:** the system delivered by developers **●Who?:** Carried out by testers and/or clients (through typical product interactions on a trial basis) 

**●** **<u>Goal:</u>** Demonstrate that the system meets requirements and is ready to use 

##### **Strategy 4: System Testing** 

**●What are you testing?:** The entire system **●Who?:** Developers and/or testers **●** **<u>Goal:</u>** Determine if the system meets the requirements (functional and nonfunctional) **●How is this different from validation testing?** 

○ _Not_ from the user’s perspective 

##### **Automated Testing** 

**Testing:** Software engineers have long desired methods to automate software testing. 



<!-- Start of picture text -->
Alin the development workflow<br>92<br>17.6:<br>: 25.9%<br>38.2%<br>33.1%<br>40.6%<br>46.2%<br>, 31.7%<br>a0.0%<br>39.6%<br><!-- End of picture text -->



<!-- Start of picture text -->
Alin the development ey meme om o™<br>workflow a<br>Developers show the most resistance to using Al for ~<br>high-responsibiity, systemic tasks lke Deployment 219%<br>And montoring (76% dor plano) ana Project 0 05<br>Planning (69% dont pan 0). ae . 2<br>R 49%<br>BB Viner par r ov r 7 30.9%<br>. tenon mer oa ‘ etre<br>29%<br>. 20%<br>arg a.<br><!-- End of picture text -->

<mark>LLMs can accelerate automated testing with more</mark> context understanding… 

## **AI for Testing: Benefits** en EE LLMs can generate syntactically valid tests, often improving code coverage. 

**[Wang]** 

**AI for Testing: Case Study** SS Automated Unit Test Improvement using Large Language Models at Meta [Alshahwan] rank test author No, of lines diffs 



<!-- Start of picture text -->
rank test author No, of lines diffs<br>tests covered<br>1. Threads Engineer 40 846«1047—~=ié«*‘’:<br>2. Home Engineer 34 650 6<br>43 . SharingBusinessEngineer Engineer 3 43 4430038168<br>5. Messagingé  Engineer 18 1572<br>6. TestGen-LLM 17 1460 17<br>7. Friends Engineer 12 u4300=«C2<br>8. Home Engineer 10 2732<br>9. Creators Engineer 10 198 3<br>10. Friends Engineer 10 196 5<br><!-- End of picture text -->



<!-- Start of picture text -->
B-¥z (rors) <> <> . = (3 © pitt<br>'S testeasescandidate “ ‘Assuredlyjemiwaeee betelreviewcodeinc<br>8 a<br>Li<br>Figure 1: TestGen-LLM top level architecture (an instance of Assured Offline LLMSE [6]).<br><!-- End of picture text -->

“TestGenLLM verifies that its generated test classes successfully clear a set of filters that assure measurable improvement over the original test suite, thereby eliminating problems due to LLM hallucination…In an evaluation on Reels and Stories products for Instagram, 75% of TestGen-LLM’s test cases built correctly [and] 57% passed reliably…During Meta’s Instagram and Facebook test-a-thons, it improved 11.5% of all classes to which it was applied, with 73% of its recommendations being accepted for production deployment by Meta software engineers. 

#### **AI for Testing: Challenges** _<sup>e_—n</sup> **_However, LLM-generated tests can be:_** 

● Irrelevant 

- Testing useless or redundant test cases for the sake of improving code coverage 

- ● Difficult to benchmark 

○ LLMs perform significantly worse on large codebases with real-world code, overfit to metrics 



<!-- Start of picture text -->
Buns:75 |<br>me —<br><!-- End of picture text -->

- Unit-testing-centric 

- ● Inconsistent 

○ flaky 

- Expensive 

- ● Prioritize Java/Python 



<!-- Start of picture text -->
[ose — tacepion Fare [ Compilation Flare | Assertion Flare [ Pane]<br>POTSGINCE Fash [8<br>ee<br>‘Qwen3 5 35B-ATB SC EC |<br>[_gemini-2:5-pro[ee s-2025-08-07 [sgtoies ae<br>[A poser a a a a<br>“us.anthropic claude-opus-46-vi [2 [yea)<br><!-- End of picture text -->

● … 

##### **Class Activity** 

Complete the following with your Project 2 group: 

**1. Identify three test cases for your Project 2 application.** 

**2. Write a black box test plan describing** **_at least three_ test cases to for your system using the template in the slides (you need ten for PM2.2):** 

(Test Author) _<u>This column should be Can ignore</u>_ Steps: ~~<u>a</u>~~ _<u>blank, unless feature is</u>_ Test Type _<u>test type</u>_ ~~—______~~ |Test Inputs ~~——~~ _<u>implemented!</u>_ 

**3. Submit the test plan for attendance on Canvas [you may work together and submit once per group, but each person in attendance should be named the author of at least one test case].** 

**Due: before the end of the day (submit whatever you complete)** 

38 

##### **References** 

- Nadia Alshahwan, et al. “Automated Unit Test Improvement using Large Language Models at Meta”. Arxiv <u><mark>https://arxiv.org/pdf/2402.09171</mark></u> 

- ● Tevfik Bultan. “272: Software Engineering; Lecture 10: Testing; Automated Testing”. 2008. 

- Wenhan Wang, et al. “TESTEVAL: Benchmarking Large Language Models for Test Case Generation”. Association for Computational Linguistics, NAACL 2025. <u><mark>https://aclanthology.org/2025.findings-naacl.197.pdf</mark></u> 

- ● RS Pressman. _“Software engineering: a practitioner's approach”._ 

- ● Ruchika Malhotra and Anuradha Chug, _“Software Maintainability: Systematic Literature Review and Current Trends”_ , 2016. 

- ● Code Reviews lecture, University of Washington. 

