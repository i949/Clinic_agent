# Single-Agent Approach

## Use case

One clinic assistant handles a staff request from start to finish. It decides whether a tool is needed, asks for missing details, calls the relevant clinic tool, and reports the verified result.

## Agent and tools

The LlamaIndex `AgentWorkflow` receives the system prompt and all four tools:

- `check_calendar_availability`
- `book_or_reschedule_appointment`
- `query_database`
- `generate_financial_report`

## Request flow

```text
Staff request → single agent → required tool(s) → verified result → staff response
```

For a booking, the agent checks availability first. The booking tool requires a successful check for the same slot and rechecks for conflicts before writing. Billing lookup is read-only. Daily report generation is gated on an explicit daily-summary or reconciliation request.

## Strengths

- Simple to understand, run, and debug.
- The staff member has one conversational entry point.
- Safety rules and tool definitions are in one place.
- Appropriate for the current four-tool demo.

## Tradeoffs

- One agent prompt must cover both scheduling and finance.
- As tools and rules grow, the agent may have a harder time selecting the right tool.
- Instructions and conversation context are shared across all tasks.

## Implementation

This is the current runnable approach in [`clinic_agent.py`](../../clinic_agent.py). It uses LlamaIndex `AgentWorkflow.from_tools_or_functions` with the four typed clinic functions.

