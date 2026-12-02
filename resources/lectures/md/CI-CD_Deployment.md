### **[CS3704] Intermediate Software Design and Engineering** 

Dr. Chris Brown Virginia Tech 11/3/2026 

1 

#### **Announcements** 

**●PM2.2 due Friday (11/6) at 11:59pm ○ Progress Report ○ Black Box Test Plan** 

**●Attending Funeral on Thursday ○ Office Hours tomorrow cancelled ○ Guest Lecture: Michael Irwin (Docker) ●Next Week** 

**○ 11/10: Testing and Debugging Workshop ○ 11/12: Guest Lecture [Bilal Aziz, insightsoftware]** 

**●Ut Prosim opportunities** 

2 

# **CI/CD and Deployment** 

DevOps CI/CD Advanced Testing Deployment Strategies Case Study 

#### **Learning Outcomes** 

By the end of the course, students should be able to: 

- **Understand software engineering processes, methods, and tools used in the software development life cycle (SDLC)** 

- **Use techniques and processes to create and analyze requirements for an application** 

- **Use techniques and processes to design a software system** 

- ● **Identify processes, methods, and tools related to phases of the SDLC** 

- **Explain the differences between software engineering processes** 

- **Discuss research questions and current topics related to software engineering** 

- **Create and communicate about the requirements and design of a software application** 

4 

#### **Warm-Up** 

**TODO:** Do you have experience developing software that was delivered for other users? How did you deploy the application? How did it go? 

5 

#### **Deployment** 

●The process of delivering software to users ○ _complete_ implementation or _partially completed_ increment. 

●Historically, **_developers_** wrote the code, **_testers_** validated the program, and a separate **_operations team_** was in charge of deploying and monitoring the system. 

6 

#### **Problems** 

●Teams couldn’t satisfy project goals ●Delivering a service from inception to its users is too slow and error-prone. 

●Internal friction points made this the case. 



<!-- Start of picture text -->
plan-driven<br>iterative<br><!-- End of picture text -->



<!-- Start of picture text -->
Business Design Development Ops Support<br>LW)<br>Test<br><!-- End of picture text -->

N74 ➔ This loses money (delay = loss) eo ➔ IT was frequently considered the bottleneck 

7 

**DevOps** Set of practices that combines software development (Dev) and IT operations (Ops) team responsibilities. 

**DevOps Values:** 

- Shared responsibilities: No team silos. 

- ● “Testing in production”. 

- ● Blameless culture; You are the support person. 

- ● Move fast. Feature experimentation. 

- ● Automate as much as possible 



<!-- Start of picture text -->
AUTOMATE<br>eU)<br>AUISTHESTHINGS!<br><!-- End of picture text -->

8 

#### **Impact of DevOps** 

**Elite:** Multiple deployments per day; < 1 hour lead time **High:** Weekly to Monthly deployments; day-week lead time **Medium:** Monthly to 6-month deployments; month-six month **Low:** Longer than six months; more than six month lead time 

- _Lead time:_ Time from code committed to running in production 



<!-- Start of picture text -->
Elite performers<br>Comparing the elite group against the low performers,<br>we find that elite performers have...<br>more frequent faster lead time<br>code deployments from commit to deploy<br>editorial error<br><!-- End of picture text -->

In the past, more frequent deployments meant lower quality software. Employing these practices now allows for more deployments with _<u><mark>higher</mark></u>_ reliability and stability of applications. 

**Spring 2027 Class! (** **_CS6704: DevOps_ )** 

9 

#### **Key Terms** 

**●Pipeline:** a series of steps that must be performed in order to deliver a new version of software. 

**●Toolchain:** a set of multiple tools to accomplish varying tasks (as opposed to just one). 

10 



<!-- Start of picture text -->
Build Test Deploy BEBEMonitor Notify<br><!-- End of picture text -->

11 

#### **Another Problem…** 

**Manual Integration (the process of merging changes into the source code repository) is expensive** 

- Integrating, testing, building, and staging can take hours or days… 

- ● Integration problems and bugs are detected too late. 

- ● Involves manually locking down part(s) of the production system while performing deployments 

12 

**Continuous Integration** SS A practice where developers automatically integrate, test, build, and stage software in response to _every software change_ committed to the source repository. 



<!-- Start of picture text -->
Continuous Integration Workflow -<br>Developer Cl Tool Everything Maintainer<br>Writes Code 0K or Developer<br>from source code area Changes<br>aA BuildRun applicationautomated<br>tests<br>Problem x} Applicationis ready for<br>detected Deployment<br>Changes needed<br><!-- End of picture text -->

13 

#### **Continuous Integration Benefits** 



<!-- Start of picture text -->
Reason total (percent)<br>CI helps us catch errors earlier 375 (715%)<br>CI makes us less worried about breaking our builds 359 (72%)<br>CI provides a common build environment 349 (70%)<br>CI helps us deploy more often 339 (68%)<br>CI allows faster iterations 284 (57%)<br>CI makes integration easier 283 (57%)<br>CI can enforce a specific workflow 198 (40%)<br>CI allows testing across multiple platforms 143 (29%)<br>CI lets us spend less time debugging 121 (24%)<br>CI allows running tests on more powerful hardware 109 (22%)<br><!-- End of picture text -->



<!-- Start of picture text -->
Pull Request Accept Time<br>Using ct |<br>° so 100<br>sme (Hours)<br><!-- End of picture text -->



<!-- Start of picture text -->
Response Options [vs fisvs[_]w<br>Fig. 2. Do projects with CI have (highersimilarlower) test quality? Nats<br><!-- End of picture text -->



<!-- Start of picture text -->
Fig. 3. Do projects with CI have (highersimitrower) code quality? N=A38<br><!-- End of picture text -->



<!-- Start of picture text -->
a t<br>Bi, 4 Ae developers on projets with Corina) prative?<br><!-- End of picture text -->

[Hilton] 

14 

- **Continuous Delivery vs. Deployment** ● **_Continuous delivery_** focuses on automation steps and strategies to safely prepare changes for production. 

   - i.e. releases, versioning, etc. 

   - Keeps the code in a deployable state at any given time 

   - ○ Testing in “production-like” environment 

- **_Continuous deployment_** focuses on delivery and the actual deployment across environments to distribute the application. 

   - “Distribution of bits to users” 

**_<mark>Which one is CD in CI/CD?</mark>_** 

<mark>It depends…</mark> 

15 

#### **Another Problem…** 

——— ●Too many tests are a liability ○More difficult to update, organize, and maintain ○Slow tests slow everyone and everything down 



<!-- Start of picture text -->
ee<br>testing. "y<br><!-- End of picture text -->

**Especially** **_integration tests!_** 

_● Reminder:_ Testing groups of subsystems, and eventually the entire system, to uncover errors associated with interfacing between units. 

16 

#### **Advanced Testing Methods** 

●Test Case Prioritization ●Fuzz Testing ●Mutation Testing [HW4] ●Chaos Engineering 

17 

#### **Test Case Prioritization** 

●Select specific test cases to run in a test suite on the basis of different factors ○During a build, only run important test cases ○Can prioritize based on code coverage, features, risk, functionality, etc. 

[Yadav] 

18 

#### **Fuzz Testing** 

**●Fuzzing:** The process of injecting invalid, malformed, or unexpected inputs into a system to reveal defects and vulnerabilities. 

○Heavily used for security _○Runtime injection_ 



<!-- Start of picture text -->
> —————® Identify Target System<br>> ————® Identify Inputs<br>> ————® Generate Fuzzed Data<br>> —————® Execute Fuzzed Data<br>> ———® Monitor System Behaviour<br>2» ——————® Log Defects<br><!-- End of picture text -->

19 

#### **Mutation Testing** 

Mutation testing is a form of whitebox testing that involves modifying the program in small ways with _mutants_ , causing the behavior of the original program to change. Unit test cases should be able to detect program behavior and fail, killing the mutants. 

###### **Example mutant operators:** 

- Statement deletion (removing line(s) of code) 

- Statement duplication or insertion (adding line(s) of code) 

- ● Replacement of boolean expressions (switching True and False values) 

- ● Replacement of arithmetic operators (i.e. +, -, *, /, %) 

- ● Replacement of boolean operators (i.e. >, <, >=, <=, ==, !=) 

- ● Replacement of variables within the same scope [Originalif(p >a) code 5; 

- ● and more! 

20 



<!-- Start of picture text -->
Chaos Engineering<br>Why AWS Outage does notaffected<br>●The concept of testing software to withstand<br>unexpected or chaotic conditions.<br>○<br>Intentionally introducing harm to the system to see how it<br>reacts (hardware and software).<br>○<br>“Imagine a monkey (or group of monkeys) gained access to<br>your system, data center, etc.”<br>Netflix did not go down during AWS outages because of its purpose-built resilient<br>architecture and operational practices that minimize dependency on any single<br>AWS region or service.<br><!-- End of picture text -->

21 

**Deployment Strategies** **_How is modern software actually deployed?_** ●Basic deployment ●Rolling deployment ●Blue-green deployment ●Canary deployment ●A/B Testing ●Shadow Deployment/Dark Launch 

[Harness] 22 

#### **Basic Deployment** 

●Target environment is updated at the same time. **Pros: Cons:** 

**Cons:** 

- ● 

- Simple, fast, and cheap Riskiest deployment strategy 

- ● Should only be used if your ● Difficult for rollbacks ● 

- product is not critical or Not outage-proof deploying to a lower Before After environment 

23 

#### **Rolling Deployment** 

●Target environments are incrementally updated in _N_ batches. 

- + Simpler roll back, less risk - Requires support for old and new versions 

- Slow 



<!-- Start of picture text -->
Before After<br>Live 1 Node 2Nodes 3 Nodes<br>SRA . SVR . BYP<br>4 Nodes 5 Nodes 6 Nodes<br>pba aaa pores) irABraier<br>RSD .. SED .. SEP<br><!-- End of picture text -->

24 

#### **Blue-Green Deployment** 

●Utilize two identical environments, i.e. _blue_ for staging and _green_ for production. Testing and validation testing can done in blue environment while user traffic is shifted to green. Then switch after successful testing and deployment. Before After 

- + Simple, easy to implement, less risk 

- + Straightforward roll backs (just flip to other environment) 

- More cost to replicate production environment 

- Shifts all user traffic at once 

25 

## **Canary Deployment** SS ●Release an application incrementally to a subset of users in small phases. 

- + Lowest risk! 

- + Fast and safe roll backs 

- + Cheaper than blue-green 

- Testing in production needed 

**Note:** Canary deployments got their name from an old British mining practice. Back in the day, miners used canaries to test coal mines’ safety before they went in. If the canaries returned unharmed, the miners felt safe to enter. However, if something did happen to the birds, they knew that the mines were filled with toxic gases. 



<!-- Start of picture text -->
live Live Phase 1 Live Phase 2 live Phase 3<br>aaa A ia as<br>Dime mmr | ma | mime<br>via via via<br><!-- End of picture text -->

26 

#### **A/B Testing** 

●Run different versions of the same application simultaneously in the same environment for a period of time. ○While other deployment strategies have an immediate goal of updating all nodes with a specific version, A/B testing is more focused on experimentation, exploration, and testing ideas. 

- + Easy and cheap to test new features 

- Experimental nature 

- Can be complex to automate 

27 

#### **A/B Testing (cont.)** 



<!-- Start of picture text -->
Live live<br>ARAM TTY.)<br>ARAM TTY<br>AAARaaa Am AAARaa<br>vio VILO(A)=71%<br><!-- End of picture text -->

**How do you run different versions of a program simultaneously?** Route user traffic to specific versions based on a given criteria to perform measurements or observe using: 

● Feature flags/toggles ● Branches ● Other automated “comes <mark>6</mark> ® tools 

28 

#### **Dark Launching** 

●The feature is available on the application, but not actually shown in the user interface. ○Purpose is to monitor the load of the system with the new feature during day-to-day interactions. 

- + Simple to implement 

- + Tests load on system without production impact 

- No user interaction 

##### **Example at Facebook:** 

_“The secret for going from zero to seventy million users overnight is to avoid doing it all in one fell swoop. We chose to simulate the impact of many real users hitting many machines by means of a "dark launch" period in which Facebook pages would make connections to the chat servers, query for presence information and simulate message sends without a single UI element drawn on the page. With the "dark launch" bugs fixed, we hope that you enjoy Facebook Chat now that the UI lights have been turned on.”_ [Obasanjo] 

29 

#### **Which Strategy to Use?** 

###### Considerations: 



<!-- Start of picture text -->
fai \ a><br>Change lead time: Deployment frequency:<br>the time it takes for acode how often application changes are<br>commit or change to be successfully deployed to production.<br>deployed to production.<br>°<br>1<br>Change fail rate: Failed deployment recovery time:<br>the percentage of deployments the time it takes to recover froma<br>that cause failures in production,’ failed deployment.<br>requiring hotfixes or rollbacks.<br><!-- End of picture text -->

**[Accelerate]** 

30 

#### **AI for CI/CD** 

**Can LLMs Write CI? A Study on Automatic Generation of GitHub Actions Configurations [Ghaleb]** 

Short Answer: **No** 

**_Their results reveal “LLM limitations for CI configuration generation. Analyzing GPT-4o outputs reveals issues like missing or renamed steps, misinterpreted descriptions, and unnecessary additions that may affect structural and contextual correctness, indicating a gap between generation quality and the precision required for executable CI configurations.”_** 

31 

#### **AI for Delivery/Deployment** 



<!-- Start of picture text -->
Aluser status<br>Percentage of respondents who use Al at work<br>_ 2 90%<br>&5<br>3Bo<br>&<br>B sox<br>3<br>2<br>8<br>é 2x 10%<br>ox<br>No Yes<br>Error bars show the 89% credible interval.<br>Figure 16: Al user status<br><!-- End of picture text -->

Higher levels of software delivery throughput, but… ●Higher levels of software delivery instability **[Accelerate]** 

**_“If perception of code quality is increasing with AI assistance but stability is dropping, it indicates a mismatch between how well we think it performs a task and how well it actually does. Given the intense focus on increasing the speed of coding, we’re likely seeing suboptimization on a massive scale.”_ [Fenton]** 

32 

#### **Case Study: Netflix** 



<!-- Start of picture text -->
; er ea)<br>©. (0) Ox<br>Ce gE ae Me<br>oy A oo ed oa<br><!-- End of picture text -->

_How many commits are_ **_<u>4,000+</u>_** _deployed daily, at Netflix?_ 



<!-- Start of picture text -->
Sf Muhammad Mudassir - 2nd + Follow °:<br>Software Enginee<br>a” 2mo-®<br>Netflix's Deployment Strategy Unveiled: A Glimpse into Efficiency 4<br>In a realm where weekly deployments are the norm, Netflix shines with a staggering<br>4,000+ daily deployments, seamlessly executed without a hint of downtime.<br>The key? Complete automation of tasks unsuitable for human intervention.<br><!-- End of picture text -->

33 

#### **Case Study: Netflix (Problem) The Challenge:** 



**<mark>[Netflix Technology Blog]</mark>** 

34 

#### **Case Study: Netflix (CI/CD)** 

<mark>“To meet demand for new features and to make a growing infrastructure easier to manage, we’ve been overhauling our dev, build, test, and deploy pipeline with an eye toward a continuous delivery…Any process requiring people to execute manual steps repetitively will get you into trouble…O</mark> nce code has been checked in, the CI servers take over.” 



<!-- Start of picture text -->
NETFLIX Tech Stack (CVCD Pipeline) {9 beg bytebytogo.com<br>ere) (ort) (J [Pentins} [anmator) carJ<br>PolyAote<br>7 | pagerdurty<br>wn JS y<br> Kotiin 4S ee<br>Dispatch<br>Sr Oper O -<br><!-- End of picture text -->

**<mark>[Netflix Technology Blog]</mark>** 

35 

#### **Case Study: Netflix (Deployment)** 

**Canary Deployment:** 

- A **<mark>canary machine</mark>** is launched first with the new software load running real traffic to sanity test the load in a production environment. If the canary doesn't die they move on with the complete upgrade. 

- Let the new **<mark>cluster bake</mark>** for a while. 

- If there aren't any problem **<mark>tear down the old</mark>** cluster and the new cluster is now the <mark>operational cluster of record.</mark> 

- <mark>If there are problems</mark> **<mark>redirect requests to the old</mark>** <mark>cluster, tear down the new cluster, and figure out what went wrong.</mark> 

- <mark>Downstream services see the same traffic volume, so the process is transparent.</mark> 

The basic idea of a <u><mark>canary</mark></u> is that you run new code on a small subset of your production infrastructure, for example, 1% of prod traffic, and you see how the new code (the canary) compares to the old code (the baseline)... Failing on a few canary machines is far superior to having a systemic failure across an entire fleet of servers.” 

**<mark>[Netflix Technology Blog]</mark>** 

36 

**Case Study: Netflix (SE Process) How does this approach impact the software engineering processes at Netflix?** 

**There's virtually no process at Netflix. They don't believe in it. They don't like to enforce anything.** It <mark>slows progress and stunts innovation. They want</mark> **<mark>h</mark> igh velocity** <mark>development. Each team can do what they want and release whenever they want, how often they want. Teams release software all the time, independent of each other. They call this an "optimistic" approach to development.</mark> 

**“ ‘It’s Engineering... but not as we know it’… Software Engineering - solution to the software crisis, or part of the problem?” [Bryant]** 

37 

#### **Class Activity** 

###### **With your Project 2 team, complete the following activity:** 

**http://gobble.cs.vt.edu/3704-ci-cd** 

**1. Reflection on CI/CD and development bots 2. Quickstart Guide for GitHub Actions (required for PM2.3) 3. Mattermost Webhook** 

**4. Post-reflection** 

**5. Mattermost Bot Project Integration (optional)** 

**Submit:** Attendance will be checked based on summary of reflections (Canvas) _and_ **_<u><mark>individual</mark></u>_** ~~<mark>a</mark>~~ **bot** post on Mattermost re 

38 

#### **References** 

- RS Pressman. _“Software engineering: a practitioner's approach”._ 

- Smith et al. _<mark>“State of DevOps 2021”.</mark>_ Google Cloud 

- Accelerate State of DevOps 2024. _“DORA: State of AI-assisted Software Development”_ . Google Cloud, <u><mark>https://dora.dev/dora-report-2025</mark></u> 

- Harness. _“Intro to Deployment Strategies: Blue-Green, Canary, and More”_ . 

- Michael Hilton, et al. _“Continuous Integration (CI) Needs and Wishes for Developers of Proprietary Code”._ 2016 

- Michael Hilton, et al. _“Usage, Costs, and Benefits of Continuous Integration in Open-Source Projects”._ 2016 

- Rohith Lyadalia. “ _<u><mark>Why Did Netflix Not Go Down During the AWS Outage?</mark></u>_ <mark>”</mark> . Medium, 2025. 

- High Scalability. “ _<u><mark>Netflix: Developing, Deploying, and Supporting Software According to the Way of the Cloud</mark></u>_ <mark>”</mark> . 2011 

- Taher A. Ghaleb and Dulina Rathnayake. “ _Can LLMs Write CI? A Study on Automatic Generation of GitHub Actions Configurations_ ”. Arxiv 2507.17165, 2025. 

- Steve Fenton. _<mark>“AI Won’t Fix Your Software Delivery Problems”</mark>_ <u><mark>.</mark></u> CoderLegion, 2025. 

- Dare Obasanjo. _“Dark Launches, Gradual Ramps and Isolation: Testing the Scalability of New Features on your_ _<u>Web Site”.</u>_ 2008 

- Marko Anastasov. “ _<u><mark>Continuous Integration (CI) Explained</mark></u>_ <mark>”</mark> . Semaphore CI, 2025 

- Netflix Technology Blog. “ _<u><mark>Deploying the Netflix API</mark></u>_ <mark>”</mark> . 2013. 

- Netflix Technology Blog. “ _<u><mark>Embracing the Differences : Inside the Netflix API Redesign</mark></u>_ <mark>”</mark> . 2012. 

- David Gray Widder, et al. _“I’m Leaving You, Travis: A Continuous Integration Breakup Story”_ . 2018 

- Dharmveer Kumar Yadav, Sandip Dutta & Chandrashekhar Azad. “ _Study and Analysis of Test Case Prioritization Technique_ ”. Lecture Notes in Electrical Engineering, vol 692. Springer, Singapore. 2021. 

- Chris Parnin 

39 

