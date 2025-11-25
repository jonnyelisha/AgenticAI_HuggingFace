# AgenticAI_HuggingFace

What is Agentic AI?
- Agentic AI understands NLPs and can engage in reasoning and planning uses tools that are implied
- AI model capable of reasoning,planning and interacting with its environment.

Think of the Agent as having two main parts:

The Brain (AI Model)
This is where all the thinking happens. The AI model handles reasoning and planning. It decides which Actions to take based on the situation.

The Body (Capabilities and Tools)
This part represents everything the Agent is equipped to do.

The scope of possible actions depends on what the agent has been equipped with. For example, because humans lack wings, they can’t perform the “fly” Action, but they can execute Actions like “walk”, “run” ,“jump”, “grab”, and so on.


Levels of Agency
1. 0 - Simple Processor - Agent output has no impact on program flow, process_llm_output(llm_response)
2. 1 - Router - Agent output determines basic control flow, if llm_decision(): path_a() else: path_b()
3. 2 - Tool caller - Agent output determines function execution,run_function(llm_chosen_tool, llm_chosen_args)
4. 3 - Multi-step Agent - Agent output controls iteration and program continuation, while llm_should_continue(): execute_next_step()
5. 3 -  Multi-Agent	- One agentic workflow can start another agentic workflow, if llm_trigger(): execute_agent()

What type of tasks can 
