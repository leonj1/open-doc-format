---
type: Convention
title: Before Coding
description: Decide whether new code is needed, reuse existing solutions, choose the smallest sufficient change, and find the docs, llms.txt files, and other clients in the repo that the change must also update.
tags: [conventions, agents, planning, reuse, simplicity, yagni, docs, llms-txt, clients, change-impact]
timestamp: 2026-12-28T00:00:00Z
---

# Before Coding

Apply while exploring a request, before choosing an implementation. Read the affected code and trace its callers first; for bugs, identify the shared root cause.

Evaluate these options in order, stopping when the requirement is satisfied:

1. Is the behavior needed now? Omit speculative work.
2. Search the codebase for reusable helpers, types, and patterns before adding equivalents.
3. Prefer a standard-library capability over custom logic.
4. Prefer a native platform capability over another dependency.
5. Reuse an installed dependency when it covers the need.
6. Choose a single clear expression when sufficient.
7. Otherwise, implement only the custom code necessary for the requirement.

Avoid scaffolding and abstractions for hypothetical future uses. Preserve explicit requirements, boundary validation, security, accessibility, and protection against data loss.

Once implementation is necessary, follow [Code Structure and Patterns](/conventions/code-structure.md) and the other conventions. Required interfaces, Fakes, typed objects, and tests still apply.

# Find What Else Must Change

Every code change also checks the repository it is made in for artifacts that describe or consume the changed behavior. Search for them while exploring, and update them in the same change, not a follow-up:

- **Wiki and docs:** `docs/`, a wiki directory or a checked-out GitHub wiki, `README.md`, API references, OpenAPI or JSON schemas, and examples.
- **LLM-facing files:** `llms.txt`, `llms-full.txt`, `AGENTS.md`, `CLAUDE.md`, and skill or prompt files that describe the code.
- **Other clients:** web frontends, iOS and Android apps, CLIs, SDKs, generated client code, and any other consumer in the repo that calls the changed endpoint, schema, or interface.

Search by the changed names: endpoint paths, error kinds, field names, commands, and config keys. When something outside the repo is likely affected, name it in the commit or PR description instead of assuming it will be noticed. Before finishing, check again; a change is incomplete while a doc, `llms.txt`, or client in the repo still describes or depends on the old behavior.

# Citations

[1] Adapted from [Ponytail's decision ladder and safeguards](https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail/SKILL.md).
