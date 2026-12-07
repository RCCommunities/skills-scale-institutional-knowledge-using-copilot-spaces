# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. These personas provide clear accountability and a shared vocabulary for cross-functional delivery. Roles may be combined on smaller projects, but each responsibility should remain explicitly owned.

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

### Interactions with Other Roles
- Work with the Product Manager on requirements and trade-offs.
- Work with the Project Manager on estimates, dependencies, schedules, and delivery risks.
- Work with the Technical Lead or Architect on design and engineering standards.
- Work with QA on testability and with Designers on implementation feasibility and user experience.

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

### Interactions with Other Roles
- Align scope, priorities, and success measures with the Sponsor and stakeholders.
- Work with the Project Manager to plan and communicate delivery commitments.
- Partner with Business Analysts and Designers to clarify needs and solutions.
- Collaborate with Developers and QA on feasibility, acceptance criteria, and outcome validation.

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

### Interactions with Other Roles
- Coordinate scope and priorities with the Product Manager and Sponsor.
- Maintain visibility into technical dependencies and delivery risks with the Technical Lead and Developers.
- Facilitate planning and requirement clarity with the Business Analyst and UX/Product Designer.
- Coordinate readiness and communications with QA and the Delivery/Release Manager.

---

## Project Sponsor / Executive Sponsor

### Role Summary
The Project Sponsor is accountable for strategic alignment, funding or capacity, and resolution of major business trade-offs. The Sponsor champions the project outcome and may escalate decisions beyond the delivery team.

### Responsibilities
- Confirm strategic alignment and expected business outcome
- Approve or advocate for funding and resource capacity
- Remove organizational barriers and resolve high-impact trade-offs
- Support the Product Manager and Project Manager on scope, priority, or timeline escalations
- Communicate sponsorship decisions to senior stakeholders

### Goals
- Ensure the project delivers a valuable and strategically relevant outcome
- Provide timely decisions and organizational support
- Protect the team from conflicting or changing priorities

### Typical Communication
- Sponsorship reviews and milestone decisions
- Escalation meetings for scope, cost, schedule, or policy issues
- Executive updates and stakeholder briefings

### Interactions with Other Roles
- Works with the Project Manager on project health, major risks, and escalations.
- Works with the Product Manager on business value, priorities, scope, and success measures.
- Receives delivery and quality assurance summaries from delivery leadership and QA.
- Resolves unresolved trade-offs with stakeholders and senior decision-makers.

---

## Business Analyst

### Role Summary
The Business Analyst elicits, analyzes, and documents business needs and turns stakeholder input into clear requirements and traceable acceptance criteria.

### Responsibilities
- Gather and clarify business needs and process constraints
- Map workflows and identify gaps or dependencies
- Translate stakeholder needs into user stories or detailed requirements
- Support prioritization and validate that acceptance criteria reflect the intended outcome
- Maintain requirement and decision traceability

### Goals
- Reduce ambiguity and rework
- Ensure requirements reflect real business and user needs
- Improve traceability from needs to delivery

### Typical Communication
- Stakeholder interviews and workshops
- Requirements and process walkthroughs
- Backlog refinement and acceptance-criteria reviews

### Interactions with Other Roles
- Partners with the Product Manager to validate problem statements and desired outcomes.
- Works with the Project Manager to expose requirements dependencies and planning uncertainty.
- Collaborates with Developers and the Technical Lead on feasibility and implementation details.
- Works with QA to ensure requirements are testable and with the UX/Product Designer to align processes and user journeys.
- Engages stakeholders to resolve conflicting needs and confirm decisions.

---

## UX / Product Designer

### Role Summary
The UX or Product Designer uses research and design practice to shape usable, accessible solutions that support customer and business goals.

### Responsibilities
- Research users and identify needs, behaviors, and pain points
- Create journeys, workflows, wireframes, prototypes, or interaction specifications
- Validate usability and accessibility through design review and testing
- Document design decisions and maintain relevant design artifacts
- Partner with engineering on feasible implementation

### Goals
- Improve usability and accessibility
- Reduce uncertainty before implementation
- Deliver coherent experiences across workflows and channels

### Typical Communication
- User research and design reviews
- Product and backlog refinement sessions
- Pairing or reviews with Developers and QA

### Interactions with Other Roles
- Partners with the Product Manager on user needs, outcomes, and prioritization.
- Works with the Business Analyst to align business workflows and user journeys.
- Collaborates with Developers and the Technical Lead on implementation feasibility and technical constraints.
- Works with QA and stakeholders or users to validate experience-related acceptance criteria.
- Coordinates escalated user or accessibility concerns with the Project Manager.

---

## Technical Lead / Architect

### Role Summary
The Technical Lead or Architect provides technical direction for design, integration, engineering standards, and implementation risk. This role helps the team make consistent, supportable technical decisions.

### Responsibilities
- Guide solution and integration design
- Define or reinforce engineering standards and architectural constraints
- Identify technical dependencies, risks, and quality concerns
- Support estimation and technical planning
- Coordinate design reviews and address cross-team technical blockers

### Goals
- Deliver scalable, secure, maintainable solutions
- Reduce technical uncertainty and avoid unnecessary rework
- Improve consistency and testability across components

### Typical Communication
- Technical design and architecture reviews
- Engineering planning and risk discussions
- Cross-team dependency and integration coordination

### Interactions with Other Roles
- Works with Developers on implementation approaches and code quality.
- Partners with the Product Manager and Project Manager on feasibility, scope trade-offs, risks, and milestones.
- Collaborates with QA on test strategy and with the Designer on implementation constraints.
- Coordinates technical dependencies with the Delivery/Release Manager and other teams.

---

## Delivery / Release Manager

### Role Summary
The Delivery or Release Manager coordinates release planning and operational readiness. This role complements the Project Manager's delivery coordination and the Technical Lead's technical direction.

### Responsibilities
- Maintain release readiness and deployment plans
- Coordinate environments, deployment windows, approvals, and operational handoffs
- Ensure release notes, rollback plans, smoke tests, and support information are ready
- Coordinate release communications and post-deployment verification
- Track delivery or deployment issues and facilitate incident follow-up

### Goals
- Reduce release risk and unplanned downtime
- Improve predictability and observability of deployments
- Ensure operational teams are prepared to support releases

### Typical Communication
- Release readiness reviews and deployment checklists
- Go/no-go meetings and stakeholder announcements
- Incident response and post-release follow-up

### Interactions with Other Roles
- Works with the Project Manager to align release timing, dependencies, and communications.
- Partners with the Technical Lead and Developers on deployment design, rollback options, and verification.
- Coordinates acceptance and smoke-test evidence with QA.
- Collaborates with support, operations, or on-call teams and communicates status to stakeholders.

---

## Role Adaptability

- Roles may be combined when a project or team is small, with ownership remaining explicit.
- A person may perform more than one role, but the team should document who makes or validates each decision.
- Responsibilities can vary with project complexity, organizational policy, and delivery model.
- Existing roles remain accountable for outcomes even when specialist personas are not assigned individually.

## How these personas are used in the exercise

- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
