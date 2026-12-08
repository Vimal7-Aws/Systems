# LangChain / LangGraph Callback Flow

## What are callbacks?

Callbacks are lifecycle hooks that fire at the start and end of every `Runnable` in a LangChain / LangGraph execution. They let you observe, trace, log, and measure every step — without touching node logic.

The built-in event types:

| Event | Fires when |
|---|---|
| `on_chain_start` / `on_chain_end` | Any chain, graph, or node starts / finishes |
| `on_llm_start` / `on_llm_end` | An LLM call starts / finishes |
| `on_tool_start` / `on_tool_end` | A tool execution starts / finishes |
| `on_chat_model_start` | A chat model specifically starts |

---

## How callbacks are attached

```python
config: RunnableConfig = {
    "configurable": {"thread_id": "1"},
    "callbacks": [recorder]          # <── attach here
}

g.invoke({"messages": [HumanMessage(content=query)]}, config=config)
```

`config` is passed into `g.invoke()`. LangGraph **propagates this config automatically** to every node and every Runnable it executes internally — you do not need to wire it up per-node.

---

## Why `chain:end` fires (and how often)

`chain:end` = `on_chain_end`. It fires **once per Runnable that completes**.

In LangGraph, the graph itself is a Runnable, and each node is a Runnable. So for a graph with an `agent → tools → agent` loop:

```
chain:start      ← graph starts
  chain:start    ← agent node (first pass)
    llm:start    ← LLM decides which tools to call
    llm:end
  chain:end      ← agent node ends

  chain:start    ← ToolNode starts
    tool:start   ← get_weather("london")
    tool:end
    tool:start   ← get_weather("tokyo")   ← parallel tool calls
    tool:end
  chain:end      ← ToolNode ends

  chain:start    ← agent node (second pass — loops back after tools)
    llm:start    ← LLM synthesises final answer from tool results
    llm:end
  chain:end      ← agent node ends

chain:end        ← graph ends
```

For the query *"What is the weather in London and Tokyo?"*, `chain:end` fires **4 times**:
1. agent node — first pass
2. ToolNode
3. agent node — second pass
4. the graph itself

---

## The critical line — threading config into the LLM call

```python
def agent(state: State, config: RunnableConfig):
    response = llm_with_tools.invoke(state["messages"], config)   # config passed here
    return {"messages": [response]}
```

`config` must be explicitly passed to `llm_with_tools.invoke()`. Without it:
- The LLM call **still executes**
- But `on_llm_start` / `on_llm_end` events **never reach your callbacks**
- You lose token counts, latency, and LLM-level tracing

LangGraph passes `config` into each node function as the second argument. The node's responsibility is to pass it down to any Runnable it calls.

---

## Callback propagation rules

```
g.invoke(input, config)
    │
    ├── config propagated to every node automatically by LangGraph
    │       │
    │       └── node must manually pass config to llm.invoke() / tool.invoke()
    │               │
    │               └── callbacks fire: on_llm_start, on_llm_end, on_tool_start ...
    │
    └── graph-level events fire automatically: on_chain_start, on_chain_end
```

---

## Full event count for a two-query run

| Query | LLM calls | Tool calls | `chain:end` fires |
|---|---|---|---|
| "Weather in London and Tokyo?" | 2 (decide + synthesise) | 2 (one per city) | 4 |
| "What is 42 plus 58?" | 2 (decide + synthesise) | 1 (add_numbers) | 4 |

Each query runs the same graph structure — agent decides, tools execute, agent synthesises.

---

## What you can do with callbacks

- **Token counting** — accumulate `prompt_tokens` + `completion_tokens` from `on_llm_end`
- **Latency tracking** — timestamp difference between `on_chain_start` and `on_chain_end`
- **Cost estimation** — tokens × price per model from `on_llm_end` response metadata
- **Tracing** — reconstruct full execution tree (parent–child Runnable hierarchy)
- **LangSmith integration** — LangSmith is itself a callback handler; pass it in `callbacks` the same way

---

## Key takeaways

1. `chain:end` fires for the graph + every node — not just once.
2. Callbacks propagate automatically through LangGraph, but you must **manually thread `config`** into LLM and tool calls inside node functions.
3. The `RunnableConfig` type carries both `callbacks` and `configurable` — always pass the whole config, not just callbacks.
4. Tool calls inside `ToolNode` automatically fire `on_tool_start` / `on_tool_end` — no extra wiring needed there since `ToolNode` is a prebuilt Runnable.