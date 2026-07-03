 * https://docs.bland.ai/welcome-to-bland
 * https://flowiseai.com/
 * napkin
 * notebook LM

# Prompt tips
- https://prompts.chat/
- define the goal
- provide context
- be specific
- stay positive
- be impolite
- when you want to edit a picture use this prompt:
```
Perform a surgical edit. Change only [describe change]. Preserve every other aspect of the image exactly as it is, including composition, perspective, lighting, colors, textures, text, proportions, and all objects. Do not introduce any additional changes or improvements.
```
### Roles
- act as an expert on a domain
- frame the response to my Point Of View
- adjust the answer to an audience

### Inquiry-Powered Generation
- create a basic game, ask me any questions necessary to output the best results

```
you are a resume writing expert who specializes in the tech industry
your task is to edit my [resume] and adjust to fit the [job description]
[resume]=
[job description]= 
```

### Few shot
- less instructions, and provide examples

``` act as Ramzi, based on these [quotes]. Generetes phrases that ramzi could say.
[quotes]=
1.
2.
```
### Chain of thought

concept:
- reasoning abilities
- reduce hallucinations
- transparency and trust
use key word to trigger:
- step by step
- explain your reasoning
- elaborate on each step
- breakdown yor task into steps
- number the steps
- first/then/before/after

### Tree of thought

### Meta prompting (it's like step by step but you define the steps)
task: fix the {error} in my {code}
Solution structure:
1. read the code {code} and explain

### RAG - Retrieval Augmented Generation


### Presentation - PPT
 - [https://gamma.app](https://gamma.app)
 - [https://pitch.com/](https://pitch.com/)
 - [https://notegpt.io/ai-keynote-generator](https://notegpt.io/ai-keynote-generator)

# Spec Driven Development

### HLD
You are a senior software architect. Read the following Markdown requirements and produce a High-Level Design (HLD).  
Include:  
 - Goals and non-goals. 
 - Assumptions and constraints. 
 - Architecture diagram (text form is fine). 
 - Key components/services and responsibilities. 
 - Data model (high level). 
 - Main user flows / sequence steps. 
 - Error handling and observability. 
 - Security/privacy considerations. 

Open questions / risks. 

Constraints: do not invent requirements;

list unknowns as Open Questions.

Don't write any code - just an MD file.

put in a new folder.
Be extensive and very specified. Note that we will break this HLD do smaller LLD so all relevant data should be there.


### LLD

Given this HLD, produce a Low-Level Design (LLD).  
Organize by component/module.  
For each component include:  
 - Responsibilities and boundaries. 
 - Public interfaces (API endpoints / functions / classes)
 - Data structures and schemas (field-level rules)
 - Control flow / sequence diagrams (text is fine)
 - Error handling strategy and retry behavior
 - Observability (logs/metrics/traces)
 - Security considerations
 - Test strategy + specific test cases
 - Constraints: do not invent requirements; list unknowns as Open Questions.
 
Don't write any code - just an MD file.
Be extensive and very specified. The SSD should very verbose so implementation tasks can be generated from it.
Do the SSD as development phases so I can run on it iteratively.


### SKills required for jobs



    Agent Orchestration: Practical experience with planning, tool routing, and memory management.
    Context Engineering: Expertise in optimizing context within agentic workflows.
    LLMOps & Data: Experience with LLMOps, embedding models, data pipelines, and vector databases.
    Code GenAI & RAG: Familiarity with using GenAI for code generation and analysis, including RAG.


## FE Skills

https://github.com/vercel-labs/agent-skills/blob/main/skills/react-best-practices/SKILL.md
https://github.com/mattpocock/skills