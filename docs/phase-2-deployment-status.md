# Phase 2: Deployment Status Report

**Date**: 2026-01-20
**Status**: Ready for Manual Deployment
**N8N Instance**: https://n8n.xsolla.com ✅ Connected

## Summary

Phase 1 has been completed successfully with all 5 workflow JSON files generated. Phase 2 requires manual deployment due to n8n API limitations and the need for credential configuration.

### ✅ Phase 1 Complete

All deliverables from Phase 1 are ready:
- 5 complete n8n workflow JSON files (validated and ready for import)
- Comprehensive deployment documentation
- Jira project setup guide
- Neo4j ontology coordination task
- Contribution guidelines

### 🔄 Phase 2: Manual Deployment Required

Due to the following factors, workflows must be deployed manually:

1. **N8N API ProjectId Bug** (documented in `/n8n-mcp-bug-report.md`)
   - Workflows created via API are placed in personal space
   - Must be manually moved to "Productivity" project (ID: tWoo5bWDTIwfdvTX) via UI

2. **Credential Binding Requirements**
   - Each workflow requires 3-4 credentials:
     - ProductBoard API Key (HTTP Header Auth)
     - Slack OAuth2 Token
     - Neo4j Basic Auth
     - Jira Basic Auth (for TIMEFRAME-03 only)
   - Credentials must be created/bound in n8n UI manually

3. **Scope Configuration**
   - Each workflow instance needs specific scope variables configured
   - Different credentials for different manager hierarchies (CEO, VP, Manager)

## N8N Instance Health Check

**Status**: ✅ Healthy and Connected

**Details:**
- **URL**: https://n8n.xsolla.com
- **API Connected**: Yes
- **Version**: 2.34.7 (up to date)
- **Management Tools**: Enabled
- **Response Time**: 201ms

**Capabilities Verified:**
- Workflow creation/update enabled
- Workflow execution enabled
- Validation tools available

## Workflow Deployment Checklist

### Step 1: Prepare Credentials (Do Once)

Before importing workflows, create these credentials in n8n:

#### ProductBoard API Credentials

Create **one credential per manager** for proper data scoping:

1. Go to n8n → **Credentials** → **Add Credential**
2. Select **"Header Auth"** credential type
3. Configure:
   - **Name**: `ProductBoard - CEO` (or `ProductBoard - Manager X`)
   - **Header Name**: `Authorization`
   - **Header Value**: `Bearer YOUR_PRODUCTBOARD_API_KEY`
4. **Save**
5. Repeat for each manager (CEO, VPs, Managers)

**Where to get ProductBoard API keys:**
- ProductBoard Settings → Integrations → API
- Each manager should use their own API key

#### Slack OAuth2 Credentials

1. Create Slack App: https://api.slack.com/apps
2. Add Bot Token Scopes: `chat:write`, `channels:read`
3. Install to Workspace
4. Go to n8n → **Credentials** → **Add Credential** → **"Slack OAuth2 API"**
5. Configure:
   - **Name**: `Slack Bot Token`
   - **OAuth Token**: `xoxb-...` (from Slack App settings)
6. **Save**

#### Neo4j Basic Auth Credentials

1. Go to n8n → **Credentials** → **Add Credential** → **"HTTP Basic Auth"**
2. Configure:
   - **Name**: `Neo4j Basic Auth`
   - **User**: Neo4j username
   - **Password**: Neo4j password
3. **Save**

**Note:** You'll also need the Neo4j host URL (to replace `PLACEHOLDER_NEO4J_HOST` in workflows)

#### Jira Basic Auth Credentials (for TIMEFRAME-03 only)

1. Create Jira API token: https://id.atlassian.com/manage/api-tokens
2. Go to n8n → **Credentials** → **Add Credential** → **"HTTP Basic Auth"**
3. Configure:
   - **Name**: `Jira Basic Auth`
   - **User**: Your Atlassian email
   - **Password**: Jira API token
4. **Save**

### Step 2: Import Workflow #1 (TIMEFRAME-01-MissingTimeframes)

**File**: `/workflows/TIMEFRAME-01-MissingTimeframes.json`

1. Open https://n8n.xsolla.com
2. Click **"+"** → **"Import from File"** or **"Import from URL"**
3. Select `/workflows/TIMEFRAME-01-MissingTimeframes.json`
4. Workflow opens in editor

**⚠️ IMPORTANT: Manual Actions Required**

#### A. Move to Productivity Project

1. Workflow is created in **personal space** (due to API bug)
2. Click workflow name dropdown at top
3. Select **"Move to project"**
4. Choose **"Productivity"** project
5. Confirm move

#### B. Bind Credentials

Replace placeholder credentials in these nodes:

1. **"Get Features from ProductBoard"** node:
   - Click node → Credentials section
   - Remove placeholder `PLACEHOLDER_PRODUCTBOARD_CREDENTIAL`
   - Select: `ProductBoard - CEO` (or appropriate manager credential)
   - Save

2. **"Alert Owner (Slack)"** node:
   - Click node → Credentials section
   - Remove placeholder `PLACEHOLDER_SLACK_CREDENTIAL`
   - Select: `Slack Bot Token`
   - Save

3. **"Escalate to Manager (Slack)"** node:
   - Same as above

4. **"Log Violation to Neo4j"** node:
   - Click node → Credentials section
   - Remove placeholder `PLACEHOLDER_NEO4J_CREDENTIAL`
   - Select: `Neo4j Basic Auth`
   - **Also update URL**: Replace `PLACEHOLDER_NEO4J_HOST` with your Neo4j host (e.g., `neo4j.company.com`)
   - Save

#### C. Configure Scope Variables

1. Click **"Set Scope Variables"** node
2. Update these values:
   - `product_filter`: Empty string "" (for CEO, sees all products)
   - `team_filter`: Empty string "" (for CEO, sees all teams)
   - `owner_filter`: Empty string "" (for CEO, sees all owners)
   - `alert_threshold`: 5 (or desired threshold)
   - `slack_channel`: `#productboard-alerts` (replace with actual channel)
   - `jira_project`: `PBGOV` (already correct)
3. Save

#### D. Test Workflow

1. Click **"Test workflow"** button (top right)
2. **Manual trigger** (since Schedule Trigger doesn't execute in test mode)
3. Verify:
   - ✅ All nodes execute successfully (green checkmarks)
   - ✅ "Get Features from ProductBoard" returns data
   - ✅ "Filter Missing Timeframes" detects violations (if any exist)
   - ✅ Slack alert sent (check channel)
   - ✅ Neo4j logging successful (query Neo4j to confirm)

#### E. Activate Workflow

1. Toggle **"Active"** switch (top right)
2. Workflow will now run daily at 9:00 AM

### Step 3: Import Remaining Workflows

Repeat Step 2 for each remaining workflow:

- **TIMEFRAME-02-StaleTimeframes.json**
  - Trigger: Daily at 10:00 AM
  - Additional scope variable: `stale_days` (default: 30), `auto_archive_enabled` (default: false)

- **TIMEFRAME-03-DependencyConflicts.json**
  - Trigger: Daily at 11:00 AM
  - Requires: **Jira Basic Auth** credential
  - Additional scope variable: `conflict_age_threshold_days` (default: 7), `create_jira_for_old_conflicts` (default: true)

- **TIMEFRAME-04-GranularityValidation.json**
  - Trigger: Weekly on Mondays at 9:00 AM
  - No additional credentials required

- **TIMEFRAME-05-CapacityCheck.json**
  - Trigger: Daily at 2:00 PM
  - Additional scope variables: `owner_capacity_threshold` (default: 5), `team_capacity_threshold` (default: 15)

### Step 4: Create Scoped Instances

For each workflow, create 2-3 additional instances for different manager scopes:

**Example: TIMEFRAME-01**

1. **CEO Instance** (already created above):
   - Name: `TIMEFRAME-01-CEO`
   - Scope: All products, all teams
   - Credential: `ProductBoard - CEO`

2. **VP Instance** (duplicate and modify):
   - Duplicate workflow: **"..."** menu → **"Duplicate"**
   - Rename: `TIMEFRAME-01-VP-ProductA`
   - Update scope variables:
     - `product_filter`: `PRODUCT_A_ID` (specific product ID)
     - `team_filter`: "" (all teams in product)
   - Bind credential: `ProductBoard - VP_ProductA`
   - Test and activate

3. **Manager Instance** (duplicate and modify):
   - Duplicate workflow
   - Rename: `TIMEFRAME-01-Manager-TeamX`
   - Update scope variables:
     - `team_filter`: `TEAM_X_ID` (specific team ID)
   - Bind credential: `ProductBoard - Manager_TeamX`
   - Test and activate

**Recommended Instances per Workflow:**
- 1 CEO instance (no filters, sees everything)
- 2-3 VP instances (filtered by product)
- 3-5 Manager instances (filtered by team)

**Total workflows after scoping: 30-45 active workflows** (5 templates × 6-9 instances each)

## Jira Project Setup

### Step 5: Create Jira Project

Follow the manual guide: `/docs/jira-setup-guide.md`

**Quick Steps:**
1. Create Jira project: **"ProductBoard Governance"** (Key: `PBGOV`)
2. Create Epic: **PBGOV-1** "Timeframe Management Initiative Launch"
3. Create 5 tickets: **PBGOV-2** through **PBGOV-6** (one per workflow)
4. Add watchers: Denis Desiatov, Andrew Petrov, Process Automation Team

### Step 6: Update Jira Tickets with Deployment Status

As you deploy each workflow, update the corresponding Jira ticket:

**Example: PBGOV-2 (TIMEFRAME-01)**

1. Move ticket to **"In Progress"**
2. Add comment:
   ```
   Deployment Status:
   - [x] Workflow imported to n8n
   - [x] Moved to Productivity project
   - [x] Credentials bound (ProductBoard, Slack, Neo4j)
   - [x] Scope variables configured
   - [x] Manual test executed successfully
   - [x] Activated (running daily at 9:00 AM)

   Test Results:
   - Execution: SUCCESS (no errors)
   - Data fetched: 147 features
   - Violations detected: 12 features missing timeframes
   - Slack alert: Sent to #productboard-alerts
   - Neo4j logging: Verified (query: MATCH (v:Violation) WHERE v.rule = "TIMEFRAME-01-MissingTimeframes" RETURN count(v))
   ```
3. Attach screenshot of successful execution
4. Move ticket to **"Done"** when all acceptance criteria passed

## Neo4j Integration

### Step 7: Coordinate with Neo4j Ontology Team

**Task Created**: `/home/shurick/projects/neo4j-ontology/tasks/productboard-label-mapping.md`

**Action Items:**
1. Share task file with Neo4j Ontology Team
2. Request review of canonical labels:
   - `Violation` (parent label)
   - `TimeframeViolation`, `DependencyConflict`, `CapacityViolation` (specific types)
   - `Feature`, `Product`, `Component`, `Team`, `User` (ProductBoard entities)
3. Await approval before deploying to production
4. Update workflows if label changes are requested

**Timeline:**
- **Requested**: 2026-01-18
- **Needed by**: 2026-01-20
- **Status**: Pending review

## Testing and Validation

### Step 8: Execute Test Plans

For each deployed workflow:

1. **Manual Trigger Test**:
   - Execute workflow manually in n8n
   - Verify no errors in execution log
   - Inspect output at each node

2. **Alert Validation**:
   - Check Slack channel for alert
   - Verify formatting is clear and actionable
   - Confirm links to ProductBoard features work

3. **Data Accuracy Check**:
   - Manually spot-check 10 violations in ProductBoard
   - Confirm they actually violate the rule
   - Calculate false positive rate (target: <5%)

4. **Credential Isolation Test** (for scoped instances):
   - Verify CEO instance sees all violations
   - Verify VP instance only sees their product's violations
   - Verify Manager instance only sees their team's violations

5. **Neo4j Logging Test**:
   - Query Neo4j to confirm violations logged:
     ```cypher
     MATCH (v:Violation)
     WHERE v.rule = "TIMEFRAME-01-MissingTimeframes"
       AND v.detected_at > datetime() - duration({days: 1})
     RETURN v
     ORDER BY v.detected_at DESC
     LIMIT 10
     ```
   - Verify canonical labels applied correctly

### Step 9: Monitor First Week

**Daily Checks (First Week):**
- Review n8n execution logs (Executions tab)
- Check Slack channels for alert quality
- Query Neo4j for violation trends
- Collect team feedback

**Red Flags:**
- ❌ Workflow execution failures (>1% failure rate)
- ❌ False positive rate >10%
- ❌ Teams ignoring/muting alerts
- ❌ Neo4j logging failures

**If Issues Occur:**
1. Check n8n execution logs for error details
2. Verify credentials are still valid
3. Check API rate limits (ProductBoard, Slack)
4. Review scope filters for accuracy
5. Adjust thresholds if alert fatigue detected

## Success Metrics

### Phase 2 Completion Criteria

- [  ] All 5 workflows deployed to n8n
- [  ] All 5 workflows manually moved to "Productivity" project
- [  ] All credentials bound and tested
- [  ] At least 1 scoped instance per workflow created and activated
- [  ] Jira project PBGOV created with Epic and 5 tickets
- [  ] Neo4j ontology team notified and task acknowledged
- [  ] All workflows pass manual execution tests
- [  ] Slack alerts received and formatted correctly
- [  ] Neo4j violations logged with correct canonical labels
- [  ] No execution failures in first 3 runs
- [  ] All Jira tickets updated with test results

### Compliance Baseline (Measure Before Enforcement)

Before activating workflows, measure current violation rates:

**Query ProductBoard:**
- Total features in active statuses: ?
- Features missing timeframes: ? (baseline for Rule 1)
- Features with past end dates: ? (baseline for Rule 2)
- Dependency conflicts: ? (baseline for Rule 3)

**Store baselines in Jira Epic PBGOV-1 description**

### Target Compliance (After 2 Weeks)

- **Rule 1**: <5% features missing timeframes (baseline: ?%)
- **Rule 2**: <2% features with stale past timeframes (baseline: ?%)
- **Rule 3**: 0 unresolved dependency conflicts >7 days old (baseline: ?)
- **Rule 4**: >90% features follow granularity rules (baseline: ?%)
- **Rule 5**: <10% owners/teams exceed capacity limits (baseline: ?%)

## Next Steps After Phase 2

### Phase 3: Optimization (Ongoing)

1. **Monitor Compliance Trends**:
   - Weekly Neo4j queries for violation trends
   - Calculate compliance improvement rates
   - Identify systemic issues (teams with recurring violations)

2. **Tune Alert Thresholds**:
   - If alert fatigue: increase thresholds (e.g., 5 → 7 features)
   - If low response rates: review alert messaging
   - Consider batch alerts (daily digest instead of real-time)

3. **Gather Team Feedback**:
   - Quarterly survey: Are alerts actionable?
   - One-on-one feedback from managers
   - Iterate on workflow logic based on feedback

4. **Refine Workflows**:
   - Update validation logic if ProductBoard schema changes
   - Add new alert formats based on feedback
   - Optimize performance (reduce API calls, parallelize operations)

5. **Propose New Principles**:
   - Identify gaps in governance coverage
   - Document new principles based on observed issues
   - Follow contribution guidelines in `/CONTRIBUTING.md`

## Resources

**Documentation:**
- [Workflow Deployment Guide](/workflows/README.md) - Comprehensive deployment instructions
- [Jira Setup Guide](/docs/jira-setup-guide.md) - Manual Jira project creation
- [N8N Workflow Templates Guide](/docs/n8n-workflow-templates.md) - Workflow architecture patterns
- [CONTRIBUTING.md](/CONTRIBUTING.md) - How to contribute to the project

**N8N:**
- **Instance**: https://n8n.xsolla.com
- **Status**: ✅ Connected and healthy
- **Management Tools**: Enabled

**Jira:**
- **Project**: PBGOV (to be created)
- **Epic**: PBGOV-1 (to be created)
- **URL**: https://xsolla.atlassian.net/browse/PBGOV

**Neo4j:**
- **Ontology Task**: `/home/shurick/projects/neo4j-ontology/tasks/productboard-label-mapping.md`
- **Status**: Pending review

**Contact:**
- **Denis Desiatov**: Prior automation expert, n8n workflows
- **Andrew Petrov**: Data integration specialist
- **Process Automation Team**: Platform support

## Troubleshooting

### Common Issues

**Issue: Cannot import workflow JSON**
- **Solution**: Ensure JSON is valid (use `jq` to validate)
- **Check**: n8n version compatibility (workflows created for v2.34.7)

**Issue: Credentials not available in dropdown**
- **Solution**: Create credentials first (Step 1)
- **Check**: Credential type matches node requirements

**Issue: Workflow execution fails with 401 error**
- **Solution**: Verify API key credentials are correct and not expired
- **Check**: ProductBoard API key has correct permissions

**Issue: Slack alert not sending**
- **Solution**: Verify Slack bot has `chat:write` scope
- **Check**: Channel exists and bot is member

**Issue: Neo4j logging fails**
- **Solution**: Check Neo4j connection (host, credentials)
- **Verify**: Cypher query syntax is correct
- **Test**: Query in Neo4j Browser directly

**Issue: Workflow stuck in personal space**
- **Solution**: Manually move via UI (known API bug)
- **Steps**: Workflow name dropdown → "Move to project" → Select "Productivity"

---

**Status**: Ready for Phase 2 Manual Deployment

**Prepared by**: ProductBoard Governance Automation Project
**Date**: 2026-01-20
