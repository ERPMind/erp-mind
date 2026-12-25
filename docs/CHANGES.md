# Contract changes, v0.1.0 to v0.2.0 (awaiting owner approval)

openapi.yaml is unchanged.

| # | File | Change | Who must approve | Approved (name, date) |
|---|---|---|---|---|
| 1 | mcp-tools.yaml | `session_id` added to the call context | Backend, AI | |
| 2 | mcp-tools.yaml | New tools: detect_rapid_repeats, detect_off_hours_atm_bursts, detect_large_transfers (default thresholds are proposals) | Backend, Risk Agent, anomaly generator | |
| 3 | mcp-tools.yaml | Proposed mapping of tool errors to public error codes | Backend, AI | |
| 4 | ai-internal.yaml | AgentResult now requires `intents` and `not_found` | AI, Backend | |
| 5 | ai-internal.yaml | History may include `system_event` messages | Backend, AI | |
| 6 | agent-contracts.yaml | New: common agent input and result, graph nodes, edges and rules | AI team | |

Still to confirm: is one SQL result per answer enough for mixed questions?
