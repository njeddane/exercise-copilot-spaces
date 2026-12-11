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

## UX / Product Designers

### Role Summary
UX / Product Designers turn customer needs and product hypotheses into accessible, usable experiences. They lead discovery activities, interaction design, and usability validation.

### Responsibilities
- Conduct or support user research and synthesize findings
- Create workflows, prototypes, information architecture, and interaction specifications
- Define usability, accessibility, and inclusive design requirements
- Validate designs through usability reviews and testing
- Maintain design patterns and document design decisions

### Goals
- Improve usability and customer outcomes
- Make accessibility and inclusive design part of delivery from the start
- Reduce rework caused by unclear or unvalidated interactions

### Typical Communication
- Discovery and design reviews with Product Managers
- Design handoffs and feasibility reviews with Developers
- Dependency and milestone updates with Project Managers

### Interactions with Existing Roles
- **Product Managers:** Collaborate to define the problem, user needs, success criteria, and prioritization trade-offs.
- **Developers:** Review feasibility and implementation details, and resolve interaction or accessibility issues during delivery.
- **Project Managers:** Identify design dependencies, review milestones, and decisions that may affect the project schedule or scope.

---

## QA / Test Leads

### Role Summary
QA / Test Leads own the quality strategy and ensure that requirements are verifiable. They coordinate test planning, defect prevention, release readiness, and quality risk management.

### Responsibilities
- Define test strategy, coverage, environments, and automation priorities
- Plan functional, regression, accessibility, performance, and exploratory testing
- Partner on testable acceptance criteria and scenario coverage
- Track defects, quality trends, and release-blocking risks
- Coordinate test evidence and final release readiness checks

### Goals
- Prevent defects and detect regressions early
- Provide clear, evidence-based quality signals
- Improve confidence in release decisions

### Typical Communication
- Acceptance criteria reviews with Product Managers
- Test planning and defect triage with Developers
- Quality risk and milestone reporting with Project Managers

### Interactions with Existing Roles
- **Product Managers:** Translate desired outcomes and acceptance criteria into meaningful user and quality scenarios.
- **Developers:** Collaborate on testability, automated coverage, defect reproduction, and remediation.
- **Project Managers:** Surface quality risks, testing dependencies, and release readiness concerns in project plans and status updates.

---

## Business Analysts / Requirements Leads

### Role Summary
Business Analysts / Requirements Leads clarify stakeholder needs and convert them into consistent, testable inputs for delivery. They help the team understand process, scope, and dependency impacts.

### Responsibilities
- Elicit, analyze, and document business and stakeholder requirements
- Map relevant workflows, roles, data, and process changes
- Facilitate requirement and scope decisions
- Define traceability from needs to backlog items and acceptance criteria
- Identify requirement conflicts, gaps, and dependencies

### Goals
- Ensure shared understanding of required outcomes
- Improve requirement quality and traceability
- Reduce ambiguity, scope churn, and missed stakeholder needs

### Typical Communication
- Stakeholder and backlog refinement sessions
- Requirement and feasibility reviews
- Scope and dependency updates

### Interactions with Existing Roles
- **Product Managers:** Help turn customer and business needs into prioritized, coherent requirements and clear measures of success.
- **Developers:** Clarify implementation inputs and resolve questions about workflow, data, edge cases, and feasibility.
- **Project Managers:** Document scope assumptions, stakeholders, and dependencies that affect plans and risk management.
- **QA / Test Leads:** Provide traceable requirements and collaborate on test scenarios and acceptance evidence.

---

## Release / DevOps Leads

### Role Summary
Release / DevOps Leads coordinate the technical path to production. They own release automation, environment readiness, deployment evidence, monitoring, and rollback coordination.

### Responsibilities
- Maintain deployment and environment standards
- Define release plans, gates, rollback procedures, and operational readiness
- Coordinate build, infrastructure, configuration, and environment dependencies
- Monitor release health and facilitate incident follow-up
- Document operational handoff and support information

### Goals
- Deliver releases predictably and safely
- Reduce deployment risk and recovery time
- Improve collaboration across engineering and operations

### Typical Communication
- Deployment and release readiness reviews
- Build and environment coordination with Developers
- Verification results and operational sign-off with QA

### Interactions with Existing Roles
- **Developers:** Coordinate build, configuration, migration, observability, rollback, and remediation work.
- **Product Managers:** Communicate release scope, timing, feature readiness, and operational trade-offs.
- **Project Managers:** Coordinate release windows, dependencies, communications, and schedule risks.
- **QA / Test Leads:** Align environment and test evidence with release readiness requirements.

---

## Data / Analytics Leads

### Role Summary
Data / Analytics Leads ensure that product outcomes and experiments are measurable. They define instrumentation, reporting, and analytical validation for project decisions.

### Responsibilities
- Define metrics, event requirements, dashboards, and reporting plans
- Validate metric definitions and data quality
- Support experiment design and interpret results
- Document analytics dependencies and data limitations
- Identify data, privacy, and instrumentation risks

### Goals
- Enable reliable outcome measurement
- Improve evidence quality for prioritization and delivery decisions
- Ensure instrumentation is included in the delivery plan

### Typical Communication
- Metric and experiment reviews with Product Managers
- Instrumentation and data model coordination with Developers
- Reporting dependency tracking with Project Managers

### Interactions with Existing Roles
- **Product Managers:** Convert product hypotheses and success metrics into measurable indicators and evaluation plans.
- **Developers:** Define event schemas, implementation details, dashboards, and data-quality checks.
- **Project Managers:** Surface analytics dependencies and ensure reporting work is included in plans and milestones.
- **QA / Test Leads:** Validate that instrumentation and reporting meet testable data requirements.

---

## Security / Compliance Leads

### Role Summary
Security / Compliance Leads establish security and compliance requirements and advise the project on threat, privacy, regulatory, and control risks.

### Responsibilities
- Perform threat, privacy, and compliance reviews
- Define control requirements and required evidence
- Advise on security architecture, exceptions, and residual risk
- Coordinate verification, remediation, and audit readiness
- Maintain risk and decision records for significant exceptions

### Goals
- Reduce security and compliance exposure
- Make control decisions traceable and risk-based
- Prevent unresolved obligations from reaching production

### Typical Communication
- Risk and control reviews with Product and Project Managers
- Secure implementation guidance with Developers
- Verification and release evidence reviews with QA and Release Leads

### Interactions with Existing Roles
- **Product Managers:** Explain security and compliance constraints that affect scope, priority, and customer commitments.
- **Developers:** Review designs and implementations and help define secure coding and remediation actions.
- **Project Managers:** Maintain visibility of compliance dependencies, deadlines, and unresolved risks.
- **QA / Test Leads:** Coordinate security and compliance test coverage and acceptance evidence.
- **Release / DevOps Leads:** Confirm that required controls and evidence are satisfied before deployment.

---

## Support / Operations Leads

### Role Summary
Support / Operations Leads represent operational and customer-facing readiness. They prepare support teams, escalation paths, knowledge resources, and post-release feedback loops.

### Responsibilities
- Identify support impacts and operational readiness requirements
- Define escalation paths, support processes, and knowledge-base updates
- Coordinate launch communications and customer-facing content
- Analyze recurring issues and trend reports
- Share post-release feedback for prioritization and remediation

### Goals
- Improve customer support readiness
- Reduce resolution time and prevent avoidable support volume
- Feed real operational experience back into product decisions

### Typical Communication
- Support readiness reviews with Product and Project Managers
- Issue diagnosis and remediation coordination with Developers
- Quality and defect trend follow-up with QA / Test Leads

### Interactions with Existing Roles
- **Product Managers:** Surface customer needs and recurring issues that affect roadmap priority and scope.
- **Developers:** Provide reproducible incident details and validate fixes and workarounds.
- **Project Managers:** Coordinate launch readiness, stakeholder communication, and post-release follow-up.
- **QA / Test Leads:** Share support trends and scenarios that should inform testing or release criteria.
- **Release / DevOps Leads:** Confirm operational handoff, monitoring, rollback, and on-call readiness.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Use the interaction sections to identify handoffs, decision owners, and escalation partners across delivery phases.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

