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
## 2. Subagent Spawning Pipeline

**Purpose:** This pipeline handles the spawning of specialized subagents to perform isolated tasks. Subagents run with their own context and return summarized results to the main agent, enabling context isolation and parallel multi-tasking.

**Key Components:**
- Task Tool (spawns subagents)
- Subagent Agent (specialized configuration)
- Separate Context (isolated history)
- Wire communication (event passing)

**Pipeline Flow:**

```
┌─────────────────────────────────────────────────────────────────┐
│         MAIN AGENT: Tool Call                                   │
│  ┌────────────────────────────────────────────────────┐         │
│  │ Task Tool invoked with parameters:                 │         │
│  │   • description: "3-5 word task summary"           │         │
│  │   • subagent_name: "coder" (or other)              │         │
│  │   • prompt: "Detailed task for subagent"           │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  Prompt from: src/kimi_cli/tools/task/task.md                   │
│  Template Variable: ${SUBAGENTS_MD} (list of available)         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 1: Load Subagent Configuration                            │
│  ┌────────────────────────────────────────────────────┐         │
│  │ • Wait for subagent loading (if not already)       │         │
│  │ • Lookup subagent_name in loaded subagents         │         │
│  │ • If not found: Return ToolError                   │         │
│  │ • Retrieve subagent Agent object                   │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  Subagent loaded from: agent_spec.subagents[name].path          │
│  Default subagent: src/kimi_cli/agents/default/sub.yaml         │
│                                                                  │
│  Subagent modifications:                                        │
│    • Extends main agent.yaml configuration                      │
│    • Adds ROLE_ADDITIONAL system prompt argument:              │
│      "You are now running as a subagent..."                     │
│    • Excludes tools: Task, SendDMail, SetTodoList              │
│    • No nested subagents allowed                                │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 2: Create Isolated Context                                │
│  ┌────────────────────────────────────────────────────┐         │
│  │ • Generate unique history file path:               │         │
│  │   {main_history}_sub_001.json (auto-increment)     │         │
│  │ • Create new Context with file backend             │         │
│  │ • Context starts EMPTY (no main agent history)     │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  This ensures complete context isolation!                       │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 3: Create Subagent Soul                                   │
│  ┌────────────────────────────────────────────────────┐         │
│  │ • Instantiate KimiSoul with:                       │         │
│  │   - Subagent Agent (modified system prompt)        │         │
│  │   - Same Runtime as main agent (shared LLM)        │         │
│  │   - New isolated Context                           │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  Subagent system prompt includes:                               │
│    • All main agent guidelines                                  │
│    • Additional role: "running as subagent"                     │
│    • Requirement: "provide comprehensive summary"               │
│    • Must mention modified files                                │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 4: Setup Wire Communication                               │
│  ┌────────────────────────────────────────────────────┐         │
│  │ Wire bridges subagent → main agent:                │         │
│  │                                                     │         │
│  │ Subagent events wrapped in SubagentEvent:          │         │
│  │   • task_tool_call_id: Links to main agent call   │         │
│  │   • event: Actual subagent message/event           │         │
│  │                                                     │         │
│  │ Special handling:                                  │         │
│  │   • ApprovalRequest: Forwarded directly to main    │         │
│  │   • All others: Wrapped in SubagentEvent           │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  This allows UI to display subagent progress!                   │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 5: Run Subagent                                           │
│  ┌────────────────────────────────────────────────────┐         │
│  │ • Call run_soul(soul, prompt, ui_loop, event)      │         │
│  │ • Subagent executes its own agent loop             │         │
│  │ • Subagent has access to most tools:               │         │
│  │   ✓ ReadFile, WriteFile, StrReplaceFile, etc.     │         │
│  │   ✓ Bash, Glob, Grep                               │         │
│  │   ✓ SearchWeb, FetchURL                            │         │
│  │   ✗ Task (no nested subagents)                     │         │
│  │   ✗ SendDMail (no time travel)                     │         │
│  │   ✗ SetTodoList (no todo management)               │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  Subagent follows same agent loop as main (see Pipeline #1)    │
│  but with isolated context and restricted tools                 │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 6: Collect Subagent Response                              │
│  ┌────────────────────────────────────────────────────┐         │
│  │ After subagent finishes:                           │         │
│  │ • Get last assistant message from subagent context │         │
│  │ • Check if response is too brief                   │         │
│  │ • If brief: Send continuation prompt               │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  Continuation Prompt (CONTINUE_PROMPT):                         │
│    "Your previous response was too brief.                       │
│     Please provide a more comprehensive summary..."             │
│                                                                  │
│  Continuation logic:                                            │
│    • Check response length vs threshold                         │
│    • Max continuation attempts: 1                               │
│    • Append continuation prompt to subagent context             │
│    • Run one more step                                          │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 7: Extract Summary & Return                               │
│  ┌────────────────────────────────────────────────────┐         │
│  │ • Extract final message content from subagent      │         │
│  │ • Validate it's not empty                          │         │
│  │ • Return as ToolSuccess or ToolError               │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  ToolSuccess contains:                                          │
│    • Subagent's comprehensive summary                           │
│    • List of modified files (if mentioned)                      │
│    • Technical details and findings                             │
│    • Code examples (if relevant)                                │
│                                                                  │
│  ToolError cases:                                               │
│    • Subagent not found                                         │
│    • MaxStepsReached (task too complex)                         │
│    • Subagent failed to run properly                            │
│    • Empty response after continuation                          │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 8: Main Agent Receives Result                             │
│  ┌────────────────────────────────────────────────────┐         │
│  │ Main agent gets ToolResult:                        │         │
│  │ • Sees only the final summary (not full history)   │         │
│  │ • Context NOT polluted with subagent details       │         │
│  │ • Can use summary to continue main task            │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  Main agent can now:                                            │
│    • Make decisions based on summary                            │
│    • Spawn more subagents in parallel                           │
│    • Continue with main task                                    │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
                   ┌─────────────────┐
                   │  TASK COMPLETED │
                   └─────────────────┘
```

**Parallel Multi-Tasking:**

```
Main Agent
    │
    ├─> Task("Subagent 1", "Fix module A") ─┐
    │                                        │
    ├─> Task("Subagent 2", "Fix module B") ─┼─> Run in parallel
    │                                        │
    └─> Task("Subagent 3", "Fix module C") ─┘
                                             │
                                             ▼
                        All results collected in single tool_results
                                             │
                                             ▼
                        Main Agent receives all summaries
                                             │
                                             ▼
                        Main Agent continues with aggregated info
```

**Context Isolation Benefits:**

1. **Clean Main Context**: Debugging details stay in subagent context
2. **Parallel Execution**: Multiple subagents can run simultaneously
3. **Focused Work**: Each subagent has single, narrow task
4. **Summary Only**: Main agent only sees what matters

**Data Flow Summary:**

1. **Main Agent** → Task tool call (description, subagent_name, prompt)
2. **Task Tool** → Load subagent config, create isolated context
3. **Subagent** → Execute task with own agent loop
4. **Subagent** → Return comprehensive summary
5. **Main Agent** → Receive summary, continue main task

**Key Files:**
- `src/kimi_cli/tools/task/__init__.py`: Task tool implementation
- `src/kimi_cli/agents/default/sub.yaml`: Subagent configuration
- `src/kimi_cli/soul/kimisoul.py`: Soul creation and execution

---
