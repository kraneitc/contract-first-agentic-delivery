# Contract-First Agentic Delivery

Contract-First Agentic Delivery is a practical framework for aligning human intent with AI-assisted software delivery. It uses durable, repo-owned documents as execution contracts for planning, scoped implementation, verification, and status reporting.

Chat remains useful for discussion and refinement, but it is not the permanent record. Decisions and delivery state belong in artifacts that humans and agents can both inspect, review, and resume from.

## Why This Approach?

AI agents can move quickly, but loose prompts and hidden conversational context create ambiguity. Important decisions can be lost between sessions, implementation can drift from intent, and reviewers may struggle to connect a change to its original purpose.

Contract-first delivery addresses this by making the repository the shared operating layer. Plans, requirements, decisions, verification evidence, and status remain visible and traceable.

## Core Principles

- Document first, implement second.
- Keep scope explicit, narrow, and reviewable.
- Prefer durable artifacts over hidden context.
- Tie each change to a named plan, requirement, issue, or request.
- Match verification to the scope and risk of the change.
- Record evidence and update status when reality changes.
- Preserve human judgment for product direction, architecture, risk, and approval.

## Artifact Flow

The default delivery flow is:

`charter or vision -> roadmap -> delivery plan -> change intake -> implementation -> verification -> status`

| Artifact or stage | Purpose |
| --- | --- |
| Charter or vision | Defines the goal, users, boundaries, and success criteria. |
| Roadmap | Organizes major milestones and delivery sequencing. |
| Delivery plan | Defines an outcome and breaks it into small, implementable slices. |
| Change intake | Captures and triages new requirements, discoveries, and sequencing changes. |
| Implementation | Delivers only the agreed slice. |
| Verification | Produces evidence that the change works and relevant behavior remains safe. |
| Status | Records what is complete, partial, blocked, deferred, or superseded. |

## Human-Led, Agent-Assisted

Humans define intent, decide scope and trade-offs, review risks and evidence, and retain final accountability.

Agents read the agreed source-of-truth artifacts, implement the scoped work, keep documentation aligned with reality, run targeted verification, and surface risks or gaps for human review.

The shared contract is simple: work from durable documents, keep scope reviewable, and connect every change to intent and evidence.

## Applying the Method

1. Create or refine the project charter or vision.
2. Organize major outcomes in a roadmap.
3. Write a high-level delivery plan and divide it into small versioned slices.
4. Capture late requirements or sequencing changes through change intake.
5. Ask the agent to implement a named slice, such as `Implement delivery plan v0.0.4`.
6. Review the implementation, risks, and verification evidence.
7. Update the plan and delivery status to reflect observed reality.
8. Repeat with the next agreed slice.

Use only the artifacts needed for the current task. Start from the named request or plan, prefer targeted discovery over broad repository scans, and expand context only when a dependency, ambiguity, or risk requires it.

## Repository Contents

- [AGENTS.md](AGENTS.md) is the repository-wide entrypoint for agent instructions.
- [Contract-First Delivery Guidance](.agents/contract-first-delivery.md) contains the detailed operating instructions for agents working in this repository.
- [Contract-First Agentic Delivery presentation](docs/Contract-First%20Agentic%20Delivery.pptx) provides a concise visual introduction to the method.

## Intended Use

Use this repository as a reference for establishing documentation-first, scoped, and verifiable agentic delivery practices in other software projects. Adapt the artifact names and level of ceremony to the size and risk of the work while preserving durable intent, narrow scope, and honest verification.
