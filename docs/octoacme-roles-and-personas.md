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

## Executive Sponsors

### Role Summary
Executive Sponsors provide strategic direction, funding, and authority for the project. They resolve high-impact tradeoffs, approve major scope or budget changes, and help remove organizational blockers.

### Responsibilities
- Confirm alignment between project outcomes and business priorities
- Approve major scope, funding, or timeline decisions
- Provide support for organizational or cross-team blockers
- Review significant risks and sponsor escalation decisions
- Reinforce accountability for outcomes

### Goals
- Maximize business and customer value
- Enable timely decisions on high-impact issues
- Maintain alignment between project commitments and organizational strategy

### Typical Communication
- Sponsorship reviews and milestone decisions
- High-impact risk and escalation discussions
- Executive summaries of outcomes and next steps

### Interactions with Existing Roles
- With Project Managers, sponsors provide decisions and escalation support while receiving clear risk, timeline, and dependency updates.
- With Product Managers, sponsors align project outcomes, funding, and prioritization with business strategy.
- With Developers and Stakeholders, sponsors establish priorities and remove organizational barriers rather than directing implementation details.

---

## UX and Design Leads

### Role Summary
UX and Design Leads are accountable for user experience and design quality. They turn user needs into clear interaction patterns and accessibility requirements.

### Responsibilities
- Lead discovery, design exploration, and usability validation
- Define interaction, visual, content, and accessibility requirements
- Validate designs with users and representative stakeholders
- Collaborate on prototypes and acceptance criteria
- Identify usability risks and track design decisions

### Goals
- Improve usability, consistency, and accessibility
- Deliver solutions that address validated user needs
- Minimize rework caused by late design or usability feedback

### Typical Communication
- Design reviews and usability test readouts
- Workshops with Product Managers and stakeholders
- Design specifications and review comments for Developers

### Interactions with Existing Roles
- With Product Managers, UX and Design Leads contribute to problem framing and validate that proposed solutions meet customer needs.
- With Developers, they clarify interaction requirements, review implementations, and agree on feasible, testable design details.
- With Project Managers, they identify design milestones, dependencies, and research or review time needed in the plan.

---

## Release Managers / Deployment Leads

### Role Summary
Release Managers or Deployment Leads coordinate release readiness and deployment activities. They ensure that release plans, approvals, rollback actions, and communications are in place.

### Responsibilities
- Maintain the release plan and deployment sequence
- Confirm that acceptance criteria, tests, and approvals are complete
- Schedule deployment windows and coordinate participating teams
- Validate rollback and mitigation plans
- Communicate release status and coordinate post-deploy verification

### Goals
- Reduce deployment risk and release coordination gaps
- Deliver predictable, observable releases
- Ensure teams can detect and recover quickly from release issues

### Typical Communication
- Release readiness reviews
- Deployment checklists and go/no-go updates
- Stakeholder and support announcements

### Interactions with Existing Roles
- With Project Managers, Release Managers align release timing, dependencies, and stakeholder communications.
- With Developers and Engineering Leads, they coordinate release candidates, technical readiness, and rollback steps.
- With QA Leads and Security Leads, they verify that quality and security gates are complete before deployment.

---

## Engineering Leads / Tech Leads

### Role Summary
Engineering Leads or Tech Leads provide technical direction and delivery guidance across the implementation team. They balance architecture, maintainability, delivery constraints, and operational quality.

### Responsibilities
- Define and communicate technical direction
- Identify architecture, integration, and delivery risks
- Lead technical design and code review practices
- Support Developers with estimation and implementation decisions
- Promote observability, maintainability, and testability

### Goals
- Build reliable and maintainable systems
- Resolve technical risks early
- Improve engineering consistency and delivery effectiveness

### Typical Communication
- Technical design and architecture reviews
- Engineering planning and estimation discussions
- Code review guidance and technical risk updates

### Interactions with Existing Roles
- With Developers, Engineering Leads provide technical direction, coaching, review, and support for complex implementation decisions.
- With Product Managers, they explain technical options, constraints, and tradeoffs affecting scope or outcomes.
- With Project Managers, they surface technical dependencies, estimates, and risks that affect the plan.
- With Operations and Security Leads, they ensure implementation supports reliable and secure operation.

---

## QA Leads / Test Managers

### Role Summary
QA Leads or Test Managers own the test strategy and quality-validation approach. They ensure that acceptance criteria are testable and that required quality activities occur before release.

### Responsibilities
- Define test strategy and acceptance-validation scope
- Coordinate unit, integration, end-to-end, and manual testing
- Maintain quality metrics and defect priorities
- Confirm readiness for feature acceptance and release
- Promote test automation and testability

### Goals
- Prevent defects from reaching customers
- Provide clear evidence of release readiness
- Improve feedback speed and test coverage

### Typical Communication
- QA planning and defect triage
- Acceptance reviews with Product Managers
- Release readiness reports

### Interactions with Existing Roles
- With Developers, QA Leads clarify test requirements and partner on automated and exploratory testing.
- With Product Managers, they ensure acceptance criteria are measurable and validate that delivered behavior meets them.
- With Project Managers, they identify QA dependencies, milestones, and unresolved quality risks.
- With Release Managers, they provide evidence of test completion and quality gates.

---

## Security Leads / Security Champions

### Role Summary
Security Leads or Security Champions identify security risks and guide secure implementation. They coordinate required controls, assessments, and security incident escalation.

### Responsibilities
- Conduct or facilitate threat modeling and security reviews
- Define required controls, remediation priorities, and compliance constraints
- Coordinate security testing and vulnerability triage
- Support incident response and security communications
- Coach teams on secure design and development practices

### Goals
- Reduce security risk and attack surface
- Provide timely vulnerability remediation
- Integrate security into delivery without creating avoidable late-stage delays

### Typical Communication
- Threat-model and security-review sessions
- Vulnerability triage and remediation updates
- Security incident escalation and post-incident follow-up

### Interactions with Existing Roles
- With Developers and Engineering Leads, Security Leads define secure design expectations and help prioritize remediation.
- With Product Managers and Project Managers, they communicate security constraints and risk tradeoffs that may affect scope or schedule.
- With Release Managers and Operations Leads, they confirm security gates, monitoring, and incident readiness.

---

## Site Reliability Engineers / Operations Leads

### Role Summary
Site Reliability Engineers or Operations Leads ensure that systems are observable, supportable, and resilient in production. They focus on operational readiness, capacity, service-level objectives, and response.

### Responsibilities
- Define monitoring, alerting, and service-level requirements
- Review operational readiness and capacity needs
- Coordinate incident response and operational runbooks
- Track reliability trends and remediation actions
- Support safe deployment and rollback procedures

### Goals
- Improve availability and operational resilience
- Reduce mean time to detect and recover from incidents
- Ensure operational needs are addressed before launch

### Typical Communication
- Operational readiness reviews
- Incident channels and post-incident reviews
- Reliability and capacity reports

### Interactions with Existing Roles
- With Developers and Engineering Leads, Operations Leads define observability and reliability requirements and review implementation for operational risk.
- With Release Managers, they verify deployment safety, monitoring, rollback readiness, and post-deploy checks.
- With Product Managers and Project Managers, they provide capacity, reliability, and operational-effort inputs for planning and prioritization.

---

## Data and Analytics Leads

### Role Summary
Data and Analytics Leads define how project outcomes are measured and ensure that product decisions are supported by reliable data.

### Responsibilities
- Define success metrics and instrumentation requirements
- Review data quality and metric definitions
- Build or guide analysis of adoption, behavior, and outcomes
- Validate experiments and interpret results
- Communicate evidence, uncertainty, and follow-up needs

### Goals
- Establish clear, measurable project outcomes
- Improve confidence in data-informed decisions
- Detect unexpected customer or business effects

### Typical Communication
- Metrics and instrumentation reviews
- Experiment or analysis readouts
- Weekly status updates containing evidence and trends

### Interactions with Existing Roles
- With Product Managers, Data and Analytics Leads define outcome metrics and help evaluate whether the solution achieved them.
- With Developers and Engineering Leads, they specify telemetry requirements and validate that events and data pipelines are reliable.
- With Stakeholders and Project Managers, they present evidence-based results, risks, and decisions in accessible form.

---

## Customer Success and Support Leads

### Role Summary
Customer Success and Support Leads represent customer impact across planning and delivery. They prepare customer-facing teams, surface adoption feedback, and coordinate known-issue communication.

### Responsibilities
- Provide customer, adoption, and support-impact input
- Prepare documentation and support teams for launches
- Collect and summarize feedback and recurring issues
- Coordinate known-issue and incident communications
- Help prioritize fixes based on customer impact

### Goals
- Improve adoption and customer satisfaction
- Reduce support surprises and escalation time
- Create a fast feedback loop between customers and delivery teams

### Typical Communication
- Launch and support-readiness reviews
- Customer feedback summaries
- Release notes, known-issue updates, and escalation coordination

### Interactions with Existing Roles
- With Product Managers, Customer Success and Support Leads contribute customer needs, feedback, and prioritization evidence.
- With Project Managers and Release Managers, they support launch timing, communications, and escalation planning.
- With Developers and QA Leads, they provide reproduction detail and customer impact for defects and acceptance issues.
- With Stakeholders, they communicate known risks, adoption results, and customer concerns.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

