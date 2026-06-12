# OctoAcme Project Management Docs

Welcome to the OctoAcme Project Management documentation hub. This repository centralizes all process documentation used to plan, execute, and deliver projects at OctoAcme. Whether you are a new team member onboarding or a seasoned contributor looking for a quick reference, these docs provide standardized, repeatable guidance to help all teams deliver with clarity, speed, and quality.

---

## Project Management Process Summary

OctoAcme follows a structured, iterative project lifecycle that moves through five key phases: **Initiation, Planning, Execution, Release, and Retrospective**. Projects begin with a lightweight initiation process where teams produce a Project One-pager capturing the problem statement, SMART objectives, success metrics, and stakeholder alignment before a formal go/no-go decision is made. Once approved, the planning phase converts the initiative into an actionable backlog — with prioritized items, T-shirt or story point estimates, a Definition of Done, a release milestone map, and a Risk Register tracking impact, likelihood, owner, and mitigation plans. This upfront investment ensures the team enters execution with clear scope, shared ownership, and documented dependencies.

During execution, OctoAcme teams operate with a consistent daily and weekly rhythm: 15-minute standups to surface blockers, weekly delivery syncs to review progress and flagged risks, and sprint or milestone-end demos. Work flows through a GitHub Projects board with columns ranging from Backlog through Done, and all code changes follow a Pull Request workflow that enforces small PRs (≤400 lines where possible), linked acceptance criteria, automated CI checks (tests, linting, security scans), and at least one peer approval before merging. Blocker escalation follows a tiered path — from team-level triage, to PM escalation with the Product Lead, up to sponsor-level intervention for business-critical issues.

OctoAcme's team is anchored by three core personas with clearly delineated responsibilities. **Project Managers** coordinate delivery, manage schedules, risks, dependencies, and stakeholder reporting. **Product Managers** own the product vision, define success metrics, prioritize the backlog, and validate solutions through user research. **Developers** implement features to meet acceptance criteria, write tests, participate in code reviews, and contribute to technical risk identification. Communication is structured across weekly PM/PdM syncs, twice-weekly standups, monthly stakeholder updates, and standardized templates for weekly status reports and incident communications, ensuring consistent transparency across all levels.

Quality and continuous improvement are embedded throughout the process. On the technical side, the team enforces unit tests, integration tests, end-to-end smoke tests for critical flows, and security scanning in CI — with manual QA reserved for feature acceptance validation before release. Releases follow a tiered model (Patch, Minor, Major) with a formal deployment checklist covering staging verification, rollback planning, and post-deploy announcements. After each sprint, release, or incident, the team runs a timeboxed retrospective to capture what went well, what to improve, and 2–3 prioritized action items with clear owners and due dates — feeding improvements back into the backlog and measuring their impact over time to sustain a culture of continuous learning.

---

## Process Documents

| Document | Description |
|---|---|
| [Project Management Overview](octoacme-project-management-overview.md) | Introduction to OctoAcme's project management approach, core roles, key artifacts, and lifecycle. |
| [Project Initiation Guide](octoacme-project-initiation.md) | Steps to validate and authorize work, align stakeholders, and create a lightweight plan. |
| [Project Planning](octoacme-project-planning.md) | How to turn an approved initiative into an actionable plan and backlog for delivery. |
| [Execution & Tracking](octoacme-execution-and-tracking.md) | Guidance for managing day-to-day execution and tracking progress toward project milestones. |
| [Risk Management & Communication](octoacme-risks-and-communication.md) | How to identify, manage, and communicate risks, dependencies, and stakeholder updates. |
| [Release & Deployment Guide](octoacme-release-and-deployment.md) | Standardized process for releasing features to production safely and with observability. |
| [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) | How to capture learnings and convert them into actionable improvements after each sprint or release. |
| [Roles and Personas](octoacme-roles-and-personas.md) | Definitions of typical roles and responsibilities used across OctoAcme project docs and exercises. |
