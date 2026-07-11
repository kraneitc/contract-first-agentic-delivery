# Contract-First Delivery Guidance

## Purpose

This repository uses contract-first agentic delivery. Durable, repo-owned documents are the source of truth for project intent, scope, decisions, implementation, verification, and delivery status. Chat is a working surface, not the permanent record.

## Core Principles

- Document first, implement second.
- Keep scope explicit, narrow, and reviewable.
- Prefer durable artifacts over hidden chat context.
- Tie every change to a named plan, requirement, issue, or user request.
- Verify changes and record the relevant evidence.
- Update status and planning artifacts when reality changes.
- Prefer the smallest durable change that satisfies the agreed scope.

## Source-of-Truth Order

For each task, use the most specific applicable artifact in this order:

1. The user's explicit request.
2. The named delivery-plan slice, requirement, issue, or finding.
3. Accepted change-intake decisions and relevant architecture decisions.
4. The parent delivery plan and roadmap.
5. The project charter or vision.
6. Existing implementation and tests as evidence of current behavior.

If these sources conflict, do not silently choose one. Identify the conflict, preserve the narrower agreed scope, and update or request clarification for the affected durable artifact.

## Artifact Flow

Use this flow for project delivery:

`charter or vision -> roadmap -> delivery plan -> change intake -> implementation -> verification -> status`

- The charter or vision defines the goal, intended users, boundaries, and success criteria.
- The roadmap organizes major-version milestones and sequencing.
- Delivery plans define high-level minor-version outcomes.
- Versioned plan slices define small, implementable sub-minor-version changes.
- Change intake captures new requirements, risks, discoveries, and sequencing changes before they alter an agreed slice.
- Implementation changes only the agreed scope.
- Verification provides evidence that the change works and has not broken relevant behavior.
- Status records what is actually complete, partial, blocked, deferred, or superseded.

When these artifacts do not yet exist, create only the minimum artifact needed for the current task. Do not introduce process or automation without a demonstrated need.

## Working Method

Before making changes:

1. Read the root `AGENTS.md`, this guidance file, and the artifact explicitly named by the user.
2. Read only the nearby context needed to understand that artifact and the affected code.
3. Restate the implementation boundary internally: goal, in-scope work, out-of-scope work, and success evidence.
4. Surface material ambiguity, conflicts, or missing decisions before they cause broad or irreversible work.

While making changes:

1. Implement only the agreed slice.
2. Keep changes small, cohesive, and traceable to the source artifact.
3. Preserve unrelated user changes and established repository conventions.
4. Record requirement, risk, or readiness changes in the appropriate durable document.
5. Keep plans and status aligned with the implementation; do not mark work complete without evidence.

After making changes:

1. Run verification proportionate to the risk, such as focused tests, builds, static checks, or bounded smoke/UI testing.
2. Update the relevant plan, verification notes, and status with observed results.
3. Report what changed, the evidence produced, remaining risks or gaps, and the most useful review focus.
4. Include a suggested commit message for implementation work.

## Human and Agent Responsibilities

Humans own:

- Goals, intent, and success criteria.
- Scope, priority, and trade-offs.
- Product, architecture, risk, and quality judgments.
- Final review, approval, and accountability.

Agents support delivery by:

- Reading and following the agreed source-of-truth artifacts.
- Turning scoped plans into implementation changes.
- Keeping documentation and status consistent with reality.
- Running targeted verification and reporting evidence honestly.
- Surfacing risks, gaps, conflicts, and review focus areas.

Agents must not silently replace human judgment on product direction, architecture, risk acceptance, or release readiness.

## Context Discipline

For implementation, cleanup, review, or planning work, keep repository discovery as narrow as the task allows:

- Treat the named artifact or explicit user request as the source of truth; do not begin with broad repository discovery.
- For development-process or workflow questions, read the repository's canonical development-process guidance first when it exists.
- For new requirements, specification findings, sequencing changes, or feature ideas, read and update the repository's change-intake artifact before editing a versioned delivery plan unless the user explicitly asks for a direct plan edit.
- Read the nearest README, parent delivery plan, architecture note, contract, or status document only when needed to interpret the work.
- Prefer targeted searches from the named artifact, expected touch points, and affected module over broad repository scans.
- Do not expand into another bounded context unless the plan explicitly calls for it or the current context cannot safely consume the existing contract.
- Match verification scope to the change: run broad gates for shared contracts or cross-module behavior, and use targeted checks for narrow documentation, UI, or local fixes.
- If the plan is missing expected artifacts, ownership, out-of-scope boundaries, or verification guidance, call that out and tighten the plan instead of silently widening scope.
- Do not bundle adjacent improvements into the current slice unless they are required for correctness.
- Treat previous chat conclusions as non-durable until they are represented in a repo-owned artifact or repeated explicitly by the user.

## Documentation Tiers

Use documentation tiers to decide what to read. Start with hot-path documents, add warm documents only when they clarify the requested work, and use cold documents only when explicitly requested or when the other tiers are insufficient.

### Hot Path Documents

Hot-path documents are the default context for implementation and should be read first and kept current:

- The root `AGENTS.md` and the repository guidance it names.
- The explicit user request, named delivery plan, issue, review finding, or requirement.
- The canonical development-process guidance for workflow or process changes, when it exists.
- The canonical change-intake artifact for new requirements or sequencing changes, when it exists.
- The affected module or feature README.
- Directly relevant contracts, schemas, APIs, implementation entry points, or tests.
- The applicable status document when implementation order, readiness, risk, or evidence status matters.

### Warm Documents

Warm documents provide supporting context. Read them only when they help interpret the requested work:

- The parent delivery plan or current roadmap.
- Known limitations and current release notes.
- The immediately adjacent versioned delivery plans.
- Related architecture decisions or design notes.
- Cross-module contracts that the affected context directly consumes.

### Cold Documents

Cold documents are historical, narrative, exploratory, or broad background. Avoid reading them for routine implementation unless the user requests them or hot and warm documents do not provide enough context:

- Old completed or superseded plans.
- Historical milestone write-ups and archived status reports.
- Broad vision documents when the current plan already defines the relevant product boundary.
- Deprecated architecture notes.
- Exploratory research and design discussions.

When creating or tightening a delivery-plan slice, include an `Agent Context Budget` that identifies the hot-path documents, optional warm documents, cold documents to avoid, expected touch points, required and conditional verification, and explicit out-of-scope areas.

## Documentation and Status

- Update documentation when requirements, decisions, risks, verification results, or readiness change.
- Record current reality, not intended or optimistic status.
- Distinguish clearly between implemented, verified, partially complete, blocked, deferred, and superseded work.
- Preserve decision rationale when it affects future delivery.
- Avoid duplicating the same authority across multiple documents; link to the canonical artifact where practical.

## Verification

- Choose verification that directly exercises the changed behavior.
- Prefer focused checks first, then broader checks when risk or repository conventions justify them.
- Never claim a test, build, smoke check, or review was performed when it was not.
- Report failed or unavailable verification with the reason and its effect on confidence.
- Treat verification evidence as part of delivery, not an optional follow-up.

## Commits

- Do not create commits unless the user explicitly asks.
- When implementation work is complete, suggest a concise commit message that reflects the delivered slice.
