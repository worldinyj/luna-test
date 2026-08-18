# Luna Chat Coder — Project Purpose

## 1. Purpose

Luna Chat Coder is a repository template and embedded Agent Skill for making software development from ordinary chat more reliable, reproducible, and recoverable.

Its purpose is **not** to provide an application runtime or a replacement development framework. Instead, it gives an AI coding agent a set of repository-local rules for working safely with a real GitHub repository while using a disposable chat sandbox as the normal development environment.

In short:

> **Luna Chat Coder connects conversational AI development with reliable repository-based engineering.**

## 2. The problem Luna addresses

Chat-based coding is useful, but it has several practical weaknesses:

- a chat sandbox can reset, disappear, or have resource and duration limits;
- required runtimes, SDKs, compilers, libraries, or other inputs may not initially be available;
- conversation history is good at preserving intent but is not a reliable source for reconstructing exact source bytes;
- GitHub Actions can provide remote execution, but using it for every task adds workflow, startup, artifact, and cleanup overhead;
- multiple humans, agents, chats, branches, or CI jobs may change the same repository concurrently.

Luna addresses these problems by establishing a clear operating policy:

```text
Repository / GitHub
        ↓
exact source identity
        ↓
Chat sandbox
(primary development environment)
        ↓
edit → build → test → debug
        ↓
only when a real gap exists
        ↓
GitHub Actions mission
        ↓
verified durable result
```

## 3. Core design principle

The central principle is:

> **Sandbox first, remote only for a real gap.**

The AI should first recover the exact target repository state, establish it in the sandbox, inspect the available capabilities, and perform normal development there.

GitHub Actions is a fallback boundary rather than the default workstation. It is used only when it provides a genuine capability, transport, or execution advantage that the sandbox cannot safely provide.

## 4. What Luna does

For substantial repository work, Luna's embedded skill instructs the agent to:

1. discover the repository's agent instructions;
2. resolve the exact branch, PR head, or commit to work from;
3. materialize and verify that exact source state before editing;
4. inspect existing sandbox capabilities before acquiring additional tools;
5. follow the repository's own runtime, dependency, build, and test requirements;
6. perform editing, building, testing, and debugging in the sandbox when possible;
7. use a bounded GitHub Actions mission only for a real capability or execution gap;
8. publish verified changes through the simplest reliable GitHub mechanism;
9. recover from lost conversational or sandbox context using durable Git/GitHub evidence;
10. report only checks and operations that actually occurred.

## 5. Why GitHub is important

GitHub is treated as the durable source of exact repository state.

Luna prefers recovery in this order:

```text
commit / PR head
    > immutable Git or Actions artifact
    > surviving sandbox working tree
    > conversation reconstruction
```

This prevents the agent from rebuilding a substantial change from conversational memory when exact source bytes already exist in Git.

Before publishing substantial work, Luna also expects the agent to bind the change to an expected base commit and deliberately handle a moving base instead of silently overwriting concurrent work.

## 6. Why GitHub Actions is not the default

Luna distinguishes three legitimate uses for an Actions mission:

- **Supply:** obtain a dependency, runtime, SDK, compiler, native library, generated input, or other external capability that the sandbox cannot obtain directly.
- **Exact transport:** move a large or complex verified change as a deterministic patch/bundle when that is safer than repeated file operations.
- **Degraded remote execution:** continue development remotely when the sandbox itself is unavailable or cannot sustain the required work.

The design deliberately discourages blind retries. Failures should be inspected and diagnosed before repeating an operation.

## 7. Repository-local architecture

The repository implements this purpose through a small set of documents:

```text
AGENTS.md
    ↓
    discovery entry point

.agents/skills/luna-chat-coder/
    ├── SKILL.md
    │     canonical operating policy
    │
    └── references/
          ├── actions-missions.md
          │     bounded Actions mission rules
          ├── recovery.md
          │     recovery and source-state rules
          └── design-rationale.md
                maintainer design memory
```

`SKILL.md` is the canonical machine-oriented policy. `AGENTS.md` provides a small entry point that directs an agent to it before substantial chat-based development.

## 8. What Luna does not do

Luna is intentionally not:

- an application framework;
- a programming language or runtime;
- a replacement for a repository's own engineering instructions;
- a permanent remote development server;
- a requirement to use GitHub Actions for every task;
- a reason to require direct access to the user's personal computer.

The target repository remains responsible for defining its own technology stack, services, tests, and engineering method.

## 9. Intended outcome

The desired outcome is a development workflow in which the user can provide a repository and a development task in ordinary chat while the agent handles the engineering mechanics reliably:

```text
User intent
    ↓
Repository discovery
    ↓
Exact source recovery
    ↓
Sandbox-first development
    ↓
Build / test / verification
    ↓
Fallback only when necessary
    ↓
Exact GitHub publication
    ↓
Evidence-based completion report
```

Therefore, the project's fundamental purpose is to make **chat-based software development behave more like disciplined repository engineering without turning the chat environment into a pretend persistent workstation**.

## 10. Summary

**Luna Chat Coder is a continuity and fallback layer for AI-assisted software development.** It combines repository-local agent instructions, exact Git/GitHub state, sandbox-first execution, bounded GitHub Actions missions, and recovery rules so that an AI agent can work on real repositories with less state loss, less unnecessary remote execution, and stronger evidence for what was actually changed and tested.
