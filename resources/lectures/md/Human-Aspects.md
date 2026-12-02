## **[CS3704] Intermediate Software Design and Engineering** 

Dr. Chris Brown Virginia Tech 11/17/2026 

1 

### **Announcements** 

- **●PM2.3 due this Friday (11/20) at 11:59pm ○ Progress Report** 

   - **Agentic Verification (see Testing and Debugging workshop)** 

   - **○ CI/CD Configuration** 

- **●HW4 due Friday (12/4) at 11:59pm ●Upcoming Classes** 

   - **11/19: Evidence-Based Software Engineering** 



   - **11/23–11/27: No Class** 

- **Complete Canvas survey for Advanced Topics lecture on 12/4** 

- **●Ut Prosim opportunities** 

**○ Due 12/9** 

2 

# **Human Aspects of SE** 

Humans in SE Human in the Loop Techniques Benefits of AI Harms of AI Activity 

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

### **SE as a Human Activity** 



●Humans are important components of software engineering (if not the most important!) - “Understanding software requires understanding the humans that create it” [Serebrenik] ●Historically, humans have been responsible for all software development tasks: 

- Requirements, Design, Writing Code, Reading code Code review, Testing, Debugging, Deployment, etc… 

- **○ SE artifacts were generated for human communication (to be read by and acted on by )!** 

5 

**SE: Humans + Automation** eee] **More recently, software development has always been humans and automation.** 

● **Compilers, version control, CI/CD, linters, static analysis tools, development bots, etc. ●Levels of Automation:** 



<!-- Start of picture text -->
Manual > Assisted -| Augmented Delegated Es<br><!-- End of picture text -->

[Parasuraman, Sheridan & Wickens] 

● **Failure modes:** _use*_ , _misuse_ , _disuse_ , _abuse_ 

[Parasuraman & Riley] 

6 



7 

### **Humans in the Loop** 

**1. Manual** 

**2. Suggestion** - autocomplete, accept/reject changes, etc. **3. Conversation** - prompt, iterate, copy-paste, etc. 

**4. Generate-then-verify** - human implementation -> AI fixes… **5. Agentic with approval gates** - plan, confirm, and review **6. Pipeline verified generation** - automated loops, etc. **7. Fully autonomous** 

8 

### **Class Discussion** 



<!-- Start of picture text -->
ft7tH te<br><!-- End of picture text -->

1. What does “human-in-the-loop” mean to you? 

2. What has been effective for using AI in coding/development tasks? 3. What has been ineffective for using AI in coding/development tasks? @ **Student traveling farthest for Thanksgiving break is the speaker** 

9 

#### **What Does Good Human-in-the-Loop Look Like?** 



<!-- Start of picture text -->
388 Generation-Then-Comprehension<br>BLL Al code generation followed by<br>2amin understanding focused queries<br>Hybrid Code-Explanation<br>4 Questions that include both code<br>— generation and explanation<br>z Conceptual Inquiry<br>—w independentOnly asked conceptualerror resolution questions;<br>2<br>N=<br>fe}<br>g AlOnly Delegationasked Al to generate code<br>‘9.sm"and pasted code as answer.<br>fa} Progressive Al Reliance<br>ain_onAsked Al for questions task 2 for task 1, relied<br>sem. Iterative Al Debugging<br>oy or Repeated  verification  Al-assisted (5-15 queries)  troubleshooting<br>Completion Time<br><!-- End of picture text -->

[Shen and Tamkin] 

10 

#### **What Does Good Human-in-the-Loop Look Like?** 



- **AI Delegation** (n=4): Participants in this group wholly relied on AI to write code and complete the task. This group completed the task the fastest and encountered few or no errors in the process. 

- ● **Progressive AI Reliance** (n=4): Participants in this group started by asking 1 or 2 questions and eventually delegated all code writing to the AI assistant. This group scored poorly on the quiz largely due to not mastering any of the concepts in the second task. 

● **Iterative AI Debugging** (n=4): Participants in this group relied on AI to debug or verify their code. This group made a higher number of queries to the AI assistant, but relied on the assistant to solve problems, rather than clarifying their own understanding. As a result, they scored poorly on the quiz and were relatively slower at completing the two tasks. 

- **Generation-Then-Comprehension** (n=2): Participants in this group first generated code and then manually copied or pasted the code into their work. After their code was generated, they then asked the AI assistant follow-up questions to improve understanding. These participants were not particularly fast when using AI, but demonstrated a high level of understanding on the quiz. Importantly, this approach looks nearly the same as the AI delegation group, but additionally uses AI to check their own understanding. 

- ● **Hybrid Code-Explanation** (n=3): Participants in this group composed hybrid queries in which they asked for code generation along with explanations of the generated code. Reading and understanding the explanations they asked for took more time. 13 

- **Conceptual Inquiry** (n=7): Participants in this group only asked conceptual questions and relied on their improved understanding to complete the task. Although this group encountered many errors, they also independently resolved these errors. On average, this mode was the fastest among high-scoring patterns and second fastest overall after the AI Delegation mode. 11 

[Shen and Tamkin] 

11 

### **Benefits of AI** 

● **Speed and Productivity** 

○ Lots of research shows speed and productivity increases related to AI adoption* 

**●Cognitive exploration of unfamiliar codebases ●Learning and understanding ●Lower barriers to programming ●Scalability** 

**●Etc…** 

- _Benefits heavily depend on the task and context, more discussion next class!_ 

12 

### **Harms of AI: Deskilling** 

- No AI group had more errors, but were able to resolve them independently and scored higher on learning assessment. 

- ● **Takeaway:** Cognitive effort, even getting painfully, is likely important for skill mastery. 



<!-- Start of picture text -->
80<br>om 67<br>60<br>50<br>50<br>40<br>30<br>20<br>10<br>0<br>Hand-coding Al assistance<br>Quiz score (%)<br><!-- End of picture text -->

[Shen and Tamkin] 

13 

**Harms of AI: Cognitive Impacts** ●AI usage impacts human cognition in multiple ways! 

“On one hand, AI enables **<mark>cognitive offloading</mark>** <mark>:</mark> the use of external aids to reduce mental effort and conserve resources for more meaningful activities. This process can support adaptive coping, helping individuals regulate stress and sustain mental health. On the other hand, the same tools may create **<mark>cognitive overload</mark>** <mark>:</mark> an erosion of introspection, over-reliance on algorithmic feedback, and anxiety induced by hyper-monitoring and optimization. The question is not whether AI is good or bad for mental health but how it is reshaping the very architecture of coping.” <mark>[Chirayath, 2024]</mark> 

14 

**Harms of AI: Verification** eee AI tools generate more complexity, increasing maintenance efforts. 

10/19 lecture 



<!-- Start of picture text -->
es)assy shown rejected wls ‘shown rejected 703)oy<br>5 <5<br>EZ wissen in Ea<br>[peeecteieeil |wit_|<br>Waiting for suggestion<br><!-- End of picture text -->

[Moznnar 2024] 

15 

### **Harms of AI: Deployment** 



<!-- Start of picture text -->
Al Boosts Coders' Output, But Not Their Releases<br>TOOL TYPE LINES OF CODE == COMMITS RELEASES<br>Autocomplete 998% 36% 10%<br>Tools<br>ei 741% 109% 20%<br>Agents<br>(Ons 658% 3.4% n/a<br>Agents<br>Percentages reflect how much a developer's output rose after adopting that category of Al tool,<br>compared with their own activity before adoption. Al delivers its biggest boost at the code-writing<br>stage, while human-driven steps — reviewing, merging, releasing — absorb most of that<br>advantage before software actually ships.<br>Source: Adapted from M. Demirer, L. Musolff, and<br>Productivity Effects Across Generations of Al CodingL. Yang,Tools,” “Writing2026.  Code vs. Shipping Code: ibidMIT<br><!-- End of picture text -->

“The researchers found that the productivity gained from AI in earlier stages of development, such as writing code, were attenuated by human bottlenecks at later stages, such as reviewing changes and launching apps. Different AI tools required different layers of human involvement in later stages, so the end productivity effects varied.” [Eastwood, 2026] 

16 

### **Harms of AI: Miscalibrated Trust** 



<!-- Start of picture text -->
What developers believed What the study measured<br>We are about 20% faster with Al They were 19% slower (METR, 2025)<br>(Our code is more secure with Al help Itwas less secure (Perry et al., CCS 2023)<br>ee ee stunk eto ets cormctiy?<br>im Com |<br>Experts and Study Participants Misjudge Al Speedup com to =<br>Bom rihtu asic thi fuk ei”<br>= nox srocasacs<br>5 sox “1 trusted the Al to produce secure code”<br>© 40% Economics expert MLexpert Developer forecasts Developer estimates Observed — i — ann oe aay<br>tees Kees, sao een eageneay ro Skee<br><!-- End of picture text -->

17 

### **Harms of AI: Others** 

There are many other harms for using AI in software development that we did not discuss and/or have not been uncovered yet. 

18 



<!-- Start of picture text -->
itll<br><!-- End of picture text -->

<mark>of</mark> Software Engineering 

19 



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

20 

### **Example** 



<!-- Start of picture text -->
(= “Coding Is Solved”<br><!-- End of picture text -->

<mark>[Baltes]</mark> 

21 

### **Example: Claude Code (cont.)** 



<!-- Start of picture text -->
fn<br><!-- End of picture text -->

22 

### **Why Humans are Still Necessary** 

Looking at data from four popular app stores, the researchers observed a broad increase in new apps since early 2025, which was when agentic AI tools for coding became generally available. However, there was no corresponding increase in app downloads or reviews. 

This suggests that the increase in supply-side productivity is largely leading to applications with little or no user base, according to the researchers. “Developers must still test, polish, and iterate toward market fit, and these higher-level tasks may remain constrained even when AI lowers the cost of writing code,” they write. [Eastwood, 2026] 

23 





<!-- Start of picture text -->
Fardus Jama @ = 3rd+ + Follow +<br>DevOps Engineer<br>5h<br>Microsoft: “We've got Al now. We don't need so many people."<br>*2 weeks later major global outage happens*<br>Microsoft staff: “Tell Al to try fix that"<br>If you're going to replace people with Al, you'd better make sure the<br>technology actually works when you need it! @<br>#ai #microsoft #outage<br>| VR<br>| 26<br>a Microso<br>2,407 O62 7 7 cee<br><!-- End of picture text -->

24 

### **The Oversight Paradox** 

**_The skills you need to supervise AI output are being eroded by using AI._** 

- Human competence in complex tasks (coding, medical diagnosis, or public administration) is built and maintained through active practice. When an AI system takes over day-to-day cognitive work, human overseers gradually lose their first-hand command of the domain, making them less equipped to catch subtle or high-stakes errors. [WE Forum] 

25 

### **Class Activity** 

Based on your own experience and the previous class discussion, complete the following activity: 

**Design a Responsible AI Workflow** **_TODO:_** Form a group to design a human-AI workflow for SE tasks. Things to consider: 

- levels of automation; 

- human-in-the-loop techniques; 

- benefits and harms of AI; 

- verification and accountability; 

- deskilling and the oversight paradox; etc. 

Create workflow for _n_ minutes; Present to class ( @ **closest traveler** ) Submit overview of devised workflow (with group member names) on Canvas. 

26 

### **References** 

- Alexander Serebrenik. 2025. Keynote Talk: Studying Humans in Software Engineering: Trade-offs and decisions. In Proceedings of the 18th Innovations in Software Engineering Conference (ISEC '25). Association for Computing Machinery, New York, NY, USA, Article 3, 1. <u><mark>https://doi.org/10.1145/3717383.3719321</mark></u> 

- Parasuraman & Riley, Human Factors, 1997 

- Parasuraman, Sheridan & Wickens, IEEE SMC-A, 2000 

- Christian Bird et al., Taking the Wheel, 2025 

- Shen, Judy Hanwen, and Alex Tamkin. "How AI impacts skill formation." arXiv preprint arXiv:2601.20245 (2026). 

- Chirayath G, Premamalini K, Joseph J. Cognitive offloading or cognitive overload? How AI alters the mental architecture of coping. Front Psychol. 2025 Nov 21;16:1699320. doi: 10.3389/fpsyg.2025.1699320. PMID: 41356052; PMCID: PMC12678390. 

- ● Becker, Joel, et al. (METR) "Measuring the impact of early-2025 AI on experienced open-source developer productivity." arXiv preprint arXiv:2507.09089 (2025). 

- Neil Perry, Megha Srivastava, Deepak Kumar, and Dan Boneh. 2023. Do Users Write More Insecure Code with AI Assistants? In Proceedings of the 2023 ACM SIGSAC Conference on Computer and Communications Security (CCS '23). Association for Computing Machinery, New York, NY, USA, 2785–2799. <u><mark>https://doi.org/10.1145/3576915.3623157</mark></u> 

- Hussein Mozannar, Gagan Bansal, Adam Fourney, and Eric Horvitz. 2024. Reading Between the Lines: Modeling User Behavior and Costs in AI-Assisted Programming. In Proceedings of the 2024 CHI Conference on Human Factors in Computing Systems (CHI '24). Association for Computing Machinery, New York, NY, USA, Article 142, 1–16. <u><mark>https://doi.org/10.1145/3613904.3641936</mark></u> 

- Brian Eastwood. AI boosts worker productivity — but does that translate to final outputs?. MIT Management Sloan School, 2026. <u><mark>https://mitsloan.mit.edu/ideas-made-to-matter/ai-boosts-worker-productivity-does-translate-to-final-outputs</mark></u> 

- World Economic Forum <u><mark>. The oversight paradox: Why human control over AI may be eroding the very competence it requires.</mark></u> 

27 

