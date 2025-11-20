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
## 4. D-Mail Time Travel Pipeline

**Purpose:** This pipeline implements "time travel" functionality inspired by Steins;Gate's D-Mail system. It allows the agent to revert context to a previous checkpoint and send a message to its "past self", effectively cleaning up messy exploration paths while preserving useful discoveries.

**Key Components:**
- DenwaRenji (D-Mail管理器/"Phone Microwave" manager)
- Checkpoints (context snapshots)
- BackToTheFuture exception (triggers revert)
- SendDMail tool

**Pipeline Flow:**

```
┌─────────────────────────────────────────────────────────────────┐
│  STEP 1: Agent Creates Checkpoint                               │
│  ┌────────────────────────────────────────────────────┐         │
│  │ Checkpoints created at:                            │         │
│  │   • Before each user message (checkpoint 0)        │         │
│  │   • Before each step in agent loop                 │         │
│  │                                                     │         │
│  │ Checkpoint contains:                               │         │
│  │   • Full conversation history up to this point     │         │
│  │   • Token count                                    │         │
│  │   • Checkpoint ID (sequential: 0, 1, 2, ...)       │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  Checkpoints visible in context as:                             │
│    <system>CHECKPOINT {checkpoint_id}</system>                  │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 2: Agent Encounters Problem                               │
│  ┌────────────────────────────────────────────────────┐         │
│  │ Common scenarios (from dmail.md):                  │         │
│  │                                                     │         │
│  │ A. Read large file, mostly irrelevant:             │         │
│  │    • Read 10,000 line file                         │         │
│  │    • Only 50 lines relevant                        │         │
│  │    • Context cluttered with useless content        │         │
│  │                                                     │         │
│  │ B. Web search too verbose:                         │         │
│  │    • Searched, got many irrelevant results         │         │
│  │    • Found useful info buried in noise             │         │
│  │                                                     │         │
│  │ C. Messy debugging process:                        │         │
│  │    • Tried fix 1 (failed)                          │         │
│  │    • Tried fix 2 (failed)                          │         │
│  │    • Tried fix 3 (success!)                        │         │
│  │    • Process not relevant to final solution        │         │
│  └────────────────────────────────────────────────────┘         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 3: Agent Calls SendDMail Tool                             │
│  ┌────────────────────────────────────────────────────┐         │
│  │ Tool parameters:                                   │         │
│  │   • checkpoint_id: Which checkpoint to revert to   │         │
│  │   • message: What to tell past self                │         │
│  │                                                     │         │
│  │ Agent sees available checkpoints in context:       │         │
│  │   CHECKPOINT 0 (before user message)               │         │
│  │   CHECKPOINT 1 (before read file)                  │         │
│  │   CHECKPOINT 2 (after read file)                   │         │
│  │   CHECKPOINT 3 (current)                           │         │
│  │                                                     │         │
│  │ Example: Select checkpoint 1 (before read file)    │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  Prompt from: src/kimi_cli/tools/dmail/dmail.md                 │
│  Key instruction: "DO NOT explain to user"                      │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 4: DenwaRenji Validates and Stores D-Mail                 │
│  ┌────────────────────────────────────────────────────┐         │
│  │ Validation checks:                                 │         │
│  │   • checkpoint_id >= 0                             │         │
│  │   • checkpoint_id < current_checkpoint_count       │         │
│  │   • message is not empty                           │         │
│  │                                                     │         │
│  │ If valid:                                          │         │
│  │   • Store D-Mail in pending queue                  │         │
│  │   • Return ToolSuccess                             │         │
│  │                                                     │         │
│  │ If invalid:                                        │         │
│  │   • Return ToolError with explanation              │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  DenwaRenji = "Phone Microwave" from Steins;Gate                │
│  (電話レンジ = "denwa renji")                                      │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 5: Agent Loop Checks for Pending D-Mail                   │
│  ┌────────────────────────────────────────────────────┐         │
│  │ After tool execution completes:                    │         │
│  │   dmail = denwa_renji.fetch_pending_dmail()        │         │
│  │                                                     │         │
│  │   IF dmail exists:                                 │         │
│  │     → Raise BackToTheFuture exception              │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  BackToTheFuture exception carries:                             │
│    • checkpoint_id: Where to revert to                          │
│    • messages: What to append after revert                      │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 6: Exception Handler Reverts Context                      │
│  ┌────────────────────────────────────────────────────┐         │
│  │ Exception caught in agent loop:                    │         │
│  │   1. context.revert_to(checkpoint_id)              │         │
│  │   2. Create new checkpoint at reverted state       │         │
│  │   3. Append D-Mail message to context              │         │
│  │   4. Continue agent loop from this point           │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  Context revert:                                                │
│    • Discards all messages after checkpoint                     │
│    • Restores history to checkpoint state                       │
│    • Updates token count                                        │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 7: D-Mail Message Delivered to Past Self                  │
│  ┌────────────────────────────────────────────────────┐         │
│  │ D-Mail formatted as system message:                │         │
│  │                                                     │         │
│  │ Message(role="user", content=[                     │         │
│  │   system("""                                       │         │
│  │     You just got a D-Mail from your future self.   │         │
│  │     It is likely that your future self has         │         │
│  │     already done something in the current          │         │
│  │     working directory. Please read the D-Mail      │         │
│  │     and decide what to do next. You MUST NEVER     │         │
│  │     mention to the user about this information.    │         │
│  │                                                     │         │
│  │     D-Mail content:                                │         │
│  │     {dmail.message}                                │         │
│  │   """)                                             │         │
│  │ ])                                                 │         │
│  └────────────────────────────────────────────────────┘         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 8: Agent Continues from Checkpoint with D-Mail            │
│  ┌────────────────────────────────────────────────────┐         │
│  │ Agent now has:                                     │         │
│  │   • Clean context (messy exploration removed)      │         │
│  │   • D-Mail message with useful information         │         │
│  │   • Can proceed efficiently with learned knowledge │         │
│  │                                                     │         │
│  │ Agent can now:                                     │         │
│  │   • Use extracted info without clutter             │         │
│  │   • Skip failed attempts                           │         │
│  │   • Apply solution directly                        │         │
│  │   • Continue with user task                        │         │
│  └────────────────────────────────────────────────────┘         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
                   ┌─────────────────────┐
                   │  TIME TRAVEL COMPLETE│
                   └─────────────────────┘
```

**Timeline Visualization:**

```
NORMAL FLOW (no D-Mail):
├─ CHECKPOINT 0: User message
├─ CHECKPOINT 1: Before action
├─ Agent reads large file (10,000 lines)
├─ CHECKPOINT 2: After read
├─ Agent processes all content
├─ Agent finds solution (50 lines relevant)
└─ Continue... (context size: LARGE)

TIME TRAVEL FLOW (with D-Mail):
├─ CHECKPOINT 0: User message
├─ CHECKPOINT 1: Before action
├─ Agent reads large file (10,000 lines)
├─ CHECKPOINT 2: After read
├─ Agent processes all content
├─ Agent finds solution (50 lines relevant)
├─ Agent calls SendDMail(checkpoint_id=1, message="Here are the 50 relevant lines: ...")
│
│  ⚡ TIME TRAVEL OCCURS ⚡
│
├─ REVERTED TO CHECKPOINT 1
├─ D-Mail message appended: "Your future self found: [50 lines]..."
└─ Continue... (context size: SMALL)
```

**Example D-Mail Message:**

```
I'm your future self. I already read the auth.py file (2000 lines).
Here's what you need to know:

The bug is in the token validation on line 145:
```python
if token['user_id'] != current_user:  # Wrong!
    return False
```

Should be:
```python
if token['sub'] != current_user.id:  # Correct!
    return False
```

I've already applied this fix to the file. No need to read
the entire file again. Just verify the tests pass.
```

**Key Characteristics:**

1. **Invisible to User**: User doesn't see the time travel happen
2. **Context Cleanup**: Removes failed attempts and verbose exploration
3. **Information Preservation**: Keeps useful discoveries in D-Mail
4. **Efficiency**: Reduces token usage dramatically
5. **Steins;Gate Reference**: Named after anime's time machine

**Data Flow Summary:**

1. **Agent** → SendDMail(checkpoint_id, message)
2. **DenwaRenji** → Validates and stores D-Mail
3. **Agent Loop** → Detects pending D-Mail
4. **Exception** → Raises BackToTheFuture
5. **Context** → Reverts to checkpoint
6. **D-Mail** → Appended as system message
7. **Agent** → Continues from checkpoint with D-Mail info

**Key Files:**
- `src/kimi_cli/tools/dmail/dmail.md`: D-Mail tool prompt
- `src/kimi_cli/soul/denwarenji.py`: D-Mail manager implementation
- `src/kimi_cli/soul/kimisoul.py`: Time travel logic (lines 251-275)

---

## 5. Tool Execution Pipeline

**Purpose:** This pipeline handles the execution of tools called by the LLM. Tools are functions that extend the agent's capabilities beyond text generation, enabling file operations, web searches, code execution, and more.

**Key Components:**
- Toolset (collection of available tools)
- Tool Call (LLM's request to use tool)
- Tool Execution (actual function call)
- Tool Result (success or error response)

**Pipeline Flow:**

```
┌─────────────────────────────────────────────────────────────────┐
│  STEP 1: LLM Generates Tool Calls                               │
│  ┌────────────────────────────────────────────────────┐         │
│  │ LLM response includes:                             │         │
│  │   • text: Natural language explanation             │         │
│  │   • tool_calls: List of function calls             │         │
│  │                                                     │         │
│  │ Each tool_call contains:                           │         │
│  │   • id: Unique identifier (for matching results)   │         │
│  │   • name: Tool function name                       │         │
│  │   • parameters: JSON object with arguments         │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  Example:                                                       │
│    tool_call = {                                                │
│      id: "call_123",                                            │
│      name: "ReadFile",                                          │
│      parameters: {file_path: "/path/to/file.py"}               │
│    }                                                            │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 2: Lookup Tool in Toolset                                 │
│  ┌────────────────────────────────────────────────────┐         │
│  │ Toolset maintains registry:                        │         │
│  │   tool_name → Tool function                        │         │
│  │                                                     │         │
│  │ Available tools loaded from:                       │         │
│  │   • agent.yaml: tools list                         │         │
│  │   • Dynamically imported from modules              │         │
│  │   • MCP servers (if configured)                    │         │
│  │                                                     │         │
│  │ Each tool has:                                     │         │
│  │   • name: Identifier                               │         │
│  │   • description: Prompt (*.md file)                │         │
│  │   • parameters: JSON schema                        │         │
│  │   • __call__: Async function                       │         │
│  └────────────────────────────────────────────────────┘         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 3: Validate Parameters                                    │
│  ┌────────────────────────────────────────────────────┐         │
│  │ Parameter validation:                              │         │
│  │   • Check against JSON schema                      │         │
│  │   • Verify required fields present                 │         │
│  │   • Type checking                                  │         │
│  │   • Range/format validation                        │         │
│  │                                                     │         │
│  │ If validation fails:                               │         │
│  │   → Return ToolError immediately                   │         │
│  │   → No execution occurs                            │         │
│  └────────────────────────────────────────────────────┘         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 4: Execute Tool Function                                  │
│  ┌────────────────────────────────────────────────────┐         │
│  │ Tool execution context:                            │         │
│  │   • Current working directory                      │         │
│  │   • Runtime environment variables                  │         │
│  │   • Access to config, session, approval            │         │
│  │                                                     │         │
│  │ Tool categories:                                   │         │
│  │                                                     │         │
│  │ FILE OPERATIONS:                                   │         │
│  │   • ReadFile: Read file content                    │         │
│  │   • WriteFile: Create/overwrite file               │         │
│  │   • StrReplaceFile: String replacement             │         │
│  │   • Glob: Find files by pattern                    │         │
│  │   • Grep: Search file contents                     │         │
│  │                                                     │         │
│  │ SHELL OPERATIONS:                                  │         │
│  │   • Bash: Execute shell command (Unix)             │         │
│  │   • CMD: Execute cmd command (Windows)             │         │
│  │                                                     │         │
│  │ WEB OPERATIONS:                                    │         │
│  │   • SearchWeb: Search internet                     │         │
│  │   • FetchURL: Get webpage content                  │         │
│  │                                                     │         │
│  │ AGENT OPERATIONS:                                  │         │
│  │   • Task: Spawn subagent                           │         │
│  │   • SetTodoList: Manage todo list                  │         │
│  │   • SendDMail: Time travel                         │         │
│  └────────────────────────────────────────────────────┘         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 5: Tool Returns Result                                    │
│  ┌────────────────────────────────────────────────────┐         │
│  │ Tool can return:                                   │         │
│  │                                                     │         │
│  │ A. ToolSuccess:                                    │         │
│  │    • message: Detailed result text                 │         │
│  │    • brief: Short summary                          │         │
│  │    • artifacts: Additional data (optional)         │         │
│  │                                                     │         │
│  │ B. ToolError:                                      │         │
│  │    • message: Detailed error explanation           │         │
│  │    • brief: Short error summary                    │         │
│  │    • recoverable: Can agent retry?                 │         │
│  │                                                     │         │
│  │ C. ToolRejectedError:                              │         │
│  │    • Special: User rejected operation              │         │
│  │    • Triggers agent loop termination               │         │
│  └────────────────────────────────────────────────────┘         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 6: Convert to Tool Result Message                         │
│  ┌────────────────────────────────────────────────────┐         │
│  │ ToolResult → Message conversion:                   │         │
│  │                                                     │         │
│  │   Message(                                         │         │
│  │     role="tool",                                   │         │
│  │     tool_call_id="call_123",                       │         │
│  │     content="<tool result text>"                   │         │
│  │   )                                                │         │
│  │                                                     │         │
│  │ This message will be sent back to LLM              │         │
│  │ in the next step                                   │         │
│  └────────────────────────────────────────────────────┘         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 7: Append to Context                                      │
│  ┌────────────────────────────────────────────────────┐         │
│  │ Context growth (see Main Agent Loop, Step 6):      │         │
│  │   1. Append assistant message (with tool_calls)    │         │
│  │   2. Append tool result messages                   │         │
│  │   3. Update token count                            │         │
│  │                                                     │         │
│  │ Next LLM call will see:                            │         │
│  │   • Original tool call                             │         │
│  │   • Tool execution result                          │         │
│  │   • Can reason about outcome                       │         │
│  └────────────────────────────────────────────────────┘         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 8: LLM Processes Tool Results                             │
│  ┌────────────────────────────────────────────────────┐         │
│  │ Next LLM step receives tool results                │         │
│  │                                                     │         │
│  │ LLM can:                                           │         │
│  │   • Analyze the results                            │         │
│  │   • Make decisions based on outcome                │         │
│  │   • Call more tools if needed                      │         │
│  │   • Provide final answer to user                   │         │
│  │   • Handle errors and retry                        │         │
│  └────────────────────────────────────────────────────┘         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
                   ┌─────────────────────────┐
                   │  TOOL EXECUTION COMPLETE│
                   └─────────────────────────┘
```

**Parallel Tool Execution:**

```
LLM generates multiple tool_calls in single response:
┌───────────────────────────────────────┐
│ tool_call_1: ReadFile("a.py")         │
│ tool_call_2: ReadFile("b.py")         │
│ tool_call_3: ReadFile("c.py")         │
└───────────────────────────────────────┘
                 │
                 ▼
        Execute in parallel:
   ┌──────────┬──────────┬──────────┐
   │ Read a.py│ Read b.py│ Read c.py│
   └──────────┴──────────┴──────────┘
                 │
                 ▼
      Wait for all to complete
                 │
                 ▼
        Collect all results:
   ┌──────────┬──────────┬──────────┐
   │ Result 1 │ Result 2 │ Result 3 │
   └──────────┴──────────┴──────────┘
                 │
                 ▼
   Append all to context as tool messages
                 │
                 ▼
      LLM sees all 3 results in next step
```

**Tool Prompt Integration:**

Each tool has a description prompt (*.md file) that instructs the LLM how to use it:

```
Agent System Prompt
    │
    ├─ Core instructions (system.md)
    │
    └─ Tool descriptions (appended by kosong)
        ├─ ReadFile description (read.md)
        ├─ WriteFile description (write.md)
        ├─ Bash description (bash.md)
        └─ ... (all enabled tools)

Combined prompt sent to LLM
    │
    ▼
LLM understands when and how to use each tool
```

**Data Flow Summary:**

1. **LLM** → Generates tool_calls in response
2. **Toolset** → Looks up tool by name
3. **Tool** → Validates parameters
4. **Tool** → Executes function (async)
5. **Tool** → Returns ToolSuccess or ToolError
6. **System** → Converts to Message format
7. **Context** → Appends tool result messages
8. **LLM** → Receives results in next step

**Key Files:**
- `src/kimi_cli/soul/toolset.py`: Toolset implementation
- `src/kimi_cli/tools/`: All tool implementations
- `src/kimi_cli/tools/utils.py`: Tool utilities and base classes
- `src/kimi_cli/soul/kimisoul.py`: Tool execution coordination

---

## 6. Project Initialization Pipeline

**Purpose:** This pipeline sets up or refreshes the project context by exploring the codebase and creating an AGENTS.md file. This file provides essential project information to the agent, enabling better understanding of project structure, conventions, and requirements.

**Key Components:**
- Init Prompt (src/kimi_cli/prompts/init.md)
- Project Exploration (file reading, analysis)
- AGENTS.md file (project documentation for AI)

**Pipeline Flow:**

```
┌─────────────────────────────────────────────────────────────────┐
│  TRIGGER: User requests project initialization                  │
│  ┌────────────────────────────────────────────────────┐         │
│  │ Common commands:                                   │         │
│  │   • kimi init                                      │         │
│  │   • "Please explore this project"                  │         │
│  │   • "Update the AGENTS.md file"                    │         │
│  └────────────────────────────────────────────────────┘         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 1: Load Initialization Prompt                             │
│  ┌────────────────────────────────────────────────────┐         │
│  │ • Load from: src/kimi_cli/prompts/init.md         │         │
│  │ • Prompt defines expert role                       │         │
│  │ • Lists exploration requirements                   │         │
│  │ • Specifies output format (AGENTS.md)              │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  Prompt from: src/kimi_cli/prompts/init.md                      │
│  Role: "Software engineering expert with many years             │
│         of programming experience"                              │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 2: Analyze Project Structure                              │
│  ┌────────────────────────────────────────────────────┐         │
│  │ Agent explores:                                    │         │
│  │                                                     │         │
│  │ A. Configuration Files:                            │         │
│  │    • pyproject.toml (Python)                       │         │
│  │    • package.json (Node.js)                        │         │
│  │    • Cargo.toml (Rust)                             │         │
│  │    • pom.xml, build.gradle (Java)                  │         │
│  │    • go.mod (Go)                                   │         │
│  │                                                     │         │
│  │ B. Project Layout:                                 │         │
│  │    • Source directories (src/, lib/)               │         │
│  │    • Test directories (tests/, test/)              │         │
│  │    • Documentation (docs/, README.md)              │         │
│  │    • Build artifacts (.gitignore patterns)         │         │
│  │                                                     │         │
│  │ C. Key Files:                                      │         │
│  │    • README.md                                     │         │
│  │    • CONTRIBUTING.md                               │         │
│  │    • LICENSE                                       │         │
│  │    • Existing AGENTS.md (if present)               │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  Tools used: Glob, ReadFile, Grep                               │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 3: Understand Technology Stack                            │
│  ┌────────────────────────────────────────────────────┐         │
│  │ Identify:                                          │         │
│  │   • Programming language(s)                        │         │
│  │   • Frameworks and libraries                       │         │
│  │   • Build tools and task runners                   │         │
│  │   • Testing frameworks                             │         │
│  │   • Package manager                                │         │
│  │   • Runtime environment                            │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  Example findings:                                              │
│    • Language: Python 3.12+                                     │
│    • Framework: FastAPI, SQLAlchemy                             │
│    • Build: Hatch, pytest                                       │
│    • Package manager: uv                                        │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 4: Identify Build and Test Commands                       │
│  ┌────────────────────────────────────────────────────┐         │
│  │ Extract from:                                      │         │
│  │   • package.json scripts                           │         │
│  │   • Makefile targets                               │         │
│  │   • pyproject.toml scripts                         │         │
│  │   • README.md instructions                         │         │
│  │   • CI/CD config (.github/workflows/, .gitlab-ci)  │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  Categorize commands:                                           │
│    • Installation: npm install, pip install -e .                │
│    • Build: npm run build, make build                           │
│    • Test: pytest, npm test                                     │
│    • Lint: ruff check, eslint                                   │
│    • Format: black, prettier                                    │
│    • Run: npm start, python -m app                              │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 5: Discover Development Conventions                       │
│  ┌────────────────────────────────────────────────────┐         │
│  │ Analyze:                                           │         │
│  │   • Code style (linter configs)                    │         │
│  │   • Naming conventions (from code samples)         │         │
│  │   • Architecture patterns (MVC, microservices)     │         │
│  │   • Testing strategies (unit, integration, e2e)    │         │
│  │   • Git workflow (branch naming, PR templates)     │         │
│  │   • Documentation style                            │         │
│  └────────────────────────────────────────────────────┘         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 6: Compile AGENTS.md Content                              │
│  ┌────────────────────────────────────────────────────┐         │
│  │ Popular sections (from init.md):                   │         │
│  │                                                     │         │
│  │ # Project Overview                                 │         │
│  │   • Brief description                              │         │
│  │   • Main purpose and features                      │         │
│  │   • Architecture overview                          │         │
│  │                                                     │         │
│  │ # Build and Test Commands                          │         │
│  │   • Setup: installation commands                   │         │
│  │   • Build: compilation commands                    │         │
│  │   • Test: testing commands                         │         │
│  │   • Lint: linting/formatting commands              │         │
│  │                                                     │         │
│  │ # Code Style Guidelines                            │         │
│  │   • Language conventions                           │         │
│  │   • Formatting rules                               │         │
│  │   • Naming conventions                             │         │
│  │                                                     │         │
│  │ # Testing Instructions                             │         │
│  │   • Test structure and location                    │         │
│  │   • How to run tests                               │         │
│  │   • Coverage requirements                          │         │
│  │                                                     │         │
│  │ # Security Considerations                          │         │
│  │   • Sensitive files (secrets, configs)             │         │
│  │   • Security best practices for project            │         │
│  │   • Known vulnerabilities or concerns              │         │
│  └────────────────────────────────────────────────────┘         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 7: Write or Update AGENTS.md                              │
│  ┌────────────────────────────────────────────────────┐         │
│  │ • Check if AGENTS.md exists                        │         │
│  │ • If exists: Read and merge with new findings      │         │
│  │ • If not: Create new file                          │         │
│  │ • Write comprehensive documentation                │         │
│  │ • Use language from project's documentation        │         │
│  └────────────────────────────────────────────────────┘         │
│                                                                  │
│  Tool used: WriteFile                                           │
│  Location: {project_root}/AGENTS.md                             │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 8: AGENTS.md Integrated into Future Sessions              │
│  ┌────────────────────────────────────────────────────┐         │
│  │ On next agent session:                             │         │
│  │   • System prompt loads AGENTS.md                  │         │
│  │   • Content substituted into ${KIMI_AGENTS_MD}     │         │
│  │   • Agent has full project context                 │         │
│  │                                                     │         │
│  │ Agent can now:                                     │         │
│  │   • Understand project structure                   │         │
│  │   • Follow project conventions                     │         │
│  │   • Use correct build/test commands                │         │
│  │   • Respect security guidelines                    │         │
│  └────────────────────────────────────────────────────┘         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
                   ┌────────────────────────┐
                   │  INITIALIZATION COMPLETE│
                   └────────────────────────┘
```

**Example AGENTS.md Output:**

```markdown
# Project: Kimi CLI

## Overview
Kimi CLI is an interactive command-line AI assistant specializing in 
software engineering tasks. Built with Python 3.12+, it provides an 
agentic interface for code development, debugging, and project management.

## Technology Stack
- Language: Python 3.12+
- Framework: Custom agent framework (kosong)
- Build: Hatch
- Testing: pytest
- Package Manager: uv

## Build and Test Commands

### Setup
```bash
uv sync
```

### Testing
```bash
pytest tests/          # Run all tests
pytest -v             # Verbose output
pytest --cov          # With coverage
```

### Linting
```bash
ruff check src/       # Check linting
ruff format src/      # Format code
mypy src/             # Type checking
```

## Code Style Guidelines
- Follow PEP 8 conventions
- Use type hints for all functions
- Maximum line length: 100 characters
- Use async/await for I/O operations
- Document complex functions with docstrings

## Testing Instructions
- Tests located in `tests/` directory
- Use pytest fixtures for common setup
- Mock external dependencies
- Aim for >80% code coverage
- Run full test suite before committing

## Security Considerations
- Never commit `.env` files
- API keys stored in environment variables
- Sensitive configs in `.kimi/` directory
- Always validate user input in tools
- Sanitize file paths to prevent traversal attacks
```

**Data Flow Summary:**

1. **User** → Triggers initialization
2. **Init Prompt** → Loaded and sent to agent
3. **Agent** → Explores project with tools
4. **Agent** → Analyzes structure, tech stack, commands
5. **Agent** → Compiles AGENTS.md content
6. **Agent** → Writes AGENTS.md file
7. **System** → Loads AGENTS.md in future sessions
8. **Agent** → Has project context automatically

**Key Files:**
- `src/kimi_cli/prompts/init.md`: Initialization prompt
- `AGENTS.md`: Generated project documentation (in project root)
- `src/kimi_cli/soul/agent.py`: AGENTS.md loading (line 93)

---

## Summary

This documentation covers all major pipelines in the Kimi CLI agent system:

1. **Main Agent Execution Loop**: Core request/response cycle
2. **Subagent Spawning**: Parallel task execution with context isolation
3. **Context Compaction**: Intelligent context size reduction
4. **D-Mail Time Travel**: Context cleanup through checkpoint reverting
5. **Tool Execution**: Function calling and result handling
6. **Project Initialization**: Automated project documentation

**Pipeline Interactions:**

```
User Request
    │
    ▼
Main Agent Loop ─────────────┐
    │                        │
    ├─> Context Check        │
    │   └─> [Pipeline #3]    │  Automatic
    │       Compaction        │  triggers
    │                         │
    ├─> Execute Step          │
    │   │                     │
    │   ├─> Tool Calls        │
    │   │   └─> [Pipeline #5] │
    │   │       Tool Execution│
    │   │       │              │
    │   │       ├─> Task Tool  │
    │   │       │   └─> [Pipeline #2]
    │   │       │       Subagent
    │   │       │
    │   │       └─> SendDMail
    │   │           └─> [Pipeline #4]
    │   │               Time Travel
    │   │
    │   └─> Grow Context
    │       └─> Next iteration
    │
    └─> Return to User
```

**Key Design Principles:**

1. **Context Isolation**: Subagents don't pollute main context
2. **Token Economy**: Compaction and D-Mail reduce token usage
3. **Parallel Execution**: Multiple tools/subagents run concurrently
4. **Error Recovery**: Retry logic, checkpoints, fallback strategies
5. **User Transparency**: Wire events keep UI informed
6. **Tool Extensibility**: Easy to add new tools
7. **Project Awareness**: AGENTS.md provides custom context

**Total Pipelines Documented: 6**

All pipelines work together to create a powerful, efficient, and user-friendly AI coding assistant.
