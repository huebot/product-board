# N8N Workflow Deployment Guide

This directory contains complete n8n workflow JSON definitions for the ProductBoard Governance automation system.

## Workflows in This Directory

### Timeframe Management Initiative

1. **TIMEFRAME-01-MissingTimeframes.json**
   - **Purpose**: Detects features without timeframes (missing startDate or endDate)
   - **Trigger**: Daily at 9:00 AM
   - **Actions**: Slack alerts to owners, escalation if >5 features, Neo4j logging
   - **Principle**: [Rule 01 - Timeframe Required](../principles/timeframe-management/rule-01-timeframe-required.md)

2. **TIMEFRAME-02-StaleTimeframes.json**
   - **Purpose**: Identifies features with past end dates not in "Done" status
   - **Trigger**: Daily at 10:00 AM
   - **Actions**: Alert for recent stale (<30 days), archive recommendation for very stale (>30 days)
   - **Principle**: [Rule 02 - Past Timeframes](../principles/timeframe-management/rule-02-past-timeframes.md)

3. **TIMEFRAME-03-DependencyConflicts.json**
   - **Purpose**: Detects dependency conflicts where blocking features end after blocked features start
   - **Trigger**: Daily at 11:00 AM
   - **Actions**: Slack alerts (minor), Jira issue creation for unresolved conflicts >7 days (critical)
   - **Principle**: [Rule 03 - Blocking Dependencies](../principles/timeframe-management/rule-03-blocking-dependencies.md)

4. **TIMEFRAME-04-GranularityValidation.json**
   - **Purpose**: Validates timeframe granularity matches distance from today
   - **Trigger**: Weekly on Mondays at 9:00 AM
   - **Actions**: Owner alerts, weekly manager report with team summary
   - **Principle**: [Rule 04 - Granularity Distance](../principles/timeframe-management/rule-04-granularity-distance.md)

5. **TIMEFRAME-05-CapacityCheck.json**
   - **Purpose**: Detects owner and team capacity overload (>5 features per owner, >15 per team per month)
   - **Trigger**: Daily at 2:00 PM
   - **Actions**: Owner alerts, team escalation, capacity heatmap for managers
   - **Principle**: [Rule 05 - Capacity Limits](../principles/timeframe-management/rule-05-capacity-limits.md)

## Deployment Instructions

### Prerequisites

1. **N8N Instance**: Access to https://n8n.xsolla.com with workflow creation permissions
2. **Credentials**: Configure the following in n8n before importing workflows:
   - **ProductBoard API Key** (HTTP Header Auth): `Authorization: Bearer YOUR_KEY`
   - **Slack OAuth2 Token**: Bot token with `chat:write` scope
   - **Jira Basic Auth**: Email + API token from https://id.atlassian.com/manage/api-tokens
   - **Neo4j Basic Auth**: Username + password for Neo4j instance

### Step 1: Import Workflow JSON

**Method A: Manual Import (Recommended)**

1. Open n8n UI at https://n8n.xsolla.com
2. Click **"+ Create new workflow"** (or "Import" if available)
3. Copy the entire contents of one of the JSON files (e.g., `TIMEFRAME-01-MissingTimeframes.json`)
4. In n8n, click the **"..." menu** → **"Import from File"** or paste directly into JSON editor
5. Click **"Import"**
6. Workflow will be created in your **personal space** (due to n8n API limitation - see bug report in [../n8n-mcp-bug-report.md](../n8n-mcp-bug-report.md))

**IMPORTANT: N8N ProjectId Bug Workaround**

Due to a known bug (documented in `n8n-mcp-bug-report.md`), workflows created via API/import are placed in the personal space instead of the specified project. **Manual workaround required:**

1. After importing, **manually move the workflow** to the **"Productivity" project** (ID: `tWoo5bWDTIwfdvTX`) via the n8n UI
2. Steps to move:
   - Click on the workflow name at the top
   - Look for "Move to project" or similar option
   - Select "Productivity" project
   - Save

### Step 2: Configure Scope Variables

Each workflow has a **"Set Scope Variables"** node with placeholders. Update these values:

**Example Configuration for CEO Instance (All Products, All Teams):**
```json
{
  "product_filter": "",          // Empty = all products
  "team_filter": "",              // Empty = all teams
  "owner_filter": "",             // Empty = all owners
  "slack_channel": "#exec-roadmap-alerts",
  "jira_project": "PBGOV"
}
```

**Example Configuration for Manager Instance (Single Team):**
```json
{
  "product_filter": "",           // Empty = all products in scope
  "team_filter": "TEAM_ID_123",   // Specific team ID
  "owner_filter": "",             // Empty = all owners in team
  "slack_channel": "#team-x-alerts",
  "jira_project": "PBGOV"
}
```

**Finding ProductBoard IDs:**
- **Product ID**: Use ProductBoard MCP `pb_product_list` or check URL in ProductBoard UI
- **Team ID**: Use ProductBoard MCP `pb_component_list` (teams are often components)
- **Owner Email**: Use exact email address from ProductBoard

### Step 3: Bind Credentials

Each workflow has placeholder credential IDs. Replace with your actual credentials:

**Nodes requiring credentials:**
1. **"Get Features from ProductBoard"** (HTTP Request node)
   - Credential Type: HTTP Header Auth
   - Replace: `PLACEHOLDER_PRODUCTBOARD_CREDENTIAL`
   - With: Your ProductBoard API key credential (e.g., `ProductBoard - CEO`, `ProductBoard - Manager X`)

2. **"Alert Owner" / "Send Manager Report"** (Slack nodes)
   - Credential Type: OAuth2 API (Slack)
   - Replace: `PLACEHOLDER_SLACK_CREDENTIAL`
   - With: Your Slack OAuth2 credential

3. **"Create Jira Issue"** (HTTP Request node, only in TIMEFRAME-03)
   - Credential Type: HTTP Basic Auth (Jira)
   - Replace: `PLACEHOLDER_JIRA_CREDENTIAL`
   - With: Your Jira API credential

4. **"Log Violation to Neo4j"** (HTTP Request node)
   - Credential Type: HTTP Basic Auth (Neo4j)
   - Replace: `PLACEHOLDER_NEO4J_CREDENTIAL`
   - With: Your Neo4j credential
   - **Also replace**: `PLACEHOLDER_NEO4J_HOST` in URL with your Neo4j host (e.g., `neo4j.company.com`)

**Credential Scoping Strategy:**

Create **one set of credentials per manager** for role-based data access:
- `ProductBoard - CEO` (full org access)
- `ProductBoard - VP_ProductA` (Product A access)
- `ProductBoard - Manager_TeamX` (Team X access)

This ensures each workflow instance only accesses data within the manager's permissions.

### Step 4: Test Workflow Execution

Before activating, manually test each workflow:

1. Click **"Test workflow"** or **"Execute"** button in n8n
2. Verify each node executes successfully (green checkmarks)
3. Inspect output at each node:
   - **"Get Features"**: Confirms data fetched from ProductBoard
   - **"Filter Violations"** / **"Detect Conflicts"**: Shows violations found
   - **"Alert Owner"**: Check Slack for test message (may need to comment out in dry run)
   - **"Log to Neo4j"**: Verify data logged correctly

**Troubleshooting Common Errors:**
- **401 Unauthorized**: Check API key credentials, ensure not expired
- **Empty Results**: Verify scope filters (product_id, team_id) are correct
- **Slack Send Fails**: Verify bot has `chat:write` permission and channel exists
- **Neo4j Fails**: Check Cypher syntax, ensure canonical labels match ontology

### Step 5: Create Scoped Instances

To deploy multiple instances of the same workflow for different managers/teams:

1. **Duplicate the workflow** in n8n UI:
   - Open the workflow
   - Click **"..." menu** → **"Duplicate"**
   - Rename to include scope: `TIMEFRAME-01-CEO`, `TIMEFRAME-01-VPA`, `TIMEFRAME-01-ManagerX`

2. **Update scope variables** in the **"Set Scope Variables"** node for each instance

3. **Bind appropriate credentials** (use manager-specific credentials)

4. **Test each instance** independently

**Recommended Instances:**
- **CEO Instance**: No filters, sees all violations across org
- **VP/Director Instances**: Filtered to their product(s) or division
- **Manager Instances**: Filtered to their specific team(s)

### Step 6: Activate Workflows

Once tested and verified:

1. Toggle workflow to **"Active"** state (switch at top right)
2. Verify trigger is enabled (Schedule Trigger node should show as active)
3. Monitor **Executions** tab in n8n for first few runs
4. Check Slack channels for alerts
5. Query Neo4j to confirm violations are being logged

**Monitoring First Week:**
- Review n8n execution logs daily
- Spot-check ProductBoard to verify violations are real (not false positives)
- Collect feedback from teams on alert usefulness
- Tune thresholds if needed (e.g., increase from 5 to 7 features)

### Step 7: Update Jira Tickets

As workflows are deployed and tested, update corresponding Jira tickets (see [Jira Tickets](#jira-tickets-for-testing) below):

1. Move ticket to "In Progress" when deployment starts
2. Add test results as comments
3. Attach screenshots of successful executions
4. Resolve ticket once workflow passes all acceptance criteria

## Workflow Architecture Overview

All workflows follow a standardized pattern:

```
Trigger (Schedule)
  ↓
Set Scope Variables (configurable filters and thresholds)
  ↓
HTTP Request to ProductBoard API (fetch features)
  ↓
Code Node (validation logic - detect violations)
  ↓
If/Switch Node (route by severity or type)
  ↓
Enforcement Actions (parallel execution):
  ├─ Slack Alert (notify owners)
  ├─ Jira Issue Creation (for critical violations)
  └─ Neo4j Logging (for pattern analysis)
```

**Key Design Principles:**
- **Parameterized**: Scope filters in Set Node for easy duplication
- **Idempotent**: Running multiple times doesn't create duplicate alerts
- **Graceful**: Handles missing data (no timeframes, unassigned owners)
- **Parallel Enforcement**: Multiple actions execute concurrently for speed

## Customization Guide

### Adjusting Alert Thresholds

**Owner Capacity (TIMEFRAME-05):**
```json
// In "Set Scope Variables" node:
"owner_capacity_threshold": 5  // Change from 5 to desired limit
```

**Dependency Conflict Age (TIMEFRAME-03):**
```json
"conflict_age_threshold_days": 7  // Change from 7 to desired days
```

### Changing Slack Channels

Update the `slack_channel` value in "Set Scope Variables":
```json
"slack_channel": "#your-channel-name"  // Must include #
```

For DMs to specific users, use their Slack user ID:
```json
"slack_channel": "@U12345ABCD"
```

### Adding Custom Fields

To include additional ProductBoard fields in alerts:

1. Modify the **"Filter Violations"** Code Node
2. Add field to the `json` object returned:
   ```javascript
   return violations.map(feature => ({
     json: {
       // ... existing fields
       custom_field: feature.json.customFields?.yourFieldName || 'N/A'
     }
   }));
   ```
3. Update Slack alert blocks to display the new field

### Disabling Auto-Actions

**Disable Jira Creation (TIMEFRAME-03):**
```json
// In "Set Scope Variables":
"create_jira_for_old_conflicts": false  // Set to false
```

**Disable Auto-Archive (TIMEFRAME-02):**
```json
"auto_archive_enabled": false  // Set to false
```

## Jira Tickets for Testing

Each workflow has a corresponding Jira ticket in the **PBGOV project** for testing and deployment tracking:

- **PBGOV-1**: Epic - Timeframe Management Initiative Launch
- **PBGOV-2**: Test and Launch TIMEFRAME-01-MissingTimeframes
- **PBGOV-3**: Test and Launch TIMEFRAME-02-StaleTimeframes
- **PBGOV-4**: Test and Launch TIMEFRAME-03-DependencyConflicts
- **PBGOV-5**: Test and Launch TIMEFRAME-04-GranularityValidation
- **PBGOV-6**: Test and Launch TIMEFRAME-05-CapacityCheck

**Ticket Acceptance Criteria:**
1. Workflow imported successfully into n8n
2. Manually moved to "Productivity" project (ID: tWoo5bWDTIwfdvTX)
3. Credentials bound and tested
4. Scope variables configured
5. Manual execution test passes (no errors)
6. Slack alerts received and formatted correctly
7. Neo4j logging verified with sample queries
8. Workflow activated and running on schedule

See Jira project for detailed test plans and results.

## Neo4j Ontology Integration

All workflows log violations to Neo4j using **canonical labels** from the [neo4j-ontology project](../../neo4j-ontology/):

**Canonical Labels Used:**
- `Violation` (parent label for all violations)
- `TimeframeViolation` (specific to timeframe-related violations)
- `DependencyConflict` (specific to dependency conflicts)
- `CapacityViolation` (specific to capacity overloads)

**Label Mapping Coordination:**
A task has been created at `/home/shurick/projects/neo4j-ontology/tasks/productboard-label-mapping.md` to define canonical labels for ProductBoard entities.

**Example Cypher Query (Violation Trend Analysis):**
```cypher
MATCH (v:Violation)
WHERE v.detected_at > datetime() - duration({days: 30})
RETURN v.rule, count(*) AS violation_count
ORDER BY violation_count DESC
```

## Maintenance and Updates

### Updating Workflow Logic

To update a workflow after it's deployed:

1. **Edit in n8n UI** (recommended for minor changes)
2. **Export updated JSON** and commit to this repository
3. **Document changes** in workflow notes and commit message
4. **Notify watchers** if logic changes affect alerting behavior

### Version Control

All workflow JSON files in this directory are **source of truth**. When making changes:

1. Update JSON file in this directory
2. Commit with descriptive message (e.g., "TIMEFRAME-01: Increase alert threshold to 7")
3. Re-import to n8n if needed
4. Update `versionId` in JSON metadata

### Monitoring Workflow Health

**Daily (First Week):**
- Check n8n **Executions** tab for errors
- Review Slack channels for alert quality
- Query Neo4j for violation trends

**Weekly (Ongoing):**
- Review success rate (target: 99%+)
- Analyze Neo4j data for patterns
- Collect team feedback
- Tune thresholds if alert fatigue detected

**Monthly:**
- Review compliance metrics (% features compliant)
- Update documentation based on lessons learned
- Propose new principles/workflows based on needs

## Resources

- **N8N Instance**: https://n8n.xsolla.com
- **N8N Documentation**: https://docs.n8n.io/
- **ProductBoard API**: https://developer.productboard.com/
- **N8N Workflow Templates Guide**: [../docs/n8n-workflow-templates.md](../docs/n8n-workflow-templates.md)
- **Manager Scoping Guide**: [../docs/manager-scoping-guide.md](../docs/manager-scoping-guide.md)
- **Bug Report (projectId Issue)**: [../n8n-mcp-bug-report.md](../n8n-mcp-bug-report.md)

## Support and Questions

For workflow-related questions or issues:

1. **Check Jira tickets** for known issues and solutions
2. **Review n8n execution logs** for error details
3. **Contact previous automation experts**:
   - Denis Desiatov (created 15+ ProductBoard workflows)
   - Andrew Petrov (data sync specialist)
   - Process Automation Team

## Contributing

To propose new workflows or improvements, see:
- [CONTRIBUTING.md](../CONTRIBUTING.md) for contribution guidelines
- [Principles README](../principles/README.md) for adding new governance rules

---

**Last Updated**: 2026-01-18
**Maintainer**: ProductBoard Governance Project Team
**N8N Instance**: https://n8n.xsolla.com
**Project ID**: tWoo5bWDTIwfdvTX (Productivity)
