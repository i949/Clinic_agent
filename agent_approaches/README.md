# Clinic Agent Architecture Approaches

This folder compares two ways to build the same clinic administration use case with LlamaIndex. Here, “swarm” means the multi-agent handoff pattern in the supplied LlamaIndex notebook, not a separate agent framework. Both approaches use the original task's model/provider selection and the same four clinic tools. They differ in how the agent responsibilities are organized.

## The shared use case

Help authorized clinic staff:

- Check a doctor's appointment availability.
- Book or reschedule an appointment after checking availability.
- Retrieve limited billing information through a read-only query.
- Generate a daily financial summary only when explicitly requested.

The demo uses fictional data. Neither architecture is intended to provide medical advice or connect to real clinic systems without a separate security and privacy review.

## Approaches

| Approach | Organization | Best fit |
|---|---|---|
| [Single agent](single_agent/README.md) | One agent selects from all four tools | The current small demo and straightforward staff requests |
| [Swarm](swarm/README.md) | A coordinator hands work to appointment or finance specialists | A larger workflow where scheduling and billing need separate instructions, context, or ownership |

## Current implementation status

The runnable [`clinic_agent.py`](../clinic_agent.py) is the single-agent version. The swarm document is the proposed second architecture; it preserves the same use case and safety rules while dividing tool ownership among agents. This comparison keeps both designs reviewable before changing the runnable agent.

