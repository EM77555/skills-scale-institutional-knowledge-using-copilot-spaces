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
Scrum Masters or delivery facilitators help the delivery team work effectively by facilitating team practices, improving delivery flow, and resolving impediments. They focus on how the team works, while Project Managers remain accountable for the overall plan, schedule, risks, and stakeholder coordination.

### Responsibilities
- Facilitate standups, planning, reviews, and retrospectives as agreed by the team
- Help the team identify and resolve impediments or escalate issues that need broader support
- Encourage continuous improvement and make delivery bottlenecks visible
- Help maintain a healthy, sustainable pace of work

### Goals
- Enable predictable, focused delivery
- Reduce avoidable blockers and improve team collaboration
- Turn retrospective feedback into practical improvements

### Typical Communication
- Team ceremony facilitation and follow-up
- Blocker and flow updates with Developers and the Project Manager
- Improvement actions from retrospectives

### Interaction with Existing Roles
- Partners with Developers to surface blockers, protect focus, and improve team practices
- Coordinates with the Project Manager on schedules, dependencies, risks, and escalations without taking over project-level accountability
- Works with Product Managers to keep work ready for planning and to make priority trade-offs visible

---

## Business Analysts / Requirements Leads

### Role Summary
Business Analysts or requirements leads clarify stakeholder needs and translate them into actionable, testable requirements that support the desired product outcomes.

### Responsibilities
- Elicit and document stakeholder needs, workflows, assumptions, and constraints
- Break down requirements and define clear acceptance criteria with the Product Manager
- Identify requirement gaps, dependencies, and changes that may affect scope
- Keep requirements and related decisions accessible to the delivery team

### Goals
- Ensure the team understands the problem and expected outcomes before implementation
- Reduce ambiguity, rework, and missed stakeholder needs
- Make requirements verifiable and aligned with product goals

### Typical Communication
- Requirements workshops and stakeholder interviews
- Backlog refinement and acceptance criteria
- Decision, assumption, and change records

### Interaction with Existing Roles
- Works with Product Managers to connect requirements to outcomes and priorities
- Collaborates with Developers to clarify feasibility, constraints, and implementation questions
- Coordinates with QA Leads to ensure acceptance criteria can be validated
- Confirms needs and resolves open questions with stakeholders, keeping the Project Manager informed of scope or schedule impacts

---

## Release Managers / DevOps Leads

### Role Summary
Release Managers or DevOps leads coordinate release readiness and the operational practices needed to deploy, observe, and recover services safely.

### Responsibilities
- Coordinate release plans, deployment dependencies, and readiness checks
- Maintain or support deployment automation, environment configuration, and operational procedures
- Prepare rollback or mitigation steps and verify monitoring and alerting readiness
- Coordinate release execution and capture deployment outcomes

### Goals
- Make releases repeatable, observable, and low risk
- Reduce deployment-related incidents and recovery time
- Ensure operational ownership is clear after release

### Typical Communication
- Release plans, deployment checklists, and readiness reviews
- Deployment status and post-deploy verification updates
- Operational runbooks and incident follow-up

### Interaction with Existing Roles
- Coordinates with Developers on build, infrastructure, and operational readiness
- Aligns with the Project Manager on release windows, dependencies, risks, and stakeholder updates
- Partners with QA Leads on test completion and release quality gates
- Works with Security / Compliance Leads to implement required deployment controls

---

## UX / Design Leads

### Role Summary
UX or design leads guide user research and experience design so that delivered work meets user needs and provides a coherent, accessible experience.

### Responsibilities
- Plan or conduct user research and synthesize findings
- Create and maintain experience flows, prototypes, and design specifications
- Validate usability and accessibility considerations throughout delivery
- Identify design decisions and open questions that affect scope or implementation

### Goals
- Deliver usable, accessible experiences grounded in user needs
- Help the team validate solutions early and avoid preventable design rework
- Maintain consistency across user journeys and product surfaces

### Typical Communication
- Research findings and design reviews
- Prototypes, interaction specifications, and design system guidance
- Usability feedback and accessibility considerations

### Interaction with Existing Roles
- Partners with Product Managers to understand customer needs and align designs with product outcomes
- Collaborates with Developers to assess feasibility and resolve implementation details
- Works with Business Analysts / Requirements Leads to connect user workflows to requirements
- Coordinates with QA Leads on usability and accessibility acceptance criteria

---

## QA Leads / Test Managers

### Role Summary
QA Leads or test managers define how the team will verify product quality and provide evidence that acceptance criteria and release expectations are met.

### Responsibilities
- Define a risk-based test strategy, test coverage, and quality gates
- Coordinate test planning, automation, exploratory testing, and defect triage
- Ensure acceptance criteria are testable and record validation results
- Communicate quality risks and unresolved defects before release decisions

### Goals
- Find important defects early and prevent regressions
- Make release quality and remaining risks transparent
- Improve confidence in product behavior across supported environments

### Typical Communication
- Test plans, quality reports, and defect tracking
- Testability discussions and automation updates with Developers
- Release readiness and acceptance evidence

### Interaction with Existing Roles
- Works with Developers on testability, test automation, and defect resolution
- Partners with Product Managers to clarify acceptance criteria and product behavior
- Keeps the Project Manager informed of quality risks, dependencies, and release readiness
- Coordinates with Business Analysts / Requirements Leads to ensure requirements can be verified

---

## Security / Compliance Leads

### Role Summary
Security or compliance leads help teams identify and address security, privacy, and regulatory requirements that apply to the project.

### Responsibilities
- Identify applicable security, privacy, and compliance requirements early
- Advise on threat or control reviews and coordinate required assessments
- Track security and compliance risks, remediation actions, and required evidence
- Support secure design, implementation, testing, and release practices

### Goals
- Reduce security and compliance risks before release
- Make required controls and approvals clear to the team
- Protect customers and the organization while enabling delivery

### Typical Communication
- Security or compliance requirements and risk reviews
- Assessment findings, remediation tracking, and approval evidence
- Incident and escalation coordination with the appropriate teams

### Interaction with Existing Roles
- Advises Developers on secure implementation and remediation
- Coordinates with Release Managers / DevOps Leads on deployment controls and release requirements
- Works with the Project Manager to track required reviews, owners, and escalations
- Partners with Product Managers and stakeholders to clarify risk acceptance and customer or regulatory obligations

---

## Customer Success / Support Leads

### Role Summary
Customer Success or Support leads represent customer-facing and operational needs, help prepare support teams for changes, and bring post-release feedback back to the project.

### Responsibilities
- Share customer feedback, support trends, and operational pain points
- Prepare support teams with release notes, known issues, and escalation guidance
- Identify adoption, training, and customer communication needs
- Track post-release issues and route feedback to the responsible teams

### Goals
- Support successful adoption and a smooth customer experience
- Reduce avoidable support escalations after release
- Ensure customer feedback informs future improvements

### Typical Communication
- Customer feedback and support trend summaries
- Release briefings, knowledge articles, and known-issue updates
- Post-release issue and adoption reports

### Interaction with Existing Roles
- Shares customer needs and usage feedback with Product Managers to inform prioritization
- Coordinates customer-facing status and known-issue communications with the Project Manager
- Provides Developers and Release Managers / DevOps Leads with operational feedback and readiness needs
- Works with stakeholders to align support and adoption plans

---

## Data / Analytics Leads

### Role Summary
Data or analytics leads help teams define measurable outcomes, collect reliable product signals, and use evidence to evaluate project results.

### Responsibilities
- Define metrics, instrumentation needs, and measurement plans with product partners
- Advise on data quality, privacy, and appropriate analysis methods
- Build or coordinate dashboards and analysis for agreed success measures
- Report findings and limitations so decisions are based on sound evidence

### Goals
- Make project outcomes measurable and interpretable
- Enable data-informed product decisions and continuous improvement
- Identify whether delivered work achieves its intended impact

### Typical Communication
- Metric definitions and instrumentation requirements
- Dashboards, analysis summaries, and experiment results
- Measurement updates in product and project reviews

### Interaction with Existing Roles
- Partners with Product Managers to define success measures and interpret product outcomes
- Works with Developers to implement and validate telemetry
- Aligns with the Project Manager on reporting cadence, project status evidence, and milestone outcomes
- Coordinates with stakeholders to ensure reporting answers relevant business questions

---

## Scaling Roles to the Project

Not every project needs a separate person for every persona. The Project Manager and Product Manager should identify which responsibilities are needed based on project size, complexity, customer impact, and risk. A person may cover multiple roles when appropriate, but ownership for requirements, quality, release readiness, security, customer support, and outcome measurement should remain explicit. Required specialist reviews or approvals must still be provided by the appropriate accountable team.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

