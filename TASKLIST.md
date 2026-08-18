# TASKLIST — Luna Chat Coder Python Project

**Status:** Planning only — do not implement yet  
**Source:** `PRD.md` and the current Luna repository policy

## Phase 0 — Confirm scope and baseline

- [ ] Confirm that this phase is documentation/planning only; no Python implementation in this change.
- [ ] Preserve the existing `.agents/skills/luna-chat-coder/` skill unchanged unless a future implementation task explicitly requires policy changes.
- [ ] Review `README.md`, `AGENTS.md`, `TEST.md`, `SKILL.md`, `actions-missions.md`, and `recovery.md` before implementation begins.
- [ ] Identify any contradictions between the PRD and the current repository policy before writing code.
- [ ] Confirm Python version support target (initial proposal: Python 3.11+).

## Phase 1 — Python project foundation

- [ ] Create `pyproject.toml` with package metadata and supported Python version.
- [ ] Choose a minimal build backend and dependency set.
- [ ] Create `src/luna_chat_coder/` package.
- [ ] Create `src/luna_chat_coder/__init__.py` with package version.
- [ ] Establish a test configuration compatible with the selected test runner.
- [ ] Add `tests/` package/directory.
- [ ] Add basic package-installation smoke test.

## Phase 2 — Domain models

- [ ] Implement `RepositoryState` model.
  - [ ] Repository identifier.
  - [ ] Branch/ref support.
  - [ ] Commit SHA support and validation.
  - [ ] Optional PR identity.
  - [ ] Source verification state.
- [ ] Implement `Task` model.
  - [ ] Task identifier.
  - [ ] Repository state.
  - [ ] Description.
  - [ ] Expected base SHA.
  - [ ] Required capabilities.
  - [ ] Verification requirements.
  - [ ] Lifecycle status.
- [ ] Implement `CapabilityInventory` model.
  - [ ] Runtime/tool availability.
  - [ ] Network availability.
  - [ ] Repository/Git capabilities.
  - [ ] Relevant execution capabilities.
- [ ] Implement `Mission` model.
  - [ ] Mission identity.
  - [ ] Mission role.
  - [ ] Expected source SHA.
  - [ ] Inputs.
  - [ ] Outputs.
  - [ ] Terminal state.
  - [ ] Evidence metadata.
- [ ] Implement `VerificationResult` model.
  - [ ] Check name.
  - [ ] Success/failure.
  - [ ] Exit status.
  - [ ] Output summary.
  - [ ] Optional run metadata.
- [ ] Add serialization/deserialization suitable for CLI input/output.
- [ ] Add unit tests for valid and invalid model instances.

## Phase 3 — Validation

- [ ] Create `validation.py`.
- [ ] Validate repository identifiers.
- [ ] Validate commit SHA format when exact source identity is required.
- [ ] Validate task completeness.
- [ ] Validate required capabilities.
- [ ] Validate mission roles.
- [ ] Validate mission source identity.
- [ ] Validate mission inputs/outputs and terminal state.
- [ ] Produce clear, actionable validation errors.
- [ ] Add negative tests for ambiguous or incomplete state.

## Phase 4 — Execution planner

- [ ] Create `planner.py`.
- [ ] Define planner outcomes:
  - [ ] `sandbox`.
  - [ ] `actions_mission`.
  - [ ] `blocked`.
- [ ] Implement sandbox-first decision logic.
- [ ] Implement capability-gap detection.
- [ ] Ensure Actions is selected only when a declared capability/transport/execution gap exists.
- [ ] Ensure planner never executes an Actions workflow.
- [ ] Ensure planner does not invent missing capabilities.
- [ ] Add deterministic unit tests covering normal, fallback, and blocked scenarios.

## Phase 5 — CLI

- [ ] Create `cli.py`.
- [ ] Add version command/output.
- [ ] Add task validation command.
- [ ] Add planning command that reports the recommended execution mode.
- [ ] Define a simple input format (for example JSON) for task definitions.
- [ ] Produce machine-readable output where practical.
- [ ] Produce concise human-readable validation errors.
- [ ] Ensure CLI works without GitHub credentials or network access.
- [ ] Add CLI tests using representative valid and invalid inputs.

## Phase 6 — Documentation integration

- [ ] Update `README.md` to explain that the repository now contains a Python implementation in addition to the Agent Skill.
- [ ] Update `README.ko.md` consistently.
- [ ] Add Python installation/usage instructions.
- [ ] Document the distinction between the Python core and the Luna Agent Skill.
- [ ] Document that v0.1 does not execute GitHub Actions or operate a sandbox.
- [ ] Keep `TEST.md` aligned with the project's purpose after implementation begins.
- [ ] Add links between PRD, TASKLIST, Python package documentation, and Agent Skill where useful.

## Phase 7 — Quality and verification

- [ ] Run the full unit test suite in a clean environment.
- [ ] Run package installation/build checks.
- [ ] Run CLI smoke tests.
- [ ] Run static/type checks if selected during implementation.
- [ ] Verify tests do not require network access.
- [ ] Verify no credentials or generated secrets are committed.
- [ ] Verify the implementation does not contradict `SKILL.md`.
- [ ] Verify exact repository-state concepts use commit SHA where appropriate.
- [ ] Verify completion reporting reflects actual executed checks only.

## Phase 8 — Future integration boundaries (deferred)

These tasks are **not part of the initial implementation**. They should only begin after the core Python project is stable.

- [ ] Design GitHub adapter interface.
- [ ] Implement read-only GitHub repository/commit inspection.
- [ ] Design sandbox adapter interface.
- [ ] Design Actions mission adapter interface.
- [ ] Add exact patch/bundle transport support.
- [ ] Add durable task-state storage if justified.
- [ ] Add richer verification/reporting.
- [ ] Add CI workflow for the Python package.
- [ ] Add policy/configuration profiles.
- [ ] Evaluate an agent-facing API.

## Definition of Done for v0.1

- [ ] `pyproject.toml` exists and the package installs cleanly.
- [ ] Core domain models are implemented and tested.
- [ ] Validation is deterministic and tested.
- [ ] Planner correctly models sandbox-first/fallback/blocked decisions.
- [ ] CLI can validate and plan a task without credentials or network access.
- [ ] Automated tests pass in a clean environment.
- [ ] Documentation explains the Python project and its limits.
- [ ] Existing Luna Agent Skill remains intact and consistent with the implementation.
- [ ] No GitHub/Actions/sandbox integration is falsely represented as implemented.
