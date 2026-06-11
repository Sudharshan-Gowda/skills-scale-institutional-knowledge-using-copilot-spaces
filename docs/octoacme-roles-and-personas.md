# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## UX Designer

### Role Summary
UX Designers ensure solutions meet usability and design standards. They advocate for user-centered design and validate that features are intuitive and accessible.

### Responsibilities
- Create wireframes, prototypes, and design specifications
- Conduct usability research and user testing
- Collaborate with Product Manager on requirements and design validation
- Review implementations to ensure design fidelity
- Provide accessibility and user experience guidance
- Participate in design reviews and iterate based on feedback

### Goals
- Deliver user-friendly, accessible solutions
- Reduce friction between user needs and implementation
- Build empathy and user-centered thinking across the team

### Typical Communication
- Design reviews and user testing sessions
- Wireframes and design specs in project documentation
- Collaboration in sprint planning and acceptance criteria definition
- Feedback in QA and demo sessions

### Key Interactions
- **Works closely with Product Manager** during scoping, user research, and validation
- **Partners with Developers** during implementation to ensure design fidelity
- **Collaborates with QA Lead** to validate user experience against acceptance criteria
- **Engages with Stakeholders** for design alignment and feedback

---

## QA Lead

### Role Summary
QA Leads own the quality strategy and process from test planning through release. They ensure features meet acceptance criteria and release gates are properly defined and enforced.

### Responsibilities
- Define test strategy, test plans, and quality metrics
- Plan manual and automated test coverage
- Manage bug triage, prioritization, and tracking
- Gate releases for quality readiness
- Collaborate on acceptance criteria definition
- Identify and escalate quality risks
- Support incident post-mortems and process improvements

### Goals
- Ensure consistent quality standards across releases
- Reduce defects reaching production
- Build testing and quality awareness across the team

### Typical Communication
- Test plans and quality reports in sprint documentation
- Bug tracking and triage updates
- Release readiness assessments
- Quality metrics in retrospectives and stakeholder updates

### Key Interactions
- **Collaborates with Developers** to plan test coverage and define testing approach
- **Partners with Product Manager and PM** on acceptance criteria and release readiness
- **Works with UX Designer** to validate user experience acceptance criteria
- **Coordinates with DevOps Engineer** on environment setup and deployment testing
- **Escalates risks** to PM and Product Lead as needed

---

## DevOps Engineer

### Role Summary
DevOps Engineers enable reliable deployments and infrastructure management. They improve CI/CD workflows, ensure observability, and support incident response.

### Responsibilities
- Configure, maintain, and optimize CI/CD pipelines
- Manage deployment environments (staging, production)
- Implement and monitor observability (logging, metrics, alerts)
- Document and maintain rollback and disaster recovery plans
- Support incident response and post-incident analysis
- Collaborate on infrastructure requirements and capacity planning
- Improve deployment automation and reliability

### Goals
- Enable fast, reliable, and safe deployments
- Minimize deployment-related incidents and downtime
- Provide visibility into system health and performance

### Typical Communication
- CI/CD pipeline updates and deployment notifications
- Infrastructure and environment readiness documentation
- Incident response and post-incident reports
- Deployment checklists and runbooks

### Key Interactions
- **Partners with Developers** on CI/CD automation, testing, and performance requirements
- **Collaborates with QA Lead** on environment setup, smoke testing, and release readiness
- **Works with PM** on deployment scheduling and release communication
- **Coordinates with on-call support** during incidents and deployments
- **Supports security teams** with monitoring and compliance requirements

---

## Cross-Functional Collaboration Matrix

| Activity | PM | Product Manager | Developer | UX Designer | QA Lead | DevOps Engineer |
|----------|-------|-----------------|-----------|-------------|---------|-----------------|
| **Project Initiation** | Lead | Define goals | Input | Consult | Consult | Consult |
| **Planning & Design** | Facilitate | Lead | Collaborate | Lead | Participate | Consult |
| **Implementation** | Track | Review | Lead | Review | Plan tests | Prepare CI/CD |
| **Testing & QA** | Monitor | Accept | Collaborate | Validate UX | Lead | Support infra |
| **Release** | Coordinate | Approve | Prepare | Validate | Gate | Execute |
| **Post-Release** | Report | Measure | Monitor | Gather feedback | Triage issues | Monitor systems |

---

## How These Personas Are Used

- Use these persona definitions to frame scenarios and sample interactions in projects and exercises.
- Each persona can be used as a perspective for understanding role-specific priorities and communication needs.
- When planning work, ensure all relevant personas are consulted and their concerns are addressed.
- Use the collaboration matrix to clarify ownership and participation for each project phase.
