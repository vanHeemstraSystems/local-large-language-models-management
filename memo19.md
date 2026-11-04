
---
title: "Local AI Coding Workflow — Master.dev Course Adoption"
description: "Evaluation and adoption strategy for the Master.dev local AI course, focused on MLXServe, LM Studio, Qwen, OpenCode, performance, tool calling, hybrid routing, and remote access."
type: memo
status: proposed
date: 2026-11-04
version: 1.0.0
project: Local LLMs Management
scope:
  - local-inference
  - runtime-evaluation
  - coding-agents
  - model-routing
  - performance
  - reliability
  - remote-access
tags:
  - local-llm
  - qwen
  - mlx
  - mlxserve
  - lm-studio
  - opencode
  - kimi
  - apple-silicon
  - tailscale
  - benchmarking
  - tool-calling
  - cost-optimization
---

# Memo 19: Local AI Coding Workflow — Master.dev Course Adoption

## 1. Executive Summary

The Master.dev course **Own Your AI Stack with Local Models**, taught by Kyle Cook (Web Dev Simplified), provides a practical foundation for deploying local AI models, optimizing inference, integrating coding agents, and accessing models remotely.

The course was published on September 10, 2026, and has a duration of approximately four hours.

**Decision proposed: ADOPT SELECTIVELY.**

Use the course as a technical learning resource and validation reference, rather than replacing the existing Local LLMs Management architecture.

The primary objective is to improve the reliability, usability, performance, and economic efficiency of local coding agents running on our Mac mini.

Priority areas:

1. MLXServe versus LM Studio runtime evaluation.
2. Qwen model configuration and quantization.
3. Reliable OpenCode tool calling.
4. Context-window and KV-cache optimization.
5. Reproducible inference benchmarks.
6. Hybrid routing between local Qwen and cloud Kimi.
7. Remote access using Tailscale.

## 2. Current Architecture

### 2.1 Hardware

- Device: Apple Mac mini M4 Pro.
- CPU: 14 cores.
- Unified memory: 24 GB.
- Operating system: macOS.

### 2.2 Local inference

Current baseline:

- Model: Qwen3-Coder-30B-A3B-Instruct, 4-bit.
- Runtime: MLXServe / MLX.
- Context window: 8192 tokens.
- Maximum output tokens: 1024.
- KV-cache quantization: 4-bit.

These are current configuration assumptions, not proof of optimal settings.

### 2.3 Developer workflow

The existing development environment includes:

- Warp terminal.
- OpenCode coding agent.
- Local Qwen inference.
- OpenCode Go subscription for cloud models, including the configured Kimi option.
- GitHub repositories and automation workflows.

The intended routing strategy is:

```mermaid
flowchart TD
    A[Developer in Warp] --> B[OpenCode]
    B --> C{Model selection}
    C -->|Local task| D[Qwen via MLXServe]
    C -->|Complex task| E[Kimi via OpenCode Go]
    D --> F[Validate output]
    E --> F
    F --> G{Successful?}
    G -->|Yes| H[Review and accept]
    G -->|No| I[Diagnose or escalate]
    I --> C
```

Cloud-model availability and exact model identifiers must be verified against the active subscription before configuration changes.

### 2.4 Existing problems

Previous investigations identified:

- Local coding-agent timeouts.
- Potentially incompatible tool-call response formats.
- Null tool-call identifiers in certain MLX server responses.
- Limited context capacity.
- Long-running multi-step coding tasks.
- Significant performance differences between local and cloud inference.
- Difficulty measuring whether local inference actually reduces total engineering costs.

The course provides useful methods for investigating these problems, but does not automatically resolve them.

## 3. Course Assessment

Source:

https://master.dev/courses/local-ai/

Course: Own Your AI Stack with Local Models.

Instructor: Kyle Cook.

Published: September 10, 2026.

### 3.1 Curriculum relevance

| Course section | Time | Priority | Application |
|---|---|---|---|
| Model families | 00:58 | High | Qwen selection |
| Mixture of Experts | 01:36 | High | Model characteristics |
| Formats and runtimes | 02:03 | High | MLX versus GGUF |
| Quantization | 02:09 | High | Memory optimization |
| Optimizing memory | 02:32 | Critical | KV-cache and context |
| Coding configuration | 02:45 | High | Sampling and templates |
| Measuring inference | 02:53 | Critical | Benchmarks |
| Local API server | 02:58 | Critical | Endpoint compatibility |
| Agentic coding tools | 03:07 | Critical | OpenCode integration |
| Connecting Pi | 03:20 | Medium | Lightweight harness comparison |
| LM Link | 03:30 | Medium | Alternative remote access |
| Tailscale | 03:40 | High | Private remote inference |
| Cloud models | 03:52 | Medium | Hybrid strategy |

The most directly applicable course material is concentrated between approximately 02:32 and 03:53.

### 3.2 Main architectural insight

The model, runtime, API server, agent harness, and developer interface are separate architectural concerns.

They must be evaluated independently.

A successful chat completion does not establish that a coding agent can reliably:

- Read files.
- Modify files.
- Execute tools.
- Handle tool-call identifiers.
- Maintain conversation state.
- Recover from failures.
- Complete multi-step coding assignments.

Therefore, the primary acceptance criterion must be successful end-to-end coding tasks rather than tokens generated per second.

## 4. Proposed Architecture

Introduce an explicit runtime evaluation layer without immediately replacing MLXServe.

```mermaid
flowchart TD
    A[Warp / OpenCode] --> B[Model Routing Policy]
    B --> C[Local Inference]
    B --> D[Cloud Inference]
    C --> E{Runtime under test}
    E --> F[MLXServe]
    E --> G[LM Studio]
    F --> H[Qwen]
    G --> H
    D --> I[Kimi via OpenCode Go]
    H --> J[Validation and Benchmarking]
    I --> J
    J --> K[Task Result]
```

The diagram represents a target evaluation architecture, not an assertion that transparent runtime switching already exists.

Runtime selection may initially be performed through separate OpenCode provider configurations.

### 4.1 Architectural principles

1. Preserve the existing working MLXServe baseline.
2. Test LM Studio as an alternative runtime.
3. Prefer Apple Silicon optimized inference where appropriate.
4. Keep cloud routing available for tasks exceeding local capabilities.
5. Require compatible API responses and correct tool-call behavior.
6. Use repeatable measurements before adopting changes.
7. Avoid exposing unauthenticated inference endpoints publicly.
8. Preserve rollback to the existing configuration.

## 5. Investigation A — Runtime Comparison

### Objective

Determine whether LM Studio provides measurable advantages over MLXServe for our Qwen coding workflow.

### Candidate runtimes

**Baseline: MLXServe**

- Existing local inference environment.
- Already integrated into the developer workflow.
- Known operational configuration.
- Known reliability issues requiring investigation.

**Candidate: LM Studio**

- Local model management.
- Apple Silicon support.
- MLX and other supported model formats.
- OpenAI-compatible API capabilities.
- Model configuration and performance monitoring.
- Documented integration patterns for coding agents.

### Method

1. Record existing MLXServe configuration.
2. Install LM Studio without modifying the baseline.
3. Obtain a compatible model and quantization.
4. Verify model revision and prompt-template compatibility.
5. Run identical prompts and coding tasks.
6. Compare resource usage, response behavior, and failures.
7. Test OpenCode integration.
8. Record results.

Do not assume that different model formats or quantizations produce identical outputs.

Where exact parity is unavailable, document the difference.

### Acceptance criteria

- LM Studio starts and serves the selected model reliably.
- API requests return valid responses.
- Model identifiers are correctly configured.
- The coding harness can complete tool-based workflows.
- No unexplained crashes or persistent memory leaks occur.
- Performance and reliability are measured against MLXServe.

**Decision gate:** Adopt LM Studio only if it offers a demonstrable operational advantage.

## 6. Investigation B — Tool-Calling Reliability

### Objective

Resolve the compatibility problems that prevent reliable local coding-agent execution.

### Known issue

Earlier investigations identified cases where an MLX server returned a null tool-call identifier.

An OpenAI-compatible tool-call response should contain usable identifiers and correctly structured tool-call arguments.

This requires testing the actual runtime and API versions currently installed.

### Proposed test suite

| Test | Expected result |
|---|---|
| Basic chat completion | Valid response |
| Single tool call | Valid identifier and arguments |
| Multiple tool calls | Distinct, usable identifiers |
| Tool result continuation | Conversation resumes |
| File reading | Correct file contents |
| File modification | Expected diff |
| Command execution | Correct execution result |
| Multi-step coding | Task completes |
| Long-context coding | No unexplained failure |
| Timeout recovery | Diagnosable failure or recovery |

### Diagnostics

Capture:

- Request identifiers.
- Runtime and model versions.
- Request and response metadata.
- Tool-call identifiers.
- Finish reasons.
- Latency.
- Token usage when available.
- Error categories.
- Relevant server logs.

Avoid recording secrets, credentials, or unnecessary proprietary source code.

### Acceptance criteria

- All tool-call responses satisfy the harness's expected schema.
- No null tool-call identifiers are produced where identifiers are required.
- Tool results can be associated with the correct calls.
- Multi-step tasks complete consistently.
- Failures are observable and reproducible.

A runtime that generates text quickly but fails agent workflows is not suitable as the primary coding backend.

## 7. Investigation C — Context and Memory Optimization

### Objective

Find a configuration that balances coding capability, latency, memory consumption, and stability on 24 GB unified memory.

### Parameters

- Context-window size.
- Maximum generated tokens.
- KV-cache quantization.
- Prompt length.
- Model quantization.
- Batch size where supported.
- Model loading and unloading behavior.

### Candidate context windows

Evaluate:

- 4096 tokens.
- 8192 tokens.
- 16384 tokens, if supported and feasible.

Larger context windows should be tested only when memory capacity and model support permit.

### Key consideration

Agent frameworks may transmit much larger prompts than expected because they include:

- System instructions.
- Tool descriptions.
- Conversation history.
- Repository context.
- Retrieved files.
- Tool results.

Therefore, context management must include both runtime configuration and agent-side prompt reduction.

### Acceptance criteria

Select the configuration that offers the best reliable task completion within memory constraints.

Do not maximize context length simply because the runtime permits it.

## 8. Investigation D — Reproducible Benchmarking

### Objective

Measure local AI performance in terms relevant to software engineering.

### Metrics

| Metric | Purpose |
|---|---|
| Model load time | Startup overhead |
| Time to first token | Responsiveness |
| Prompt processing speed | Large-context performance |
| Output tokens per second | Generation throughput |
| Peak memory | Hardware feasibility |
| Tool-call success rate | Agent compatibility |
| Task completion rate | Practical capability |
| Task duration | Developer productivity |
| Retry count | Reliability |
| Human correction time | Output quality |
| Cost per successful task | Economic efficiency |

### Benchmark workloads

**Workload 1: Simple coding**

Generate a small function and accompanying tests.

**Workload 2: Repository comprehension**

Read a small repository and explain a selected component.

**Workload 3: Bug fixing**

Diagnose and repair a deliberately introduced defect.

**Workload 4: Refactoring**

Modify multiple files while preserving existing tests.

**Workload 5: Agent workflow**

Read files, edit code, execute tests, inspect failures, and correct the implementation.

### Measurement procedure

- Use a fixed repository revision.
- Record model and runtime versions.
- Use consistent prompts and settings.
- Repeat tests multiple times.
- Separate cold-start and warm-start measurements.
- Record successful and failed attempts.
- Compare outputs against automated tests and human review.

### Economic model

Measure:

```text
Total Cost =
    Hardware Amortization
  + Electricity
  + Cloud Subscription
  + Engineering Time
  + Retry and Correction Costs
```

Then calculate:

```text
Cost per Successful Task =
    Total Attributable Cost
    -----------------------
    Successfully Completed Tasks
```

Hardware already owned should also be evaluated using marginal operating cost, separately from full ownership cost.

Avoid treating subscription prices as direct equivalents of token consumption.

## 9. Investigation E — Hybrid Model Routing

### Objective

Use local Qwen for suitable tasks and cloud Kimi for tasks where local execution is unreliable or inefficient.

### Initial routing policy

| Task category | Preferred route |
|---|---|
| Small code generation | Local |
| Documentation | Local |
| Simple refactoring | Local after validation |
| Small bug fixes | Local after validation |
| Complex debugging | Cloud |
| Large repository analysis | Cloud unless local benchmarks justify otherwise |
| Multi-file architectural changes | Cloud initially |
| Repeated deterministic transformations | Local where suitable |
| Failed local tool workflow | Diagnose or escalate |

### Routing rules

1. Begin with explicit, observable routing.
2. Do not implement an autonomous router before gathering baseline data.
3. Escalate on capability, reliability, or latency thresholds.
4. Avoid repeated local retries when they are unlikely to succeed.
5. Require human review for significant changes.
6. Respect data-classification restrictions before cloud escalation.

### Future improvement

A routing component could eventually consider:

- Task complexity.
- Estimated prompt size.
- Required tools.
- Model capability.
- Recent failure rates.
- Expected completion time.
- Subscription availability.
- Privacy requirements.

The initial implementation should remain simple and auditable.

## 10. Investigation F — Remote Access

### Objective

Access the Mac mini's local AI environment remotely from an iPad mini or another authorized device.

### Preferred solution

Tailscale.

### Proposed topology

```mermaid
flowchart LR
    A[iPad mini] --> B[Tailscale]
    B --> C[Mac mini]
    C --> D[Local AI Runtime]
    D --> E[Qwen]
```

### Security requirements

- Restrict access to authorized devices.
- Apply appropriate Tailscale access policies.
- Avoid exposing the inference API to the public internet.
- Authenticate and authorize access to sensitive services.
- Keep model and runtime software updated.
- Avoid storing credentials in repository configuration.
- Test reconnection and failure recovery.

### Important distinction

Remote inference access is not equivalent to a complete remote development desktop.

For Warp and other GUI-based workflows, remote desktop or an appropriate terminal-access solution may still be required.

### Acceptance criteria

- Authorized remote clients can reach the service.
- Unauthorized clients cannot access it.
- Remote inference works without public port forwarding.
- Network interruptions are handled predictably.
- Latency is acceptable for intended workloads.

## 11. Implementation Roadmap

### Phase 1 — Baseline

Deliverables:

- Inventory current model and runtime versions.
- Capture configuration.
- Establish reproducible benchmark tasks.
- Record current failures.
- Create rollback documentation.

### Phase 2 — Runtime Evaluation

Deliverables:

- LM Studio test environment.
- Equivalent model configuration where possible.
- MLXServe versus LM Studio benchmark results.
- Runtime comparison report.

### Phase 3 — Agent Compatibility

Deliverables:

- Tool-calling compatibility tests.
- OpenCode integration results.
- Failure classification.
- Recommended fixes or workarounds.

### Phase 4 — Optimization

Deliverables:

- Context-window recommendation.
- KV-cache configuration.
- Prompt-size management guidelines.
- Performance benchmark report.

### Phase 5 — Routing

Deliverables:

- Explicit local/cloud routing policy.
- Task-based model selection guidelines.
- Escalation and fallback rules.
- Cost-per-successful-task analysis.

### Phase 6 — Remote Operation

Deliverables:

- Tailscale connectivity design.
- Security configuration.
- iPad remote-access validation.
- Operational documentation.

## 12. Proposed Repository Artifacts

The investigation can produce the following artifacts:

```text
local-large-language-models-management/
├── memo.md
├── investigations/
│   └── local-inference-runtime/
│       ├── README.md
│       ├── baseline.md
│       ├── runtime-comparison.md
│       ├── tool-calling.md
│       ├── memory-optimization.md
│       ├── benchmark-results.md
│       └── recommendations.md
├── benchmarks/
│   ├── workloads/
│   ├── results/
│   └── README.md
├── configurations/
│   ├── mlxserve/
│   ├── lm-studio/
│   └── opencode/
└── operations/
    ├── routing.md
    ├── remote-access.md
    └── rollback.md
```

These paths are proposed and should be reconciled with the existing repository structure before implementation.

Follow the Rule of Existing Gravity: inspect existing documentation, conventions, and automation before introducing new structures.

## 13. Risks and Mitigations

| Risk | Mitigation |
|---|---|
| Runtime migration breaks working setup | Parallel evaluation and rollback |
| Model exceeds available memory | Controlled context and quantization |
| Tool-call incompatibility | Protocol-level tests |
| Local inference too slow | Task-based routing |
| Large prompts cause timeouts | Context reduction and diagnostics |
| Remote endpoint exposure | Tailscale access controls |
| Cloud costs increase | Subscription-aware routing |
| Benchmark results are misleading | Repeatable real coding tasks |
| Course guidance becomes outdated | Verify against current official documentation |

## 14. Decision Record

**Proposed decision:** Adopt the Master.dev course as a reference for improving Local LLMs Management.

**Adopt immediately:**

- Runtime benchmarking methodology.
- Memory and context optimization techniques.
- Coding-agent integration validation.
- Tool-call compatibility testing.
- Private remote access patterns.

**Evaluate before adoption:**

- LM Studio as an alternative to MLXServe.
- Pi as a lightweight agent harness.
- Alternative model formats.
- Larger context windows.
- Automated model routing.

**Do not adopt without evidence:**

- Replacing the existing runtime.
- Purchasing additional hardware.
- Moving all workloads to local inference.
- Treating local inference as economically free.
- Assuming API compatibility implies reliable agent operation.

## 15. Success Criteria

The initiative succeeds when:

1. Local coding-agent workflows complete reliably.
2. Tool-call interoperability problems are resolved or bypassed safely.
3. Runtime performance is measured reproducibly.
4. Memory settings are appropriate for the Mac mini.
5. Developers can switch predictably between local and cloud models.
6. Remote access is secure and operational.
7. Local inference reduces attributable costs for selected workloads without unacceptable productivity loss.
8. Operational documentation supports repeatable setup and recovery.

## 16. Final Recommendation

**ADOPT — HIGH PRIORITY.**

The course is especially valuable because it connects model configuration, inference performance, agent integration, and remote operation.

However, the primary engineering objective is not simply to maximize local token generation.

The objective is to build a reliable and economically effective local AI coding capability.

The recommended first action is to establish the existing MLXServe baseline and run a controlled LM Studio comparison, emphasizing end-to-end OpenCode tool-calling reliability.

The existing local Qwen and cloud Kimi hybrid architecture should remain intact until benchmark evidence supports a change.

## 17. References

### Primary course

[1] Master.dev — Own Your AI Stack with Local Models.
https://master.dev/courses/local-ai/

### Runtime documentation

[2] LM Studio — Official documentation.
https://lmstudio.ai/docs

[3] Apple MLX — Official GitHub repository.
https://github.com/ml-explore/mlx

[4] MLX LM — Official GitHub repository.
https://github.com/ml-explore/mlx-lm

### Models and coding agents

[5] Qwen — Official model organization.
https://huggingface.co/Qwen

[6] OpenCode — Official documentation.
https://opencode.ai/docs/

[7] OpenCode — Official GitHub repository.
https://github.com/anomalyco/opencode

### Remote connectivity

[8] Tailscale — Official documentation.
https://tailscale.com/kb

### API interoperability

[9] OpenAI — Chat Completions API reference.
https://platform.openai.com/docs/api-reference/chat

[10] MLX LM — Issue tracker, including tool-calling interoperability investigations.
https://github.com/ml-explore/mlx-lm/issues/607

### Additional background

[11] Hugging Face — Model Hub.
https://huggingface.co/models

[12] GGUF — llama.cpp documentation and repository.
https://github.com/ggml-org/llama.cpp

---

## 18. Status

Status: Proposed.

Owner: Local LLMs Management.

Next action: Establish baseline benchmarks and launch the MLXServe versus LM Studio investigation.

Implementation requires validation against the current repository, installed software versions, and available hardware resources.
  
