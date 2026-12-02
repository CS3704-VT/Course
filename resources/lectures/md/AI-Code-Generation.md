# AI-Code-Generation

**[CS3704] Intermediate Software Design and Engineering** 

Dr. Chris Brown Virginia Tech 10/20/2026 

## **Announcements** 

**●PM2.1 [Development Sprint I] due Friday (10/23) before midnight ●HW3 due next Friday (10/30) before midnight ○Canvas Questions and GitHub contribution ○Start early! ●Ut Prosim opportunities ● Next Class** 

**○Guest Lecture: Ben Nelson [Kinsale Insurance]** 

2 

# **AI Writing Code** 

Code Generation Models Benchmarking AI Usage in Practice 

## **Learning Outcomes** 

By the end of the course, students should be able to: 

- **Understand software engineering processes, methods, and tools used in the software development life cycle (SDLC)** 

- **Use techniques and processes to create and analyze requirements for an application** 

- **Use techniques and processes to design a software system** 

- **Identify processes, methods, and tools related to phases of the SDLC** 

- **Explain the differences between software engineering processes** 

- ● **Discuss research questions and current topics related to software engineering** 

- **Create and communicate about the requirements and design of a software application** 

4 

**Warm-Up Have you used AI tools for coding? Which tools? What was your experience?** 

**1-2-4-All** 



Person with closest birthday is “speaker” for group 

## **Implementation** 



<!-- Start of picture text -->
im]<br><!-- End of picture text -->

**Goal:** translate software design into a concrete system (i.e. write code) 

• Can use any programming language, but some languages are better suited to certain types of programs than others 

- SE/implementation is a _team_ activity! 

• _Software Artifacts_ : source code, documentation, configuration files, media, executables, bug database, source code repository, issue trackers… 

6 

## **Code Generation with AI** 

“AI code-generation software is a class of tools that use artificial intelligence—usually large language models (LLMs)—to automatically produce computer code from natural language instructions or partial code snippets.” **[Smalley]** 

Rather than having humans manually write all the code, AI-powered code generation tools can produce code automatically based on certain inputs and parameters. 

● LLMs and generative AI tools are fundamentally changing the future of software engineering. 



<!-- Start of picture text -->
dai  -.i  cg ey = |[will AJ iaS : WillSoftware Al Replace Engineers?<br>©. ChatGPT Will Replace<br>) g- 2 Programmers Within 10 Years<br>kK a Predicting The End of Manmade Software<br><!-- End of picture text -->

**Future of SE** 



<!-- Start of picture text -->
Days before OpenAL Days after OpenAL<br>Developer coding ChatGPT generates<br>~ 2 hours Codes - 5 min<br>© inl<br><ligl ita<br>Developer debugging - Developer debugging<br>- 6 hours - 24 hours<br><!-- End of picture text -->

**Future of SE (cont.)** 

## **Brief History** 

AI for Code Generation in Pre-LLM era: **2016:** Code summarization 

**2019:** Code search, better summarization 

● Code completion tools used smaller-scale version of current code generation processes! 

**2020:** Beta version of GPT-3 

**2021:** Initial Codex model and data **2023:** GPT-4, GitHub Copilot 

**[Luan]** 

## **Motivations For and Against Usage** 



<!-- Start of picture text -->
Motivation | Distribution<br>A. For using<br>M1 To have an autocomplete or reduce the amount of keystrokes I make. 60 Ee Ml 6.2%<br>M2. To finish my programming tasks faster. oS AS 12%<br>M3 To skip needing to go online to find specific code snippets, programming | 68% [iy inn ma 14%<br>syntax, or API calls I’m aware of, but can’t remember.<br>M4 To discover potential ways or starting points to write a solution toa | 50% DI 24%<br>problem I’m facing.<br>M5 __ To find an edge case for my code I haven’t considered. 56% a 44%<br>B. For not using<br>M6 Code generation tools write code that doesn’t meet functional or non- | 547 To 34%<br>functional (e.g,, security, performance) requirements that I need.<br>M7 It’s hard to control code generation tools to get code that I want. 435 36%<br>M8 I spend too much time debugging or modifying code written by code | 33% Ar 45%:<br>generation tools.<br>M9 I don’t think code generation tools provide helpful suggestions. 4% 46%<br>M10 I don’t want to use a tool that has access to my code. 30% 5%<br>M11 Iwrite and use proprietary code that code generation tools haven't seen | 25% ISI NS 50%<br>before and don’t generate.<br>M12. To prevent potential intellectual property infringement. 26 66%<br>M13. find the tool’s suggestions too distracting. 265 51%<br>M14 I don’t understand the code written by code generation tools. 165 a 76%<br>M15 I don’t want to use open-source code. 105 89%:<br>@ Very important ™ Important — Moderately important ™ Slightly important MM Not important at all<br><!-- End of picture text -->

**[Liang]** 

**Large Language Models** AI code generation is possible due to recent advancements in machine learning, generative AI, and NLP: 

●LLMs are trained on billions of input tokens ○Natural language, code, etc. ○Allows models to learn patterns ■ Reasoning capabilities, but not actual reasoning 

●Models can interpret input prompts, then predict the next token to generate code. 

## **How does AI code generation work?** 

●Step 1: Write a prompt <mark>User: "Write a Python function to calculate the factorial of a number."</mark> ●Step 2: Tokenization 

<mark>Input: "Write a Python function to calculate the factorial of a number." Tokens: ["Write", "a", "Python", "function", "to", "calculate", "the", "factorial", "of", "a", "number", "."]</mark> 

●Step 3: Prediction Loop <mark>LLM 🤖 (Hmm…Python functions usually start with “def”) LLM: ee "def" LLM: a "def" + "factorial" LLM: @ "def factorial" + "(" = LLM: = "def factorial(" + "n"</mark> LLM: "def factorial(n)" + ":" **<mark>.</mark> ..** 



<!-- Start of picture text -->
LLM: &<br>def factorial(n):<br>if n == @:<br>return 1<br>else:<br>return n * factorial(n-1)<br><!-- End of picture text -->

●Step 4: Attention/Refinement 

●Step 5: Code Generation **[Gemini- “Explain how llm code generation works”]** 

**AI Code Generation Approaches LLM Code Generation:** Conversational, predict tokens based on patterns in data **Agentic AI:** Autonomous AI-powered agents break down complex tasks **Augmented Generation:** Inject context from knowledge base into model reasoning **Finetuning:** Aligning models to perform specific tasks based on exemplars 

## **Vibe Coding** 



<!-- Start of picture text -->
a. Andrej Karpathy @ oe<br>"gy @karpathy<br>There's a new kind of coding| call "vibe coding", where you fully give in to<br>the vibes, embrace exponentials, and forget that the code even exists.<br>It's possible because the LLMs (e.g. Cursor Composer w Sonnet) are<br>getting too good. Also| just talk to Composer with SuperWhisper so |<br>barely even touch the keyboard. | ask for the dumbest things like<br>"decrease the padding on the sidebar by half" because I'm too lazy to<br>find it. | "Accept All" always, | don't read the diffs anymore. When | get<br>error messages | just copy paste them in with no comment, usually that<br>fixes it. The code grows beyond my usual comprehension, I'd have to<br>really read through it for a while. Sometimes the LLMs can't fix a bug so |<br>just work around it or ask for random changes until it goes away. It's not<br>too bad for throwaway weekend projects, but still quite amusing. I'm<br>building a project or webapp, but it's not really coding - I just see stuff,<br>say stuff, run stuff, and copy paste stuff, and it mostly works.<br>6:17 PM - Feb 2, 2025 - 51M Views<br><!-- End of picture text -->

**_Based on what we’ve discussed in class so far, why is this a good or bad idea?_** 

**[Pandey]** 

**[Review]** 

●No requirements from stakeholders ●No verification of requirements ●No design ●No usability testing ●More difficult to maintain ●Hard to debug ●More complex code ●… 

16 



<!-- Start of picture text -->
Sentiment and usage / All Respondents<br>AI tools in the development process<br>Yes, | use Al tools daily Po 47.1%<br>Yes, | use Al tools weekly Ly 17.7%<br>Yes, | use Al tools monthly or i 13.7%<br>No, but | plan to soon @ 5.3%<br>No, and | don't plan to 7 16.2%<br>RS ar Source: survey.stackoverflow.co/2025<br>=] survey Data licensed under Open Database License (ODbL)<br><!-- End of picture text -->

**Developer AI Sentiment and Usage** 

## **AI Sentiment and Usage (cont.)** 



<!-- Start of picture text -->
Sentiment and usage / All Respondents Developer tools/ AllRespondents<br>AI tool sentiment Accuracy of AI tools<br>2024 2024<br>23.6% 2.7%<br>Very favorable GES 22.9% Highly trust 3.1%<br>40.3%<br>48.3%<br>ereene (ED 36.8% Somewhat trust CS 29.6 %<br>26.6%<br>18.7%<br>indifferent GS 17.6% Somewhat distrust CN 26.1%<br>7.9%<br>uinsure 8 ae3% 3.0% Highly distrust GN 19.6%<br>5.2%<br>Unfavorable Fe 10.8% \ 2025<br>1.2%<br>Very unfavorable GS 9.6% SD developer<br>=I Sinmeya Da<br>Decrease in sentiment/trust from last year!<br><!-- End of picture text -->



<!-- Start of picture text -->
Developer tools / Currently Mostly Al RS IEE<br>Al in the development workflow<br>Po xx on i<br>Testing code GE 17.9% i a, .<br>Writing code GE 16.9% 0 Moan, Ph<br>Predictive analytics Gl 11% My ny<br>a a4 og<br>Project planning GEE 10.8% ~<br>Committing and reviewing coo (IB 10.2% . mo<br>eesmcectinenm | \Gens Se<br>DS 2B coer Source: survey.stactoveriow.co/2025<br>L=I survey Data errsee ces Ober Desbaze Costes (OCU. Speers sta icensed under Open Database License (ODD<br><!-- End of picture text -->

**Developer AI Workflow** 



<!-- Start of picture text -->
MOST LIKELY DELEGATEDTO Al Top 5 LEAST LKELY DELEGATEDTO Al<br>Writing boilerplate, 1 Communicating through<br>repetitive code email and messaging<br>Searching for<br>development-related > Writing application logic<br>information on the code<br>internet<br>Converting code to other 3 Performing actions in the<br>languages terminal / CLI<br>Writing code comments<br>or code documentation 4 Debugalna<br>summNene oonrceneit code 5 Understanding code<br>changes<br><!-- End of picture text -->

**Developer AI Workflow (cont.)** 

## **Humans vs. AI** 

ChatGPT generates more complex and longer programs than humans **[Azeem]** 



<!-- Start of picture text -->
_Sourea!_“Mean’estate Median (Si Dev"“RongsiJOR! Stewmers_Kurtonis<br>O — ChatGPT 11.56 8.0 9.62 a1 9 3.05 1717<br>cal “Human64ST95770 —=836<br>Distinct ChatGPT 3.73 3.0 2.13 "1 3 099 0.98<br>A)iipeas ChatGPT 107.78 92.0 58.33 439 66 —*1.92 Te6.51<br>is Human 8341 71.0 4935 266° ~~67 ~+1.10 115<br>Distinct ChatGPT 47.97 46.0 16.10 127 —-20~—*1.69 7.09<br>SODAe men ts<br>Program: ChatGPT 51.71 49.0 16.92 133 21 171 7.46<br>Vocabulary “Human 41.76 400 17.17 +110 ~—«23—«OO8T 129<br>Program ChatGPT 119.34 1015 6518 527. 722.11 B32<br>Length Human 92.98 84.0 53.75 292 721.07 1.06<br><!-- End of picture text -->



<!-- Start of picture text -->
Attribute Source Mean Median StdDev Range IQR  Skewness Kurtosis<br>———<br>Vt ChatGPT 693.50 588.5 442.04 3900 460 2.68 13.63<br>Human 515.48 445.5 345.67 2055 429 1.28 1.93<br>ChatGPT 4.45 3.0 37433 4 2.95 15.38<br>Difficulty oo<br>Human 3.71 3.0 3.13 19 3 2.09 5.64<br>Errore ChatGPT 4113.71 2145.0 7136.76 73534 3629 5.60 42.71<br>Human 2431.26 1216.0 3770.79 27035 2226 3.97 19.76<br>“Cyclomatic. ChatGPT 602. 50 356 24. «3 241455. ° 4333<br>Gyclomatie bs ; b : s ‘<br>Complexity Human 4.95 40 2.94 16 4 1.23 1.51<br><!-- End of picture text -->

|Attribute<br>O<br>—<br>cal<br><br>|Source<br>ChatGPT<br>“Human<br><br>|Mean<br>11.56<br>957<br><br>|Median <br>8.0<br>70<br><br>|StdDev<br>9.62<br>—=836<br><br>|Range<br>a1<br><br>|IQR Skewness<br>9<br>3.05<br><br>|Kurtosis <br>1717 <br><br>|“Attribute<br> e<br>|Source. <br>e<br><br>|Mean <br><br><br>|Median <br>e<br><br>|StdDev <br><br><br>|Range <br>—<br><br>|IQR <br>eEeE—<br><br>|Skewness <br>—EE—————<br><br>|Kurtosis —<br>——EEEEE<br><br>|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||<br><br>|<br><br>|||||||||||||||
|Speers<br>_ia<br>—<br>is<br>|ChatGPT <br>ilm<br>ChatGPT<br>Human<br>|373°<br>an<br>107.78<br>83.41<br>|30<br>|_<br>92.0<br>71.0<br>|21<br>3.<br>20s) <br>58.33<br>4935<br>|11<br>32<br> N_ <br>439°<br>266<br>|099<br>/_30<br>2g <br>«66<br>«1.92<br>67<br>_~—*1:.10<br>|<br>0.98<br>)__<br>AAD<br>651<br>1.15<br>|<br>=<br>Difficulty<br>|<br>Human<br>ChatGPT<br>oo<br>Human<br>|<br>515.48<br>4.45<br>3.71<br>|445.5<br>3.0<br>3.0<br>|**3**45.67<br>.74<br>3.13<br>|2055<br>33<br>19<br>|**4**29<br>3<br>|.28<br>2.95<br>2.09<br>|**1**.9**3**<br>5. 8<br>5.64<br>|
|Distinct<br>|ChatGPT<br>|47.97<br>|46.0<br><br>|1610<br>|(127<br>|~—«20~—«*1.69<br>|7.09<br>|Errore|ChatGPT<br>|4113.71<br>|2145.0<br>|7136.76<br>|73534<br>|3629<br>|5.60<br>|42.71<br>|
|Operands<br>|<br>Human<br>|<br>3845<br>|360<br><br>|1674<br>|101<br>|23079<br><br>|.05<br>||Human<br>|2431.26<br>|1216.0<br>|3770.79<br>|27035<br><br>|2226<br><br>|3.97<br><br>|19.76<br>|
|Program:<br>Vocabulary<br>|<br>ChatGPT<br>Human<br>|<br>51.71<br>41.76<br>|49.0<br>40.0<br>|16.92<br>17.47<br>|133<br>+110<br>|<br>21<br>171<br>~~=«23~=—«O8T<br>|7.46<br>1.29<br>|“Cyclomatic.<br>Cea<br>|ChatGPT <br>I<br>|602. <br>O<br>|50<br><br>|356 <br>|#24<br>4<br>|#«3<br><br>|#2429255<br><br>|#4333<br>|
|Program|ChatGPT|119.34|1015|6518|527.|722.11|B32|Complexity|Human|4.95|40|2.94|16|4|1.23|1.51|
|Length|Human|92.98|84.0|53.75|292|721.07|1.06||||||||||



##### Halstead’s Metrics 

#### Cyclomatic Complexity 

e Metrics of the software should reflect the The number of independent paths in a programming language. program. e Calculations: maint) e Also known as McCabe's Cyclomatic Complexity N= NJog,,+ NyJog,n, = the number of distinct operators Saretenbtenterst e Measures the the number of linear segments in a Length: 1m = the number ofastinct operands scant ind 83 Sa", 6a, 8, Se) vouame: v-N=N,von +N, o1, = th **e** totalrruminum **ber of** operatoroperand **s** , Ce e Usefulmethodfor (branches) measuring the minimum numbermethodfor (branches) measuring the minimum numberfor (branches) measuring the minimum number (branches) measuring the minimum number measuring the minimum number the minimum number minimum number number of test “pepe meee Oe Oe tate wants yoy tts peat os cases for comprehe comprehe : Effort: E=0*V ay e Calculate: Definite Exam Exam Question: Potential Exam Question: Why different for the same program writenis Halstead'sin Java andmetric Python Te ctnetoperands (what o apply asso care on 3 NUMBEOF aeeisionsy aeeisionsy isSAMe cyclomatic complexity code cyclomatic complexity code the same and in [Java] and the[Python], why "| Halstead’s metric different? 

- e Also known as McCabe's Cyclomatic Complexity e Measures the the number of linear segments in a e Usefulmethodfor (branches) measuring the minimum numbermethodfor (branches) measuring the minimum numberfor (branches) measuring the minimum number (branches) measuring the minimum number measuring the minimum number the minimum number minimum number number of test cases for comprehe comprehe : ; 

- e Calculate: Definite Exam Exam Question: Given the 3 NUMBEOF aeeisionsy aeeisionsy SAMe cyclomatic complexity code code in [Java] and the[Python], why isSAMe cyclomatic complexity code cyclomatic complexity code the same and 

### **Open Challenges** 

**_●_** AI lacks project context a ● Current benchmarks are inaccurate ul ○ For example, the most widely recognized benchmark (HumanEval) is: _■ Mostly Python, ■ Leetcode-style programs, ■ Suffers from data leakage, ■ Limited unit tests,..._ 

- More complex debugging and understanding ® ○ Reviewing AI code increases cognitive effort **[Tang]** 

- ● Security risks Fay ○ 45% of AI generated code contains known vulnerabilities **[Veracode]** 

- ● Ethical concerns (i.e., Licensing/Attribution) 

## **Class Activity** 

**1. Find a partner in class who was not in your Project 1 or Project 2 groups.** 

**2. Select** **_three_ LeetCode problems of similar difficulty** 

**3. Implement as much as you can of the selected problems with your partner in three separate files, rotating between the driver and navigator (** **_active participant)_ . Write code for each of the problems based on the following:** 

   - **a. For the first** **_n_ minutes, only use the existing knowledge between you and your partner to solve the first problem.** 

   - **b. For the next** **_n_ minutes, you can use static online resources (i.e., documentation and Stack Overflow) to solve the second problem.** 

   - **c. For the final** **_n_ minutes, you can use AI tool of your choice (i.e., ChatGPT, GitHub Copilot, Claude Code etc.) to solve the third problem.*** 

**4. Submit the following on Canvas: [submit individually]** 

   - a. Three files correlating with the three selected problems from the activity. 

   - b. What are the advantages/disadvantages of using online resources and AI tools for coding? 

   - c. What are the advantages/disadvantages of pair programming? 

   - d. Reflect on the accuracy complexity of the code generated through each approach 

- If you prefer to not use AI tools, repeat option a or b again. 

## **Pair Programming** 



<!-- Start of picture text -->
oz<br>>eFs-  ~<br>SS<br><!-- End of picture text -->



<!-- Start of picture text -->
5<br><!-- End of picture text -->

   - ●The process of two software engineers working on a task at one computer. 

      - One programmer, **the driver** , has control of the keyboard and mouse to create the implementation 

- The other programmer, **the navigator** , _actively_ watches the driver’s implementation to identify defects and participate in on-demand brainstorming ME 100%= 

- **Person whose name** Percentage of Test Cases Passed* i il |_| 

- abe <mark>a</mark> =|. **is first alphabetically will** Program 1 Individuals.734 Pairs86.4 60%40% I i ul ne ree 

- **be the** **_driver_ first.** Program 3 704 e741 ares 

25 

## **Class Activity** 

**1. Find a partner in class who was not in your Project 1 or Project 2 groups.** 

**2. Select** **_three_ LeetCode problems of similar difficulty** 

**3. Implement as much as you can of the selected problems with your partner in three separate files, rotating between the driver and navigator (** **_active participant)_ . Write code for each of the problems based on the following:** 

   - **a. For the first** **_n_ minutes, only use the existing knowledge between you and your partner to solve the first problem.** 

   - **b. For the next** **_n_ minutes, you can use static online resources (i.e., documentation and Stack Overflow) to solve the second problem.** 

   - **c. For the final** **_n_ minutes, you can use AI tool of your choice (i.e., ChatGPT, GitHub Copilot, Claude Code etc.) to solve the third problem.*** 

**4. Submit the following on Canvas: [submit individually]** 

   - a. Three files correlating with the three selected problems from the activity. 

   - b. What are the advantages/disadvantages of using online resources and AI tools for coding? 

   - c. What are the advantages/disadvantages of pair programming? 

   - d. Reflect on the accuracy complexity of the code generated through each approach 

- If you prefer to not use AI tools, repeat option a or b again. 

## **References** 

- 025 genai code security report. Technical report, Veracode, 2025. https://www.veracode.com/wp-content/uploads/2025_GenAI_Code_Security_Report_Final.pdf. 

- Josh Payne. _“Code Generation with LLMs”_ . Stanford. 

- Samina Azeem, Muhammad Shumail Naveed, Muhammad Sajid, Imran Ali. _“AI vs. Human Programmers: Complexity and Performance in Code Generation”_ . Transactions on Computer Sciences, 2025. 

- Jenny T. Liang, Chenyang Yang, Brad A. Myers. _“A Large-Scale Survey on the Usability of AI Programming Assistants: Successes and Challenges”_ . International Conference on Software Engineering. 2024. 

- ● Luan, Sifei, et al. _"Aroma: Code recommendation via structural code search"._ Proceedings of the ACM on Programming Languages 3.OOPSLA (2019): 1-28. 

- Brij Kishore Pandey. “LLM ≠ Generative AI ≠ AI Agents ≠ Agentic AI”. LinkedIn. 2025. <u><mark>https://www.linkedin.com/posts/brijpandeyji_llm-generative-ai-ai-agents-agentic-activity-735596577001249 1776-jAH9/</mark></u> 

- Ningzhi Tang, Meng Chen, Zheng Ning, Aakash Bansal, Yu Huang, Collin McMillan, Toby Jia-Jun Li. _“An Empirical Study of Developer Behaviors for Validating and Repairing AI-Generated Code”_ .  Workshop on the Intersection of HCI and PL, 2023. 

- Adam Hughes. _“ChatGPT Will Replace Programmers Within 10 Years”_ . LevelUp Coding, 2023. 

- Stack Overflow Developer Survey. <u><mark>https://survey.stackoverflow.co/2025/</mark></u> 

- Sarah Heckman 

27 

