# Manager Scoping Guide

**Purpose**: Guide for managers to understand, request, and use scoped workflow instances for their teams.

**Audience**: Product managers, engineering managers, executives

---

## Table of Contents

1. [What is Workflow Scoping?](#what-is-workflow-scoping)
2. [How Scoping Works](#how-scoping-works)
3. [Benefits for Managers](#benefits-for-managers)
4. [Requesting a Scoped Workflow](#requesting-a-scoped-workflow)
5. [Understanding Your Alerts](#understanding-your-alerts)
6. [Acting on Violations](#acting-on-violations)
7. [Customizing Your Workflow](#customizing-your-workflow)
8. [FAQ](#faq)

---

## What is Workflow Scoping?

**Scoped workflows** are automated ProductBoard governance checks that run with **your credentials** and **your scope** (your products, teams, or reports).

### The Concept

Instead of one global workflow that alerts everyone, each manager gets their own workflow instance that:
- Uses **your ProductBoard credentials** (sees only what you can see)
- Filters to **your scope** (your product, team, or direct reports)
- Sends **alerts to you** (and your team members)
- Runs **independently** of other managers' workflows

### Example

**Global Workflow (Old Way):**
- Runs once
- Checks all features across all products
- Sends 100 alerts to generic channel
- Hard to know which are your responsibility

**Scoped Workflows (New Way):**
- CEO Instance: All products, weekly rollup
- VP Product A Instance: Product A only, daily alerts to Product A Slack channel
- Manager Team X Instance: Team X only, daily alerts to team channel + DMs

---

## How Scoping Works

### Workflow Template

Each governance principle has a **workflow template** (e.g., "Check for Missing Timeframes"). The template contains the logic but no credentials or scope.

### Scoped Instance

When you request a scoped workflow, the platform team:
1. **Duplicates the template**
2. **Binds your credentials** (ProductBoard API key, Jira token)
3. **Configures scope filters** (your product, team, or owners)
4. **Sets alert targets** (your Slack channel, email)
5. **Activates the workflow**

Now the workflow runs on schedule (daily/weekly) and only checks **your data**.

### Credential Isolation

**Important**: Each scoped instance uses **your credentials**, which means:
- ✅ You only see data you have access to (respects ProductBoard permissions)
- ✅ Actions taken appear as you (audit trail)
- ✅ If you leave the company, your workflow can be deactivated
- ❌ You cannot see other managers' data (unless you have permission in ProductBoard)

---

## Benefits for Managers

### 1. Focused Alerts

Only receive alerts relevant to your team:
- **No noise**: Only your products/teams
- **Actionable**: You have authority to fix violations
- **Context**: Alerts include your team's specific data

### 2. Data Privacy

Your data stays private:
- **Your credentials**: Only access what you're authorized to see
- **Isolated**: Cannot see other teams' violations (unless exec)
- **Secure**: Credentials managed by platform team

### 3. Customization

Tune the workflow to your needs:
- **Alert frequency**: Daily, weekly, or on-demand
- **Thresholds**: Adjust sensitivity (e.g., alert at 7 features instead of 5)
- **Channels**: Direct to team Slack channel or DMs
- **Escalation**: Define who gets notified for critical issues

### 4. Team Accountability

Empower your team:
- **Transparency**: Everyone sees the same data
- **Ownership**: Team members get direct alerts
- **Coaching**: Use violations as learning opportunities
- **Metrics**: Track compliance trends over time

---

## Requesting a Scoped Workflow

### Step 1: Identify the Principle

Review available principles:
- [Timeframe Management Initiative](/principles/timeframe-management/README.md)
  - Rule 1: Missing timeframes
  - Rule 2: Past timeframes
  - Rule 3: Dependency conflicts
  - Rule 4: Granularity validation
  - Rule 5: Capacity limits
- [Data Quality Initiative](/principles/data-quality/README.md) (coming soon)
- [Workflow Governance Initiative](/principles/workflow-governance/README.md) (coming soon)

### Step 2: Define Your Scope

Decide what data to check:

**Option 1: Product Scope**
- All features in Product A
- Example: VP of Product A

**Option 2: Team Scope**
- All features owned by Team X
- Example: Engineering Manager of Team X

**Option 3: Owner Scope**
- All features owned by specific individuals
- Example: Director overseeing 3 direct reports

**Option 4: Combination**
- Product A + Team X (intersection)
- Example: Frontend team working on Product A

### Step 3: Define Alert Preferences

Specify notification settings:

**Alert Target:**
- Slack channel (e.g., `#team-x-alerts`)
- Direct messages to owners
- Email (fallback)

**Alert Frequency:**
- Daily (recommended for active principles)
- Weekly (for less critical checks)
- On-demand (manual triggers only)

**Escalation:**
- Who gets notified for critical violations?
- Manager, skip-level, both?

### Step 4: Submit Request

**To**: Platform/DevOps Team or Product Operations

**Include:**
- **Principle**: Which rule(s) you want enforced
- **Scope**: Product, team, or owner filters
- **Credentials**: Provide ProductBoard API key, Jira token (if needed)
- **Alerts**: Slack channel, frequency, escalation preferences
- **Customization**: Any threshold adjustments

**Example Request:**
```
Subject: Request Scoped Workflow: TIMEFRAME-01 for Team X

Hi Platform Team,

I'd like to request a scoped workflow instance for:

- Principle: Rule 1 - Missing Timeframes
- Scope: Team X (team_id=123)
- Credentials:
  - ProductBoard API Key: [provided separately via 1Password]
  - Jira Token: [provided separately]
- Alerts:
  - Slack channel: #team-x-roadmap
  - Frequency: Daily at 9 AM PST
  - Escalation: DM me if any owner has >5 violations
- Customization: None (use default threshold of 5)

Thank you!
[Manager Name]
```

### Step 5: Testing & Activation

Platform team will:
1. Deploy your scoped instance
2. Run a test execution
3. Send a test alert to verify delivery
4. Activate on schedule
5. Notify you when live

---

## Understanding Your Alerts

### Alert Anatomy

**Slack Alert Example:**
```
🚨 Timeframe Missing: 7 Features Need Timeframes

Hi @john,

The following features are missing timeframes:

1. Improve checkout flow - Status: Planned for delivery - [Link]
2. Add payment options - Status: In progress - [Link]
3. ...

⏰ Action Required: Add timeframes to these features today.

[Quick Guide] [Snooze] [False Positive?]
```

**Components:**
- **Icon**: Severity (🚨 urgent, ⚠️ warning, 💡 info)
- **Title**: Violation type and count
- **Owner**: Who is responsible
- **Feature List**: Specific violations with links
- **Action**: What to do
- **Quick Links**: Documentation, actions

### Alert Types by Principle

**Rule 1 (Missing Timeframes):**
- Lists features without timeframes
- Groups by owner
- Escalates if >5 per owner

**Rule 2 (Past Timeframes):**
- Lists features with past end dates
- Shows days overdue
- Suggests actions (mark Done, update timeframe, archive)

**Rule 3 (Dependency Conflicts):**
- Shows blocking and blocked features
- Indicates days of overlap
- Includes link to both features
- Creates Jira issue if >7 days old

**Rule 4 (Granularity):**
- Lists features with wrong granularity
- Explains recommended granularity
- Educational tone (not urgent)

**Rule 5 (Capacity):**
- Shows overloaded months
- Lists all features in that month
- Suggests deferring or spreading work

### Alert Severity Levels

- **🔴 Critical**: Requires immediate action (risk to roadmap)
- **🟠 Urgent**: Needs attention within 24 hours
- **🟡 Warning**: Address within a week
- **🔵 Info**: FYI, no immediate action needed

---

## Acting on Violations

### General Response Flow

1. **Receive alert** in Slack
2. **Review violations** in ProductBoard (click links)
3. **Determine action** (fix, defer, delegate, or dispute)
4. **Update ProductBoard** (add timeframes, change status, etc.)
5. **Confirm resolution** (optional: reply in Slack thread)

### Principle-Specific Actions

#### Rule 1: Missing Timeframes

**Action:**
1. Open each feature in ProductBoard
2. Add realistic timeframe (start + end date)
3. Consider dependencies and team capacity
4. If uncertain, use quarter-level granularity

**Delegation:**
- Assign to feature owner to add timeframe
- Set deadline: Add timeframe within 3 business days

#### Rule 2: Past Timeframes

**Action (Feature Complete):**
1. Change status to "Done"
2. Add comment with actual completion date

**Action (Feature Delayed):**
1. Update timeframe to realistic future dates
2. Add comment explaining delay
3. Notify stakeholders if deadline missed

**Action (Feature Abandoned):**
1. Archive the feature
2. Add comment explaining why (reprioritized, obsolete, etc.)

#### Rule 3: Dependency Conflicts

**Action (Adjust Blocker):**
1. Open blocking feature
2. Move end date earlier (if possible)
3. Coordinate with blocking feature owner

**Action (Adjust Blocked):**
1. Open blocked feature
2. Move start date later (after blocker finishes)
3. Update any dependent features

**Action (Remove Dependency):**
1. If dependency not truly blocking, remove it
2. Add comment explaining why

#### Rule 4: Granularity

**Action (Near-term → Day):**
1. Update timeframe to day-level dates
2. Coordinate with team on sprint dates

**Action (Far-future → Quarter):**
1. Update timeframe to quarter-level dates
2. Remove false precision

#### Rule 5: Capacity

**Action (Defer Features):**
1. Review priorities for overloaded month
2. Move lower-priority features to later months
3. Update timeframes in ProductBoard

**Action (Request Help):**
1. Escalate to skip-level or leadership
2. Request additional capacity (hire, borrow, or reduce scope)

---

## Customizing Your Workflow

### Adjusting Thresholds

**Example**: Change Rule 1 threshold from 5 to 7 features before escalating.

**Request:**
```
Subject: Adjust Threshold for TIMEFRAME-01-TeamX

Hi Platform Team,

Please adjust my scoped workflow:
- Workflow: TIMEFRAME-01-TeamX
- Change: Increase owner threshold from 5 to 7 features
- Reason: Team has many small features, 5 is too sensitive

Thank you!
```

### Changing Alert Frequency

**Example**: Change from daily to weekly.

**Request:**
```
Subject: Change Alert Frequency for TIMEFRAME-04-TeamX

Hi Platform Team,

Please change alert frequency:
- Workflow: TIMEFRAME-04-TeamX (Granularity Validation)
- From: Daily
- To: Weekly (Mondays at 9 AM)
- Reason: Granularity violations are low urgency

Thank you!
```

### Adding Additional Scopes

**Example**: Add a second product to your scope.

**Request:**
```
Subject: Expand Scope for TIMEFRAME-01-VPA

Hi Platform Team,

Please expand my workflow scope:
- Workflow: TIMEFRAME-01-VPA
- Current Scope: Product A
- Add: Product B
- Reason: Now managing both products

Thank you!
```

### Pausing/Resuming

**Example**: Pause alerts during vacation.

**Request:**
```
Subject: Pause Workflow During PTO

Hi Platform Team,

Please pause my workflows:
- All workflows for Manager_TeamX
- From: Jan 20 - Feb 3
- Reason: PTO
- Resume: Feb 4 at normal schedule

Thank you!
```

---

## FAQ

### General Questions

**Q: Do I need a separate workflow for each principle?**
A: Yes, each principle (Rule 1, Rule 2, etc.) is a separate workflow. You can request all 5 timeframe rules or just a subset.

**Q: Can I see other teams' violations?**
A: Only if you have permission in ProductBoard. Scoped workflows use YOUR credentials, so data access respects ProductBoard permissions.

**Q: What if I manage multiple teams?**
A: You can request multiple scoped instances (one per team) or a single instance that covers all your teams.

**Q: Can I turn off a workflow if it's too noisy?**
A: Yes, request the platform team to deactivate it. Better: tune the threshold or frequency first.

### Technical Questions

**Q: How do I get a ProductBoard API key?**
A: ProductBoard Settings → Integrations → API → Create API Token. Share securely with platform team.

**Q: What permissions do my credentials need?**
A: Read access to features, components, products. Write access if using auto-correct workflows.

**Q: Can I run a workflow manually?**
A: Yes, ask platform team for webhook URL. Trigger with `curl` or Slack command.

**Q: How do I know if a workflow failed?**
A: Platform team monitors execution logs. Failed workflows trigger alerts to platform team.

### Workflow-Specific Questions

**Q: Rule 1 alerts on features in "Discovery" status. Can I exclude them?**
A: Yes, request scope customization to exclude "Discovery" status.

**Q: Rule 5 says I'm over capacity, but some features are small. How to account for this?**
A: Request threshold adjustment (e.g., 7 instead of 5) or use ProductBoard "effort" field (coming soon).

**Q: Rule 3 flagged a dependency conflict, but it's intentional (parallel work). What do I do?**
A: Remove the formal dependency in ProductBoard, use tags or comments instead.

**Q: Can I get a weekly rollup instead of daily alerts?**
A: Yes, request frequency change to weekly. Best for lower-urgency principles (Rule 4, Rule 5).

### Data & Privacy Questions

**Q: Where is violation data stored?**
A: Logged to Neo4j graph database for trend analysis. Access restricted to platform team and executives.

**Q: Can I see historical trends for my team?**
A: Yes, request access to team compliance dashboard (Neo4j-powered).

**Q: Who can see my Slack alerts?**
A: Only members of the Slack channel you specified. Private channels are supported.

**Q: What if I leave the company?**
A: Platform team deactivates your workflows and reassigns to your replacement.

---

## Best Practices

### For Individual Contributors

1. **Respond promptly**: Address violations within 1-2 days
2. **Add context**: Use ProductBoard comments to explain changes
3. **Proactive updates**: Update timeframes before alerts fire
4. **Ask questions**: Unclear why something is a violation? Ask your manager

### For Managers

1. **Review weekly trends**: Look for patterns (repeated violations, specific owners)
2. **Coaching opportunities**: Use violations as teaching moments, not punishment
3. **Tune thresholds**: Adjust based on team feedback and data
4. **Celebrate compliance**: Recognize teams with high compliance rates
5. **Escalate blockers**: If violations indicate systemic issues, escalate to leadership

### For Executives

1. **Monitor org-wide health**: Use CEO-scoped instances for high-level view
2. **Identify patterns**: Which teams consistently struggle? Why?
3. **Resource allocation**: Use capacity data to inform hiring decisions
4. **Process improvements**: If violations persist, improve processes (not just people)
5. **Balance governance with velocity**: Too many rules → slow teams down

---

## Getting Help

**Platform/DevOps Team:**
- Workflow setup, credential issues, customization requests
- Slack: `#platform-support`
- Email: platform@company.com

**Product Operations:**
- Principle questions, threshold recommendations, training
- Slack: `#product-ops`
- Email: product-ops@company.com

**Your Manager/Skip-Level:**
- Escalation for capacity issues, systemic problems, priority conflicts

**Documentation:**
- [Principles Repository](/principles/README.md)
- [N8N Workflow Templates Guide](/docs/n8n-workflow-templates.md)
- [ProductBoard API Docs](https://developer.productboard.com/)

---

## Changelog

- **2026-01-18**: Initial version
- **Future**: Track common questions, update FAQ, add troubleshooting section

---

**Feedback:**
Have suggestions for this guide? Submit feedback via [feedback form] or Slack `#product-ops`.

---

**Last Updated**: 2026-01-18
**Maintainer**: Product Operations Team
