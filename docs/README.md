# OctoAcme Project Management Docs

This README provides a single reference index for all OctoAcme project management processes and templates. It helps new and experienced team members find guidance and best practices for every project phase.

## Project Management Processes Summary

**Lifecycle & Core Workflows**

OctoAcme follows a structured, iterative project lifecycle that prioritizes customer value and data-driven decision-making. The approach spans five key phases: (1) **Initiation**, where business needs are validated and stakeholder alignment is achieved through a Project One-pager; (2) **Planning**, which breaks work into prioritized, estimated backlog items with clear acceptance criteria; (3) **Execution & Tracking**, where teams use GitHub Projects boards (with columns: Backlog, Ready, In Progress, In Review, QA, Done) and maintain daily standups; (4) **Release & Deployment**, which includes pre-release requirements, smoke testing, and rollback playbooks; and (5) **Retrospectives**, where teams capture learnings and convert them into action items. Throughout this lifecycle, small pull requests (≤400 lines), automated CI/CD pipelines, and regular demos ensure quality and transparency.

**Roles & Responsibilities**

OctoAcme defines clear ownership through four core personas: the **Project Manager (PM)** coordinates delivery, manages schedules, risks, and communications; the **Product Manager (PdM)** defines outcomes, prioritizes the backlog, and measures success; **Developers** implement features, collaborate on design, and maintain code quality; and **QA/Testing** validates acceptance criteria and ensures quality gates are met. Weekly syncs between PM and PdM, twice-weekly delivery standups, and monthly stakeholder updates ensure alignment across all roles. This clear role definition eliminates ambiguity and accelerates decision-making.

**Communication & Risk Management**

OctoAcme uses a tiered escalation model and maintains a formal Risk Register to track issues by ID, description, impact, probability, owner, and mitigation status. Risk communication follows a three-level escalation: team-level triage in daily standups, PM escalation to Product Lead for cross-team dependencies, and sponsor-level escalation for business-impacting issues. Stakeholder communication is standardized through weekly status templates that include progress, next steps, risks/blockers, and decisions needed. This structured approach ensures risks are identified early and communicated transparently, reducing surprises and enabling proactive mitigation.

**Quality Assurance & Execution Excellence**

Quality is embedded throughout OctoAcme's workflows via multiple gates: unit and integration tests are required for new logic, end-to-end smoke tests validate critical flows before release, security scanning runs in CI, and manual QA confirms feature acceptance when needed. Definition of Done (DoD) is documented during planning to ensure consistent quality standards, and teams track velocity, burndown, and success metrics identified in the Project One-pager. By combining automated testing in CI, peer code reviews (minimum one approval before merge), and clear acceptance criteria on every backlog item, OctoAcme balances speed with reliability.

---

## Index of Process Docs

- [Project Management Overview](octoacme-project-management-overview.md) — High-level introduction to OctoAcme's approach, principles, roles, and key artifacts
- [Project Initiation](octoacme-project-initiation.md) — Steps to validate work, align stakeholders, and create a lightweight initial plan
- [Project Planning](octoacme-project-planning.md) — Turn an approved initiative into an actionable plan and backlog for delivery
- [Execution & Tracking](octoacme-execution-and-tracking.md) — Manage day-to-day execution and track progress toward milestones
- [Risks & Communication](octoacme-risks-and-communication.md) — Identify, manage, and communicate risks and dependencies
- [Release & Deployment](octoacme-release-and-deployment.md) — Standardized process for releasing features to production
- [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) — Capture learnings and convert them into actionable improvements
- [Roles & Personas](octoacme-roles-and-personas.md) — Definition of typical roles and responsibilities in OctoAcme projects

---

## How to Use These Docs

- **New to OctoAcme?** Start with [Project Management Overview](octoacme-project-management-overview.md) for a concise introduction.
- **Starting a new project?** Follow the sequence: [Initiation](octoacme-project-initiation.md) → [Planning](octoacme-project-planning.md) → [Execution & Tracking](octoacme-execution-and-tracking.md) → [Release & Deployment](octoacme-release-and-deployment.md) → [Retrospective](octoacme-retrospective-and-continuous-improvement.md).
- **Seeking specific guidance?** Use the Index above to find the relevant process document.
- **Questions about roles?** See [Roles & Personas](octoacme-roles-and-personas.md) for role definitions and responsibilities.

## Key Takeaways

- **Customer-first, iterative delivery** with measurable outcomes
- **Clear role separation** (PM, PdM, Dev, QA) for accountability
- **Structured communication cadence** and risk escalation
- **Quality embedded** via CI/CD automation, testing, and code review
