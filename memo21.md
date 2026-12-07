---
title: "Amazon Ergo Integration with Local LLMs Management"
description: "Evaluation of Amazon Ergo as an optional inference provider within our hybrid local and cloud-based software engineering environment."
type: memo
status: proposed
date: 2026-12-07
version: 1.0.0
project: Local LLMs Management
scope: Model Routing, Inference, Software Engineering
tags:
  - local-llms
  - amazon-ergo
  - aws
  - amazon-bedrock
  - opencode
  - warp
  - mlx
  - qwen
  - kimi
  - model-routing
  - cost-optimization
  - open-engineering
---

# Memo 21: Amazon Ergo Integration with Local LLMs Management

## 1. Executive Summary

Amazon Ergo is an open-weight large language model designed for software engineering, reasoning, and agentic workflows.

Its large context window, Mixture-of-Experts (MoE) architecture, and documented integration with OpenCode make it a relevant candidate for Local LLMs Management.

However, its memory requirements substantially exceed the capacity of our current Mac mini M4 Pro.

Rather than replacing our existing local inference infrastructure, Amazon Ergo should be evaluated as an optional cloud-based escalation model.

Our guiding principle remains:

> Local first. Subscription second. Pay-per-token third. Human validation throughout.

The proposed adoption of Amazon Ergo must not compromise our objectives of:

- Reducing software development costs.
- Maximizing local inference.
- Maintaining control over confidential information.
- Avoiding unnecessary vendor lock-in.
- Supporting interchangeable language models.
- Improving the reliability of agentic software engineering.

## 2. Amazon Ergo

Amazon Ergo is an open-weight model offered by Amazon Web Services (AWS), with managed inference available through Amazon Bedrock.

### 2.1 Reported Specifications

| Property | Specification |
|---|---|
| Model | Amazon Ergo 1.0 |
| Architecture | Mixture-of-Experts (MoE) |
| Total parameters | Approximately 1.1 trillion |
| Active parameters | Approximately 55 billion |
| Context window | Approximately 1 million tokens |
| Maximum output | Up to 128K tokens |
| Model availability | Open weights |
| Managed inference | Amazon Bedrock |
| Coding agent integration | OpenCode |
| Alternative inference frameworks | vLLM, SGLang |

These specifications are based on the preceding evaluation of Amazon's product documentation and must be reconfirmed before implementation.

Reported inference performance must not be interpreted as performance achievable on consumer hardware.

### 2.2 Relevant Capabilities

Amazon Ergo is particularly interesting for:

- Large-scale repository analysis.
- Agentic software engineering.
- Multi-file refactoring.
- Architectural reasoning.
- Complex debugging.
- Long-context information extraction.
- Tool-based workflows.
- Software dependency analysis.

These capabilities potentially complement our existing local coding model.

## 3. Existing Local Infrastructure

Our current development environment consists of:

| Component | Configuration |
|---|---|
| Hardware | Apple Mac mini M4 Pro |
| CPU | 14 cores |
| Unified memory | 24 GB |
| Inference framework | MLX / MLX LM |
| Local model | Qwen3-Coder-30B-A3B-Instruct-4bit |
| Local context configuration | 8192 tokens |
| Coding agent | OpenCode |
| Development environment | Warp |
| Cloud subscription candidate | OpenCode Go |
| Cloud model candidate | Kimi 3 |
| Human oversight | Developer review |

The existing infrastructure represents the foundation of our local-first software engineering strategy.

Amazon Ergo should complement this infrastructure rather than replace it.

## 4. Local Hardware Compatibility

### 4.1 Estimated Memory Requirements

A theoretical estimate of model weight memory can be calculated using:

    Memory in bytes = Parameter count × Bits per parameter / 8

For Amazon Ergo at four-bit quantization:

    1,100,000,000,000 × 4 / 8
    = 550,000,000,000 bytes
    = approximately 550 GB

For comparison:

| Model or Hardware | Estimated Capacity |
|---|---:|
| Qwen3-Coder 30B at 4-bit | 15 GB |
| Mac mini M4 Pro unified memory | 24 GB |
| Amazon Ergo at 2-bit | 275 GB |
| Amazon Ergo at 4-bit | 550 GB |
| Amazon Ergo at 8-bit | 1,100 GB |
| Amazon Ergo at 16-bit | 2,200 GB |

These are theoretical weight-only estimates.

Actual inference requirements additionally include:

- Quantization metadata.
- Key-value caches.
- Runtime memory.
- Operating system memory.
- Intermediate computations.
- Framework-specific overhead.

The availability and quality of particular quantization formats must also be verified.

### 4.2 Mixture-of-Experts Considerations

Although Amazon Ergo reportedly activates approximately 55 billion parameters per token, this does not mean that only 55 billion parameters need to be stored.

A Mixture-of-Experts architecture selects subsets of its available experts during inference.

The remaining expert weights must remain accessible to the inference infrastructure.

Expert offloading could reduce accelerator memory requirements, but introduces storage, bandwidth, and latency constraints.

### 4.3 Conclusion

Amazon Ergo is not a practical local inference candidate for our current Mac mini M4 Pro.

Open-weight availability should not be confused with consumer hardware compatibility.

Future self-hosting may become relevant if:

- Smaller Ergo variants become available.
- Suitable distilled models become available.
- Inference frameworks improve expert offloading.
- Memory capacities increase substantially.
- Affordable dedicated inference infrastructure becomes available.

These are future possibilities, not currently established capabilities of our environment.

## 5. Proposed Hybrid Architecture

Amazon Ergo should be introduced as an optional third inference tier.

```mermaid
flowchart TD
    Developer[Software Engineer]
    Warp[Warp Development Environment]
    OpenCode[OpenCode Coding Agent]
    Router[LLM Router]

    Developer --> Warp
    Warp --> OpenCode
    OpenCode --> Router

    Router --> Local
    Router --> Subscription
    Router --> OnDemand

    subgraph Local["Tier 1: Local Inference"]
        MLX[MLX Server]
        Qwen[Qwen3-Coder]
        MLX --> Qwen
    end

    subgraph Subscription["Tier 2: Subscription Inference"]
        Go[OpenCode Go]
        Kimi[Kimi 3]
        Go --> Kimi
    end

    subgraph OnDemand["Tier 3: Metered Inference"]
        Bedrock[Amazon Bedrock]
        Ergo[Amazon Ergo]
        Bedrock --> Ergo
    end

    Local --> Validation
    Subscription --> Validation
    OnDemand --> Validation

    Validation[Automated Validation]
    Review[Human Review]

    Validation --> Review
```

The LLM Router represents a proposed logical capability.

It does not imply that automatic routing has already been implemented.

Initially, model selection can remain manual through OpenCode.

## 6. Model Routing Strategy

### 6.1 Tier 1: Local Inference

Provider:

- MLX LM.

Model:

- Qwen3-Coder-30B-A3B-Instruct-4bit.

Preferred responsibilities:

- Boilerplate generation.
- Documentation.
- Small code modifications.
- Unit test generation.
- Structured information extraction.
- Repetitive software engineering tasks.
- Processing confidential information within approved local boundaries.

Advantages:

- No per-token API charges.
- Local execution.
- Greater control over information.
- Reuse of existing hardware.

Limitations:

- Restricted context capacity.
- Limited available memory.
- Potential inference timeouts.
- Reduced performance on complex agentic tasks.

### 6.2 Tier 2: Subscription-Based Inference

Provider:

- OpenCode Go.

Model candidate:

- Kimi 3.

Preferred responsibilities:

- Complex software implementations.
- Multi-file modifications.
- Debugging.
- Architectural reasoning.
- Agentic workflows exceeding local capabilities.
- Recovery from local inference failures.

Advantages:

- More predictable subscription costs.
- Access to more capable models.
- Reduced reliance on metered inference.

Model availability, usage allowances, and subscription conditions must be verified against the current OpenCode Go offering.

### 6.3 Tier 3: Metered Cloud Inference

Provider:

- Amazon Bedrock.

Model candidate:

- Amazon Ergo.

Preferred responsibilities:

- Large repository analysis.
- Extensive architectural refactoring.
- Long-context reasoning.
- Cross-repository dependency analysis.
- Complex extraction workflows.
- Exceptional tasks exceeding the capabilities or allowances of the preceding tiers.

Advantages:

- Large context capacity.
- Managed inference infrastructure.
- Open-weight model availability.
- Documented OpenCode integration.

Limitations:

- Pay-per-token billing.
- External processing of information.
- AWS account and credential requirements.
- Regional availability and quota restrictions.
- Potentially unpredictable agentic workflow costs.

### 6.4 Routing Decision Matrix

| Task | Primary | Secondary | Escalation |
|---|---|---|---|
| Boilerplate | Qwen | Kimi | None |
| Documentation | Qwen | Kimi | Ergo |
| Unit tests | Qwen | Kimi | Ergo |
| Small code changes | Qwen | Kimi | Ergo |
| Complex implementation | Kimi | Ergo | Human |
| Large repository analysis | Kimi | Ergo | Human |
| Architectural refactoring | Kimi | Ergo | Human |
| Cross-repository analysis | Kimi | Ergo | Human |
| Confidential information | Approved local model | Human | Approved environment only |
| Local inference timeout | Qwen retry | Kimi | Ergo |

Escalation must always remain subject to information classification, authorization, and budget constraints.

## 7. OpenCode Integration

Amazon documents an integration between Amazon Ergo and OpenCode through an OpenAI-compatible Amazon Bedrock endpoint.

This potentially allows us to introduce Amazon Ergo without replacing Warp, OpenCode, or our existing MLX server.

### 7.1 Prerequisites

- AWS account.
- Amazon Bedrock access.
- Appropriate IAM permissions.
- Supported model and inference profile.
- Valid authentication credentials.
- Compatible OpenCode version.
- Approved information security configuration.
- Defined inference budget.

### 7.2 Proposed Provider Configuration

The following configuration is an illustrative starting point for integration.

File:

    ~/.config/opencode/opencode.json

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "bedrock-runtime": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Amazon Bedrock",
      "options": {
        "baseURL": "https://bedrock-runtime.us-west-2.amazonaws.com/openai/v1",
        "apiKey": "{env:AWS_BEARER_TOKEN_BEDROCK}"
      },
      "models": {
        "global.amazon.ergo-1.0": {
          "name": "Ergo 1.0",
          "limit": {
            "context": 1048568,
            "output": 16384
          },
          "options": {
            "reasoningEffort": "medium"
          }
        }
      }
    }
  }
}
```

Important considerations:

- Merge this provider into the existing configuration.
- Do not overwrite the existing Qwen or subscription providers.
- Do not configure Ergo as the default model.
- Do not commit authentication credentials to Git.
- Verify the endpoint, model identifier, context limit, and reasoning options against current AWS documentation.
- Treat the global inference profile as a potential cross-region processing mechanism.
- Use only an approved inference profile for sensitive information.

The proposed output limit of 16,384 tokens is an initial evaluation choice, not a model limitation.

### 7.3 Authentication

The example configuration references the environment variable:

    AWS_BEARER_TOKEN_BEDROCK

Credentials should be supplied through an approved secret management mechanism.

They must never be stored in:

- Source code.
- Repository configuration.
- Committed environment files.
- Documentation.
- Application logs.
- Model prompts.

Where supported, short-lived credentials should be preferred.

### 7.4 Model Selection

From a Warp terminal:

```bash
opencode
```

Within OpenCode:

```text
/models
```

Select the appropriate configured model:

- Local Qwen.
- Kimi through OpenCode Go.
- Amazon Ergo through Amazon Bedrock.

Manual model selection should be established and validated before introducing automated routing.

## 8. Tool-Call Interoperability

Previous experiences with local inference have demonstrated that model quality alone does not determine the effectiveness of an agentic coding environment.

Interoperability between the inference server, model, and coding agent is equally important.

Amazon Ergo must therefore be evaluated for:

- Streaming responses.
- Tool-call identifiers.
- Structured tool arguments.
- Parallel tool calls.
- Sequential tool calls.
- File reading.
- File modification.
- Terminal command execution.
- Error recovery.
- Request cancellation.
- Context compaction.
- Timeout handling.

Particular attention should be paid to previously encountered issues involving malformed or missing tool-call identifiers.

A model that performs well in benchmarks but fails to complete tool-based workflows is unsuitable for production adoption.

## 9. Cost Management

### 9.1 Indicative Pricing

The preceding evaluation identified the following indicative Amazon Ergo inference rates:

| Token Type | USD per Million Tokens |
|---|---:|
| Input | $1.00 |
| Output | $3.00 |
| Cached input | $0.03 |

These rates must be verified against current Amazon Bedrock pricing, including any cache-write charges, regional differences, and reasoning-token billing.

### 9.2 Illustrative Monthly Costs

| Input Tokens | Output Tokens | Estimated Cost |
|---:|---:|---:|
| 1 million | 200,000 | $1.60 |
| 5 million | 1 million | $8.00 |
| 10 million | 2 million | $16.00 |
| 25 million | 5 million | $40.00 |
| 50 million | 10 million | $80.00 |
| 100 million | 20 million | $160.00 |

These examples assume uncached input and exclude taxes and additional AWS charges.

### 9.3 Cost Calculation

An illustrative inference cost formula is:

    Cost =
        (Uncached input tokens / 1,000,000 × Input rate)
        +
        (Cached input tokens / 1,000,000 × Cached input rate)
        +
        (Output tokens / 1,000,000 × Output rate)

Additional applicable charges must be incorporated when implementing actual cost accounting.

### 9.4 Cost per Successfully Completed Task

The most meaningful economic metric is not simply the cost per token.

It is:

> Cost per successfully completed and validated software engineering task.

This metric should account for:

- Input tokens.
- Output tokens.
- Reasoning tokens where billed.
- Tool-call iterations.
- Failed attempts.
- Retries.
- Human intervention.
- Execution time.
- Local electricity consumption.
- Allocated subscription costs.
- Infrastructure costs.

A more expensive model may be economically preferable when it completes a difficult task with substantially fewer retries.

Conversely, using an expensive model for repetitive tasks unnecessarily increases development costs.

### 9.5 Proposed Spending Controls

For an initial experiment:

| Control | Proposed Value |
|---|---|
| Monthly experimental budget | $10 |
| Maximum estimated cost per task | $0.50 |
| Maximum automatic escalation attempts | 1 |
| Default provider | Local Qwen |
| Subscription preference | Enabled |
| Metered inference | Explicit approval |
| Unrestricted automatic escalation | Disabled |

These are proposed experimental defaults and require approval.

AWS Budgets should be configured for monitoring and notifications.

However, AWS budget notifications should not be treated as guaranteed hard spending limits.

Application-level request admission, token reservations, usage accounting, and provider access controls should enforce the intended spending policy.

## 10. Model Router

A future Model Router should select the most appropriate model based on task characteristics and operational constraints.

### 10.1 Responsibilities

The Model Router should evaluate:

- Task complexity.
- Required context size.
- Information classification.
- Model capabilities.
- Model availability.
- Current subscription allowances.
- Estimated inference cost.
- Historical task completion rates.
- Previous inference failures.
- Available hardware resources.

### 10.2 Conceptual TypeScript Contracts

```typescript
export type InferenceTier =
  | 'local'
  | 'subscription'
  | 'metered';

export type DataClassification =
  | 'public'
  | 'internal'
  | 'confidential'
  | 'restricted';

export type TaskComplexity =
  | 'low'
  | 'medium'
  | 'high'
  | 'exceptional';

export interface InferenceTask {
  readonly id: string;
  readonly complexity: TaskComplexity;
  readonly classification: DataClassification;
  readonly estimatedInputTokens: number;
  readonly estimatedOutputTokens: number;
  readonly requiresToolCalls: boolean;
  readonly maximumCostUsd: number;
}

export interface ModelCapability {
  readonly id: string;
  readonly provider: string;
  readonly tier: InferenceTier;
  readonly contextWindow: number;
  readonly maximumOutputTokens: number;
  readonly supportsToolCalls: boolean;
  readonly approvedClassifications:
    readonly DataClassification[];
}

export interface RoutingDecision {
  readonly taskId: string;
  readonly modelId: string;
  readonly provider: string;
  readonly tier: InferenceTier;
  readonly reason: string;
  readonly estimatedCostUsd: number;
  readonly requiresApproval: boolean;
}

export interface ModelRouter {
  route(
    task: InferenceTask,
    models: readonly ModelCapability[]
  ): Promise<RoutingDecision>;
}
```

These interfaces are illustrative architectural contracts.

They do not represent an existing implementation.

### 10.3 Routing Workflow

```mermaid
flowchart TD
    Start[Receive Task]
    Classification[Classify Information]
    Policy{Cloud Processing Allowed?}
    LocalOnly[Approved Local Model or Human]
    Complexity[Evaluate Task Complexity]
    LocalSuitable{Local Model Suitable?}
    Local[Execute Local Model]
    SubscriptionSuitable{Subscription Model Suitable?}
    Subscription[Execute Subscription Model]
    Budget{Metered Budget Available?}
    Approval{Escalation Approved?}
    Ergo[Execute Amazon Ergo]
    Validate[Validate Result]
    Success{Successful?}
    Complete[Complete Task]
    Review[Human Review or Controlled Retry]

    Start --> Classification
    Classification --> Policy

    Policy -->|No| LocalOnly
    Policy -->|Yes| Complexity

    Complexity --> LocalSuitable
    LocalSuitable -->|Yes| Local
    LocalSuitable -->|No| SubscriptionSuitable

    SubscriptionSuitable -->|Yes| Subscription
    SubscriptionSuitable -->|No| Budget

    Budget -->|Yes| Approval
    Budget -->|No| Review

    Approval -->|Yes| Ergo
    Approval -->|No| Review

    LocalOnly --> Validate
    Local --> Validate
    Subscription --> Validate
    Ergo --> Validate

    Validate --> Success
    Success -->|Yes| Complete
    Success -->|No| Review
```

Retries must be bounded and must not silently bypass information security or budget policies.

## 11. Relevance to Open Engineering

Amazon Ergo may also be useful within the Open Engineering Ecosystem.

Our growing portfolio of Extraction Engines requires language models with different capabilities and context capacities.

### 11.1 Extraction Engine Candidates

| Extraction Engine | Potential Application |
|---|---|
| Core Extraction Engine | Identify reusable extraction patterns |
| Software Extraction Engine | Analyse extensive software repositories |
| Code Smell Extraction Engine | Identify cross-module architectural problems |
| Hardware Extraction Engine | Process extensive technical documentation |
| Architecture Extraction Engine | Extract systems, components, and relationships |
| Plot Extraction Engine | Analyse complete screenplays |
| Character Extraction Engine | Analyse character development across narratives |
| Universe Extraction Engine | Extract interconnected fictional environments |
| Screenplay Extraction Engine | Extract scenes, dialogue, and narrative structure |

All external processing must respect intellectual property, licensing, confidentiality, and information security requirements.

### 11.2 Provider Independence

Open Engineering Extraction Engines should not depend directly on Amazon Ergo, Qwen, Kimi, or any other individual language model.

Instead, they should depend on provider-independent inference contracts.

```mermaid
flowchart TD
    Software[Software Extraction Engine]
    Plot[Plot Extraction Engine]
    Smell[Code Smell Extraction Engine]
    Architecture[Architecture Extraction Engine]

    Software --> Core
    Plot --> Core
    Smell --> Core
    Architecture --> Core

    Core[Core Extraction Engine]
    Core --> Contract[Inference Contract]
    Contract --> Router[Model Router]

    Router --> MLX[MLX Adapter]
    Router --> Go[Subscription Adapter]
    Router --> AWS[Amazon Bedrock Adapter]

    MLX --> Qwen[Qwen]
    Go --> Kimi[Kimi]
    AWS --> Ergo[Ergo]
```

This supports:

- Dependency Inversion.
- Separation of concerns.
- Single Responsibility.
- Provider substitution.
- Testability.
- Cost-aware inference.
- Local-first execution.
- Avoidance of vendor lock-in.

Provider-specific authentication, billing, and protocol handling should remain outside the domain-specific Extraction Engines.

## 12. Benchmarking Strategy

Amazon Ergo should not be adopted solely on the basis of vendor-reported benchmarks.

We should establish our own representative software engineering benchmark suite.

### 12.1 Benchmark Tasks

| ID | Task |
|---|---|
| BENCH-001 | Generate a TypeScript function |
| BENCH-002 | Generate unit tests |
| BENCH-003 | Resolve a TypeScript compilation error |
| BENCH-004 | Refactor a single module |
| BENCH-005 | Refactor multiple related modules |
| BENCH-006 | Identify a code smell |
| BENCH-007 | Analyse repository architecture |
| BENCH-008 | Extract LikeC4 architecture elements |
| BENCH-009 | Implement a Brick using its template |
| BENCH-010 | Implement a Capsule using its template |
| BENCH-011 | Analyse cross-repository dependencies |
| BENCH-012 | Recover from a failed tool call |

Each model should receive equivalent tasks, repository snapshots, acceptance criteria, and tool permissions wherever technically possible.

### 12.2 Evaluation Metrics

| Metric | Purpose |
|---|---|
| Task completion rate | Measure practical effectiveness |
| Time to first token | Measure responsiveness |
| Total execution time | Measure developer waiting time |
| Tokens per second | Measure inference throughput |
| Input token consumption | Measure context efficiency |
| Output token consumption | Measure generation efficiency |
| Tool-call success rate | Measure agent interoperability |
| Timeout frequency | Measure reliability |
| Retry frequency | Measure workflow stability |
| Test pass rate | Measure implementation correctness |
| Human intervention | Measure autonomy |
| Cost per completed task | Measure economic effectiveness |

### 12.3 Benchmark Result Template

```yaml
benchmark:
  id: BENCH-007
  description: Analyse repository architecture
  status: pending

model:
  id: amazon-ergo-1.0
  provider: amazon-bedrock
  tier: metered

configuration:
  reasoning_effort: medium
  maximum_output_tokens: 16384

measurements:
  time_to_first_token_ms: null
  execution_time_ms: null
  input_tokens: null
  output_tokens: null
  cached_input_tokens: null
  tool_calls: null
  failed_tool_calls: null
  retries: null
  estimated_cost_usd: null
  actual_cost_usd: null

validation:
  task_completed: null
  acceptance_criteria_met: null
  human_intervention_required: null
  observations: []
```

The null values deliberately indicate that no benchmark has yet been executed.

## 13. Information Security

Local inference provides greater control over where information is processed.

Introducing Amazon Bedrock creates an additional trust boundary.

Before sending information to Amazon Ergo, we must evaluate:

- Information classification.
- Client authorization.
- Intellectual property restrictions.
- Data residency.
- Cross-region inference.
- Provider retention policies.
- Logging configuration.
- Credential management.
- IAM permissions.
- Encryption.
- Auditability.
- Contractual obligations.

### 13.1 Proposed Information Policy

| Classification | Local | Subscription | Amazon Ergo |
|---|---|---|---|
| Public | Allowed | Allowed | Allowed |
| Internal | Subject to policy | Approval required | Approval required |
| Confidential | Approved environment only | Restricted | Restricted |
| Restricted | Explicit authorization | Denied by default | Denied by default |

Local execution is not automatically sufficient to satisfy every security requirement.

Employer and client policies remain authoritative.

### 13.2 Client Information

No confidential client source code, architecture documentation, credentials, or proprietary information should be transmitted to Amazon Bedrock without explicit authorization.

In particular, global inference profiles must be evaluated for potential cross-region processing before use.

Initial benchmarks should use public repositories, synthetic data, or personally owned non-confidential source code.

## 14. Implementation Roadmap

### Phase 1: Research and Registration

- [ ] Verify current Amazon Ergo specifications.
- [ ] Verify model license and usage conditions.
- [ ] Verify Amazon Bedrock pricing.
- [ ] Verify regional availability.
- [ ] Verify current OpenCode integration instructions.
- [ ] Register Amazon Ergo in the model inventory.
- [ ] Classify Amazon Ergo as a metered cloud model.

### Phase 2: Controlled Integration

- [ ] Configure AWS account access.
- [ ] Configure least-privilege IAM permissions.
- [ ] Establish secure credential management.
- [ ] Configure AWS budget notifications.
- [ ] Establish application-level spending controls.
- [ ] Add Amazon Bedrock to OpenCode.
- [ ] Preserve the existing local model configuration.
- [ ] Validate manual model selection.

### Phase 3: Interoperability Testing

- [ ] Validate basic inference.
- [ ] Validate streaming.
- [ ] Validate tool-call identifiers.
- [ ] Validate structured tool arguments.
- [ ] Validate file operations.
- [ ] Validate terminal operations.
- [ ] Validate timeout handling.
- [ ] Validate cancellation and recovery.

### Phase 4: Benchmarking

- [ ] Establish the benchmark suite.
- [ ] Benchmark local Qwen.
- [ ] Benchmark Kimi.
- [ ] Benchmark Amazon Ergo.
- [ ] Compare task completion rates.
- [ ] Compare execution times.
- [ ] Compare tool-call reliability.
- [ ] Compare cost per successfully completed task.

### Phase 5: Model Routing

- [ ] Define provider-independent inference contracts.
- [ ] Implement information classification policies.
- [ ] Implement model capability registration.
- [ ] Implement cost estimation.
- [ ] Implement budget-aware request admission.
- [ ] Implement bounded escalation.
- [ ] Implement human approval gates.
- [ ] Implement inference telemetry.

### Phase 6: Open Engineering Integration

- [ ] Evaluate integration with the Core Extraction Engine.
- [ ] Introduce provider-independent inference adapters.
- [ ] Establish extraction-specific benchmarks.
- [ ] Validate reusable extraction workflows.
- [ ] Document successful integration patterns.
- [ ] Publish reusable components where appropriate.

## 15. Acceptance Criteria

Amazon Ergo may progress from experimental candidate to approved inference provider when:

- OpenCode integration works reliably.
- Streaming and tool calls complete successfully.
- Existing local inference remains unaffected.
- Information security policies are enforced.
- Metered inference costs are measurable.
- Spending controls are effective.
- Escalation requires appropriate authorization.
- Benchmark results demonstrate measurable value.
- Provider substitution remains possible.
- Automated and human validation remain available.

Amazon Ergo should not become a default inference provider merely because it has a larger context window.

## 16. Risks and Mitigations

| Risk | Mitigation |
|---|---|
| Excessive inference costs | Budget-aware routing and explicit approval |
| Confidential information exposure | Information classification and provider restrictions |
| Vendor lock-in | Provider-independent inference contracts |
| Unreliable tool calls | Interoperability testing |
| Excessive context consumption | Context selection and compaction |
| Unexpected cross-region processing | Approved regional inference profiles |
| Credential exposure | Secure secret management |
| Model availability changes | Capability registry and fallback providers |
| Unverified benchmark claims | Independent representative benchmarks |
| Unnecessary cloud dependence | Local-first routing policy |
| Uncontrolled retries | Bounded retry and escalation policies |

## 17. Future Opportunities

The open-weight nature of Amazon Ergo creates potential opportunities beyond Amazon Bedrock.

Future research may investigate:

- Smaller model variants.
- Distilled models.
- Quantized distributions.
- Dedicated inference servers.
- Distributed inference.
- Expert offloading.
- Alternative inference providers.
- vLLM-based serving.
- SGLang-based serving.
- Potential MLX compatibility.

None of these possibilities should be interpreted as confirmation that Amazon Ergo currently runs effectively on our Mac mini.

## 18. Architectural Decision

### Proposed Decision

Register Amazon Ergo as an optional tertiary inference provider within Local LLMs Management.

### Rationale

Amazon Ergo potentially offers:

- Advanced software engineering capabilities.
- Extensive context capacity.
- Open-weight availability.
- OpenCode interoperability.
- Additional provider diversity.
- Support for exceptional inference workloads.

However:

- It cannot practically run on our current hardware.
- Its managed inference is metered.
- It introduces an external trust boundary.
- Its practical effectiveness has not yet been benchmarked in our environment.

### Consequences

- Our local Qwen model remains the primary inference candidate.
- Subscription-based inference remains preferable for routine cloud escalation.
- Amazon Ergo becomes an optional, explicitly authorized escalation provider.
- Provider-independent inference contracts become increasingly important.
- Benchmarking and cost accounting become architectural requirements.

### Decision Status

Proposed — pending technical validation and economic evaluation.

## 19. Model Inventory Registration

```yaml
model:
  name: Amazon Ergo
  version: "1.0"
  provider: Amazon Bedrock
  identifier: global.amazon.ergo-1.0

  architecture:
    type: mixture-of-experts
    total_parameters: 1100000000000
    active_parameters: 55000000000

  capabilities:
    software_engineering: true
    agentic_workflows: true
    long_context: true
    tool_calling: true

  deployment:
    open_weights: true
    managed_cloud_inference: true
    current_local_hardware_compatible: false

  integration:
    coding_agent: OpenCode
    development_environment: Warp
    protocol: openai-compatible
    validation_status: pending

  economics:
    billing: pay-per-token
    pricing_verification: required

  routing:
    tier: 3
    default: false
    automatic_escalation: false
    requires_approval: true

  security:
    external_processing: true
    regional_validation_required: true
    confidential_data_allowed_by_default: false

  adoption:
    status: experimental-candidate
    benchmark_status: pending
```

The inventory values are provisional until confirmed against current provider documentation.

## 20. References

### Amazon Ergo

1. Amazon Web Services — Amazon Ergo  
   https://aws.amazon.com/products/ergo/

2. Amazon Web Services — Amazon Ergo Coding Tools Integration  
   https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-coding-tools.html

### Amazon Bedrock

3. Amazon Bedrock  
   https://aws.amazon.com/bedrock/

4. Amazon Bedrock Pricing  
   https://aws.amazon.com/bedrock/pricing/

5. Amazon Bedrock User Guide  
   https://docs.aws.amazon.com/bedrock/latest/userguide/

6. Amazon Bedrock — Cross-Region Inference  
   https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html

7. Amazon Bedrock — Security  
   https://docs.aws.amazon.com/bedrock/latest/userguide/security.html

8. AWS Budgets  
   https://aws.amazon.com/aws-cost-management/aws-budgets/

9. AWS Identity and Access Management  
   https://aws.amazon.com/iam/

### OpenCode and Warp

10. OpenCode  
    https://opencode.ai/

11. OpenCode — Configuration  
    https://opencode.ai/docs/config/

12. OpenCode — Providers  
    https://opencode.ai/docs/providers/

13. OpenCode Go  
    https://opencode.ai/docs/go/

14. Warp  
    https://www.warp.dev/

### Local Inference

15. Apple MLX  
    https://github.com/ml-explore/mlx

16. MLX LM  
    https://github.com/ml-explore/mlx-lm

17. Qwen3-Coder-30B-A3B-Instruct  
    https://huggingface.co/Qwen/Qwen3-Coder-30B-A3B-Instruct

18. MLX Community — Qwen3-Coder-30B-A3B-Instruct-4bit  
    https://huggingface.co/mlx-community/Qwen3-Coder-30B-A3B-Instruct-4bit

### Alternative Inference Infrastructure

19. vLLM  
    https://github.com/vllm-project/vllm

20. SGLang  
    https://github.com/sgl-project/sglang

### Architectural Principles

21. Martin Fowler — Inversion of Control Containers and the Dependency Injection Pattern  
    https://martinfowler.com/articles/injection.html

22. FinOps Foundation — FinOps Framework  
    https://www.finops.org/framework/

## 21. Verification Status

This memo is a proposed architecture and evaluation strategy, not an implementation report.

The following remain unverified in our actual environment:

- Amazon Ergo inference performance.
- OpenCode provider configuration.
- AWS account access.
- Regional availability.
- Current pricing.
- Model licensing conditions.
- Tool-call interoperability.
- Benchmark results.
- Effective spending controls.

The external references are retained from the preceding evaluation or provided as relevant implementation resources. Their current contents and availability must be checked before implementation.

The proposed $10 monthly experimental budget, $0.50 per-task limit, routing priority, and initial output token limit are architectural recommendations rather than previously approved decisions.

No AWS resources have been provisioned and no inference charges have been incurred as part of preparing this memo.

## 22. Conclusion

Amazon Ergo represents a promising addition to our hybrid inference strategy.

Its primary value is not that it can replace our local language model, but that it potentially extends the range of software engineering tasks our overall inference environment can support.

By introducing Amazon Ergo behind provider-independent contracts and a cost-aware Model Router, we can benefit from its capabilities without abandoning our investment in local inference.

The objective is not to find one language model that performs every task.

The objective is to assemble an inference environment in which each task is assigned to the most appropriate available model.

> The best model is not necessarily the most powerful model.
> It is the model that completes the task correctly, securely,
> reliably, and economically.

Our guiding principle remains:

**Local first. Subscription second. Pay-per-token third.
Human validation throughout.**
