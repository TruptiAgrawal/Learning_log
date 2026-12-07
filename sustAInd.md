# Engineering Sustainable Agentic AI Systems: The Sustainable AI India Way 

## **Workshop Overview: Engineering Sustainable Agentic AI Systems**
This workshop focused on understanding how to build **efficient, reliable, and sustainable AI agents**.
- **Agentic AI:** Understanding how AI agents think, plan, use tools and perform tasks.
- **Sustainable AI:** Measuring and reducing energy consumption, computational cost and environmental impact.
- **Energy Measurement:** Using tools like PyRAPL and RAPL to measure energy usage.
- **Agent Design:** Exploring how model selection, context, retrieval and output length affect efficiency.
- **Technical Sustainability:** Writing maintainable, readable and adaptable code through refactoring..
- **Prompt Quality:** Writing clear instructions and designing proper error-handling mechanisms.

# Dr. karthik vaidhyanathan Sir
## **SustAInd – Sustainable AI**
### **1. What does "Sustainable" mean?**
- Measuring efficiency in terms of power and energy.
- Ability to work efficiently in the long run.
- Consistent performance.
- Minimal harm to the environment.

### **2. Characteristics of SustAInd**
- It is an **ANRF project**.
- Focuses on empirical studies and creating benchmarks.
- Measures the efficiency and sustainability of AI systems.

### **3. Why is it useful to know?**
- Helps make better design decisions while building Agentic AI systems.
- Helps build sustainable Generative AI for Software Engineering:
  - Code generation
  - UML generation
  - Software development
- Helps build self-adaptive systems.
  - Example: An ATM that can identify and fix its own problems using intelligence.

### **4. What is an Agent?**
- Something that performs tasks on your behalf.
- It can give advice, assist you, or take actions for you.
- Every agent knows **what** it needs to do and **how** to do it.
- Example: Perplexity Comet, similar to Claude Code in its ability to perform tasks.

**Basic Agent Workflow:**
`Input → Agent (Think, Store, Process) → Plan of Action → Execution`
\- The agent decides what action to take, so its exact behaviour can be unpredictable.

### **5. Agents Building Software**
- JetBrains – IDE providers exploring AI-assisted software development.
- Building software using mobile devices.
- AI agents can assist in different stages of software development.

**Note:** Stay curious and explore new possibilities!

### **6. Evolution of AI and LLMs**
- Initially, models tried to predict the next word based on given words.
- Recurrent Neural Networks (RNNs) were used for sequence prediction.
- Predictions became difficult when models needed to understand longer contexts.
- The major breakthrough in LLMs was **Transformers**.

**Important concepts:**
- **Foundation Models:** Large models trained on broad datasets that can be adapted to different tasks.
- **Fine-tuning:** Further training a model for a specific task.
- **LLMs are expert predictors:** They predict patterns based on what they learned during training.
- LLMs are essentially performing pattern prediction, not thinking like humans.

### **7. LLMs and Software Engineering**
- Natural language (English) can be ambiguous.
- Code is more deterministic and follows defined rules.
- LLMs can understand requirements and generate code.
- Compilers execute and validate the generated code.
- An LLM is not the only component responsible for completing the task.

**Important:** Use the right tool for the right purpose. You wouldn't kill a bee with a sledgehammer!

### **8. AI Ecosystem**
An AI ecosystem consists of multiple components working together:

- LLM – Understands input and generates responses.
- Shell / Tools – Allows the system to execute commands.
- Output – Produces the result.

**Agent:** The ability to perform a task, not just generate a response.

### **9. Knowledge-Aware Agents (RAG)**
- **RAG (Retrieval-Augmented Generation):** Uses existing knowledge to generate better, context-aware responses.
- Instead of relying only on what the model learned during training, it retrieves relevant external information.

**Basic flow:**
`Input → AI Agent → Action`

The agent uses existing knowledge to decide and perform actions.

### **10. Research and Other Concepts**
- **LigGPT:** IIIT Hyderabad research related to molecules.
- **Adaptive Multi-Agent Systems:** Multiple agents that adapt their behaviour based on changing conditions.
- Adaptive multi-agent systems can become difficult to control.

### **11. The Bigger Challenge – Digital Dark Matter**
The environmental impact of digital technologies is often overlooked.

Important factors:
- **Carbon Footprint:** Carbon emissions produced by digital systems.
- **Water Consumption:** Water used in data centres and computing infrastructure.
- **Embodied Carbon:** Carbon emissions generated during the manufacturing of devices like laptops.
- **Greenhouse Effect:** Greenhouse gases trap heat in the atmosphere, contributing to global warming.

Even activities like streaming videos consume energy and indirectly require water for infrastructure cooling.

**Key point:** We need to measure the environmental impact of AI systems, not just their performance.

### **12. How to Build a Sustainable Agent?**
- Build systems that perform tasks efficiently while maintaining balance.
- Avoid unnecessary computation.
- Control how much an agent thinks before producing an answer.
- Use resources only when required.

**Important concepts:**
- **Intent-Driven AI-Native Engineering:** Building AI systems around the user's intent.
- **Goal-Directed Bounded Autonomy:** Giving agents a goal while keeping their autonomy within defined limits.
- **Harmonica Tools:** Tools/frameworks discussed during the session.

### **13. Research Goal – Controlling Agent Thinking**
Design an architecture that decides:
**How many times does an agent need to think before it can produce an answer?**
The goal is to avoid unnecessary reasoning and computation.

### **14. How to Measure Energy Consumption?**
**Measurement procedure:**
1. Measure the energy consumed by the machine when it is idle.
2. Start the energy meter.
3. Run the LLM call.
4. Stop the energy meter.
5. Subtract the idle energy consumption.
6. Repeat the experiment approximately 10 times.
7. Calculate the average energy consumption.

**Formula:**
\\[ E\_{\text{actual}} = E\_{\text{total}} - E\_{\text{idle}} \\]
This gives an estimate of the energy consumed by the LLM operation, excluding the machine's baseline energy usage.


# Aneetta Sara Shany Ma'am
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

### Main takeaway
- Don't just focus on building AI. Focus on building efficient AI systems. An AI system should not only give correct answers but should also do so with minimum unnecessary computation, energy and cost.

# Chandrasekar S Sir
## **Technical Sustainability**

- Ability of a system to work and evolve over a long period.
- How easily changes can be made to the system.
- Larger systems require careful code refactoring as compared to Simpler systems. 
**Three important terms:**

- **Maintainability:** How easily and cheaply a system can be changed or fixed.
- **Evolvability:** How easily a system can adapt to future changes.
- **Adaptability:** How easily new changes can be introduced into the existing system.

## **Software Metrics**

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

### **Remember:** 
- Your code should not just work. It should also be readable and easy to maintain. Identify code smells and refactor whenever necessary.

# Akhila Ma'am
## Uncertainity 
- A refernce of the hera pheri movie clip where babu rao picks up the phone and gets frustrated at the caller.
- There is a thin line between uncertainity and failure errors. That is, Unknown knowledge and the inability to use the kknown knowledge.

## Prompt Quality
- Being clear matters.
- If you can not understand what is that you are asking the agent to do, do not expect the agent to understand it either.
- uncertainity and self adaptation are friends
1. **Watch:** Check whether the tool or function returned an error and identify what went wrong.
2. **Decide:** Allow the system to retry after the first failure. Stop after the second failure.
3. **Act:** Inform the LLM about the error and let it correct the output. If it fails again, notify the user using a predefined message without making another LLM call.
- "read the screen" but make it AI 😁😁

## **Green AI Labs – IIIT Hyderabad Initiative**
1\. If you cannot measure, you cannot reduce.
- First measure the energy consumption of an AI system, then identify ways to reduce it.
2\. **RAPL (Running Average Power Limit)**
- An Intel technology used to measure and monitor CPU energy consumption.
- Helps estimate how much energy the processor consumes while running a program.

## Hackathon 
-We were given a codebase and asked to improve its quality, reduce code smells and decrease its energy usage.

## **Important Links**
1. [Agentic AI](https://sa4s-serc.github.io/agenticai?utm_source=chatgpt.com) ↗
2. [Green AI Labs – IIIT Hyderabad](https://sa4s-serc.github.io/greenailab/?utm_source=chatgpt.com) ↗
3. [SustainD](https://sa4s-serc.github.io/sustaind/about?utm_source=chatgpt.com) ↗
4. [A Brief History of AI with Deep Learning](https://medium.com/@lmpo/a-brief-history-of-ai-with-deep-learning-26f7948bc87b?utm_source=chatgpt.com) ↗
5. [Aneetta Sara](https://aneettasara.github.io/?utm_source=chatgpt.com) ↗
6. [Perplexity Comet](https://www.perplexity.ai/comet?utm_source=chatgpt.com) ↗
7. [Autose](https://autose.dev/?utm_source=chatgpt.com) ↗
8. [Google Colab – Energy Measurement Notebook](https://colab.research.google.com/drive/1Kugv5vd6EIfS98f-cKP9U-b3klWeS4wX?usp=sharing\&utm_source=chatgpt.com#scrollTo=VXMsVL3ebDxy) ↗
