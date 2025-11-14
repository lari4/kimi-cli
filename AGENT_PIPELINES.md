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
## 3. Context Compaction Pipeline

**Purpose:** This pipeline compresses conversation context when it approaches the token limit. It intelligently reduces context size while preserving critical information like errors, solutions, and current task state.

**Key Components:**
- SimpleCompaction (compaction strategy)
- Compaction Prompt Template (src/kimi_cli/prompts/compact.md)
- LLM (for summarization)
- Context (history management)

**Trigger Condition:**
```
IF: context.token_count + RESERVED_TOKENS >= llm.max_context_size
THEN: Run compaction
WHERE: RESERVED_TOKENS = 50,000
```

**Pipeline Flow:**

```
┌─────────────────────────────────────────────────────────────────┐
│  TRIGGER: Context Size Check (in agent loop)                    │
│  ┌────────────────────────────────────────────────────┐         │
│  │ Before each step:                                  │         │
│  │   current_tokens = context.token_count             │         │
│  │   max_tokens = llm.max_context_size                │         │
│  │   reserved = 50,000                                │         │
│  │                                                     │         │
│  │   IF current_tokens + reserved >= max_tokens:      │         │
│  │     → Trigger compaction                           │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  Wire event: CompactionBegin() sent to UI                       │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 1: Load Compaction Prompt Template                        │
│  ┌────────────────────────────────────────────────────┐         │
│  │ • Load from: src/kimi_cli/prompts/compact.md      │         │
│  │ • Template uses string.Template substitution       │         │
│  │ • Single variable: ${CONTEXT}                      │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  Prompt from: src/kimi_cli/prompts/compact.md                   │
│  Key instruction: "compact coding conversation context"         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 2: Prepare Context for Compaction                         │
│  ┌────────────────────────────────────────────────────┐         │
│  │ • Get full conversation history                    │         │
│  │ • Convert to text representation                   │         │
│  │ • Substitute into ${CONTEXT} variable              │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  History includes:                                              │
│    • All user messages                                          │
│    • All assistant messages                                     │
│    • All tool call/result messages                              │
│    • System messages (if any)                                   │
│                                                                  │
│  Format: Sequential message dump                                │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 3: Call LLM for Compaction                                │
│  ┌────────────────────────────────────────────────────┐         │
│  │ LLM Call Configuration:                            │         │
│  │   system_prompt: "You are a helpful assistant     │         │
│  │                   that compacts conversation       │         │
│  │                   context."                        │         │
│  │   tools: [] (no tools available)                   │         │
│  │   history: [compact_message]                       │         │
│  │                                                     │         │
│  │ Retry logic:                                       │         │
│  │   • Exponential backoff: 0.3s to 5s                │         │
│  │   • Max retries: max_retries_per_step              │         │
│  │   • Retry on network/timeout errors                │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  System prompt: Simple, from compaction.py line 80              │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 4: LLM Processes with Compression Rules                   │
│  ┌────────────────────────────────────────────────────┐         │
│  │ Compression Priorities (from compact.md):          │         │
│  │   1. Current Task State (what's happening NOW)     │         │
│  │   2. Errors & Solutions (all encountered)          │         │
│  │   3. Code Evolution (final versions only)          │         │
│  │   4. System Context (project structure, deps)      │         │
│  │   5. Design Decisions (architectural choices)      │         │
│  │   6. TODO Items (unfinished tasks)                 │         │
│  │                                                     │         │
│  │ Compression Rules:                                 │         │
│  │   KEEP: Errors, solutions, current task            │         │
│  │   MERGE: Similar discussions → single summary      │         │
│  │   REMOVE: Redundant explanations, failed attempts  │         │
│  │   CONDENSE: Code > 20 lines → signature + logic    │         │
│  └────────────────────────────────────────────────────┘         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 5: LLM Returns Structured Output                          │
│  ┌────────────────────────────────────────────────────┐         │
│  │ Required XML structure (from compact.md):          │         │
│  │                                                     │         │
│  │ <current_focus>                                    │         │
│  │   What we're working on now                        │         │
│  │ </current_focus>                                   │         │
│  │                                                     │         │
│  │ <environment>                                      │         │
│  │   - Key setup/config points                        │         │
│  │ </environment>                                     │         │
│  │                                                     │         │
│  │ <completed_tasks>                                  │         │
│  │   - Task: Brief outcome                            │         │
│  │ </completed_tasks>                                 │         │
│  │                                                     │         │
│  │ <active_issues>                                    │         │
│  │   - Issue: Status/Next steps                       │         │
│  │ </active_issues>                                   │         │
│  │                                                     │         │
│  │ <code_state>                                       │         │
│  │   <file>filename                                   │         │
│  │     Summary, Key elements, Latest version          │         │
│  │   </file>                                          │         │
│  │ </code_state>                                      │         │
│  │                                                     │         │
│  │ <important_context>                                │         │
│  │   - Any crucial info not covered above             │         │
│  │ </important_context>                               │         │
│  └────────────────────────────────────────────────────┘         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 6: Parse Compacted Context                                │
│  ┌────────────────────────────────────────────────────┐         │
│  │ • Extract text content from LLM response           │         │
│  │ • Parse XML structure                              │         │
│  │ • Validate all required sections present           │         │
│  │ • Handle parsing errors gracefully                 │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  Result: Structured compacted context                           │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 7: Replace Context History                                │
│  ┌────────────────────────────────────────────────────┐         │
│  │ Context replacement strategy:                      │         │
│  │   1. Create new message with compacted content     │         │
│  │   2. Clear old conversation history                │         │
│  │   3. Set new history to [compacted_message]        │         │
│  │   4. Reset token count                             │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  New history format:                                            │
│    [ Message(role="user", content="<compacted_xml>") ]          │
│                                                                  │
│  This single message contains all essential information!        │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 8: Verify & Continue                                      │
│  ┌────────────────────────────────────────────────────┐         │
│  │ • Verify new token count < old token count         │         │
│  │ • Log compaction statistics:                       │         │
│  │   - Old token count                                │         │
│  │   - New token count                                │         │
│  │   - Compression ratio                              │         │
│  │ • Send CompactionEnd() to wire                     │         │
│  │ • Continue agent loop normally                     │         │
│  └────────────────────────────────────────────────────┘         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  Agent Continues with Compacted Context                         │
│  ┌────────────────────────────────────────────────────┐         │
│  │ • Next LLM call uses compacted history             │         │
│  │ • Agent retains essential information              │         │
│  │ • Can continue working on task                     │         │
│  │ • New messages append to compacted history         │         │
│  └────────────────────────────────────────────────────┘         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
                   ┌─────────────────────┐
                   │  COMPACTION COMPLETE│
                   └─────────────────────┘
```

**Before & After Example:**

```
BEFORE COMPACTION (e.g., 120,000 tokens):
┌──────────────────────────────────────────┐
│ User: "Fix the login bug"                │
│ Assistant: "Let me check the auth code"  │
│ <reads 5 files, 10,000 lines>           │
│ Assistant: "Found it, let me try fix 1"  │
│ <error output>                           │
│ Assistant: "That didn't work, try fix 2" │
│ <error output>                           │
│ Assistant: "That didn't work, try fix 3" │
│ <error output>                           │
│ Assistant: "Found the solution!"         │
│ <writes correct code>                    │
│ <test output showing success>            │
└──────────────────────────────────────────┘

AFTER COMPACTION (e.g., 15,000 tokens):
┌──────────────────────────────────────────┐
│ <current_focus>                          │
│ Fixed login authentication bug           │
│ </current_focus>                         │
│                                          │
│ <environment>                            │
│ - Auth system uses JWT tokens            │
│ - Code in src/auth/login.py              │
│ </environment>                           │
│                                          │
│ <completed_tasks>                        │
│ - Fixed token validation: was checking   │
│   wrong field, now checks 'exp' field    │
│ </completed_tasks>                       │
│                                          │
│ <code_state>                             │
│ <file>src/auth/login.py                  │
│ Key change: Line 45, token validation    │
│ Latest: if token.exp > now: ...          │
│ </file>                                  │
│ </code_state>                            │
└──────────────────────────────────────────┘
```

**Compaction Effectiveness:**

- **Typical Compression**: 70-90% token reduction
- **Preserved Information**: All critical decisions, final code, current state
- **Lost Information**: Failed attempts (with lessons learned), verbose explanations
- **Trade-off**: Context clarity vs token economy

**Key Characteristics:**

1. **Automatic**: Triggered by token limit, no manual intervention
2. **Intelligent**: Uses LLM to understand and preserve important parts
3. **Structured**: Output format ensures all key sections included
4. **Transparent**: UI shows CompactionBegin/End events
5. **Lossy**: Some detail lost, but essential info preserved

**Data Flow Summary:**

1. **Full Context** → Compaction prompt template
2. **Prompt + Context** → LLM
3. **LLM** → Structured XML output
4. **Structured Output** → Parsed compacted context
5. **Compacted Context** → Replaces full history
6. **Agent** → Continues with smaller context

**Key Files:**
- `src/kimi_cli/soul/compaction.py`: Compaction implementation
- `src/kimi_cli/prompts/compact.md`: Compaction prompt template
- `src/kimi_cli/soul/kimisoul.py`: Trigger logic (lines 176-183)

---
