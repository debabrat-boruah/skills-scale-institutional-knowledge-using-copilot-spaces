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

### Interaction with Other Roles
- **QA/Testing Engineers**: Collaborate on test strategy, accept QA feedback on code quality and testability
- **Technical Leads**: Seek architectural guidance, participate in design reviews, accept mentoring feedback
- **Product Managers**: Clarify acceptance criteria and requirements, provide effort estimates
- **UX/Product Designers**: Implement design specifications, provide technical feasibility input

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

### Interaction with Other Roles
- **Developers**: Provide clear requirements and acceptance criteria, discuss trade-offs
- **UX/Product Designers**: Collaborate on user research, validate design direction with customers
- **QA/Testing Engineers**: Define acceptance criteria interpretation, coordinate release readiness
- **Security Leads**: Incorporate security requirements into roadmap prioritization
- **Project Managers**: Align on scope, timeline, and resource needs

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

### Interaction with Other Roles
- **All Roles**: Coordinate schedules, escalate blockers, facilitate communication
- **Technical Leads**: Track technical dependencies and risks, escalate architectural concerns
- **Security Leads**: Incorporate security review timelines and compliance requirements
- **Stakeholders/Sponsors**: Report progress, escalate business-impacting issues

---

## QA/Testing Engineer

### Role Summary
QA Engineers ensure product quality, validate acceptance criteria, and maintain quality standards throughout the development lifecycle. They collaborate with developers and product managers to define testability requirements and execute comprehensive testing strategies.

### Responsibilities
- Create and maintain test plans aligned with acceptance criteria
- Execute manual and automated test cases
- Report, triage, and verify bug fixes
- Advocate for quality and testability in design discussions
- Define QA approach and acceptance criteria interpretation
- Coordinate smoke tests before production releases

### Goals
- Ensure all features meet acceptance criteria and quality standards
- Reduce post-release defects and support burden
- Enable fast, confident releases

### Typical Communication
- Sprint planning and acceptance criteria refinement
- Bug reports and test result summaries
- Release readiness sign-off

### Interaction with Other Roles
- **Developers**: Provide test results, collaborate on bug fixes, discuss testability requirements
- **Product Managers**: Clarify acceptance criteria, coordinate test coverage priorities
- **UX/Product Designers**: Validate user experience quality and accessibility
- **Project Managers**: Report test status, identify quality-related risks and delays
- **Security Leads**: Coordinate security testing and compliance validation

---

## Technical Lead/Architect

### Role Summary
Technical Leads provide architectural guidance, ensure technical excellence, and help identify and mitigate technical risks. They mentor developers, guide design decisions, and ensure solutions are scalable and maintainable.

### Responsibilities
- Guide technical design and architecture decisions
- Review design proposals for scalability and maintainability
- Identify technical risks and propose mitigation strategies
- Mentor developers and conduct architecture-level code reviews
- Ensure consistency with technical standards and best practices
- Support dependency mapping and integration planning

### Goals
- Ensure technical quality and long-term system health
- Reduce technical debt and rework
- Enable scalable, maintainable solutions

### Typical Communication
- Technical design reviews and architecture discussions
- Risk identification and mitigation planning
- Code review and mentoring feedback

### Interaction with Other Roles
- **Developers**: Provide architectural guidance, mentor on design patterns, review complex code
- **Project Managers**: Identify technical risks and dependencies, estimate architectural effort
- **Security Leads**: Collaborate on secure architecture design and threat mitigation
- **QA/Testing Engineers**: Guide testability strategy and quality architecture
- **Product Managers**: Discuss technical trade-offs and feasibility during planning

---

## UX/Product Designer

### Role Summary
Product Designers translate user needs into intuitive, accessible experiences. They collaborate with product and engineering to ensure features are usable, discoverable, and aligned with customer expectations.

### Responsibilities
- Conduct user research and define requirements
- Create wireframes, prototypes, and design specs
- Validate designs with users and stakeholders
- Ensure accessibility and usability standards are met
- Collaborate on implementation details and edge cases
- Incorporate user feedback into iterative designs

### Goals
- Deliver intuitive, delightful user experiences
- Reduce support burden through better UX
- Maximize feature adoption and customer satisfaction

### Typical Communication
- Design reviews and user feedback sessions
- Acceptance criteria refinement (usability aspects)
- Sprint planning and implementation discussions

### Interaction with Other Roles
- **Product Managers**: Conduct user research, validate market fit and usability
- **Developers**: Provide design specifications, discuss implementation feasibility
- **QA/Testing Engineers**: Define usability acceptance criteria and test approach
- **Project Managers**: Provide design timeline estimates, communicate dependencies
- **Security Leads**: Incorporate security requirements into user experience design

---

## Security Lead

### Role Summary
Security Leads embed security practices into the development lifecycle, identify security risks, and ensure compliance with organizational policies and standards.

### Responsibilities
- Conduct security design reviews
- Identify and prioritize security risks in requirements and design
- Define security testing and scanning requirements
- Review security-related code and configurations
- Support incident response and security remediation
- Ensure compliance with security policies and standards

### Goals
- Prevent security breaches and data loss
- Reduce security-related rework and incidents
- Build customer trust through secure, compliant features

### Typical Communication
- Security design reviews and risk assessments
- Incident response and remediation tracking
- Release sign-off for security-critical changes

### Interaction with Other Roles
- **Developers**: Review code for security issues, guide secure coding practices
- **Technical Leads**: Collaborate on secure architecture, identify security risks early
- **Product Managers**: Incorporate security requirements into roadmap, discuss compliance needs
- **QA/Testing Engineers**: Define security testing strategy and compliance validation
- **Project Managers**: Identify security-related risks and timeline impacts
- **Stakeholders/Sponsors**: Report on compliance and security posture

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Reference the "Interaction with Other Roles" sections to understand cross-functional dependencies and communication patterns.
