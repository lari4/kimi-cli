# Kimi CLI - Agent Pipelines Documentation

This document provides comprehensive diagrams and explanations of all agent workflows and pipelines in the Kimi CLI application. Each pipeline shows how prompts, tools, and data flow through the system.

---

## Table of Contents

1. [Main Agent Execution Loop](#1-main-agent-execution-loop)
2. [Subagent Spawning Pipeline](#2-subagent-spawning-pipeline)
3. [Context Compaction Pipeline](#3-context-compaction-pipeline)
4. [D-Mail Time Travel Pipeline](#4-d-mail-time-travel-pipeline)
5. [Tool Execution Pipeline](#5-tool-execution-pipeline)
6. [Project Initialization Pipeline](#6-project-initialization-pipeline)

---

## 1. Main Agent Execution Loop

**Purpose:** This is the core execution loop that processes user requests through the Kimi CLI agent. It handles the entire lifecycle of a user interaction from input to completion.

**Key Components:**
- KimiSoul (main agent controller)
- Agent (system prompt + toolset)
- Context (conversation history)
- LLM Chat Provider (AI model)

**Pipeline Flow:**

```
┌─────────────────────────────────────────────────────────────────┐
│                      USER INPUT                                 │
│                  (Text or ContentParts)                         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 1: Message Preparation & Checkpoint                       │
│  ┌────────────────────────────────────────────────────┐         │
│  │ • Check LLM capabilities vs message requirements   │         │
│  │ • Raise LLMNotSupported if capabilities missing    │         │
│  │ • Create checkpoint (for D-Mail time travel)       │         │
│  │ • Append user message to context history           │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  Data: user_message = Message(role="user", content=...)         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              AGENT LOOP (Repeats until finished)                │
│  ┌────────────────────────────────────────────────────┐         │
│  │ Loop Control:                                      │         │
│  │ • max_steps_per_run (default: prevents infinite)  │         │
│  │ • step_no starts at 1, increments each iteration  │         │
│  └────────────────────────────────────────────────────┘         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 2: Context Size Check                                     │
│  ┌────────────────────────────────────────────────────┐         │
│  │ IF: context_tokens + RESERVED_TOKENS >= max_size  │         │
│  │ THEN:                                              │         │
│  │   • Send CompactionBegin wire message              │         │
│  │   • Run Context Compaction Pipeline (see #3)      │         │
│  │   • Send CompactionEnd wire message                │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  Data: RESERVED_TOKENS = 50,000                                 │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 3: Create Checkpoint & Execute LLM Step                   │
│  ┌────────────────────────────────────────────────────┐         │
│  │ • Create checkpoint for this step                  │         │
│  │ • Update DenwaRenji with checkpoint count          │         │
│  │ • Call kosong.step() with retry logic              │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  Input to LLM:                                                  │
│    • system_prompt (from agent.system_prompt)                   │
│    • toolset (from agent.toolset)                               │
│    • history (from context.history)                             │
│    • thinking_effort (if enabled)                               │
│                                                                  │
│  Retry Configuration:                                           │
│    • Exponential backoff: 0.3s initial, 5s max                 │
│    • Max retries: max_retries_per_step                          │
│    • Retries on: Connection, Timeout, Status errors            │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 4: Process LLM Response                                   │
│  ┌────────────────────────────────────────────────────┐         │
│  │ StepResult contains:                               │         │
│  │ • message: Assistant's text response               │         │
│  │ • tool_calls: List of requested tool executions   │         │
│  │ • usage: Token usage statistics                   │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  Actions:                                                       │
│    • Stream message parts to wire (UI updates)                  │
│    • Update context token count with input tokens               │
│    • Send StatusUpdate to wire                                  │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 5: Execute Tools (if any tool_calls)                      │
│  ┌────────────────────────────────────────────────────┐         │
│  │ FOR EACH tool_call:                                │         │
│  │   • Look up tool in toolset                        │         │
│  │   • Parse parameters                               │         │
│  │   • Execute tool function                          │         │
│  │   • Collect ToolResult                             │         │
│  │   • Stream tool results to wire                    │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  ToolResult contains:                                           │
│    • tool_call_id: Links back to original call                  │
│    • result: Success data OR ToolRejectedError                  │
│                                                                  │
│  See Pipeline #5 for detailed Tool Execution flow               │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 6: Grow Context with Results                              │
│  ┌────────────────────────────────────────────────────┐         │
│  │ Protected by asyncio.shield (uninterruptible):     │         │
│  │   1. Append assistant message to context           │         │
│  │   2. Update token count with total usage           │         │
│  │   3. Convert ToolResults to Messages               │         │
│  │   4. Append tool result messages to context        │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  Tool messages format:                                          │
│    Message(role="tool", tool_call_id=..., content=...)          │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 7: Handle Special Cases                                   │
│  ┌────────────────────────────────────────────────────┐         │
│  │ A. Tool Rejection Check:                           │         │
│  │    IF any tool returned ToolRejectedError:         │         │
│  │      • Clear pending D-Mail (if any)               │         │
│  │      • Return finished=True (stop loop)            │         │
│  │                                                     │         │
│  │ B. D-Mail Check:                                   │         │
│  │    IF pending D-Mail exists:                       │         │
│  │      • Raise BackToTheFuture exception             │         │
│  │      • Exception handler reverts to checkpoint     │         │
│  │      • See Pipeline #4 for details                 │         │
│  │                                                     │         │
│  │ C. Completion Check:                               │         │
│  │    IF no tool_calls in step result:                │         │
│  │      • Return finished=True (agent is done)        │         │
│  │    ELSE:                                            │         │
│  │      • Return finished=False (continue loop)       │         │
│  └────────────────────────────────────────────────────┘         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 8: Loop Decision                                          │
│  ┌────────────────────────────────────────────────────┐         │
│  │ IF finished=True:                                  │         │
│  │   • Exit agent loop                                │         │
│  │   • Return control to user                         │         │
│  │                                                     │         │
│  │ IF finished=False:                                 │         │
│  │   • Increment step_no                              │         │
│  │   • Check step_no <= max_steps_per_run             │         │
│  │   • IF exceeded: Raise MaxStepsReached             │         │
│  │   • ELSE: Go back to STEP 2                        │         │
│  └────────────────────────────────────────────────────┘         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
                   ┌─────────────────┐
                   │  RUN COMPLETED  │
                   └─────────────────┘
```

**Data Flow Summary:**

1. **User Input** → Context (as Message)
2. **Context + System Prompt** → LLM
3. **LLM Response** → StepResult (message + tool_calls + usage)
4. **Tool Calls** → Tool Execution → ToolResults
5. **Assistant Message + Tool Results** → Context
6. **Updated Context** → Next iteration (if not finished)

**Exception Handling:**

- **ChatProviderError**: Network/API errors trigger retry with exponential backoff
- **BackToTheFuture**: D-Mail time travel, reverts context to checkpoint
- **MaxStepsReached**: Safety limit, prevents infinite loops
- **asyncio.CancelledError**: User interruption, stops agent gracefully

**Key Files:**
- `src/kimi_cli/soul/kimisoul.py`: Main loop implementation
- `src/kimi_cli/soul/agent.py`: Agent loading and configuration
- `src/kimi_cli/soul/context.py`: Context management

---
