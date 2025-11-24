# Bad Example: Stakeholder-Heavy Plan

This example demonstrates common anti-patterns to avoid when creating implementation plans.

## Add User Preferences Feature

### Phase 0: Planning & Discovery (Week 1-2)

**Stakeholder Alignment**
- Schedule kickoff meeting with Product, Engineering, and Design
- Present technical approach to architecture review board
- Get sign-off from VP of Engineering
- Create RFC document and circulate for feedback
- Schedule follow-up alignment meeting to address concerns

**Requirements Gathering**
- Meet with product team to understand user stories
- Review designs with UX team
- Identify acceptance criteria
- Create detailed specification document
- Get approval from product owner

**Technical Investigation**
- Research best practices for storing user preferences
- Evaluate different database approaches
- Create POC for JSONB vs separate table
- Present findings to team
- Get consensus on approach

### Phase 1: Database Design (Week 3)

**Schema Design**
- Design database schema
- Review schema with DBA team
- Create ER diagrams
- Document design decisions
- Get DBA approval

**Migration Planning**
- Plan migration strategy
- Identify rollback approach
- Schedule migration window with ops team
- Create runbook
- Get ops approval

### Phase 2: Implementation (Week 4-6)

**Backend Development**
- Update database schema
- Modify application code
- Create API endpoints
- Implement business logic
- Ensure code quality

**Testing**
- Write unit tests
- Write integration tests
- Perform manual testing
- Fix any bugs found
- Re-test until stable

**Code Review**
- Submit PR for review
- Address reviewer feedback
- Make requested changes
- Get approval from 2+ senior engineers
- Wait for CI/CD pipeline

### Phase 3: QA & Validation (Week 7)

**Quality Assurance**
- QA team validates on staging
- Product team UAT testing
- Security review
- Performance testing
- Address any issues found

**Documentation**
- Update API documentation
- Write user guide
- Create internal wiki pages
- Document deployment procedure
- Get technical writing review

### Phase 4: Deployment (Week 8-9)

**Staging Deployment**
- Deploy to staging environment
- Validate in staging
- Get stakeholder approval to proceed
- Schedule production deployment

**Production Deployment**
- Create deployment ticket
- Schedule maintenance window
- Deploy to production
- Run smoke tests
- Monitor for issues

**Post-Deployment**
- Send deployment notification
- Update status page
- Monitor metrics for 1 week
- Create retrospective document
- Schedule retro meeting

### Phase 5: Monitoring & Support (Week 10+)

**Ongoing Monitoring**
- Set up dashboards
- Configure alerts
- Review metrics weekly
- Address any issues
- Report status to leadership

---

## Why This Plan Fails

### ❌ Enterprise Theater
Excessive stakeholder management:
- Multiple approval gates
- Architecture review boards
- VP sign-offs
- RFC circulation
- Consensus building

**Reality**: Bobby is a solo implementer. Work is already approved. These steps waste time.

### ❌ Meaningless Timelines
Week-based estimates for tasks that take hours:
- "Week 1-2: Planning" - could be 30 minutes of questions
- "Week 4-6: Implementation" - could be done in an afternoon
- "Week 7: QA" - could be concurrent with development

**Reality**: Bobby's team completes these in days, not weeks.

### ❌ Vague Instructions
Generic verbs without specifics:
- "Update database schema" - how? what changes?
- "Modify application code" - which files? what modifications?
- "Ensure code quality" - what does this mean? how to verify?

**Reality**: AI needs specific, actionable instructions.

### ❌ No AI Delegation
Doesn't specify:
- What AI should do
- What human should review
- How to verify success
- What context AI needs

**Reality**: Can't execute this with AI agents.

### ❌ Assumption Blindness
No verification of:
- Does PostgreSQL version support JSONB?
- Do we have ALTER permissions?
- What's the current schema?
- Are there existing preferences patterns?

**Reality**: Plans built on wrong assumptions collapse mid-execution.

### ❌ Serial Dependencies
Forces sequential steps that could be parallel:
- Must complete all testing before any review
- Must finish all code before any QA
- Must wait for approvals at every gate

**Reality**: Creates artificial delays.

### ❌ Process Over Progress
Focuses on process artifacts:
- RFC documents
- ER diagrams
- Runbooks
- Retrospective documents
- Status reports

**Reality**: None of these deliver working code.

### ❌ Team That Doesn't Exist
References teams and roles that don't apply:
- DBA team
- QA team
- Ops team
- Architecture review board
- Technical writing team

**Reality**: Bobby + 2 other engineers with different focus areas.

### ❌ Over-Documentation
Creates documentation that:
- Won't be read (too long)
- Won't be maintained (too detailed)
- Won't help execution (too generic)
- Wastes time creating

**Reality**: Team ignores documents this verbose.

### ❌ No Technical Details
Doesn't specify:
- Which files to modify
- What libraries to use
- What patterns to follow
- How to verify changes
- What success looks like

**Reality**: Can't execute without technical specifics.

## The Fatal Flaw

This plan assumes Bobby needs to:
1. Convince people (work is approved)
2. Coordinate teams (team is 3 engineers)
3. Take weeks (actually takes days)
4. Follow enterprise process (solo implementation)
5. Create artifacts (waste of time)

**What Bobby actually needs**:
1. Validate assumptions
2. Get specific steps for AI
3. Know what to review manually
4. Execute quickly
5. Deliver working code

## Time Comparison

**This plan**: 10+ weeks with 5 phases

**Reality with good plan**: 2-3 hours of actual work

The bad plan inflates a simple database change into a quarter-long initiative through pure process overhead.
