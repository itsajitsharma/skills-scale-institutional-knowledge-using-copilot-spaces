# OctoAcme Project Management Docs

## Overview

OctoAcme follows a **lightweight, iterative project management approach** with clearly defined phases and consistent processes. This suite of documents provides guidance for managing projects from initiation through retrospective and continuous improvement.

### Core Approach

- **Customer-first**: Prioritize customer value and usability
- **Iterative delivery**: Deliver small, testable increments
- **Clear ownership**: Each project has named Project Manager (PM) and Product Lead
- **Data-informed decisions**: Measure impact and iterate based on evidence
- **Psychological safety**: Encourage feedback and learning

### Project Lifecycle

OctoAcme projects follow these phases:

1. **Initiation** — Validate business need, align stakeholders, define success criteria
2. **Planning** — Break work into shippable increments, identify dependencies and risks
3. **Execution & Tracking** — Build, test, review, and iterate with regular team synchronization
4. **Risk & Communication** — Manage risks and maintain stakeholder communication
5. **Release & Deployment** — Deploy to production with reduced risk and improved observability
6. **Retrospective & Improvement** — Capture learnings and convert them into actionable improvements

---

## Process Documentation

### 📋 [Project Management Overview](./octoacme-project-management-overview.md)
**One-line summary:** High-level introduction to OctoAcme's project approach, core roles, key artifacts, and communication cadence.

**When to use:** New team members should start here to understand the overall framework and key roles (PM, Product Manager, Developers, QA, Stakeholders).

---

### 🚀 [Project Initiation Guide](./octoacme-project-initiation.md)
**One-line summary:** Steps to validate business need, align stakeholders, and authorize work to move into planning.

**When to use:** When a new project idea or feature proposal is ready to be explored. Includes the Project One-pager template and initiation checklist.

**Key deliverables:**
- Project One-pager (Problem, Goal, Success Metrics)
- Stakeholder list & communication plan
- High-level timeline and key milestones
- Initial risk list

---

### 📐 [Project Planning](./octoacme-project-planning.md)
**One-line summary:** Turn an approved initiative into an actionable plan, prioritized backlog, and release timeline.

**When to use:** After initiation approval. Includes backlog item template, sprint planning guidance, and risk/dependency management.

**Key deliverables:**
- Prioritized backlog with acceptance criteria
- Release timeline and milestones
- Definition of Done (DoD)
- Initial test plan / QA approach

---

### ⚙️ [Execution & Tracking](./octoacme-execution-and-tracking.md)
**One-line summary:** Guidance for managing day-to-day execution, tracking progress, and escalating blockers.

**When to use:** During sprint execution. Covers team rhythms (standups, syncs, demos), pull request workflow, quality standards, and blocker escalation.

**Key elements:**
- Daily standups (15 min)
- Weekly delivery sync
- Pull request workflow (small PRs ≤ 400 lines)
- Quality & testing standards
- Blocker escalation levels

---

### 🛡️ [Risk Management & Communication](./octoacme-risks-and-communication.md)
**One-line summary:** Strategies for identifying, managing, and communicating risks, dependencies, and stakeholder updates.

**When to use:** Throughout the project lifecycle. Includes risk register template, stakeholder communication templates, and escalation paths.

**Key templates:**
- Risk Register (ID, Description, Impact, Likelihood, Owner, Mitigation)
- Weekly Status Template
- Incident Communication Template

---

### 🚢 [Release & Deployment Guide](./octoacme-release-and-deployment.md)
**One-line summary:** Standardized process for releasing features to production to reduce risk and improve observability.

**When to use:** Before any production release. Covers pre-release requirements, deployment checklist, rollback procedures, and release notes template.

**Release types:**
- Patch: Hotfixes for critical production issues
- Minor: Incremental features and improvements
- Major: Significant functionality or breaking changes

---

### 🔄 [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md)
**One-line summary:** Process for capturing learnings and converting them into actionable improvements after sprints, releases, or milestones.

**When to use:** After each sprint, release, or important milestone. Also used after incidents. Includes retrospective structure and action item tracking.

**Structure:**
- What went well
- What could be improved
- Action items (owner, due date)
- Follow-up on previous action items

---

### 👥 [Roles & Personas](./octoacme-roles-and-personas.md)
**One-line summary:** Definitions of typical roles and responsibilities for Developers, Product Managers, and Project Managers.

**When to use:** Reference when onboarding new team members or clarifying role expectations. Includes role summaries, responsibilities, goals, and typical communication patterns.

---

## How to Use These Docs

### For New Team Members
1. Start with [Project Management Overview](./octoacme-project-management-overview.md)
2. Review [Roles & Personas](./octoacme-roles-and-personas.md) to understand your role and others
3. Use phase-specific docs (Initiation, Planning, Execution, etc.) as you engage in projects

### For Project Managers
- Use this README as a reference guide for the complete project lifecycle
- Link to relevant docs in project kickoff meetings and communications
- Reference specific checklists when managing projects

### For Developers & QA
- Review [Execution & Tracking](./octoacme-execution-and-tracking.md) for workflow and quality standards
- Reference [Release & Deployment](./octoacme-release-and-deployment.md) before releases
- Check [Project Planning](./octoacme-project-planning.md) for acceptance criteria and Definition of Done

### For Product Managers
- Use [Project Initiation Guide](./octoacme-project-initiation.md) to define success metrics
- Reference [Project Planning](./octoacme-project-planning.md) for backlog prioritization
- Check [Risk Management & Communication](./octoacme-risks-and-communication.md) for stakeholder updates

---

## Proposing Changes to Process Docs

OctoAcme values continuous improvement. To propose updates or additions to these process documents:

1. **Create an issue** using the "Add Content to Project Management Process Docs" template (`.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml`)
2. **Include in your issue:**
   - Which document(s) you want to update
   - Summary of new content
   - Rationale for the change
   - Suggested content (optional)
3. **Submit a pull request** with your proposed changes
4. **Get feedback** from the team and update based on comments
5. **Merge** once approved

### PR Checklist for Process Doc Updates
- [ ] Content aligns with existing process docs
- [ ] Update improves clarity or closes a documented gap
- [ ] Changes reviewed with relevant stakeholders (if needed)
- [ ] Link to the related GitHub issue in the PR description
- [ ] Update README if creating a new process doc

---

## Ownership & Maintenance

These documents are living artifacts owned by the OctoAcme team. Regular updates ensure they reflect current practices and learnings.

**Questions or suggestions?** 
- Open an issue with the "Add Content to Project Management Process Docs" template
- Discuss in team sync or retrospectives
- Submit a pull request with proposed improvements

---

## Document Index (Quick Links)

| Document | Purpose | Key Audience |
|----------|---------|--------------|
| [Project Management Overview](./octoacme-project-management-overview.md) | Framework introduction | All team members |
| [Project Initiation Guide](./octoacme-project-initiation.md) | Validate & authorize work | PM, Product Lead |
| [Project Planning](./octoacme-project-planning.md) | Create actionable plan | PM, Developers, QA |
| [Execution & Tracking](./octoacme-execution-and-tracking.md) | Day-to-day management | All team members |
| [Risk Management & Communication](./octoacme-risks-and-communication.md) | Risk & stakeholder mgmt | PM, Product Lead, Sponsors |
| [Release & Deployment Guide](./octoacme-release-and-deployment.md) | Production releases | Developers, QA, DevOps |
| [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md) | Learning & improvement | All team members |
| [Roles & Personas](./octoacme-roles-and-personas.md) | Role definitions | All team members |
