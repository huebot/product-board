# Contributing to ProductBoard Governance Automation

Thank you for your interest in contributing to the ProductBoard Governance Automation project! This guide will help you understand how to propose new principles, develop workflows, and collaborate with the team.

## Table of Contents

1. [Project Overview](#project-overview)
2. [Who Can Contribute](#who-can-contribute)
3. [Ways to Contribute](#ways-to-contribute)
4. [Contribution Workflow](#contribution-workflow)
5. [Principle Development Lifecycle](#principle-development-lifecycle)
6. [Workflow Development Standards](#workflow-development-standards)
7. [Testing and Validation](#testing-and-validation)
8. [Code Review Process](#code-review-process)
9. [Contact and Support](#contact-and-support)
10. [Contributor Recognition](#contributor-recognition)

## Project Overview

This project implements **principle-driven automation** for ProductBoard governance:

```
Initiative → Principles/Rules → n8n Workflows → Enforcement/Validation/Reporting
```

**Key Concepts:**
- **Evergreen**: Project evolves as organizational needs change
- **Principle-Driven**: Each rule is documented and enforced through automation
- **Multi-Scope**: Workflows are duplicated with different credentials and filters for different manager hierarchies
- **Enforcement-Focused**: Validate, alert, auto-correct, and report on compliance

## Who Can Contribute

We welcome contributions from:

- **Product Managers**: Propose new governance principles based on team needs
- **Technical Implementers**: Build n8n workflows, integrate with APIs
- **Data Analysts**: Analyze compliance trends, propose metrics
- **Platform/DevOps Teams**: Maintain infrastructure, optimize workflows
- **Anyone**: Report issues, suggest improvements, provide feedback

## Ways to Contribute

### 1. Propose New Governance Principles

**When to propose:**
- You notice a recurring data quality issue in ProductBoard
- Teams are making common mistakes that could be automated
- Manual governance processes are time-consuming and error-prone

**How to propose:**
1. Create a new issue in Jira project **PBGOV** with label `new-principle`
2. Use template: **"Propose New Governance Principle"**
3. Describe:
   - **Problem**: What governance issue are we solving?
   - **Rule Statement**: Clear, specific requirement
   - **Scope**: What entities does it apply to?
   - **Enforcement Type**: Validate, alert, auto-correct, or report?
   - **Expected Impact**: How will this improve data quality or process efficiency?

**Example:**
```
Title: [NEW PRINCIPLE] Features Must Have Assigned Owners

Problem: Many features remain unassigned for weeks, delaying prioritization decisions.

Rule Statement: All features in "Discovery", "Backlog", or "Planned for delivery" statuses must have an assigned owner.

Scope: Features in non-archived statuses (excluding "Done")

Enforcement Type: Validate & Alert (notify team leads of unassigned features daily)

Expected Impact: Reduce unassigned features from 15% to <5% within 2 weeks
```

### 2. Implement n8n Workflows

**When to implement:**
- A new principle has been approved (labeled `approved` in Jira)
- An existing workflow needs enhancement or bug fixes

**How to implement:**
1. Check out the project repository
2. Review existing workflows in `/workflows/` for patterns
3. Follow the [N8N Workflow Templates Guide](docs/n8n-workflow-templates.md)
4. Create workflow JSON using the [standardized architecture](#workflow-development-standards)
5. Submit for review (see [Code Review Process](#code-review-process))

**Mentorship Available:**
- **Denis Desiatov**: Created 15+ ProductBoard workflows, expert in n8n patterns
- **Andrew Petrov**: Data synchronization specialist, API integration expert
- **Process Automation Team**: Overall platform guidance and best practices

### 3. Improve Documentation

**What needs documentation:**
- Principle documents (`/principles/` directory)
- Workflow deployment guides
- Troubleshooting runbooks
- Compliance reports and analysis

**How to contribute:**
1. Fork or branch the repository
2. Make documentation changes
3. Ensure markdown is well-formatted and links work
4. Submit pull request or commit directly (if you have access)

### 4. Test and Validate Workflows

**When to test:**
- New workflows before deployment
- Existing workflows after changes
- Regular validation to catch drift

**How to test:**
1. Review Jira ticket acceptance criteria (e.g., PBGOV-2 for TIMEFRAME-01)
2. Import workflow to n8n test instance
3. Execute with test scope (filtered to test data or small team)
4. Validate:
   - No errors in execution logs
   - Alerts received and correctly formatted
   - Data logged to Neo4j accurately
   - No false positives detected
5. Document results in Jira ticket

### 5. Analyze Compliance Data

**What to analyze:**
- Violation trends over time (query Neo4j)
- Alert effectiveness (are teams responding?)
- Threshold tuning (are we alerting too much/too little?)

**How to contribute:**
1. Query Neo4j for violation data (see examples in [workflows/README.md](workflows/README.md))
2. Create visualizations or reports
3. Propose threshold adjustments or new metrics
4. Share findings with the team (Jira, Confluence, or Slack)

## Contribution Workflow

### Step-by-Step Process

```
1. Identify Need
   ↓
2. Create Jira Issue (PBGOV project)
   ↓
3. Get Approval (from project owner or technical lead)
   ↓
4. Develop Solution (principle doc, workflow, or documentation)
   ↓
5. Submit for Review (add watchers: Denis, Andrew, Process Automation Team)
   ↓
6. Address Feedback
   ↓
7. Deploy to Test Environment
   ↓
8. Validate and Document Results
   ↓
9. Deploy to Production
   ↓
10. Monitor and Iterate
```

### Using Jira for Tracking

**PBGOV Project Structure:**
- **Epics**: Initiatives (e.g., "Timeframe Management", "Data Quality")
- **Stories**: Principle proposals (e.g., "Rule 01: Timeframe Required")
- **Tasks**: Implementation work (e.g., "Build TIMEFRAME-01 workflow", "Test and Deploy")
- **Bugs**: Issues with existing workflows

**Required Fields:**
- **Watchers**: Always add Denis Desiatov, Andrew Petrov, and Process Automation Team
- **Labels**: `new-principle`, `workflow-development`, `documentation`, `testing`, `deployment`
- **Links**: Link to related principle documents, workflow files, and deployment tickets

### Using Git (if applicable)

**Branching Strategy:**
- `main`: Production-ready code
- `develop`: Integration branch for testing
- Feature branches: `feature/PBGOV-<ticket#>-<short-desc>`

**Commit Messages:**
```
PBGOV-<ticket#>: <Short summary>

<Detailed description of changes>
<Impact on existing workflows>
<Testing performed>
```

**Example:**
```
PBGOV-7: Add parent relationship validation workflow

- Created TIMEFRAME-06-ParentValidation.json
- Detects features without parent relationships when required
- Alerts owners daily at 12:00 PM
- Tested with ProductA data, 12 violations detected

Principle doc: principles/data-quality/rule-01-parent-required.md
```

## Principle Development Lifecycle

### 1. Ideation and Proposal

**Checklist:**
- [ ] Problem clearly defined
- [ ] Rule statement is specific and measurable
- [ ] Scope is well-defined (what entities, statuses, conditions)
- [ ] Enforcement type chosen (validate, alert, auto-correct, report)
- [ ] Success metrics defined (e.g., "<5% violations", "90% compliance")
- [ ] Jira issue created with label `new-principle`

### 2. Review and Approval

**Who reviews:**
- **Project Owner** (CEO/Executive): Business impact, strategic alignment
- **Technical Lead**: Feasibility, integration complexity
- **Prior Automation Experts**: Patterns, best practices

**Approval criteria:**
- Rule is actionable and enforceable
- Expected impact is measurable
- Resource requirements are reasonable (dev time, API quotas)

**Timeline:** 3-5 business days for review

### 3. Documentation

**Create principle document** at `/principles/<initiative>/<rule-XX-short-name>.md`:

**Required sections:**
- Rule Statement
- Rationale
- Scope
- Enforcement Type
- Associated Workflows
- Success Metrics
- Owner

**Template:** See existing principle docs like [rule-01-timeframe-required.md](principles/timeframe-management/rule-01-timeframe-required.md)

### 4. Workflow Development

**Steps:**
1. Design workflow architecture (follow [N8N Workflow Templates Guide](docs/n8n-workflow-templates.md))
2. Implement as JSON (use existing workflows as templates)
3. Parameterize scope variables (product, team, owner filters)
4. Add credential placeholders
5. Include detailed node notes
6. Test locally or in n8n test instance

**Estimated time:** 2-5 days depending on complexity

### 5. Testing and Validation

**Test plan (for Jira ticket):**
1. **Manual trigger test**: Execute workflow, verify no errors
2. **Alert validation**: Confirm Slack/email alerts received and formatted correctly
3. **Data accuracy check**: Query ProductBoard to verify violations are real
4. **Credential isolation test**: Ensure scoped instances only access authorized data
5. **Neo4j logging test**: Verify violations logged with correct canonical labels
6. **False positive check**: Manually review 10 random violations for accuracy

**Acceptance criteria:** All tests pass, documented in Jira

### 6. Deployment

**Deployment checklist:**
- [ ] Workflow imported to n8n production instance (https://n8n.xsolla.com)
- [ ] **Manually moved to "Productivity" project** (workaround for projectId bug)
- [ ] Credentials bound (manager-specific)
- [ ] Scope variables configured
- [ ] Manual execution test passed
- [ ] Workflow activated
- [ ] Monitoring configured (first week daily checks)

### 7. Monitoring and Iteration

**Week 1: Daily monitoring**
- Check execution logs
- Review alert quality (false positives?)
- Collect team feedback

**Month 1: Weekly reviews**
- Measure compliance improvement
- Tune thresholds if needed
- Optimize performance

**Ongoing: Monthly analysis**
- Review Neo4j trends
- Propose enhancements
- Archive principle if no longer relevant

## Workflow Development Standards

### Required Components

Every workflow must include:

1. **Schedule Trigger**: Define when workflow runs (daily, weekly)
2. **Set Scope Variables**: Parameterized filters for duplication
3. **API Data Fetching**: Get data from ProductBoard (with pagination)
4. **Validation Logic**: Code node to detect violations
5. **Routing**: If/Switch node for severity-based actions
6. **Enforcement Actions**: Slack alerts, Jira creation, Neo4j logging

### Naming Conventions

**Workflow Names:**
```
[INITIATIVE]-[RULE#]-[SCOPE]-[MANAGER]
```

Examples:
- `TIMEFRAME-01-CEO` (all products, CEO credentials)
- `TIMEFRAME-01-ProductA-VPA` (Product A only, VP A credentials)
- `TIMEFRAME-03-TeamX-ManagerY` (Team X, Manager Y credentials)

**Node Names:**
- Use descriptive, action-oriented names
- Good: "Filter Missing Timeframes", "Alert Owner (Slack)", "Log to Neo4j"
- Bad: "Code 1", "HTTP Request", "If"

### Code Quality Standards

**JavaScript Code Nodes:**
- Use clear variable names
- Add comments for complex logic
- Handle edge cases (missing data, null values)
- Return data in consistent format

**Error Handling:**
- Gracefully handle API failures (500 errors, rate limits)
- Log errors to separate Slack channel or Neo4j
- Don't block workflow execution on non-critical failures

**Performance:**
- Use pagination for large datasets
- Parallelize independent operations
- Cache data if queried multiple times

### Documentation Requirements

**Workflow JSON:**
- Include `notes` field on each node explaining purpose
- Document credential placeholders
- List scope variable meanings

**Principle Document:**
- Must exist before workflow deployment
- Link to workflow in "Associated Workflows" section
- Keep updated as workflows evolve

## Testing and Validation

### Unit Testing (Per Workflow)

**Test Cases:**
1. **No Violations**: Execute with compliant data, expect no alerts
2. **Single Violation**: Test alert formatting and routing
3. **Multiple Violations**: Test grouping and aggregation logic
4. **Edge Cases**: Missing fields, null values, empty results
5. **Threshold Boundaries**: Test behavior at exact threshold values

**Tools:**
- n8n manual execution
- ProductBoard API test data (or staging environment)
- Test Slack channels (avoid production channels during testing)

### Integration Testing

**Test Scenarios:**
1. **End-to-End**: Trigger → API → Validation → Alert → Neo4j
2. **Credential Scoping**: Verify manager-specific credentials only access authorized data
3. **Multi-Instance**: Run multiple scoped instances, ensure no cross-talk
4. **Schedule Reliability**: Verify workflows trigger on schedule

### Production Validation

**After Deployment:**
1. Monitor first 3 executions closely
2. Manually verify a sample of violations (spot-check 10 random alerts)
3. Query Neo4j for logged violations
4. Confirm teams are receiving and acting on alerts

**Metrics to Track:**
- Execution success rate (target: 99%+)
- Alert false positive rate (target: <5%)
- Team response rate (target: >80% within 48 hours)
- Compliance improvement (track via Neo4j)

## Code Review Process

### Who Reviews

**Required Reviewers:**
- **Technical Lead** or **Project Owner**: Final approval
- **One Prior Automation Expert**: Denis Desiatov OR Andrew Petrov

**Optional Reviewers:**
- Platform/DevOps team (for infrastructure concerns)
- Neo4j ontology team (for label mapping)

### Review Checklist

**Principle Document Review:**
- [ ] Rule is clear and measurable
- [ ] Rationale explains business value
- [ ] Scope is well-defined
- [ ] Success metrics are quantifiable
- [ ] Owner is assigned

**Workflow Review:**
- [ ] Follows standardized architecture pattern
- [ ] Scope variables are parameterized
- [ ] Credentials are placeholders (not hardcoded)
- [ ] Validation logic is correct (no bugs)
- [ ] Alerts are actionable (not noise)
- [ ] Neo4j labels match canonical ontology
- [ ] Node notes are clear and helpful
- [ ] Error handling is implemented

**Testing Review:**
- [ ] Test plan covers all acceptance criteria
- [ ] Test results documented in Jira
- [ ] False positive rate is acceptable
- [ ] Performance is acceptable (<5 min execution)

### Approval Process

1. **Submit for review**: Add watchers to Jira ticket
2. **Reviewers provide feedback**: Comments in Jira or inline in code
3. **Address feedback**: Update workflow/documentation
4. **Re-submit if needed**
5. **Final approval**: Technical lead or project owner marks approved
6. **Deploy to production**

**Timeline:** 2-3 business days for review turnaround

## Contact and Support

### Key Contributors

**Prior ProductBoard Automation Experts:**

- **Denis Desiatov**
  - **Role**: Senior Automation Developer
  - **Expertise**: N8N workflows, ProductBoard API, alert patterns
  - **Created**: 15+ ProductBoard automation workflows (2023-2024)
  - **Contact**: Add as Jira watcher, mention in Slack for quick questions

- **Andrew Petrov**
  - **Role**: Data Integration Specialist
  - **Expertise**: Data synchronization, API integrations (VSD-432, VSD-433)
  - **Created**: ProductBoard-Jira sync workflows, data consistency checks
  - **Contact**: Add as Jira watcher, best for integration architecture questions

**Process Automation Team:**
  - **Role**: Platform maintainers, n8n instance administrators
  - **Expertise**: Infrastructure, monitoring, best practices
  - **Contact**: For n8n instance access, credential management, or platform issues

**Neo4j Ontology Team:**
  - **Role**: Canonical data model stewards
  - **Expertise**: Graph database schema, label definitions
  - **Contact**: For label mapping questions, see [neo4j-ontology project](../neo4j-ontology/)

### Communication Channels

**For Questions:**
1. **Jira Comments**: Best for workflow-specific questions (add watchers)
2. **Slack**: For quick clarifications (mention Denis or Andrew)
3. **Confluence**: For architecture discussions (if applicable)

**For Issues:**
1. **Create Jira Bug**: Label `bug`, assign to workflow owner
2. **Urgent Issues**: Mention in Slack + Jira

**For Proposals:**
1. **Create Jira Story**: Use template "Propose New Governance Principle"
2. **Add Watchers**: Denis, Andrew, Process Automation Team, Project Owner

### Getting Help

**Common Scenarios:**

**Scenario: I want to propose a new principle, but not sure if it's feasible**
→ Create Jira issue with label `proposal-draft`, add Denis and Andrew as watchers, ask for feasibility feedback

**Scenario: My workflow is failing with 401 errors**
→ Check credentials in n8n, verify API key hasn't expired, contact Process Automation Team if persists

**Scenario: I'm getting false positives in alerts**
→ Review validation logic in Code node, check scope filters, ask Denis for pattern review

**Scenario: I need help with Cypher queries for Neo4j logging**
→ Check [neo4j-ontology project](../neo4j-ontology/) for examples, contact Neo4j Ontology Team for label questions

## Contributor Recognition

We value all contributions! Contributors are recognized through:

### 1. Documentation Credits

- Added to principle document as **"Contributors"** section
- Listed in workflow JSON metadata as `author` or `contributors`
- Mentioned in project README acknowledgments

### 2. Jira Attribution

- Jira tickets show reporter and assignee
- Major contributions tagged with `major-contribution` label
- Epic-level contributions acknowledged in Epic description

### 3. Team Shoutouts

- Monthly project updates highlight key contributors
- Shared in team channels (Slack, Confluence)
- Presented in quarterly governance reviews

### Hall of Fame

**Top Contributors (All Time):**

1. **Denis Desiatov**: 15+ workflows created, mentorship to 5+ developers
2. **Andrew Petrov**: Data sync pioneer, foundational integration patterns
3. **Process Automation Team**: Platform infrastructure and support

**Want to be on this list?** Start contributing! 🚀

## Additional Resources

- **N8N Workflow Templates Guide**: [docs/n8n-workflow-templates.md](docs/n8n-workflow-templates.md)
- **Manager Scoping Guide**: [docs/manager-scoping-guide.md](docs/manager-scoping-guide.md)
- **Principles Repository**: [principles/README.md](principles/README.md)
- **Workflow Deployment Guide**: [workflows/README.md](workflows/README.md)
- **N8N ProjectId Bug Report**: [n8n-mcp-bug-report.md](n8n-mcp-bug-report.md)

## License and Usage

This project is internal to the organization. All workflows, principles, and documentation are proprietary. Contributors agree that their contributions become part of the organization's intellectual property.

---

**Questions or Suggestions?**

Open a Jira issue with label `contribution-question` or reach out to the team via Slack!

**Last Updated**: 2026-01-18
**Maintainer**: ProductBoard Governance Project Team
