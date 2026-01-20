# Jira Project Setup Guide

## Overview

This guide provides step-by-step instructions for creating the ProductBoard Governance Jira project and all required tickets for workflow testing.

## Step 1: Create Jira Project

### Project Details

- **Project Name**: ProductBoard Governance
- **Project Key**: `PBGOV`
- **Project Type**: Team-managed or Company-managed (recommended: Team-managed for flexibility)
- **Project Template**: Kanban or Scrum (recommended: Kanban)
- **Project Lead**: CEO/Executive or designated project owner

### Creation Steps

1. Go to your Jira instance (e.g., https://xsolla.atlassian.net)
2. Click **"Create project"** (top right or Projects menu)
3. Select project template: **Kanban** or **Scrum**
4. Configure:
   - Name: `ProductBoard Governance`
   - Key: `PBGOV` (auto-generated, verify it matches)
   - Access: Select appropriate team access (e.g., all developers + product managers)
5. Click **"Create"**

### Project Configuration

After creation, configure:

**Board Columns** (if Kanban):
- To Do
- In Progress
- Testing
- Done

**Issue Types**:
- Epic
- Story
- Task
- Bug

**Watchers** (Add as default watchers):
- Denis Desiatov
- Andrew Petrov
- Process Automation Team members

## Step 2: Create Epic

### Epic Details

- **Project**: PBGOV
- **Issue Type**: Epic
- **Epic Name**: Timeframe Management Initiative Launch
- **Summary**: Timeframe Management Initiative Launch
- **Key**: `PBGOV-1` (auto-assigned)

### Epic Description

```markdown
## Initiative Overview

Launch the Timeframe Management Quality initiative with 5 automated governance workflows.

**Goal**: Ensure all ProductBoard features have accurate, realistic timeframes that respect dependencies and team capacity.

## Principles

This Epic implements 5 governance principles:

1. **Rule 01**: All Features Must Have Timeframes
2. **Rule 02**: Past Timeframes Require Action
3. **Rule 03**: Blocking Dependencies Must Precede Blocked Items
4. **Rule 04**: Timeframe Granularity Matches Distance
5. **Rule 05**: No Owner/Team Overload in Same Timeframe

## Workflows

Each principle is enforced through an n8n workflow:

- TIMEFRAME-01-MissingTimeframes
- TIMEFRAME-02-StaleTimeframes
- TIMEFRAME-03-DependencyConflicts
- TIMEFRAME-04-GranularityValidation
- TIMEFRAME-05-CapacityCheck

## Success Metrics

- <5% features missing timeframes
- <2% features with stale past timeframes
- 0 unresolved dependency conflicts >7 days old
- >90% features follow granularity rules
- <10% owners/teams exceed capacity limits

## Documentation

- Principles: /principles/timeframe-management/
- Workflows: /workflows/
- Deployment Guide: /workflows/README.md

## Timeline

- **Phase 1**: Documentation and workflow generation (Week 1)
- **Phase 2**: Workflow deployment and testing (Week 2)
- **Phase 3**: Monitoring and tuning (Weeks 3-4)
```

### Epic Fields

- **Status**: To Do
- **Priority**: High
- **Labels**: `productboard-governance`, `timeframe-management`, `automation`
- **Assignee**: Project Owner or Technical Lead
- **Due Date**: 2 weeks from creation

### Epic Watchers

Add these watchers to the Epic:
- Denis Desiatov
- Andrew Petrov
- Process Automation Team
- All relevant managers (VPs, Directors)

## Step 3: Create Workflow Testing Tickets

Create 5 Task tickets, one for each workflow. All tickets should be linked to Epic PBGOV-1.

### Ticket 1: TIMEFRAME-01-MissingTimeframes

**Issue Type**: Task

**Summary**: Test and Launch TIMEFRAME-01-MissingTimeframes

**Description**:
```markdown
## Workflow Purpose

Detects features without timeframes (missing startDate or endDate) in non-archived statuses.

## Workflow Details

- **File**: `/workflows/TIMEFRAME-01-MissingTimeframes.json`
- **Principle**: [Rule 01 - Timeframe Required](/principles/timeframe-management/rule-01-timeframe-required.md)
- **Trigger**: Daily at 9:00 AM
- **Actions**:
  - Slack alerts to feature owners
  - Escalation to manager if >5 features per owner
  - Neo4j logging for pattern analysis

## Deployment Checklist

- [ ] Import workflow JSON to n8n (https://n8n.xsolla.com)
- [ ] **Manually move workflow to "Productivity" project** (ID: tWoo5bWDTIwfdvTX)
- [ ] Configure scope variables in "Set Scope Variables" node
- [ ] Bind ProductBoard API credentials (manager-specific)
- [ ] Bind Slack OAuth2 credentials
- [ ] Bind Neo4j credentials
- [ ] Update Neo4j host in "Log Violation to Neo4j" node
- [ ] Test manual execution (no errors)
- [ ] Verify Slack alerts received and formatted correctly
- [ ] Verify Neo4j logging (query violations table)
- [ ] Create scoped instances (CEO, VP, Manager)
- [ ] Activate workflow and monitor first 3 executions

## Acceptance Criteria

1. Workflow executes without errors in n8n
2. Slack alerts are sent to configured channel
3. Alert formatting is clear and actionable
4. Neo4j violations logged with correct canonical labels
5. No false positives detected (spot-check 10 random alerts)
6. Scoped instances only access authorized data (credential isolation)
7. Workflow runs on schedule (daily at 9:00 AM)

## Test Results

_Add test results here after execution_

## Success Metrics (Post-Deployment)

- Baseline: X% features missing timeframes (measure before deployment)
- Target: <5% features missing timeframes within 2 weeks
- Track weekly in Neo4j queries

## Links

- Workflow JSON: /workflows/TIMEFRAME-01-MissingTimeframes.json
- Deployment Guide: /workflows/README.md
- Principle Doc: /principles/timeframe-management/rule-01-timeframe-required.md
```

**Fields**:
- **Epic Link**: PBGOV-1
- **Priority**: High
- **Labels**: `workflow-testing`, `timeframe-management`, `phase-2`
- **Assignee**: Workflow developer or tester
- **Watchers**: Denis Desiatov, Andrew Petrov, Process Automation Team
- **Attachments**: Link to workflow JSON file

---

### Ticket 2: TIMEFRAME-02-StaleTimeframes

**Issue Type**: Task

**Summary**: Test and Launch TIMEFRAME-02-StaleTimeframes

**Description**:
```markdown
## Workflow Purpose

Identifies features with past end dates not in "Done" status. Routes by staleness: recent (<30 days) vs very stale (>30 days).

## Workflow Details

- **File**: `/workflows/TIMEFRAME-02-StaleTimeframes.json`
- **Principle**: [Rule 02 - Past Timeframes](/principles/timeframe-management/rule-02-past-timeframes.md)
- **Trigger**: Daily at 10:00 AM
- **Actions**:
  - Alert owners to update recently stale features
  - Recommend archiving very stale features (>30 days)
  - Optional auto-archive (configurable)
  - Neo4j logging

## Deployment Checklist

- [ ] Import workflow JSON to n8n
- [ ] **Manually move to "Productivity" project** (ID: tWoo5bWDTIwfdvTX)
- [ ] Configure scope variables (product, team, stale_days threshold)
- [ ] Bind ProductBoard, Slack, Neo4j credentials
- [ ] Test manual execution
- [ ] Verify alert formatting for recent vs very stale
- [ ] Verify auto-archive logic (if enabled)
- [ ] Verify Neo4j logging
- [ ] Create scoped instances
- [ ] Activate and monitor

## Acceptance Criteria

1. Workflow executes without errors
2. Different alerts for recent vs very stale features
3. Auto-archive logic works if enabled (test with single feature)
4. Neo4j violations logged correctly
5. No false positives (verify features actually have past dates)
6. Scoped instances work correctly

## Test Results

_Add test results here_

## Success Metrics

- Baseline: X% features with stale past timeframes
- Target: <2% features with stale past timeframes within 2 weeks

## Links

- Workflow JSON: /workflows/TIMEFRAME-02-StaleTimeframes.json
- Principle Doc: /principles/timeframe-management/rule-02-past-timeframes.md
```

**Fields**:
- **Epic Link**: PBGOV-1
- **Priority**: High
- **Labels**: `workflow-testing`, `timeframe-management`, `phase-2`
- **Assignee**: Workflow developer or tester
- **Watchers**: Denis Desiatov, Andrew Petrov, Process Automation Team

---

### Ticket 3: TIMEFRAME-03-DependencyConflicts

**Issue Type**: Task

**Summary**: Test and Launch TIMEFRAME-03-DependencyConflicts

**Description**:
```markdown
## Workflow Purpose

Detects dependency conflicts where blocking features end after blocked features start. Routes by severity: minor (<7 days) vs critical (>7 days with Jira escalation).

## Workflow Details

- **File**: `/workflows/TIMEFRAME-03-DependencyConflicts.json`
- **Principle**: [Rule 03 - Blocking Dependencies](/principles/timeframe-management/rule-03-blocking-dependencies.md)
- **Trigger**: Daily at 11:00 AM
- **Actions**:
  - Slack alerts to owners of both features (blocked and blocking)
  - Create Jira issues for unresolved conflicts >7 days (optional)
  - Neo4j logging with severity

## Deployment Checklist

- [ ] Import workflow JSON to n8n
- [ ] **Manually move to "Productivity" project**
- [ ] Configure scope variables (conflict_age_threshold, jira_project)
- [ ] Bind ProductBoard, Slack, Jira, Neo4j credentials
- [ ] Test manual execution with features that have dependencies
- [ ] Verify conflict detection logic (blocking feature ends after blocked feature starts)
- [ ] Verify Slack alerts to both owners
- [ ] Test Jira issue creation (if enabled)
- [ ] Verify Neo4j logging with severity labels
- [ ] Create scoped instances
- [ ] Activate and monitor

## Acceptance Criteria

1. Workflow executes without errors
2. Dependency conflicts correctly detected
3. Alerts sent to owners of both features
4. Jira issues created for old conflicts if enabled
5. Neo4j logging includes severity (minor/critical)
6. No false positives (verify conflicts manually in ProductBoard)

## Test Results

_Add test results here_

## Success Metrics

- Baseline: X unresolved dependency conflicts
- Target: 0 unresolved dependency conflicts >7 days old

## Links

- Workflow JSON: /workflows/TIMEFRAME-03-DependencyConflicts.json
- Principle Doc: /principles/timeframe-management/rule-03-blocking-dependencies.md
```

**Fields**:
- **Epic Link**: PBGOV-1
- **Priority**: High
- **Labels**: `workflow-testing`, `timeframe-management`, `phase-2`, `jira-integration`
- **Assignee**: Workflow developer or tester
- **Watchers**: Denis Desiatov, Andrew Petrov, Process Automation Team

---

### Ticket 4: TIMEFRAME-04-GranularityValidation

**Issue Type**: Task

**Summary**: Test and Launch TIMEFRAME-04-GranularityValidation

**Description**:
```markdown
## Workflow Purpose

Validates that timeframe granularity matches distance from today. Rules: <1 quarter = day, <6 months = month, >6 months = quarter/year.

## Workflow Details

- **File**: `/workflows/TIMEFRAME-04-GranularityValidation.json`
- **Principle**: [Rule 04 - Granularity Distance](/principles/timeframe-management/rule-04-granularity-distance.md)
- **Trigger**: Weekly on Mondays at 9:00 AM
- **Actions**:
  - Alert owners about granularity mismatches
  - Weekly manager report with team summary
  - Neo4j logging

## Deployment Checklist

- [ ] Import workflow JSON to n8n
- [ ] **Manually move to "Productivity" project**
- [ ] Configure scope variables
- [ ] Bind ProductBoard, Slack, Neo4j credentials
- [ ] Test manual execution
- [ ] Verify granularity validation logic (<90 days, <180 days, >180 days)
- [ ] Verify owner alerts show expected vs current granularity
- [ ] Verify weekly manager report
- [ ] Verify Neo4j logging
- [ ] Create scoped instances
- [ ] Activate and monitor

## Acceptance Criteria

1. Workflow executes without errors
2. Granularity rules correctly applied (test with sample features)
3. Owner alerts show clear recommendations
4. Manager report includes team-level summary
5. Neo4j violations logged correctly
6. No false positives

## Test Results

_Add test results here_

## Success Metrics

- Baseline: X% features violate granularity rules
- Target: >90% features follow granularity rules

## Links

- Workflow JSON: /workflows/TIMEFRAME-04-GranularityValidation.json
- Principle Doc: /principles/timeframe-management/rule-04-granularity-distance.md
```

**Fields**:
- **Epic Link**: PBGOV-1
- **Priority**: Medium
- **Labels**: `workflow-testing`, `timeframe-management`, `phase-2`
- **Assignee**: Workflow developer or tester
- **Watchers**: Denis Desiatov, Andrew Petrov, Process Automation Team

---

### Ticket 5: TIMEFRAME-05-CapacityCheck

**Issue Type**: Task

**Summary**: Test and Launch TIMEFRAME-05-CapacityCheck

**Description**:
```markdown
## Workflow Purpose

Detects owner and team capacity overload. Rules: >5 features per owner per month, >15 features per team per month (day granularity only).

## Workflow Details

- **File**: `/workflows/TIMEFRAME-05-CapacityCheck.json`
- **Principle**: [Rule 05 - Capacity Limits](/principles/timeframe-management/rule-05-capacity-limits.md)
- **Trigger**: Daily at 2:00 PM
- **Actions**:
  - Alert owners about capacity overload
  - Escalate team-level overloads to managers
  - Generate capacity heatmap for planning
  - Neo4j logging by owner and team

## Deployment Checklist

- [ ] Import workflow JSON to n8n
- [ ] **Manually move to "Productivity" project**
- [ ] Configure scope variables (owner_capacity_threshold, team_capacity_threshold)
- [ ] Bind ProductBoard, Slack, Neo4j credentials
- [ ] Test manual execution
- [ ] Verify capacity calculation (group by owner+month and team+month)
- [ ] Verify owner overload alerts
- [ ] Verify team escalation alerts
- [ ] Verify manager heatmap report
- [ ] Verify Neo4j logging
- [ ] Create scoped instances
- [ ] Activate and monitor

## Acceptance Criteria

1. Workflow executes without errors
2. Capacity calculation correctly groups by month
3. Only day-granularity features counted (month/quarter excluded)
4. Owner and team alerts separately routed
5. Manager heatmap shows trend data
6. Neo4j violations logged by entity type (owner/team)
7. No false positives

## Test Results

_Add test results here_

## Success Metrics

- Baseline: X% owners/teams exceed capacity limits
- Target: <10% owners/teams exceed capacity limits

## Links

- Workflow JSON: /workflows/TIMEFRAME-05-CapacityCheck.json
- Principle Doc: /principles/timeframe-management/rule-05-capacity-limits.md
```

**Fields**:
- **Epic Link**: PBGOV-1
- **Priority**: Medium
- **Labels**: `workflow-testing`, `timeframe-management`, `phase-2`, `capacity-planning`
- **Assignee**: Workflow developer or tester
- **Watchers**: Denis Desiatov, Andrew Petrov, Process Automation Team

---

## Step 4: Organize Tickets

After creating all tickets:

1. **Link to Epic**: Ensure all 5 tickets are linked to Epic PBGOV-1
2. **Order on Board**: Arrange in order (PBGOV-2, PBGOV-3, PBGOV-4, PBGOV-5, PBGOV-6)
3. **Assign Owners**: Assign each ticket to appropriate developer/tester
4. **Set Sprint** (if Scrum): Add to current sprint or create "Phase 2: Deployment" sprint

## Step 5: Configure Automation (Optional)

If your Jira instance supports automation rules:

**Rule 1: Auto-watch for Automation Team**
- Trigger: Issue created in PBGOV project
- Action: Add Denis Desiatov, Andrew Petrov, Process Automation Team as watchers

**Rule 2: Epic Progress Tracking**
- Trigger: Issue transitioned to "Done"
- Condition: Issue is linked to Epic PBGOV-1
- Action: Update Epic status field with completion percentage

## Step 6: Create Dashboard (Optional)

Create a Jira dashboard to track progress:

**Dashboard Name**: ProductBoard Governance Progress

**Gadgets**:
1. **Epic Progress** (shows PBGOV-1 completion)
2. **Issues in Progress** (filter: project = PBGOV AND status = "In Progress")
3. **Recently Completed** (filter: project = PBGOV AND status = Done AND updated <= -7d)
4. **Pie Chart** (by status: To Do, In Progress, Testing, Done)

## Verification

After setup, verify:
- [ ] Project PBGOV created and accessible to team
- [ ] Epic PBGOV-1 created with full description
- [ ] All 5 workflow tickets created (PBGOV-2 through PBGOV-6)
- [ ] All tickets linked to Epic PBGOV-1
- [ ] Watchers added: Denis Desiatov, Andrew Petrov, Process Automation Team
- [ ] Labels applied consistently
- [ ] Workflow JSON files linked or attached

## Next Steps

Once Jira setup is complete:

1. **Communicate to Team**: Share PBGOV project link in Slack/email
2. **Assign Tickets**: Delegate workflow testing to team members
3. **Begin Deployment**: Follow deployment guide in [/workflows/README.md](/workflows/README.md)
4. **Update Tickets**: Log test results and deployment progress in each ticket

---

**Questions or Issues?**

Contact project owner or check CONTRIBUTING.md for collaboration guidelines.

**Last Updated**: 2026-01-18
