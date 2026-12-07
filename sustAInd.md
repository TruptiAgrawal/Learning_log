Engineering Sustainable Agentic AI Systems: The Sustainable AI India Way 
========================================================================
== Dr. karthik vaidhyanathan ==

what does "sustainable" mean ?
------------------------------
- Calculate efficiency in terms of power.
- long run.
- consistent.
- hamrless to nature. 

characteristics about SustAInd:
-------------------------------
- It is an ANRF project.
- Emperical study - create a benchmark.

why is it useful to know?
-------------------------
- design decisions to build agentic ai ecosystem. 
- GenAi for software engineering - code generation, uml - but sustainable.
- to potentially build self adaptive systems. [what if the atm fixes itself - needs intelligence]

agent 
-----
- something who would do something for you, someone who can give you an ADVICE, extending hand, or 
somebody who can act on behalf of you.
- every agent knows WHAT and HOW they are supposed to do 
- ex: perplexity comet - basically similar to claude code 
- input -> agent(- think and store, process) -> plan of action [but unpredictable]


agents building s/w
-------------------
- jet brains - IDE providers 
- build software from the mobile
ps: get more curious! 
 


- given a set of words can it predict a next word? -> led vicrrent network? 
- predcictiom was becoming bad -> we needed context. 
- the breakthrough of LLMS => TRANSFORMERS!!!!!!!!!!!!!
- what kind of tool for what purpose? you would not want to kill a bee with a sledge hammer -LMOAOOOO MAKES SENSE!!!!
- will you keep talking of the porblems for ever or will you look around for solutions ? LITM ! reseARCH1
- foundation model / fine tuning 
- MODELS ARE EXPERT PREDICTORS! LLM IS JUST PATTERN MATCHING 
- sam altmon
- english is ambigous. CODE is deterministic - less ambigous (better than humans) 
- LLM FOR CODE AND UNDERSTANDING TO GENERATE CODE. BUT UP CAN RUN IT USING COMPLIERS. SO LLM ISNT THE ONLY HTING DOING A WORK


- ECOSYSTEM - LLM , CALL SHELL, GENERATING OUTPUT.

- AGENT - ABILITY TO PERFORM TASK 
-(RAG)
-IP => AI AGENT => ACTION


-IP => AI AGENT => ACTION
-(MAKE USE OF EXISTING KNOWLEDGE, KNOWLEDGE -AWARE)

-LigGpt = iiit hyderabad work on molecule work.

-adaptive multi agent - uncontrobale 

-BIGGER CHALLENGE - THE DIGITAL DARK MATTER 
-CARBON FOOT PRINT
-WATER !!! == WHY ARE WE KILLING ENVIRONMENT AND NOT TALKING ABOUT IT!!! 

-Streaming one hour of video on Netflix uses roughly 0.2 gallons (~0.76 liters) to 2–12 liters (about 0.5 to 3 gallons) of wate 
-WHATTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTT 

-GREEN HOUSE EFFECT? 
-the more carbon 

-laptop = emobideed carbon 

-measure the carbon efficience. 


-HOWW TO BUILD A SUSTAINABLE AGENT? 
-YOU HAVE TO HAVE SYSTEMS RUNNING WHILE KEEPING IT BALANCED. 

-INTENT DRIVEN AI NATIVE ENGINEERING. 

-GOAL DIRECTED BOUNDED AUTONOMY. 

-harmonica tools 


-goal: ARCHITECTURE THAT DECIDED HOW MANY TIMES AN AGENT NEEDS TO THINK BEFOREIT CAN ANSWES 



-HOW TO MEASURE:
-MEASURE THE IDLE MACHINE FIRST
-STATRT THE METER, RUN LLM CALL. STOM METER 
-SUBSTRACT THE IDEL ENDGER 
-REPEAT THE ABOUT 10 TIMES AND TAKE THE ABERAGFE


# Aneetta Sara Shany Ma'am
--------------------------
## Sustainable AI Systems – Energy Measurement
### Why are we measuring energy?
- AI agents consume computational resources.
- More computation means more energy consumption and higher costs.
- The goal is to build AI agents that are efficient, cost-effective and sustainable.

### Tools & Setup
1. Install the required packages in the terminal.
2. Connect Google Colab to the IIIT Hyderabad energy measurement server.
3. Connect to the local runtime.
4. Use an LLM and measure the energy consumed for its response.
5. Build a campus helpdesk agent and compare its energy consumption.
Practical Implementation
- Built a campus helpdesk agent using an LLM.
- Used a handbook as the context/knowledge source for the agent.
- Tested two Qwen models: a smaller model and a larger model.
- Measured CPU, RAM, tokens generated and energy consumption using Power Metrics (PyRAPL).

## Emperical Study
### Design decision ways
1	One LLM with one question
2	Without the handbook
3	With the complete handbook
4	Using a search function to retrieve only relevant information
5	Smaller model vs. larger model
6	LLM for arithmetic vs. calculator function
7	Long answer vs. short answer

### Observations
- Smaller models generally consume less energy than larger models.
- Using the complete handbook can increase resource consumption.
- Searching for only relevant information can reduce unnecessary context.
- Using a calculator function for arithmetic is more efficient than asking an LLM.
- Longer answers consume more energy than shorter answers.
- Fewer output tokens generally mean lower energy consumption.

## Key Takeaways – Sustainable AI Design
- Every design decision in an AI agent affects its energy consumption.
- Choose the right model for the task.
- Retrieve only relevant context instead of passing unnecessary information.
- Use normal functions/tools for simple tasks instead of an LLM.
- Keep responses concise and avoid unnecessary output tokens.
- Measure energy consumption at every step of the agent.

## Main takeaway: Don't just focus on building AI. Focus on building efficient AI systems. An AI system should not only give correct answers but should also do so with minimum unnecessary computation, energy and cost.

# Chandrasekar S Sir
--------------------
## **Technical Sustainability**

- Ability of a system to work and evolve over a long period.
- How easily changes can be made to the system.

**Three important terms:**

- **Maintainability:** How easily and cheaply a system can be changed or fixed.
- **Evolvability:** How easily a system can adapt to future changes.
- **Adaptability:** How easily new changes can be introduced into the existing system.

### **Software Metrics**

Used to measure software size and complexity:

- LOC / SLOC
- Halstead Metrics
- Object-Oriented Metrics

### **Technical Debt**

- Shortcuts or poor design decisions that are okay now but may cause problems later.
- Identified through code smells.
- The longer we delay fixing them, the more expensive they become.

### **Code Smells**
Signs of bad code structure.
1. **Bloaters** – Code that is too large or complex.
2. **OO Abusers** – Incorrect use of object-oriented concepts.
3. **Change Preventers** – Code that makes changes difficult.
4. **Dispensables** – Unnecessary code.
5. **Couplers** – Too many dependencies between classes.

### **Refactoring**
- Changing the internal structure of code without changing its functionality.
- Improves readability and maintainability.
- Makes future changes easier.

**Remember:** Your code should not just work. It should also be readable and easy to maintain. Identify code smells and refactor whenever necessary.

## **Green AI Labs – IIIT Hyderabad Initiative**
-----------------------------------------------
1\. If you cannot measure, you cannot reduce.
2\. **RAPL (Running Average Power Limit)**
- An Intel technology used to measure and monitor CPU energy consumption.
- Helps estimate how much energy the processor consumes while running a program.

## Links: 
----------
https://sa4s-serc.github.io/agenticai
https://sa4s-serc.github.io/greenailab/
https://sa4s-serc.github.io/sustaind/about
https://medium.com/@lmpo/a-brief-history-of-ai-with-deep-learning-26f7948bc87b 
https://aneettasara.github.io/
https://sa4s-serc.github.io/agenticai
https://www.perplexity.ai/comet
https://autose.dev/
https://medium.com/@lmpo/a-brief-history-of-ai-with-deep-learning-26f7948bc87b
https://colab.research.google.com/drive/1Kugv5vd6EIfS98f-cKP9U-b3klWeS4wX?usp=sharing#scrollTo=VXMsVL3ebDxy
