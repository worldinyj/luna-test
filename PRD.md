# PRD — Luna Chat Coder Python Project

**Status:** Draft / planning only  
**Version:** 0.1  
**Scope:** Convert the current `luna-test` repository from a documentation/Agent Skill template into a small, testable Python project without replacing Luna's existing repository-local policy.

## 1. Product overview

Luna Chat Coder currently provides a repository-local Agent Skill and documentation for reliable software development from ordinary chat. Its central policy is **sandbox first, remote only for a real gap**, with GitHub as durable source truth and bounded GitHub Actions missions as fallback execution.

The next step is to turn this repository into a **small Python project that can represent, validate, and reason about the core Luna workflow as executable software**, while keeping the existing documentation and Agent Skill as the authoritative description of the policy.

The first implementation should deliberately be small. It should establish a clean Python package, a CLI-oriented foundation, data models for Luna tasks/missions, validation of required state, and automated tests. It should not attempt to implement a complete autonomous coding agent, GitHub client, sandbox runtime, or Actions orchestrator in v0.1.

## 2. Problem statement

The current repository describes a robust workflow in Markdown, but the workflow itself is not yet represented by executable Python structures. That makes it difficult to:

- validate Luna task inputs consistently;
- represent repository state and bounded Actions missions as structured data;
- test policy-oriented behavior automatically;
- evolve the project from documentation into a maintainable software component.

The Python project should provide a small, deterministic foundation without pretending to perform capabilities that the current repository does not yet implement.

## 3. Product goals

### Primary goals

1. Create a minimal, idiomatic Python project structure.
2. Represent the essential Luna concepts as typed Python models.
3. Provide deterministic validation and planning behavior for a Luna task.
4. Provide a small CLI that can inspect/validate a task definition locally.
5. Establish automated unit tests from the beginning.
6. Keep the implementation aligned with `README.md`, `AGENTS.md`, `SKILL.md`, and the reference documents.
7. Make the project easy to extend later with GitHub, sandbox, and Actions integrations.

### Non-goals for v0.1

- Direct GitHub API integration.
- Executing GitHub Actions workflows.
- Running an actual coding sandbox.
- Autonomous source-code modification.
- Authentication or credential management.
- A web UI.
- A long-running agent service.
- Replacing the existing Agent Skill with Python logic.

## 4. Target users

### Primary user

A developer or AI-agent maintainer who wants to experiment with Luna as an executable Python project and gradually evolve its documented protocol into testable software.

### Secondary user

An AI coding agent working inside the repository. The project should expose clear types, commands, tests, and documentation that make the intended behavior easy to discover.

## 5. Product concept

The initial Python implementation should model a simple lifecycle:

```text
Task definition
      ↓
Repository state
      ↓
Capability inventory
      ↓
Policy decision
      ↓
Normal sandbox path OR bounded fallback mission
      ↓
Verification result
      ↓
Completion report
```

For v0.1, these are **models and deterministic planning/validation operations**, not real execution engines.

## 6. Core domain concepts

The initial package should define clear typed representations for at least:

### RepositoryState

Represents the durable source identity needed for safe work.

Suggested fields:

- repository identifier (`owner/name` or equivalent);
- branch or ref, optional;
- commit SHA, required for exact state where applicable;
- PR number, optional;
- dirty/working-state information where relevant;
- source verification status.

### Task

Represents a requested development task.

Suggested fields:

- task identifier;
- repository;
- task description;
- expected base SHA when known;
- required capabilities;
- verification requirements;
- current lifecycle status.

### CapabilityInventory

Represents capabilities already available to the development environment.

Examples:

- Python/runtime availability;
- Git availability;
- network availability;
- required tool/SDK presence;
- test/build command availability.

### Mission

Represents a bounded fallback operation, consistent with Luna's `Actions mission` terminology.

Suggested fields:

- mission identifier;
- purpose/role (`supply`, `transport`, or `degraded_remote_execution`);
- expected source SHA;
- inputs;
- requested outputs;
- terminal status;
- evidence/result metadata.

### VerificationResult

Represents what was actually checked.

Suggested fields:

- command/check name;
- success/failure;
- exit status where applicable;
- concise output summary;
- timestamp or run identifier if useful.

## 7. Functional requirements

### FR-1: Project initialization

The repository shall contain a standard Python project layout with a package, tests, project metadata, and a runnable CLI entry point.

### FR-2: Typed domain models

The project shall expose typed models for repository state, tasks, capabilities, missions, and verification results.

### FR-3: Input validation

Invalid or incomplete task/repository definitions shall produce clear validation errors rather than silently creating ambiguous state.

At minimum, exact-source operations should be able to require a commit SHA when policy demands it.

### FR-4: Policy-aware planning

Given a task and capability inventory, the project shall be able to determine a high-level recommended execution mode:

- `sandbox`
- `actions_mission`
- `blocked`

The planner must not execute either environment in v0.1.

### FR-5: Mission validation

A mission definition shall validate that it has sufficient identity, purpose, inputs, outputs, and terminal-state information for bounded execution.

### FR-6: Verification representation

The project shall make it possible to record only checks that actually ran and their outcomes.

### FR-7: CLI

A minimal CLI shall support at least:

- displaying project/version information;
- validating a task definition;
- showing the planner's recommended execution mode.

The CLI should be deterministic and usable without GitHub credentials.

### FR-8: Tests

Core models, validation, planner decisions, and CLI behavior shall have automated tests.

### FR-9: Documentation alignment

The implementation shall preserve and reference the existing Luna policy rather than silently redefining it.

## 8. Non-functional requirements

- Python 3.11+ unless implementation evidence supports a narrower/broader compatible range.
- Type hints throughout the public package.
- Small dependency footprint.
- Deterministic unit tests with no network dependency.
- Clear separation between domain logic and future integrations.
- No secrets committed to the repository.
- CLI errors should be understandable to a developer and an AI coding agent.
- The project should be usable in an isolated environment.

## 9. Proposed project structure

The implementation is expected to evolve toward:

```text
luna-test/
├── .agents/
│   └── skills/
│       └── luna-chat-coder/
├── src/
│   └── luna_chat_coder/
│       ├── __init__.py
│       ├── models.py
│       ├── planner.py
│       ├── validation.py
│       └── cli.py
├── tests/
│   ├── test_models.py
│   ├── test_validation.py
│   ├── test_planner.py
│   └── test_cli.py
├── pyproject.toml
├── AGENTS.md
├── README.md
├── README.ko.md
├── TEST.md
├── PRD.md
└── TASKLIST.md
```

Exact module names may be adjusted during implementation if a simpler structure better fits the repository.

## 10. Architecture principles

1. **Policy first:** Python implements small, explicit, testable representations of Luna's documented concepts.
2. **No fake integrations:** v0.1 must not claim to control GitHub, Actions, or a sandbox unless it actually does so.
3. **Pure core:** domain models and planning should be usable without network access or credentials.
4. **Integration boundaries:** future GitHub/sandbox/Actions adapters should be separable from core policy logic.
5. **Exact state:** commit SHA remains the authoritative identity for repository state where exactness matters.
6. **Evidence-based completion:** verification objects represent actual checks rather than inferred success.

## 11. Success criteria

The v0.1 project is successful when a clean Python environment can:

1. install the package from the repository;
2. invoke its CLI;
3. create/parse valid Luna task data;
4. reject invalid task/repository state with useful errors;
5. deterministically select sandbox, Actions mission, or blocked based on declared capabilities;
6. validate bounded mission definitions;
7. run the complete automated test suite without network access;
8. preserve the existing Agent Skill and documentation without contradiction.

## 12. Future roadmap

After v0.1 proves the core model, possible later increments are:

- GitHub repository/commit inspection adapter;
- sandbox capability adapter;
- Actions mission adapter;
- exact patch/bundle transport;
- persistent task state;
- richer verification/reporting;
- CI workflow for the Python package;
- configuration and policy profiles;
- optional agent-facing API.

These are explicitly deferred so the first Python implementation remains small and testable.
