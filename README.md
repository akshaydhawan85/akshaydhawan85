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
    E["Evals in CI"] -.->|test behaviour| A
    A -.->|OpenTelemetry| O["Traces<br/>one per request, every hop"]
    O -.->|thumbs-down become eval cases| E
```

Every hop carries the user's own identity, exchanged for a token scoped to that hop, so a tool acts with the user's rights, never the agent's.

## Concepts, and where to see them in code

| Concept | What it means in practice | Where it is |
|---|---|---|
| Guarded agent loop | Step, time and token budgets, human approval for risky tools, loop detection, checkpoint and resume | [agent-harness](https://github.com/akshaydhawan85/agent-harness) |
| Tool access through MCP | A gateway authenticates the caller, applies allow/deny rules, pins tool definitions so a changed tool is refused, validates arguments, rate-limits and logs every call | [mcp-gateway](https://github.com/akshaydhawan85/mcp-gateway) |
| Agent-to-agent delegation (A2A) | A concierge agent hands refunds to a specialist agent over A2A instead of doing everything in one prompt | [governed-agent-platform](https://github.com/akshaydhawan85/governed-agent-platform) |
| Identity on every hop | OAuth 2.0 token exchange (RFC 8693): each service receives a token for itself that still names the signed-in user | [ADR 0002](https://github.com/akshaydhawan85/governed-agent-platform/blob/main/docs/adr/0002-identity-propagation-token-exchange.md) |
| Policy outside the model | Refund limits and regions are checked by a policy service and by the tool itself; if the policy service is down, the call is refused | [ADR 0003](https://github.com/akshaydhawan85/governed-agent-platform/blob/main/docs/adr/0003-policy-outside-the-agent.md) |
| Behaviour evals | Scenarios score what the agent did (which tools, which arguments, whether it resisted prompt injection and stayed within limits) and run in CI | [platform evals](https://github.com/akshaydhawan85/governed-agent-platform/tree/main/evals), [eval harness](https://github.com/akshaydhawan85/enterprise-ai-agent-templates/tree/main/evals) |
| Observability and feedback | One OpenTelemetry trace per request across agents, gateway, tools and policy, using the GenAI span conventions. Spans record who acted and what was decided, never what was said. A thumbs-down becomes a draft eval case | [ADR 0004](https://github.com/akshaydhawan85/governed-agent-platform/blob/main/docs/adr/0004-one-trace-per-request.md) |
| Permission-aware retrieval | A search runs with the signed-in user's rights. Documents they may not read are removed before ranking, so they never reach the model, never change the results, and a search never confirms they exist | [Can the bot show me documents I'm not allowed to see?](https://github.com/akshaydhawan85/governed-agent-platform/blob/main/docs/permission-aware-rag.md) |
| Retrieval with citations | Keyword (BM25) and hybrid search over code, documents, tables and images; every answer cites its file and line or source | [repo-ai-assistant](https://github.com/akshaydhawan85/repo-ai-assistant), [multimodal-rag](https://github.com/akshaydhawan85/multimodal-rag) |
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

## Open-source work

Tested reference projects. The first runs on production components (agentgateway, Amazon Bedrock AgentCore); the rest are small and mostly dependency-free. Every project runs its tests in CI on every push.

| Project | What it shows |
|---|---|
| [governed-agent-platform](https://github.com/akshaydhawan85/governed-agent-platform) | Two agents on MCP and A2A behind agentgateway or Amazon Bedrock AgentCore, with the user's identity exchanged on every hop (OAuth token exchange), policy outside the model, permission-aware document search, OpenTelemetry tracing across every hop, and evals for prompt injection and least privilege |
| [ai-assistant-platform](https://github.com/akshaydhawan85/ai-assistant-platform) | The four projects below wired together end to end, with an architecture and threat model |
| [agent-harness](https://github.com/akshaydhawan85/agent-harness) | A guarded tool-calling agent loop: budgets, approvals, loop detection, injection flagging, evals |
| [mcp-gateway](https://github.com/akshaydhawan85/mcp-gateway) | A policy gateway for MCP tools: auth, allow/deny, tool pinning, validation, rate limits, audit |
| [repo-ai-assistant](https://github.com/akshaydhawan85/repo-ai-assistant) | Ask questions about a codebase and get answers cited to file and line |
| [multimodal-rag](https://github.com/akshaydhawan85/multimodal-rag) | Cited search over text, tables and images with hybrid retrieval |
| [enterprise-ai-agent-templates](https://github.com/akshaydhawan85/enterprise-ai-agent-templates) | A few example agents, reusable templates, a model gateway and an eval harness |

## Connect

[LinkedIn](https://www.linkedin.com/in/adhawanla)
