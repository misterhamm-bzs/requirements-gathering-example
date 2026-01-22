# Kentico Migration - Stakeholder Interview Guide

**Purpose:** Gather detailed requirements and validate assumptions for Kentico 13 to Xperience migration
**Timeline:** Weeks 1-6 of Discovery Phase
**Interview Duration:** 45-60 minutes per session

---

## Interview Preparation Checklist

**Before Each Interview:**
- [ ] Send calendar invite with agenda 1 week in advance
- [ ] Send pre-read materials (project overview, current draft requirements)
- [ ] Prepare specific questions based on stakeholder role
- [ ] Set up recording tools (with permission) or assign note-taker
- [ ] Review any previous documentation related to stakeholder's area

**Materials Needed:**
- This interview guide
- Requirements document (draft)
- Laptop for note-taking
- Screen sharing capability (for demos)
- Recording consent form (if applicable)

---

## Interview Format

### Opening (5 minutes)
1. Thank stakeholder for their time
2. Explain purpose of migration project
3. Explain how their input will be used
4. Get permission to record (if applicable)
5. Set expectations for interview duration

### Main Discussion (40 minutes)
- Follow role-specific question guide below
- Take detailed notes
- Ask follow-up questions for clarity
- Show empathy for pain points
- Probe for specific examples

### Closing (10 minutes)
1. Summarize key points heard
2. Ask: "What have I missed?"
3. Discuss next steps
4. Request any supporting documentation
5. Schedule follow-up if needed

---

## Role-Specific Interview Guides

---

## 1. BUSINESS OWNER / STAKEHOLDER INTERVIEW

**Interviewee Role:** [Name, Title]
**Date:** [Date]
**Interviewer:** [Name]

### Business Goals & Strategy

1. **What are the primary business goals for this migration?**
   - Why now?
   - What happens if we don't migrate?
   - Expected ROI or business value?

2. **How does this migration align with broader business strategy?**
   - Digital transformation initiatives?
   - Customer experience improvements?
   - Operational efficiency goals?

3. **What business processes depend on the current Kentico system?**
   - Content publishing workflows
   - Marketing campaigns
   - Customer engagement
   - E-commerce operations
   - Internal communications

### Success Criteria & Metrics

4. **How will you measure the success of this migration?**
   - Quantitative metrics (e.g., uptime, performance, cost savings)
   - Qualitative metrics (e.g., user satisfaction, functionality)
   - Timeline expectations

5. **What would constitute a failed migration in your view?**
   - What are the deal-breakers?
   - What risks concern you most?

### Budget & Resources

6. **What budget has been allocated for this project?**
   - Total budget
   - Breakdown (software, consulting, internal resources)
   - Contingency percentage

7. **What internal resources can be dedicated to this project?**
   - Team members and time commitments
   - Subject matter experts
   - Decision-making authority

### Constraints & Concerns

8. **Are there any business events or deadlines that affect the timeline?**
   - Product launches
   - Marketing campaigns
   - Fiscal year considerations
   - Seasonal traffic patterns

9. **What are your biggest concerns about this migration?**
   - Business continuity
   - Data loss
   - Cost overruns
   - Timeline delays
   - User adoption

10. **What compliance or regulatory requirements must we maintain?**
    - GDPR, HIPAA, PCI-DSS, etc.
    - Industry-specific regulations
    - Internal security policies

### Feature Priorities

11. **Are there any new capabilities you want to gain from Xperience?**
    - Headless CMS capabilities
    - Improved personalization
    - Better analytics
    - Enhanced marketing automation

12. **What existing functionality is absolutely critical to maintain?**
    - Rank in order of importance
    - What can we live without temporarily?

**Action Items from Interview:**
- [ ]
- [ ]
- [ ]

---

## 2. END USER / CONTENT EDITOR INTERVIEW

**Interviewee Role:** [Name, Title]
**Date:** [Date]
**Interviewer:** [Name]

### Current Workflows

1. **Walk me through your typical content publishing workflow.**
   - How do you create new content?
   - What approval processes are involved?
   - How do you handle updates to existing content?

2. **What are your most common daily tasks in Kentico?**
   - Create pages
   - Upload media
   - Edit content
   - Manage navigation
   - Other?

3. **How do you collaborate with others in the system?**
   - Content approval workflows
   - Sharing drafts
   - Content hand-offs

### Pain Points & Challenges

4. **What frustrates you most about the current Kentico system?**
   - Usability issues
   - Performance problems
   - Missing features
   - Complexity

5. **What tasks take longer than they should?**
   - Examples of inefficient processes
   - Workarounds currently used

6. **Have you ever lost work or data? If so, how?**
   - Autosave issues
   - Accidental deletions
   - Version control problems

### Features & Functionality

7. **What features do you use most often?**
   - WYSIWYG editor
   - Media library
   - Form builder
   - Workflow management
   - Content scheduling

8. **What features do you never use or don't understand?**
   - Unused functionality
   - Training gaps

9. **Are there capabilities you wish you had but don't?**
   - Desired features
   - Workarounds for missing functionality

### Training & Support

10. **How were you trained on the current system?**
    - Formal training
    - Self-taught
    - Documentation quality

11. **What would help you be successful in a new system?**
    - Training format preferences
    - Documentation needs
    - Support requirements

### Change Management

12. **How do you feel about the upcoming migration?**
    - Excitement vs. concern
    - Readiness for change

13. **What would make the transition easier for you?**
    - Early access to training
    - Sandbox environment
    - Cheat sheets/quick references

**Observations:**
- [ ] Watch user perform typical tasks (if possible)
- [ ] Note inefficient workflows
- [ ] Identify customizations they depend on

**Action Items from Interview:**
- [ ]
- [ ]
- [ ]

---

## 3. TECHNICAL TEAM / DEVELOPER INTERVIEW

**Interviewee Role:** [Name, Title]
**Date:** [Date]
**Interviewer:** [Name]

### Current System Architecture

1. **Describe the current Kentico 13 implementation architecture.**
   - Hosting environment (cloud/on-prem)
   - Server specifications
   - Database configuration
   - Load balancing/CDN

2. **What version of Kentico 13 are we running?**
   - Exact version number
   - Hotfixes applied
   - Last upgrade date

3. **What is the technical stack?**
   - .NET Framework version
   - SQL Server version
   - IIS version
   - Third-party libraries

### Customizations Inventory

4. **What custom modules have been developed?**
   - List each custom module
   - Purpose of each
   - Business criticality (must have, should have, could have)
   - Estimated complexity to migrate

5. **What custom widgets or web parts exist?**
   - Inventory of customizations
   - Usage frequency
   - Dependencies

6. **Are there any custom page types or data structures?**
   - Custom tables
   - Custom fields
   - Relationships

7. **What custom workflows or automation exist?**
   - Approval workflows
   - Scheduled tasks
   - Event handlers

### Integrations

8. **What integrations are in place?**
   - List all integrated systems
   - Integration method (API, webhook, file transfer, etc.)
   - Data flow direction (inbound, outbound, bidirectional)
   - Criticality to business

9. **Are API endpoints documented?**
   - Documentation availability
   - API versioning
   - Authentication methods

10. **What authentication/SSO is used?**
    - Active Directory
    - OAuth providers
    - Custom authentication

### Data & Content

11. **How much content exists in the system?**
    - Number of pages/documents
    - Media library size (GB)
    - Number of users
    - Database size

12. **Is there archived or legacy content?**
    - Content older than X years
    - Unpublished drafts
    - Migration decision needed

### Performance & Scalability

13. **What are current performance benchmarks?**
    - Page load times
    - Database query performance
    - Concurrent user capacity
    - Peak traffic periods

14. **Have there been any performance issues?**
    - Bottlenecks identified
    - Caching strategy
    - Optimization done

### Development Practices

15. **What is the current development workflow?**
    - Source control (Git, TFS, etc.)
    - Branching strategy
    - CI/CD pipeline
    - Deployment process

16. **How is testing currently done?**
    - Unit tests
    - Integration tests
    - UAT process
    - Test coverage

### Technical Debt & Challenges

17. **What technical debt exists in the current system?**
    - Outdated dependencies
    - Code quality issues
    - Documentation gaps

18. **What are the biggest technical challenges?**
    - Maintenance burden
    - Scalability limits
    - Security concerns

### Migration Concerns

19. **What are your biggest technical concerns about the migration?**
    - Custom code compatibility
    - Data migration complexity
    - Integration re-implementation
    - Timeline feasibility

20. **What unknowns do we need to investigate?**
    - Proof of concept needs
    - Compatibility questions
    - Architecture decisions

### Xperience Knowledge

21. **Does the team have experience with Xperience by Kentico?**
    - Training needs
    - Certification requirements
    - Learning curve concerns

**Technical Audit Tasks:**
- [ ] Request database backup for analysis
- [ ] Get access to source code repository
- [ ] Review custom module code
- [ ] Document integration endpoints
- [ ] Capture performance baselines

**Action Items from Interview:**
- [ ]
- [ ]
- [ ]

---

## 4. OPERATIONS / SUPPORT TEAM INTERVIEW

**Interviewee Role:** [Name, Title]
**Date:** [Date]
**Interviewer:** [Name]

### Current Operations

1. **What are your responsibilities for the Kentico system?**
   - Monitoring
   - Backups
   - Updates/patches
   - User support

2. **What is your monitoring and alerting setup?**
   - Uptime monitoring
   - Performance monitoring
   - Error logging
   - Alert thresholds

3. **What is the backup and disaster recovery strategy?**
   - Backup frequency
   - Retention policy
   - Recovery time objective (RTO)
   - Recovery point objective (RPO)
   - Last DR test date

### Support & Incidents

4. **What are the most common support issues?**
   - User issues
   - System errors
   - Performance complaints
   - Integration failures

5. **What has been the incident history?**
   - Major outages
   - Data loss events
   - Security incidents
   - Root causes

6. **How are incidents triaged and resolved?**
   - Escalation process
   - SLA commitments
   - Resolution time averages

### Availability & Performance

7. **What is the current uptime/availability?**
   - Historical uptime percentage
   - Planned vs. unplanned downtime
   - Maintenance windows

8. **Are there capacity or scalability concerns?**
   - Server resource utilization
   - Database growth rate
   - Bandwidth requirements

### Security & Compliance

9. **What security measures are in place?**
   - SSL/TLS configuration
   - Firewall rules
   - Access controls
   - Security scanning

10. **How are patches and updates managed?**
    - Patching schedule
    - Testing process
    - Rollback procedures

### Migration Operations Planning

11. **What operational considerations are needed for migration?**
    - Downtime windows
    - Cutover timing
    - Rollback plans
    - Communication plans

12. **What monitoring and support will be needed post-migration?**
    - Hypercare period
    - Escalation process
    - Documentation needs

**Action Items from Interview:**
- [ ]
- [ ]
- [ ]

---

## Post-Interview Actions

### Immediately After Interview (Same Day)
- [ ] Clean up and organize notes
- [ ] Highlight key requirements and concerns
- [ ] Note any action items or follow-ups
- [ ] Send thank you email to interviewee

### Within 48 Hours
- [ ] Update requirements document with findings
- [ ] Update traceability matrix if new needs identified
- [ ] Create any technical audit tasks
- [ ] Schedule follow-up if needed

### Weekly
- [ ] Consolidate findings from all interviews
- [ ] Identify patterns and common themes
- [ ] Update risk register with new risks
- [ ] Update stakeholder analysis

---

## Interview Synthesis Template

After completing all interviews, synthesize findings:

### Key Themes Identified
1. **[Theme 1]**: Description and frequency
2. **[Theme 2]**: Description and frequency
3. **[Theme 3]**: Description and frequency

### Conflicting Requirements
- **Conflict**: [Stakeholder A wants X, Stakeholder B wants Y]
- **Resolution Strategy**: [How to resolve]

### New Requirements Discovered
- **REQ-XXX**: [Requirement description]
  - Source: [Which stakeholder(s)]
  - Priority: [Must/Should/Could/Won't]

### Risks Identified
- **Risk**: [Description]
  - Source: [Which stakeholder raised it]
  - Mitigation: [Proposed approach]

### Assumptions Validated/Invalidated
- **Assumption**: [Original assumption]
  - **Status**: ✅ Validated / ❌ Invalidated
  - **Evidence**: [What we learned]

### Action Items Summary
- [ ] [Action item 1]
- [ ] [Action item 2]
- [ ] [Action item 3]

---

## Appendix: Sample Questions for Different Scenarios

### If You Encounter Resistance
- "What concerns you most about this change?"
- "What would need to be true for you to feel comfortable with this migration?"
- "Have you been through a similar migration before? What was that experience like?"

### If Requirements Are Vague
- "Can you give me a specific example?"
- "Walk me through the last time you did [task]. What were the exact steps?"
- "What does success look like? How would you measure it?"

### If Scope Creep Appears
- "Is this a must-have for the migration, or could it be a phase 2 enhancement?"
- "Help me understand the business impact if we don't include this."
- "What's the cost of not having this feature for the first 3 months?"

### If Stakeholders Disagree
- "I'm hearing different priorities from different stakeholders. Can you help me understand your perspective?"
- "If we had to choose between X and Y, which is more critical and why?"
- "What would be the impact of deferring [feature] to a later phase?"

---

*Document Version: 1.0*
*Last Updated: 2026-01-22*
