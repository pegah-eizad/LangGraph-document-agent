# Document Assistant

`main.py` is the project entry point.

## LangGraph

- **Stateful graph orchestration:** a `StateGraph` with a typed `AgentState` shared by every node
- **Intent-based routing:** conditional edges send each message to a specialized agent
- **Specialized ReAct agents:** separate Q&A, summarization and calculation agents built with `create_react_agent`
- **State reducers:** `add_messages` accumulates messages and `operator.add` accumulates the actions taken
- **Checkpointed memory:** `InMemorySaver` keeps conversation state per `thread_id`
- **Runtime configuration:** the LLM and tools are injected into nodes through `RunnableConfig`

## LangChain

- **Tool calling:** `@tool` functions for calculation, document search, document reading and collection statistics
- **Structured output:** Pydantic schemas enforced with `with_structured_output` and `response_format`
- **Prompt templates:** `PromptTemplate` and `ChatPromptTemplate`, with `MessagesPlaceholder` for chat history

## Other AI Engineering Methods

- **LLM intent classification:** returns an intent, a confidence score and reasoning
- **Agentic retrieval:** agents choose between keyword, type and amount searches to ground their answers in documents
- **Role-specific system prompts:** one per agent, with document ID citation guidelines
- **Conversation summarization:** the LLM updates a running summary and the list of active documents after each turn
- **Tool guardrails:** the calculator parses expressions into an AST and allows only basic arithmetic within set limits
- **Tool-use logging:** every tool call is saved with its input and output
