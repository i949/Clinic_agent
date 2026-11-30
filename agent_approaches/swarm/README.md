# Swarm Approach

## Use case

A clinic staff request is handled by a small set of specialist agents that can hand work to one another. The staff member still interacts with one assistant, while appointment and finance tasks have separate instructions and tool access.

## Proposed agents

| Agent | Responsibility | Tools |
|---|---|---|
| **Clinic coordinator** | Understands the request, routes it, and combines the result | No direct data-write tools |
| **Appointment specialist** | Checks availability and manages bookings/rescheduling | `check_calendar_availability`, `book_or_reschedule_appointment` |
| **Finance specialist** | Looks up billing and prepares explicit daily reports | `query_database`, `generate_financial_report` |

## Handoff flow

```text
Staff request
      │
      ▼
Clinic coordinator
  ┌───┴───────────┐
  ▼               ▼
Appointment       Finance
specialist        specialist
  │               │
  └───── result ──┘
          │
          ▼
Coordinator replies with verified result
```

An appointment request goes to the appointment specialist. A billing question or explicitly requested daily report goes to the finance specialist. A request combining both may involve both specialists, with the coordinator combining only their verified outputs.

## Rules shared by every agent

- The appointment specialist must check the exact slot before booking or rescheduling.
- The booking tool must continue to enforce the check and prevent conflicting writes; an LLM handoff alone is not a safety control.
- The finance specialist's database lookup remains read-only.
- The report tool is available only for explicit daily-summary or reconciliation requests.
- Agents return only the minimum patient information needed and do not answer clinical questions.
- Tool errors and empty results must be passed to the coordinator without inventing a result.

## Strengths

- Appointment and finance instructions stay focused.
- Tool access can be limited to each specialist's responsibility.
- The design can grow by adding another specialist, such as a clinic-policy agent, if that need is approved later.

## Tradeoffs

- More prompts, handoffs, and shared state make the system harder to debug.
- Handoffs can add latency and may lose important request details unless state is passed carefully.
- Authorization and tool-level validation are still required for every specialist.
- The current small demo may not need this extra coordination.

## LlamaIndex implementation direction

Implement this as a multi-agent `AgentWorkflow` with a coordinator as the root agent and explicit handoff permissions to the appointment and finance specialists. Keep the existing booking and report guards in the underlying tool layer. Add the swarm as a separate entry point so it can be compared with the current single-agent demo without changing its behavior.

**Status:** design proposal only; the runnable swarm implementation has not been added yet.

