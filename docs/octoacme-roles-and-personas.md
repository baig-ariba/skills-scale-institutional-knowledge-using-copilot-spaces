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

## Release/Delivery Managers

### Role Summary
Release/Delivery Managers coordinate release readiness, deployment activities, approvals, and go/no-go decisions. They focus on making releases predictable and reducing operational and customer risk.

### Responsibilities
- Define release readiness criteria and coordinate deployment plans
- Track release dependencies, operational risks, and rollback plans
- Facilitate release approvals and go/no-go decisions
- Coordinate release communications and post-release verification
- Capture release outcomes and improvement actions

### Goals
- Deliver reliable releases with minimal disruption
- Make release readiness and ownership explicit
- Reduce rollback frequency and unresolved release dependencies

### Typical Communication
- Release planning and readiness reviews
- Deployment checklists, runbooks, and rollback plans
- Go/no-go updates and post-release summaries

### Interactions with Existing Roles
- With **Project Managers**: align the release plan, dependencies, risks, schedule, and status reporting.
- With **Developers**: confirm implementation and operational readiness and coordinate fixes or rollback decisions.
- With **Product Managers**: align launch timing, customer impact, adoption plans, and acceptance of release trade-offs.

---

## QA/Test Leads

### Role Summary
QA/Test Leads define the test strategy and quality gates used to verify that work meets functional and non-functional requirements. They help teams identify defects early and make quality risks visible.

### Responsibilities
- Define test scope, strategy, environments, and quality gates
- Review acceptance criteria for testability and completeness
- Prioritize defects and coordinate validation and regression testing
- Track quality metrics and unresolved risks
- Advocate for test coverage, automation, and continuous improvement

### Goals
- Prevent defects from reaching customers
- Make quality status and risk transparent
- Improve test coverage and feedback speed

### Typical Communication
- Test plans and defect reports
- Release and quality readiness reviews
- Acceptance-criteria refinement and test results

### Interactions with Existing Roles
- With **Developers**: clarify test scenarios, reproduce defects, and agree on fixes and validation.
- With **Product Managers**: validate that acceptance criteria represent intended customer and business outcomes.
- With **Project Managers**: report quality risks, dependencies, and schedule impacts.
- With **Release/Delivery Managers**: confirm quality gates are met before release approval.

---

## UX/Design Leads

### Role Summary
UX/Design Leads represent users in discovery and delivery through research, interaction design, visual guidance, and usability validation. They ensure solutions are understandable, accessible, and usable.

### Responsibilities
- Lead or synthesize user research and usability testing
- Define user flows, interaction patterns, and design guidance
- Collaborate on wireframes, prototypes, and acceptance criteria
- Identify accessibility and experience risks
- Maintain consistency across product surfaces

### Goals
- Improve usability and accessibility
- Reduce experience inconsistencies and rework
- Validate designs with customer evidence

### Typical Communication
- Design reviews and usability test sessions
- Wireframes, prototypes, and design specifications
- Research summaries and accessibility findings

### Interactions with Existing Roles
- With **Product Managers**: shape problem statements, success measures, and prioritization based on user evidence.
- With **Developers**: clarify feasibility, implementation details, responsive behavior, and accessibility requirements.
- With **Project Managers**: identify design dependencies, reviews, and milestones that affect delivery plans.

---

## Business Analysts / Requirements Leads

### Role Summary
Business Analysts and Requirements Leads turn stakeholder needs into clear, traceable requirements and decisions. They help teams maintain a shared understanding of scope and edge cases.

### Responsibilities
- Gather, analyze, and document stakeholder needs
- Translate needs into testable requirements and process flows
- Trace requirements to decisions, backlog items, and validation
- Identify requirement conflicts, assumptions, and gaps
- Support change impact analysis and stakeholder approvals

### Goals
- Improve requirement clarity and traceability
- Reduce scope ambiguity and late rework
- Ensure business needs remain visible throughout delivery

### Typical Communication
- Requirements and process documentation
- Stakeholder workshops and decision records
- Refinement, impact analysis, and traceability reviews

### Interactions with Existing Roles
- With **Product Managers**: refine problem statements, scope boundaries, priorities, and success measures.
- With **Developers**: clarify detailed requirements and resolve feasibility or implementation questions.
- With **Project Managers**: maintain the impact view for dependencies, approvals, changes, and schedule risks.

---

## Customer/Stakeholder Advocates

### Role Summary
Customer/Stakeholder Advocates represent customer or business needs throughout delivery. They provide feedback, support prioritization, and help teams plan for communication and adoption.

### Responsibilities
- Communicate customer or stakeholder needs and constraints
- Provide timely feedback on proposed and delivered solutions
- Support change impact assessments and adoption planning
- Help validate outcomes and escalate unresolved concerns
- Represent a diverse set of stakeholder views rather than a single personal preference

### Goals
- Keep delivery connected to real customer and business value
- Improve stakeholder alignment and adoption
- Surface feedback early and consistently

### Typical Communication
- Stakeholder briefings and feedback sessions
- User or customer validation reviews
- Adoption plans and change communications

### Interactions with Existing Roles
- With **Product Managers**: contribute evidence and prioritization context for roadmap and backlog decisions.
- With **Project Managers**: communicate stakeholder constraints, decisions, impacts, and unresolved escalations.
- With **Developers and QA/Test Leads**: validate solutions, clarify scenarios, and provide feedback on defects or usability.

---

## Security Leads

### Role Summary
Security Leads set security expectations, assess significant risks, and advise teams on required controls and remediation. They help security be considered during planning rather than only before release.

### Responsibilities
- Define applicable security requirements and guardrails
- Review significant threats, vulnerabilities, and mitigations
- Coordinate security validation and remediation
- Advise on exception handling and residual risk
- Track security actions through resolution

### Goals
- Reduce security exposure and avoidable vulnerabilities
- Make security decisions and residual risks explicit
- Improve security ownership across delivery teams

### Typical Communication
- Threat models and security reviews
- Vulnerability reports and remediation plans
- Risk exceptions and release security assessments

### Interactions with Existing Roles
- With **Developers**: define secure implementation patterns and review remediation work.
- With **QA/Test Leads**: agree on security test coverage and validation evidence.
- With **Release/Delivery Managers**: participate in release readiness and residual-risk decisions.
- With **Project Managers**: ensure security dependencies, exceptions, and escalations are visible in plans and risk registers.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

