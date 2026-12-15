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

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters and Delivery Facilitators help the delivery team follow agreed ways of working, remove team-level impediments, and sustain a healthy, predictable flow of work.

### Responsibilities
- Facilitate standups, planning, retrospectives, and other agreed ceremonies
- Remove or escalate team-level blockers and coordination delays
- Coach the team on iterative delivery and continuous improvement
- Track process issues and team health without owning the project schedule
- Help teams keep work visible and aligned with the project board

### Goals
- Improve delivery flow and team predictability
- Reduce avoidable interruptions and unresolved dependencies
- Build a psychologically safe environment for feedback and improvement

### Typical Communication
- Regular ceremonies and daily team check-ins
- Collaboration with the Project Manager on impediments, dependencies, and delivery risks
- Feedback to Developers and other contributors on workflow and collaboration improvements

---

## UX / Design Leads

### Role Summary
UX and Design Leads turn customer and business needs into usable, accessible experiences. They own design quality while working with Product Managers and delivery teams to balance value, feasibility, and effort.

### Responsibilities
- Lead or coordinate user research and usability testing
- Create and maintain user flows, prototypes, and interface specifications
- Define usability and accessibility requirements
- Collaborate on acceptance criteria and validate implemented experiences
- Identify design decisions that affect scope or technical approaches

### Goals
- Deliver usable, accessible, customer-centered experiences
- Reduce rework caused by unclear or unvalidated design decisions
- Maintain consistency across the product experience

### Typical Communication
- Discovery sessions and design reviews with the Product Manager and stakeholders
- Early feasibility reviews with Developers
- Handoff reviews and usability feedback with QA or acceptance testers

---

## Business Analysts

### Role Summary
Business Analysts clarify requirements and translate stakeholder needs into actionable, testable backlog items. They help connect process knowledge, edge cases, and cross-functional dependencies.

### Responsibilities
- Gather and analyze stakeholder, process, and system requirements
- Document workflows, rules, assumptions, and edge cases
- Refine backlog items and acceptance criteria with Product Managers
- Identify requirement dependencies and gaps
- Support validation of delivered solutions against intended business behavior

### Goals
- Improve requirement completeness and traceability
- Reduce ambiguity, scope churn, and conflicting interpretations
- Provide evidence for prioritization and delivery decisions

### Typical Communication
- Requirements and process workshops with stakeholders
- Backlog refinement with the Product Manager and Developers
- Dependency and decision tracking with the Project Manager

---

## QA Leads / Test Managers

### Role Summary
QA Leads and Test Managers own the testing strategy and quality evidence for a project. They coordinate quality activities while Developers remain responsible for implementation tests and testable code.

### Responsibilities
- Define the test strategy, test coverage approach, and release quality gates
- Coordinate manual, integration, end-to-end, and exploratory testing
- Maintain or improve the quality view in project reporting
- Review testability and acceptance criteria with Developers and Product Managers
- Identify quality risks and recommend mitigations

### Goals
- Verify that acceptance criteria and quality standards are met
- Improve defect detection earlier in the delivery cycle
- Provide clear, reliable evidence of release readiness

### Typical Communication
- Planning and test-estimation sessions with Developers and the Project Manager
- Acceptance reviews with Product Managers
- Quality risk and release status updates with stakeholders

---

## Release Managers / Deployment Owners

### Role Summary
Release Managers or Deployment Owners coordinate release planning and execution across technical, operational, and business stakeholders. They maintain release readiness and rollback plans without replacing on-call or operational ownership.

### Responsibilities
- Plan release windows, approvals, and deployment steps
- Coordinate staging and production verification
- Maintain rollback, mitigation, and communication plans
- Confirm prerequisites, including passing checks and release notes
- Coordinate post-deployment verification and stakeholder announcements

### Goals
- Reduce release failures and operational disruption
- Make rollback and recovery actions clear before deployment
- Create consistent, observable release processes

### Typical Communication
- Release planning and go/no-go reviews with the Project Manager
- Deployment coordination with Developers and Operations or Support
- Release status and known issues shared with stakeholders

---

## Security and Compliance Leads

### Role Summary
Security and Compliance Leads establish security and regulatory requirements, assess project risks, and define evidence needed for approval. They advise delivery teams and remain accountable for formal risk decisions within their delegated authority.

### Responsibilities
- Translate policies and compliance obligations into project requirements
- Review architecture, threat models, dependencies, and exceptions
- Guide security testing and remediation priorities
- Verify required evidence and approval records
- Escalate unresolved security or compliance risks

### Goals
- Prevent avoidable security and compliance failures
- Ensure risks and exceptions are visible and reviewed
- Embed security and evidence collection into delivery work

### Typical Communication
- Security and compliance reviews with Developers and technical leads
- Risk and mitigation updates with the Project Manager
- Validation and reporting coordination with QA Leads

---

## Operations / Support Leads

### Role Summary
Operations and Support Leads represent production readiness and ongoing service support. They ensure that delivered work can be operated, monitored, supported, and improved after release.

### Responsibilities
- Define operational readiness, monitoring, and support requirements
- Prepare runbooks, escalation routes, and support processes
- Coordinate incident response and known-issue communication
- Provide operational capacity and customer feedback to delivery teams
- Validate production telemetry and post-release behavior

### Goals
- Improve service reliability and supportability
- Reduce time to detect and resolve operational issues
- Convert operational feedback into product and process improvements

### Typical Communication
- Readiness reviews with Developers and the Release Manager
- Operational risk updates with the Project Manager
- Incident and customer-impact updates with stakeholders and the Product Manager

---

## Data / Analytics Owners

### Role Summary
Data and Analytics Owners define how project outcomes will be measured and ensure that reliable telemetry and analysis support decisions throughout delivery.

### Responsibilities
- Define success metrics, baselines, and measurement plans
- Specify required events, telemetry, reporting, and data quality checks
- Build or validate dashboards and analysis views
- Interpret results and communicate trade-offs or unexpected findings
- Identify additional measurement or experiment needs

### Goals
- Make project outcomes measurable and observable
- Improve the quality and timeliness of delivery decisions
- Connect implemented behavior to customer and business impact

### Typical Communication
- Success metric and instrumentation planning with Product Managers
- Data requirements and implementation reviews with Developers
- Result reporting and risk updates with Project Managers and stakeholders

---

## How roles work together

- Project Managers remain accountable for delivery plans, schedules, risks, dependencies, and stakeholder coordination; specialized leads provide subject-matter ownership without transferring those PM responsibilities.
- Product Managers remain accountable for the product outcome and backlog priority; the UX, Business Analysis, QA, Security, Operations, and Analytics roles inform decisions and acceptance evidence.
- Developers remain accountable for implementation and maintainable code; they collaborate with UX, QA, Security, Analytics, Operations, and Release roles on design, testability, telemetry, and release readiness.
- QA, Security, Release, and Operations roles may report separate readiness views. The Project Manager coordinates the final go/no-go decision, while formal approval authority remains with the named owner or sponsor for that risk.

Specialized personas may be full-time roles, shared responsibilities assigned to existing team members, or added only when a project's scope requires them. Teams should document named owners and decision rights for each project rather than assuming title-based coverage.

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

