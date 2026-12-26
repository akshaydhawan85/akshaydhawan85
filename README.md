# Akshay Dhawan

Engineering leader focused on AI platforms, agents and enterprise AI tooling.

I work on what decides whether an AI agent can go to production in a regulated company: whose identity it acts with, which tools it may call, where the rules are enforced, and how its behaviour is tested before release. The projects below are small, tested reference implementations of those ideas.

## The architecture these projects implement

```mermaid
flowchart LR
    U["User<br/>signed in through the IdP"] --> A["Agent<br/>loop with budgets and approvals"]
    A -->|A2A| S["Specialist agent"]
    A -->|MCP| G["Gateway<br/>auth, allow/deny, rate limits, audit"]
    S -->|MCP| G
    G --> T["Tool servers"]
    T --> P["Policy service<br/>limits the model cannot override"]
    A --> M["Model gateway<br/>Bedrock, Anthropic, OpenAI-compatible"]
    A --> R["Retrieval<br/>only what the user may read, cited"]
    E["Eval gate in CI<br/>a change ships only if it passes"] -.->|test behaviour| A
    A -.->|OpenTelemetry| O["Traces<br/>one per request, every hop"]
    O -.->|thumbs-down become eval cases| E
```

Every hop carries the user's own identity, exchanged for a token scoped to that hop, so a tool acts with the user's rights, never the agent's.

## Concepts, and where to see them in code

| Concept | What it means in practice | Where it is |
|---|---|---|
| Guarded agent loop | Step, time and token budgets, human approval for risky tools, loop detection, checkpoint and resume | [agent-harness](https://github.com/akshaydhawan85/agent-harness) |
| Tool access through MCP | A gateway authenticates the caller, applies allow/deny rules, pins tool definitions so a changed tool is refused, validates arguments, rate-limits and logs every call | [mcp-gateway](https://github.com/akshaydhawan85/mcp-gateway) |
| Agent-to-agent delegation (A2A 1.0) | The concierge discovers specialists with the user's own token, so an agent the user may not see never becomes a tool. Delegation is limited in depth, count and time, and running tasks are cancelled on timeout or disconnect | [verified delegation](https://github.com/akshaydhawan85/governed-agent-platform/blob/main/docs/multi-agent.md) |
| Answers checked against tool results | A specialist's fact counts only if the tool it cites succeeded and the value appears in that result; otherwise confidence drops. This is checked in code, not by the model | [verified delegation](https://github.com/akshaydhawan85/governed-agent-platform/blob/main/docs/multi-agent.md) |
| Identity on every hop | OAuth 2.0 token exchange (RFC 8693): each service receives a token for itself that still names the signed-in user | [ADR 0002](https://github.com/akshaydhawan85/governed-agent-platform/blob/main/docs/adr/0002-identity-propagation-token-exchange.md) |
| Who acted for whom | Each token carries the full delegation chain (user → concierge → specialist), and every tool call passes five authorization layers that can only narrow: channel, consent, the agent's frozen scope, tool policy, data rows | [identity and authorization](https://github.com/akshaydhawan85/governed-agent-platform/blob/main/docs/identity-and-authz.md) |
| Policy outside the model | Refund limits and regions are checked by a policy service and by the tool itself; if the policy service is down, the call is refused | [ADR 0003](https://github.com/akshaydhawan85/governed-agent-platform/blob/main/docs/adr/0003-policy-outside-the-agent.md) |
| Behaviour evals | Scenarios score what the agent did (which tools, which arguments, whether it resisted prompt injection and stayed within limits) and run in CI | [platform evals](https://github.com/akshaydhawan85/governed-agent-platform/tree/main/evals), [eval harness](https://github.com/akshaydhawan85/enterprise-ai-agent-templates/tree/main/evals) |
| Eval-gated releases | Prompt, model and guardrail changes ship only if the gate passes. Critical cases must pass every trial, the LLM judge is trusted only when it agrees with labelled answers, fairness is tested on paired cases, and a fallback model needs a passing parity record. Mutation tests prove each check can fail | [eval gate](https://github.com/akshaydhawan85/governed-agent-platform/blob/main/docs/evals.md) |
| Guardrails and model resilience | Guards on input, tool results and output (confidential-text leaks, other customers' data, planted canaries); a circuit breaker and per-tenant token budget on every model call | [guardrails](https://github.com/akshaydhawan85/governed-agent-platform/blob/main/docs/guardrails.md) |
| Privacy by design | Consent by purpose, data export and erasure requests, and an audit trail that keeps no conversation content | [privacy](https://github.com/akshaydhawan85/governed-agent-platform/blob/main/docs/privacy.md) |
| Observability and feedback | One OpenTelemetry trace per request across agents, gateway, tools and policy, using the GenAI span conventions. Spans record who acted and what was decided, never what was said. A thumbs-down becomes a draft eval case | [ADR 0004](https://github.com/akshaydhawan85/governed-agent-platform/blob/main/docs/adr/0004-one-trace-per-request.md) |
| Permission-aware retrieval | A search runs with the signed-in user's rights. Documents they may not read are removed before ranking, so they never reach the model, never change the results, and a search never confirms they exist | [Can the bot show me documents I'm not allowed to see?](https://github.com/akshaydhawan85/governed-agent-platform/blob/main/docs/permission-aware-rag.md) |
| Retrieval with citations | Keyword (BM25) and hybrid search over code, documents, tables and images; every answer cites its file and line or source | [repo-ai-assistant](https://github.com/akshaydhawan85/repo-ai-assistant), [multimodal-rag](https://github.com/akshaydhawan85/multimodal-rag) |
| Signing in AI clients as the user | An OAuth 2.1 server and MCP gateway: Claude, ChatGPT and IDE agents connect to internal MCP servers with the user's identity (PKCE, dynamic client registration, resource indicators). Tools are filtered per user, and the user's real IdP tokens never leave the gateway | [mcp-oauth-gateway](https://github.com/akshaydhawan85/mcp-oauth-gateway) |
| Embedding an agent in an existing product | A drop-in chat component and server. Replies stream over a numbered event log, so they survive dropped connections, restarts and several replicas. The agent acts on the page only within an allowlist the host sets, checked live, and a submit waits for the user | [embedded-agent-kit](https://github.com/akshaydhawan85/embedded-agent-kit) |
| Interactive apps inside the chat | MCP Apps: a tool returns a view that renders in the chat client, runs a background job and hands out signed, single-use download links tied to the user | [mcp-app template](https://github.com/akshaydhawan85/enterprise-ai-agent-templates/tree/main/templates/mcp-app) |
| Rolling out coding agents safely | A Claude Code plugin marketplace: a guard hook that parses shell commands and blocks force pushes, secret reads and `curl \| bash`; engineering standards with rule IDs; role agents matched to model tiers | [agentic-sdlc-kit](https://github.com/akshaydhawan85/agentic-sdlc-kit) |
| Provider-neutral models | One model interface; switch between Amazon Bedrock, Anthropic and OpenAI-compatible APIs with a setting | [model-gateway](https://github.com/akshaydhawan85/enterprise-ai-agent-templates/tree/main/templates/model-gateway) |
| Threat modelling | Each threat mapped to the control that handles it, with known gaps written down | [threat model](https://github.com/akshaydhawan85/governed-agent-platform/blob/main/docs/threat-model.md) |

## How I evaluate an agent framework before a team adopts it

I put frameworks and managed services (for example Strands Agents, CrewAI, agentgateway and Amazon Bedrock AgentCore) through the same questions:

1. **Whose identity reaches the tool?** If tools see only the agent's service account, every user gets the agent's rights.
2. **Where are the rules enforced?** A rule that lives only in the prompt can be removed by a prompt injection. It belongs in the gateway, the tool or a policy service.
3. **Can I test behaviour in CI without a live model?** I want scripted-model runs and evals that check tool calls, not just the final text.
4. **What does it lock in?** Open protocols (MCP, A2A, OAuth) keep agents portable. [ADR 0001](https://github.com/akshaydhawan85/governed-agent-platform/blob/main/docs/adr/0001-agentgateway-and-agentcore.md) runs the same agents on agentgateway and on AgentCore and writes down where the two differ.
5. **What do I see when it goes wrong?** One trace across every agent and tool, and an audit record per decision that links to it, without copying customer conversations into the traces.
6. **What stops a runaway agent?** Budgets, loop detection and human approval for consequential actions.
7. **How does it fail?** When a dependency is down, it should refuse, not allow.
8. **How do prompt and model changes ship?** Like code: behind an eval gate with a baseline, so a regression blocks the release.
9. **Can I check an answer against what the tools returned?** If the framework can't tie each fact to a tool result, a confident wrong answer looks the same as a right one.

## Open-source work

Tested reference projects. Every project runs its tests in CI on every push.

**Production patterns (start here)**

| Project | What it shows |
|---|---|
| [governed-agent-platform](https://github.com/akshaydhawan85/governed-agent-platform) | Agents on MCP and A2A 1.0 behind agentgateway or Amazon Bedrock AgentCore: the user's identity and delegation chain on every hop, five narrowing authorization layers, answers checked against tool results, guardrails, consent and erasure, permission-aware search, one trace per request, and eval-gated releases. Python, 356 tests |
| [mcp-oauth-gateway](https://github.com/akshaydhawan85/mcp-oauth-gateway) | OAuth 2.1 authorization server and MCP gateway: AI clients reach internal MCP servers as the signed-in user, even when the company IdP lacks dynamic client registration. Refresh rotation with reuse detection, sealed upstream tokens, per-user tool filtering, token exchange. TypeScript, 132 tests including an end-to-end run with the official MCP SDK client |
| [embedded-agent-kit](https://github.com/akshaydhawan85/embedded-agent-kit) | A `<agent-chat>` web component and server for putting an agent inside an existing product: a versioned streaming protocol, resumable turns across replicas, fencing and idempotency, and page actions checked against a host allowlist. TypeScript, React, Redis, 155 tests plus a browser smoke test |
| [agentic-sdlc-kit](https://github.com/akshaydhawan85/agentic-sdlc-kit) | Claude Code plugins for rolling coding agents out to a team: a shell-parsing guard hook (376 tests), 44 engineering standards with rule IDs, 7 role agents on model tiers, and the same rules exported for Cursor and Codex |

**Building blocks**

| Project | What it shows |
|---|---|
| [mcp-gateway](https://github.com/akshaydhawan85/mcp-gateway) | A policy gateway for MCP tools: auth, allow/deny, tool pinning, validation, rate limits, audit |
| [agent-harness](https://github.com/akshaydhawan85/agent-harness) | A guarded tool-calling agent loop: budgets, approvals, loop detection, injection flagging, evals |
| [enterprise-ai-agent-templates](https://github.com/akshaydhawan85/enterprise-ai-agent-templates) | Example agents, reusable templates (A2A agent, MCP server, MCP App, model gateway), and an eval harness |
| [ai-assistant-platform](https://github.com/akshaydhawan85/ai-assistant-platform) | The harness, gateway and search projects wired together end to end, with an architecture and threat model |
| [repo-ai-assistant](https://github.com/akshaydhawan85/repo-ai-assistant) | Ask questions about a codebase and get answers cited to file and line |
| [multimodal-rag](https://github.com/akshaydhawan85/multimodal-rag) | Cited search over text, tables and images with hybrid retrieval |

## Connect

[LinkedIn](https://www.linkedin.com/in/adhawanla)
