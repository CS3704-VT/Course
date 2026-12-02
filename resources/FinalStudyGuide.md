# Exam Study Guide
The exam will be an overview of all the materials covered in class except the guest lectures. The exam will be approximately one hour. You are prohibited from using your notes, lectures slides, other course materials, and electronic devices. You may **NOT** work with another person or use generative AI tools for this exam. Below is a high-level study guide to help organize your preparation efforts. If you are using the course agent-template, use the `quiz` or `concept-explain` skills to help with your study efforts (please use `git pull` to access the latest version first!). The exam content will include but is not limited to the following:

### General
* Identify concepts belonging to each SDLC phase (Requirements, Design, Implementation, Maintenance, Testing, and Deployment)
* Define general terms related to software engineering

### Software Processes
* Name plan-driven and iterative process models (Waterfall, V-Model, Spiral, Incremental, Prototyping, XP/Scrum/Kanban)
* Explain the advantages and disadvantages of iterative and plan-driven processes
* Describe the SDLC phases and the goal of each
* Select an appropriate process for a given scenario, and justify your process choice

### Project Management and Team Practices
* Compare and contrast different agile-based processes and concepts
* Define different agile meetings (_e.g.,_ sprint planning, sprint review, retrospective, stand-up, triage)
* Apply estimation techniques and agile practices to a given scenario, and justify your choice
* Define common `git` commands and version control practices
* Understand the difference between `git` objects (_e.g.,_ commit, blob, tree, etc.)
* Explain common practices on version control platforms such as GitHub (_e.g.,_ branches, issues, pull requests, forks, etc.)

### Requirements
* Explain the difference between requirements analysis, specification, elicitation, and engineering
* Differentiate functional from non-functional requirements
* Describe requirements elicitation techniques
* Write a user story for a given scenario
* Understand the difference between requirements modeling UML diagrams
* Describe techniques for requirements prioritization

### Design
* Understand the difference between high-level, low-level, database, and user interface design
* Name high-level design architectures and low-level design pattern families
* Understand different software design concepts (i.e. abstraction, modularity, etc.)
* Decompose a given program to expose usability, low-level design, and high-level architectural problems
* Explain the advantages and disadvantages of using design patterns
* Translate between design diagrams and code
* Explain the difference between design modeling UML diagrams
* Apply Nielsen's design heuristics for a given scenario
* Select a UI design process to improve a user interface

### Implementation and Code Quality
* Describe the goal of the implementation phase and common software artifacts
* Define common code metrics (_e.g.,_ lines of code, cyclomatic complexity, Halstead's metrics, maintainability index) and object-oriented metrics (_e.g.,_ weighted methods per class, inheritance tree depth, number of children)
* Explain why the same program written in two languages will likely have the same cyclomatic complexity but different Halstead metrics
* Explain the design tradeoffs of classes with many children or deep inheritance trees
* Differentiate static analysis from dynamic analysis, and give examples of each (_e.g.,_ linters, code metrics, loggers, debuggers)
* Explain how source code instrumentation supports dynamic analysis (_e.g.,_ call site vs. method entry instrumentation)
* Explain the advantages and disadvantages of AI and agents for coding based on SDLC concepts from this class

### Maintenance
* Define software maintenance and explain why it dominates software costs
* Name and differentiate the four types of software maintenance (corrective, preventative, perfective, adaptive), and classify a given change by type
* Define refactoring and identify common refactorings in example code (_e.g.,_ rename method, extract interface, introduce explaining variable)
* Describe the open-source contribution workflow on GitHub (_e.g.,_ fork, clone, branch, issue, pull request, review)


### Testing
* Differentiate black box testing from white box testing
* Explain the relationship between cyclomatic complexity and the minimum number of unit tests
* Write a test case with the required information (unique identifier, input, expected output, actual results)
* Describe and differentiate between testing strategies from "testing-in-the-small" to "testing-in-the-large" (unit, integration, validation, and system testing)

### CI/CD and Deployment
* Explain continuous integration and its benefits
* Describe advanced testing methods (test case prioritization, fuzz testing, mutation testing, chaos engineering)
* Compare deployment strategies (basic, rolling, blue-green, canary, A/B testing, dark launching) and their advantages and disadvantages
* Select an appropriate deployment strategy for a given scenario, and justify your choice

### Advanced Topics
* Explain why software engineering is a human activity, and how humans and automation work together in software development
* Describe the benefits and harms of AI in software engineering (_e.g.,_ productivity, deskilling, cognitive offloading vs. overload, verification, miscalibrated trust)
* Explain the oversight paradox
* Define evidence-based software engineering and explain why it matters for software engineers
* Explain the problem with adopting practices based on folklore and hype 
* Explain Goodhart's Law and apply it to a given scenario
* Select an empirical measurement techniques (benchmarks, mining software repositories, controlled experiments, case studies, surveys, interviews, program analysis) and justify your choice
* Describe challenges and threats to validity of benchmarks for evaluating AI models
