# OctoAcme Project Management Docs

This README is the central gateway to OctoAcme's project management processes, guides, and templates. It summarizes our approach and provides direct links to the process documentation in this folder so teammates can quickly find what they need.

## Brief Overview

OctoAcme runs projects with a clear, outcome-driven lifecycle that moves from lightweight initiation into collaborative planning, disciplined execution, and structured release and retrospective phases. Work begins with a Project One-pager that captures the problem statement, SMART objectives, and measurable success metrics; initiatives only move into planning once stakeholders and team availability are aligned. Planning breaks approved work into prioritized, shippable increments with acceptance criteria and a documented Definition of Done, while a simple Risk Register captures cross-team dependencies and mitigations reviewed during regular syncs.

Day-to-day delivery follows a predictable team rhythm—short standups, weekly delivery syncs, and end-of-sprint demos—backed by a project board workflow (Backlog → Ready → In Progress → In Review → QA → Done) and a pull request policy that prioritizes small, testable changes. Automated CI gates (unit, integration, and security scans) run before reviews and merges; teams complement those checks with targeted integration and smoke tests and manual QA where needed. Releases follow pre-release checks (passing CI, release notes, rollback plan), staged deployments to staging, and post-deploy verifications, with an incident playbook for escalation and rollback when incidents occur.

Roles and communication are explicit: Product Managers define outcomes and prioritize the backlog, Project Managers coordinate plans, risks, and stakeholder communications, developers implement and test, and QA validates acceptance criteria. Communication cadence includes weekly PM+PdM syncs, regular team touchpoints, and monthly stakeholder updates; templated weekly status reports surface progress, blockers, and decisions. Retrospectives are timeboxed and action-oriented—teams prioritize a small set of improvement items, assign owners and due dates, and track impact through follow-up in the backlog and weekly syncs to ensure continuous improvement.

## 📚 Links to Docs
- [Project Management Overview](./octoacme-project-management-overview.md)
- [Project Initiation Guide](./octoacme-project-initiation.md)
- [Project Planning](./octoacme-project-planning.md)
- [Execution & Tracking](./octoacme-execution-and-tracking.md)
- [Risk Management & Communication](./octoacme-risks-and-communication.md)
- [Release & Deployment Guide](./octoacme-release-and-deployment.md)
- [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md)
- [Roles and Personas](./octoacme-roles-and-personas.md)

## How to Use

- Start with the **Project Initiation Guide** to define outcomes and success metrics.
- Use **Project Planning** to translate outcomes into prioritized increments and milestones.
- Track execution with **Execution & Tracking** and manage risks with **Risk Management & Communication**.
- Follow **Release & Deployment Guide** for deployment steps and rollbacks.
- Run retrospectives using **Retrospective & Continuous Improvement** to feed learnings back into future work.

## Contributing & Updates
If you have improvements to these processes, open a PR against the `docs/` folder with proposed changes and link relevant stakeholders for review.

## Acceptance Criteria
- [x] Content aligns with existing process docs
- [x] Update improves clarity or closes a documented gap
- [ ] Proposed content has been reviewed with stakeholders (if needed)

---

If you'd like, I can open a PR with this change, or add a short CHANGELOG entry describing the README addition.