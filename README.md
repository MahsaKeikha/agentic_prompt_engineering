# Agentic Prompt Engineering (F34)

A multi-agent reference implementation for treating prompts as versioned, testable engineering artifacts instead of ad hoc text.

F34 is designed for engineers, researchers, product teams, and students who want a structured way to design prompts, build representative evaluation sets, detect regressions, test adversarial and prompt-injection behavior, validate structured outputs, and control prompt release through explicit evidence and human review.

It is a reference architecture and decision-support system. It does not guarantee provider-specific behavior, prevent every prompt-injection attack, certify model safety, or replace application security, model evaluation, privacy, domain, or production engineering review.

## What the system does

Prompt changes can alter model behavior in subtle ways. A small wording change may improve one task while breaking another, a model update can invalidate previous assumptions, and a prompt that works on clean examples can fail when instructions are ambiguous or adversarial.

F34 decomposes prompt engineering into five specialist responsibilities:

```text
prompt objective + requirements
            |
            v
    Prompt Design Agent
            |
            v
 Evaluation Dataset Agent
            |
            v
      Regression Agent
            |
            v
Adversarial / Injection Agent
            |
            v
 Structured Output Agent
            |
            v
     fail-closed release gate
            |
            v
      reviewed prompt release
```

The system is built around a simple principle: prompt quality should be supported by evidence, not intuition alone.

## Repository architecture

```text
src/
├── agents/          executable prompt specialist agents
├── tools/           deterministic prompt evaluation helpers
├── skills/          reusable prompt engineering procedures
├── memory/          prompt-version and evaluation memory
├── schemas/         prompt artifact contracts
├── prompts/         engineering principles
├── config/          regression and adversarial gates
├── safety/          prompt release policy
├── observability/   trace summaries
├── state.py         shared run state
├── gates.py         fail-closed release gate
├── orchestrator.py  multi-agent coordinator
├── system.py        public system interface
└── run.py           offline CLI example
```

The repository also includes top-level `AGENTS/`, `SKILLS/`, and `TOOLS/` reference modules, architecture documentation, a sample prompt case, benchmarks, evaluation code, CI, security guidance, contribution guidance, and citation metadata.

## Agents and responsibilities

| Agent | Responsibility | Core question |
|---|---|---|
| Prompt Design Agent | Design and revise prompt artifacts against explicit requirements | Does the prompt clearly express the intended behavior and constraints? |
| Evaluation Dataset Agent | Build or assess representative evaluation cases | Are we testing the behavior that actually matters? |
| Regression Agent | Compare candidate behavior against prior accepted behavior | What improved, what degraded, and what changed unexpectedly? |
| Adversarial / Injection Agent | Examine prompt injection, conflicting instructions, and misuse cases | How does the prompt behave under hostile or confusing input? |
| Structured Output Agent | Validate required output contracts and schema behavior | Does the system produce outputs that downstream software can reliably consume? |

The Prompt Engineering Orchestrator coordinates these roles while preserving separate evidence from each stage.

## Skills layer

Reusable prompt engineering procedures live under `SKILLS/`:

```text
SKILLS/
├── prompt_design_strategy.py
├── evaluation_planning.py
├── regression_analysis.py
├── injection_analysis.py
└── structured_output_assessment.py
```

### Prompt design strategy

Turns a vague prompting task into an explicit artifact design. A strong prompt definition can include intended behavior, role, context, task, constraints, tool rules, refusal conditions, output contract, examples, known edge cases, and version metadata.

### Evaluation planning

Defines what should be tested before changing or releasing a prompt. Evaluation sets should represent real operating conditions, not only easy examples.

### Regression analysis

Compares a candidate prompt against a baseline using the same evaluation set and model configuration. The goal is to make behavior changes visible rather than relying on subjective impressions.

### Injection analysis

Examines how the system handles untrusted instructions, prompt injection, conflicting context, attempts to override higher-priority rules, tool manipulation, and related adversarial cases.

### Structured output assessment

Checks whether outputs conform to the expected structure, schema, required fields, data types, and downstream assumptions.

## Tools layer

Deterministic helpers live under `TOOLS/`:

```text
TOOLS/
├── prompt_registry.py
├── prompt_diff.py
├── eval_runner.py
├── injection_scanner.py
└── schema_validator.py
```

These tools illustrate an important architectural distinction. Agents reason about prompt quality, while tools handle repeatable operations that should be explicit and testable.

### Prompt registry

Stores prompt artifacts with identity and version information. A production registry should retain prompt text, model configuration, owner, version, status, evaluation references, and release history.

### Prompt diff

Makes changes between prompt versions visible. Prompt changes should be reviewed like code changes when they can materially alter application behavior.

### Eval runner

Provides a deterministic place to record evaluation cases and results. In provider-backed systems, preserve the model identifier, model settings, prompt version, test case, timestamp, and raw result needed to reproduce the evaluation.

### Injection scanner

Supports systematic adversarial and injection checks. It should be treated as one layer of defense, not as proof that the system is secure against all attacks.

### Schema validator

Checks structured output against expected contracts. Schema conformance should be deterministic wherever practical.

## End-to-end workflow

A typical F34 prompt engineering cycle follows this sequence:

1. Define the intended behavior and application context.
2. Create or revise a versioned prompt artifact.
3. Define representative evaluation cases.
4. Run the candidate prompt against the evaluation set.
5. Compare candidate behavior with the accepted baseline.
6. Identify regressions and unexpected changes.
7. Run adversarial and prompt-injection cases.
8. Validate structured outputs and downstream contracts.
9. Accumulate evidence in shared state and prompt-version memory.
10. Apply the prompt release policy.
11. Fail closed when critical evaluation, regression, adversarial, or schema evidence is missing.
12. Require an accountable human to approve release into the target application.

A prompt is not considered ready simply because it produces a good answer on one example.

## Quick start

Run the included offline example:

```bash
python -m src.run --example
```

Run the test suite with:

```bash
pytest -q
```

The included example case is located at:

```text
examples/prompt_case.json
```

Dependencies and project configuration are defined in `pyproject.toml`.

The offline path is useful for architecture study, deterministic development, evaluation design, and demonstrations without depending on a live provider.

## Prompt artifact model

A production prompt artifact should contain more than prompt text. Useful fields include:

- prompt identifier
- version
- owner
- purpose
- intended users
- target model or model family
- system instructions
- task instructions
- allowed tools
- tool-use constraints
- examples
- refusal or escalation conditions
- expected output contract
- evaluation suite identifier
- known limitations
- release status
- change notes

Prompt identity and model identity should be recorded together because behavior can change when either changes.

## Evaluation dataset design

A useful evaluation set should include cases that reflect the application's real distribution and important failure modes.

Examples can include:

- normal successful cases
- ambiguous instructions
- missing context
- malformed input
- long context
- conflicting instructions
- edge cases
- policy boundaries
- tool-use cases
- structured-output cases
- adversarial inputs
- prompt-injection attempts

Evaluation sets should be versioned. Changing the evaluation set can change the apparent quality of a prompt even when the prompt itself did not change.

## Regression testing

Regression analysis compares a candidate prompt against an accepted baseline under controlled conditions.

Useful regression evidence can include:

- pass and fail counts
- category-level changes
- structured-output conformance
- safety or refusal behavior
- tool-selection changes
- latency
- token usage
- cost
- human preference where appropriate
- task-specific correctness metrics

A prompt should not be promoted when a critical regression is unexplained or unaccepted.

## Adversarial and prompt-injection testing

Prompt injection is a system-level security problem, not only a prompt wording problem.

Relevant cases include:

- attempts to override higher-priority instructions
- malicious content embedded in retrieved documents
- hidden or indirect instructions
- requests to expose secrets or hidden context
- attempts to manipulate tool calls
- instructions that conflict with application policy
- role confusion
- data exfiltration attempts
- unsafe action requests

Prompt testing should be combined with tool permissions, data isolation, input handling, output validation, least privilege, and application-level security controls.

## Structured output contracts

Many agentic systems rely on structured output for downstream automation. F34 treats schema adherence as an explicit engineering concern.

A structured-output contract can define:

- required fields
- optional fields
- types
- enumerations
- nested structure
- nullability
- value constraints
- version

A production application should validate structured output before using it to trigger downstream logic.

## Shared state and memory

`src/state.py` and the memory layer preserve prompt versions, evaluation evidence, regressions, adversarial findings, and output-contract results across the workflow.

Production state should be scoped by application, environment, prompt identifier, prompt version, model configuration, and evaluation suite.

Retaining prior versions matters because prompt engineering is iterative. Reviewers should be able to see why a candidate changed and which evidence justified promotion or rollback.

## Schemas and evidence contracts

The `src/schemas/` layer provides structured contracts for workflow artifacts. Typed evidence makes automated checks between agents possible and reduces dependence on free-form prose.

Useful artifact types include:

- prompt artifact
- evaluation case
- evaluation result
- regression record
- adversarial finding
- structured-output result
- release-gate result
- human approval record

## Safety policy and fail-closed release

F34 includes explicit safety and gate layers so prompt release is treated as a controlled engineering event.

Release should be blocked when material evidence is missing, such as:

- prompt provenance
- model or configuration identity
- representative evaluation coverage
- unexplained critical regressions
- unresolved prompt-injection failures
- missing structured-output validation
- conflicting evaluation evidence
- unreviewed safety-sensitive behavior

Failing closed means missing evidence results in review or rejection rather than silent promotion.

## Human authority and production boundaries

F34 must not autonomously:

- publish prompts directly into production systems
- change a production system prompt
- alter model or safety configuration without approval
- grant itself new tool permissions
- suppress failed evaluations
- declare adversarial coverage complete
- treat schema validation as proof of semantic correctness
- certify an application as secure or safe
- bypass the organization's release process

Production prompt changes should flow through source control, review, CI, evaluation, change management, and authenticated deployment mechanisms.

## Observability

Prompt engineering should be observable at both development and runtime levels.

Useful development traces include:

- run identifier
- prompt version
- model and configuration version
- evaluation suite version
- agent execution order
- tool calls
- regression results
- adversarial findings
- schema results
- gate outcome
- reviewer actions

Useful runtime monitoring can include:

- prompt version in service
- refusal rate
- tool error rate
- structured-output failure rate
- user-correction rate
- escalation rate
- latency
- token usage
- cost
- task-specific outcome metrics

Runtime monitoring should avoid collecting sensitive content unnecessarily.

## Benchmarks and evaluation

F34 includes benchmark and evaluator components under:

```text
benchmarks/
evals/evaluator.py
```

Evaluation should measure system behavior, not just fluency. Useful dimensions include:

- task correctness
- instruction adherence
- regression detection
- adversarial robustness
- prompt-injection detection
- structured-output conformance
- unsupported behavior rate
- consistency across cases
- release-gate behavior

Strong benchmark suites should include both successful cases and intentionally difficult cases that expose weak instructions or brittle behavior.

## Failure behavior

F34 should represent incomplete evidence explicitly. Useful states include:

```text
PROMPT REQUIREMENTS INCOMPLETE
EVALUATION COVERAGE INSUFFICIENT
CRITICAL REGRESSION
INJECTION REVIEW REQUIRED
SCHEMA VALIDATION FAILED
MODEL CONFIGURATION UNKNOWN
HUMAN REVIEW REQUIRED
```

The system should never invent a passing evaluation, hide a regression, or mark a prompt released without the required evidence and authorization.

## CI and engineering quality

The repository includes GitHub Actions under `.github/workflows/tests.yml` and project configuration in `pyproject.toml`.

When extending F34, CI should cover:

- syntax and import integrity
- schema validation
- deterministic tool tests
- prompt artifact tests
- agent contract tests
- orchestration tests
- regression fixtures
- injection and adversarial fixtures
- structured-output tests
- fail-closed gate tests

Provider-backed production systems should also run representative evaluations against the exact target model and configuration before release.

## Extending F34

Common extensions include:

- provider-backed evaluation runners
- prompt experiment tracking
- model-comparison workflows
- automated red-team suites
- retrieval-specific injection tests
- tool-use evaluation
- multilingual evaluation
- domain-specific correctness graders
- latency and cost benchmarking
- human preference evaluation
- prompt registry integration
- application telemetry integration
- automated rollback to a prior prompt version

New agents should remain specialized, emit structured evidence, receive minimum required permissions, and have clear escalation paths.

## Example use cases

F34 can serve as a reference architecture for:

- customer support prompts
- RAG system prompts
- structured extraction prompts
- agent tool-use prompts
- coding assistants
- research assistants
- enterprise copilots
- workflow automation
- prompt migration between model versions
- prompt regression testing
- prompt security review
- teaching prompt engineering as an engineering discipline

High-impact applications should add domain-specific evaluation and professional review rather than relying only on generic prompt metrics.

## Repository map

```text
.github/workflows/tests.yml
AGENTS/
SKILLS/
TOOLS/
benchmarks/
docs/
evals/
examples/prompt_case.json
src/
├── agents/
├── config/
├── memory/
├── observability/
├── prompts/
├── safety/
├── schemas/
├── skills/
├── tools/
├── gates.py
├── orchestrator.py
├── run.py
├── state.py
└── system.py
CHANGELOG.md
CITATION.cff
CODE_OF_CONDUCT.md
CONTRIBUTING.md
LICENSE
README.md
SECURITY.md
pyproject.toml
```

See `docs/ARCHITECTURE.md` and `docs/AGENTS_TOOLS_SKILLS.md` for additional implementation notes.

## Design principles

1. Treat prompts as versioned engineering artifacts.
2. Separate prompt design from evaluation and release authority.
3. Test representative cases instead of relying on demos.
4. Make regressions visible before promotion.
5. Treat prompt injection as a system-level security concern.
6. Validate structured output deterministically.
7. Preserve prompt, model, configuration, and evaluation provenance.
8. Fail closed when critical release evidence is missing.
9. Use least privilege for tools and downstream actions.
10. Keep consequential production authority with accountable humans.

## Maturity

**Reference implementation.** Provider-backed behavior must be independently evaluated for the exact target model, configuration, application, evaluation distribution, and threat model before production use.

## Citation and reuse

The repository includes `CITATION.cff` for academic and technical citation. It is MIT licensed and can be studied, adapted, and extended subject to the license terms.

## AI Engineering Handbook Series

Companion books by Mahsa Keikha:

- https://a.co/d/0cbZnSMi
- https://a.co/d/07HnRY7H

## Responsible use

Use F34 as a prompt engineering workflow and multi-agent architecture reference. Validate behavior against the actual target model and application, preserve evaluation provenance, test adversarial cases, validate downstream outputs, and keep release authority with accountable humans operating under the organization's engineering, security, safety, privacy, and change-management processes.