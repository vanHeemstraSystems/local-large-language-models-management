---
title: "Cortecs — European Cloud Inference Gateway for Local LLMs Management"
description: "Evaluate Cortecs as an optional European cloud inference gateway alongside local Qwen and subscription-based Kimi through OpenCode Go."
type: memo
status: proposed
date: 2026-11-18
version: 1.0.0
project: Local Large Language Models Management
scope:
  - local-llms
  - hybrid-inference
  - model-routing
  - cloud-inference
  - opencode
  - cortecs
tags:
  - local-llms
  - cortecs
  - qwen
  - kimi
  - opencode
  - mlx
  - european-cloud
  - gdpr
  - inference-gateway
  - cost-optimization
  - observability
  - bricks
  - capsules
  - assemblies
---

# Memo 20: Cortecs as a European Cloud Inference Gateway

## 1. Executive Summary

This memo proposes evaluating [Cortecs](https://cortecs.ai/) as an optional European cloud inference gateway for Local Large Language Models (LLMs) Management.

Our existing strategy combines:

1. Local inference using Qwen on Apple Silicon.
2. Cloud inference through Kimi using an OpenCode Go subscription.
3. Human review for sensitive or complex changes.

Cortecs introduces a potential fourth capability: policy-controlled access to multiple cloud inference providers through a unified API.

**Recommendation: adopt Cortecs experimentally as an additional inference provider, without replacing Qwen or OpenCode Go.**

Cortecs should remain behind our own model-routing abstraction, preserving our local-first strategy, cost controls and provider independence.

## 2. Context

### 2.1 Existing Environment

| Component | Current configuration |
|---|---|
| Hardware | Mac mini M4 Pro, 24 GB unified memory |
| Local model | Qwen3-Coder-30B-A3B-Instruct, 4-bit |
| Local serving | MLXServe / MLX |
| Context configuration | 8192 tokens |
| Generation configuration | 1024 maximum output tokens |
| KV cache | 4-bit quantization |
| Coding agent | OpenCode |
| Cloud strategy | OpenCode Go with Kimi |
| Development environment | Warp |
| Primary objective | Reliable, cost-efficient local-first coding |

The project has previously encountered timeouts and tool-call interoperability issues when using local models for agentic coding.

These issues should be investigated independently of the introduction of additional cloud providers.

### 2.2 Strategic Requirements

Our inference architecture should:

- Prefer local inference when practical.
- Minimize recurring cloud inference costs.
- Preserve subscription-based inference where economically advantageous.
- Support provider independence.
- Avoid exposing sensitive code without authorization.
- Detect and classify inference failures.
- Support controlled fallback.
- Measure latency, reliability and cost.
- Remain compatible with OpenCode and OpenAI-style APIs.

## 3. What Is Cortecs?

Cortecs describes itself as Europe's LLM Router.

It provides a unified gateway to cloud-hosted AI models across multiple providers.

Its published capabilities include:

- OpenAI-compatible and Anthropic-compatible interfaces.
- Integration with OpenCode.
- Policy-based provider selection.
- Routing based on cost and performance.
- Automatic provider fallback.
- Spend monitoring and budgets.
- European provider selection.
- Multimodal inference support.
- Access to a broad catalog of models.

Cortecs is primarily a cloud inference gateway, not a local model-serving engine.

It does not automatically manage our MLXServe installation, local model lifecycle or Mac mini hardware.

References: [1], [2], [3].

## 4. Proposed Architecture

### 4.1 Architectural Principle

**Our own routing layer must remain authoritative.**

Cortecs is a provider adapter, not the central architectural dependency.

The proposed architecture is:

```text
                Warp / OpenCode / Agents
                          |
                          v
               Local LLMs Management
                          |
                          v
                    Model Router
                          |
             +------------+------------+
             |            |            |
             v            v            v
       Local Qwen     OpenCode Go    Cortecs
        MLXServe         Kimi        Gateway
             |            |            |
             v            v            v
       Mac mini M4    Subscription   EU Cloud
```

The router selects an inference path according to:

1. Data sensitivity.
2. Task complexity.
3. Model capability.
4. Context requirements.
5. Tool-call compatibility.
6. Expected latency.
7. Cost and remaining budget.
8. Provider availability.
9. Explicit user preferences.

### 4.2 Important Integration Constraint

OpenCode supports selecting different model providers.

However, automatic per-request fallback between local Qwen, OpenCode Go and Cortecs is not guaranteed by configuring these providers alone.

Such behavior requires a compatible orchestration layer or custom router.

In particular, an OpenCode Go subscription must not be treated as a generic API endpoint that can automatically be proxied through arbitrary software.

Subscription access, authentication and routing must respect OpenCode's supported interfaces and terms.

The initial proof of concept should therefore use manual provider selection before implementing automatic routing.

## 5. Cortecs in the Open Engineering Ontology

The integration should follow the Open Engineering composition model:

**Bricks → Capsules → Assemblies → Software Product**

### 5.1 Bricks

Candidate reusable bricks:

| Brick | Responsibility |
|---|---|
| Model Endpoint | Identifies a model and provider |
| Provider Configuration | Defines API endpoint and capabilities |
| Credential Reference | References securely stored credentials |
| Routing Policy | Defines provider-selection rules |
| Privacy Classification | Identifies permitted data destinations |
| Cost Budget | Defines maximum allowed spending |
| Timeout Policy | Defines request deadlines |
| Retry Policy | Defines safe retry behavior |
| Health Check | Evaluates endpoint availability |
| Inference Metric | Records latency, tokens and cost |
| Tool Compatibility | Defines supported tool-call behavior |

These are logical definitions, not necessarily separate repositories.

### 5.2 Capsules

#### Local Inference Capsule

Provides access to Qwen through MLXServe.

Responsibilities:

- Local endpoint configuration.
- Model availability checks.
- Context-limit validation.
- Local inference telemetry.
- Timeout classification.

#### Cloud Inference Capsule

Provides a generic interface to cloud-hosted models.

Responsibilities:

- Provider authentication.
- Request normalization.
- Response normalization.
- Error classification.
- Streaming compatibility.

#### Model Routing Capsule

Selects the inference destination.

Responsibilities:

- Evaluate routing policies.
- Apply privacy constraints.
- Enforce cost limits.
- Select a compatible provider.
- Initiate authorized fallback.

#### Inference Observability Capsule

Measures inference behavior.

Responsibilities:

- First-token latency.
- Total completion latency.
- Tokens per second.
- Request success rate.
- Tool-call success rate.
- Estimated and actual cost.
- Timeout and retry frequency.

#### Cortecs Provider Capsule

Implements the Cortecs-specific provider adapter.

Responsibilities:

- Cortecs API configuration.
- Model catalog discovery.
- Provider-policy configuration.
- Budget integration.
- API compatibility validation.

### 5.3 Assembly

Proposed assembly:

`Hybrid LLM Inference`

It composes:

- Local Inference Capsule.
- Cloud Inference Capsule.
- Model Routing Capsule.
- Inference Observability Capsule.
- Cortecs Provider Capsule.

The assembly must function without Cortecs being available.

### 5.4 Software Product

The resulting assembly contributes to:

**Local Large Language Models Management**

The product remains responsible for user-facing configuration, operational workflows, security policies and acceptance criteria.

## 6. Model Routing Strategy

### 6.1 Proposed Routing Matrix

| Workload | Preferred path | Alternative |
|---|---|---|
| Documentation | Local Qwen | Authorized cloud |
| Boilerplate | Local Qwen | OpenCode Go |
| Small code changes | Local Qwen | OpenCode Go |
| Complex refactoring | OpenCode Go | Cortecs |
| Long-context analysis | Compatible cloud model | Another approved provider |
| Local model timeout | Diagnose first | Authorized fallback |
| EU provider requirement | Approved Cortecs route | No fallback if policy fails |
| Strictly local data | Local Qwen | No cloud fallback |
| Cloud provider outage | Another permitted provider | Fail closed |

This matrix is a proposed policy, not an implemented routing feature.

### 6.2 Routing Order

The router should apply constraints in this order:

1. Reject prohibited data destinations.
2. Identify models supporting required capabilities.
3. Exclude unavailable or unhealthy endpoints.
4. Exclude routes exceeding budget.
5. Rank remaining candidates by task suitability.
6. Prefer local inference when practical.
7. Apply latency and cost preferences.
8. Record the routing decision.

Privacy restrictions must never be relaxed merely because a cheaper or faster provider is available.

### 6.3 Fallback Policy

Fallback must be explicit and bounded.

A timeout does not necessarily indicate that a model is unsuitable.

Potential causes include:

- Model loading.
- Prompt processing.
- Context-window overflow.
- Slow generation.
- Memory pressure.
- Streaming incompatibility.
- Tool-call serialization errors.
- Agent-side timeout settings.

Before falling back, classify the failure.

Avoid automatic retries for operations that may have produced side effects.

A failed agent task involving file modifications or external tools must not be replayed without checking its execution state.

## 7. OpenCode Integration

Cortecs documents an OpenCode integration.

Reference: [4].

### 7.1 Initial Setup

The documented authentication flow begins with:

```bash
opencode auth login
```

Select Cortecs, if available in the installed OpenCode version, and enter the Cortecs API key.

Start OpenCode:

```bash
opencode
```

Within OpenCode, use:

```text
/models
```

Select an available Cortecs model.

The precise model identifiers should be obtained from the current Cortecs catalog rather than hardcoded from marketing examples.

If Cortecs is not available as a built-in provider, follow its current documentation for configuring a custom provider.

### 7.2 Existing Provider Preservation

Do not overwrite the existing:

- Local Qwen configuration.
- MLXServe scripts.
- OpenCode Go authentication.
- Kimi model selection.
- Working OpenCode configuration.

Cortecs must be added as an independently selectable provider.

### 7.3 API Connectivity Test

Cortecs documents an OpenAI-compatible interface.

The following illustrates a connectivity test, subject to verification of the current API base URL and authentication requirements.

```bash
curl https://api.cortecs.ai/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $CORTECS_API_KEY" \
  -d '{
    "model": "<VERIFIED_MODEL_ID>",
    "messages": [
      {
        "role": "user",
        "content": "Reply with OK."
      }
    ],
    "max_tokens": 32
  }'
```

Replace `<VERIFIED_MODEL_ID>` with a model ID verified against the current catalog.

Never commit API keys to Git.

Reference: [1].

## 8. Cost Management

### 8.1 Commercial Model

Cortecs advertises usage-based pricing with a 5% service fee.

The exact billing treatment, applicable model prices and any additional charges should be confirmed before committing funds.

References: [1], [5].

### 8.2 Existing Economic Preference

Our project previously favored subscription-based cloud inference over unrestricted pay-per-token consumption.

This preference remains unchanged.

Cortecs should be used only where its additional flexibility or capabilities justify the cost.

### 8.3 Proposed Budget Policy

Initial experimental controls:

| Control | Proposed setting |
|---|---|
| Initial spending allowance | €10 |
| Automatic top-up | Disabled |
| Project budget | €10 maximum |
| Request cost estimation | Enabled where possible |
| Usage logging | Enabled |
| Budget alerts | Enabled |
| Automatic paid fallback | Disabled initially |

These are proposed proof-of-concept limits, not Cortecs default settings.

### 8.4 Cost Evaluation

For each test, record:

- Input tokens.
- Output tokens.
- Upstream model price.
- Cortecs service fee.
- Total request cost.
- Number of successful tasks.
- Cost per successful task.

Compare cost per completed coding task rather than token price alone.

Local inference should also be evaluated using elapsed time, electricity consumption and developer productivity.

## 9. Privacy, Security and Compliance

Cortecs markets European provider selection and GDPR-oriented processing capabilities.

These are useful capabilities but should not be interpreted as independently verified guarantees for every possible model and provider configuration.

References: [1], [6].

Before processing sensitive information:

1. Review the Data Processing Agreement.
2. Identify the selected upstream provider.
3. Verify the processing region.
4. Verify retention and training policies.
5. Review subprocessors and international transfers.
6. Confirm authentication and key management.
7. Determine whether prompt or metadata logging is enabled.
8. Confirm applicable contractual restrictions.
9. Test provider allowlists and deny rules.

For source code belonging to employers or clients, obtain the necessary authorization before sending it to external inference providers.

**Strictly local workloads must never fall back to Cortecs automatically.**

## 10. Proof of Concept

### Phase 1 — Discovery

- Review current Cortecs documentation.
- Inspect available coding models.
- Confirm model identifiers.
- Confirm pricing and billing.
- Review security documentation.
- Verify OpenCode integration requirements.

Deliverable:

`CORTECS_DISCOVERY.md`

### Phase 2 — Isolated Integration

- Create a Cortecs account.
- Configure a restricted API key.
- Disable automatic top-ups.
- Set the experimental budget.
- Add Cortecs to OpenCode.
- Verify that local Qwen remains functional.
- Verify that OpenCode Go remains functional.

Deliverable:

`CORTECS_INTEGRATION.md`

### Phase 3 — Compatibility Testing

Test the following:

1. Basic completion.
2. Streaming completion.
3. Tool invocation.
4. Tool-call identifier handling.
5. File inspection.
6. Small code modification.
7. Multi-step coding task.
8. Long-context request.
9. Timeout behavior.
10. Provider failure.

Use the same task fixtures where practical.

Avoid using sensitive production repositories during initial testing.

Deliverable:

`CORTECS_COMPATIBILITY.md`

### Phase 4 — Benchmarking

Measure:

| Metric | Purpose |
|---|---|
| Time to first token | Responsiveness |
| Total completion time | Productivity |
| Output tokens per second | Generation performance |
| Tool-call success | Agent compatibility |
| Task completion rate | Practical reliability |
| Test suite pass rate | Code correctness |
| Cost per completed task | Economic efficiency |
| Timeout frequency | Stability |
| Fallback frequency | Resilience |

Compare:

- Local Qwen.
- Kimi through OpenCode Go.
- Selected Cortecs coding models.

Deliverable:

`CORTECS_BENCHMARK.md`

### Phase 5 — Routing Experiment

Only after the initial benchmarks:

- Implement an optional Cortecs provider adapter.
- Add provider-selection policies.
- Add privacy classification.
- Add cost-based eligibility.
- Add bounded retry behavior.
- Add explicit fallback authorization.
- Add routing observability.

Deliverable:

`HYBRID_INFERENCE_ROUTING.md`

## 11. Acceptance Criteria

The experiment succeeds if:

- [ ] Cortecs can be configured without breaking existing providers.
- [ ] OpenCode can successfully invoke a Cortecs model.
- [ ] Streaming responses work correctly.
- [ ] Tool calls are structurally valid.
- [ ] Coding tasks can be completed successfully.
- [ ] Request costs are observable.
- [ ] Spending limits can be enforced.
- [ ] Sensitive workloads cannot escape local-only policies.
- [ ] Failure handling is predictable.
- [ ] Provider selection remains reversible.
- [ ] Cortecs can be disabled without impacting local Qwen.
- [ ] Results demonstrate a measurable benefit over existing inference paths.

The experiment should be rejected or deferred if it introduces unacceptable security exposure, uncontrolled costs, unreliable agent execution or unnecessary architectural complexity.

## 12. Risks and Mitigations

| Risk | Mitigation |
|---|---|
| Unexpected token costs | Hard budgets and disabled auto-top-up |
| Sensitive code disclosure | Privacy classification and explicit authorization |
| Vendor dependency | Provider abstraction |
| Tool-call incompatibility | Contract tests |
| Provider outage | Bounded, policy-approved fallback |
| Hidden latency | End-to-end measurements |
| Incorrect model selection | Capability registry |
| Subscription conflicts | Keep OpenCode Go separate |
| Repeated side effects | Verify execution state before retry |
| Configuration drift | Version-controlled, secret-free definitions |

## 13. Proposed Repository Structure

The following is a conceptual organization, subject to the existing repository conventions and the Rule of Existing Gravity.

```text
local-large-language-models-management/
|
+-- docs/
|   +-- memos/
|   |   +-- memo.md
|   |
|   +-- cortecs/
|       +-- CORTECS_DISCOVERY.md
|       +-- CORTECS_INTEGRATION.md
|       +-- CORTECS_COMPATIBILITY.md
|       +-- CORTECS_BENCHMARK.md
|       +-- HYBRID_INFERENCE_ROUTING.md
|
+-- config/
|   +-- providers/
|   +-- routing/
|   +-- budgets/
|
+-- tests/
    +-- inference/
    +-- compatibility/
    +-- routing/
```

Do not create or move directories before auditing the current repository structure.

## 14. Architectural Decisions

### Proposed Decision 1

**Cortecs is an optional provider, not the primary router.**

Rationale:

Preserves independence and local-first operation.

### Proposed Decision 2

**Local inference remains the preferred path for suitable workloads.**

Rationale:

Supports privacy, cost reduction and hardware utilization.

### Proposed Decision 3

**OpenCode Go remains a separate subscription-based inference path.**

Rationale:

Avoids replacing predictable subscription economics with unrestricted usage billing.

### Proposed Decision 4

**Cloud fallback requires policy authorization.**

Rationale:

Prevents accidental disclosure of sensitive prompts or source code.

### Proposed Decision 5

**Agent compatibility must be demonstrated, not assumed.**

Rationale:

Previous local inference issues show that successful text completion does not guarantee reliable coding-agent execution.

## 15. Recommended Next Actions

1. Audit the existing Local LLMs Management repository.
2. Verify current Cortecs documentation and pricing.
3. Create an isolated Cortecs integration.
4. Test OpenCode authentication and model selection.
5. Run tool-call compatibility tests.
6. Benchmark against local Qwen and OpenCode Go.
7. Evaluate security and economic results.
8. Decide whether to implement the Cortecs Provider Capsule.
9. Consider automatic routing only after manual integration succeeds.

## 16. Conclusion

Cortecs is a promising addition to Local LLMs Management because it provides a unified gateway to multiple cloud inference providers with routing, governance and spending controls.

Its greatest value is not replacing local inference.

Its value is providing a controlled additional inference path when local hardware or the existing subscription route cannot meet a task's requirements.

The recommended target architecture remains:

**Local-first, subscription-aware, privacy-controlled and provider-independent.**

Cortecs should be evaluated as an optional Cloud Inference Gateway within the Hybrid LLM Inference Assembly.

## 17. References

[1] Cortecs — Official Website  
https://cortecs.ai/

[2] Cortecs — Documentation  
https://docs.cortecs.ai/

[3] Cortecs — Model Catalog  
https://cortecs.ai/serverlessModels

[4] Cortecs — OpenCode Integration  
https://docs.cortecs.ai/integration-examples/coding/opencode

[5] Cortecs — Pricing  
https://cortecs.ai/pricing

[6] Cortecs — About / European Sovereignty  
https://cortecs.ai/aboutUs

[7] OpenCode — Documentation  
https://opencode.ai/docs/

[8] OpenCode — Go Subscription  
https://opencode.ai/docs/go/

[9] MLX-LM — Apple Silicon Language Model Inference  
https://github.com/ml-explore/mlx-lm

[10] OpenAI — API Reference  
https://platform.openai.com/docs/api-reference

[11] GDPR — Regulation (EU) 2016/679  
https://eur-lex.europa.eu/eli/reg/2016/679/oj

---

**Status:** Proposed  
**Decision:** Evaluate Cortecs through a controlled proof of concept.  
**Implementation:** Not yet approved.  
**Next milestone:** Isolated OpenCode integration and compatibility benchmark.
