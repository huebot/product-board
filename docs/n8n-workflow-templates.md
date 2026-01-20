# N8N Workflow Templates Guide

**Purpose**: Technical guide for building, deploying, and managing n8n workflows that enforce ProductBoard governance principles.

**Audience**: Technical implementers, DevOps, Platform teams

---

## Table of Contents

1. [Overview](#overview)
2. [Workflow Architecture Pattern](#workflow-architecture-pattern)
3. [Common Node Types](#common-node-types)
4. [Credential Management](#credential-management)
5. [Building a Workflow](#building-a-workflow)
6. [Deploying Scoped Instances](#deploying-scoped-instances)
7. [Testing and Validation](#testing-and-validation)
8. [Monitoring and Maintenance](#monitoring-and-maintenance)
9. [Example Workflows](#example-workflows)

---

## Overview

### Principle-Driven Workflow Pattern

Every principle follows this pattern:

```
Principle Document → Workflow Template → Multiple Scoped Instances
```

**Workflow Template**: Core logic, no credentials bound
**Scoped Instance**: Template deployed with:
- Manager-specific credentials
- Scope filters (product, team, owner)
- Custom alert targets

### Key Technologies

- **n8n**: Workflow automation platform
- **ProductBoard API**: Source data (features, timeframes, dependencies)
- **Jira API**: Issue creation for escalation
- **Neo4j**: Violation logging and pattern analysis
- **Slack**: Alerting and notifications

---

## Workflow Architecture Pattern

All governance workflows follow this standardized architecture:

```
┌─────────────────────┐
│  Trigger            │  Schedule, Webhook, or Execute Workflow
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│  Set Node           │  Define scope variables and thresholds
│  - Scope filters    │
│  - Thresholds       │
│  - Alert targets    │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│  HTTP Request       │  Fetch ProductBoard data
│  - Auth: Credential │
│  - Parameterized    │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│  Code Node          │  Validation logic
│  - Filter violations│
│  - Calculate metrics│
│  - Determine actions│
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│  Switch/If Node     │  Route by severity or type
└──────────┬──────────┘
           ↓
┌─────────────────────────────────┐
│  Enforcement Actions (parallel) │
│  ├─ Slack Alert                 │
│  ├─ Jira Issue Creation         │
│  ├─ ProductBoard Update         │
│  └─ Neo4j Logging               │
└─────────────────────────────────┘
```

### Workflow Components

1. **Trigger**: When the workflow runs
2. **Scope Definition**: What data to check
3. **Data Fetching**: Get data from ProductBoard
4. **Validation Logic**: Check for violations
5. **Routing**: Determine action based on severity
6. **Enforcement**: Take action (alert, update, log)

---

## Common Node Types

### 1. Schedule Trigger

**Purpose**: Run workflow on a schedule (daily, weekly)

**Configuration:**
```json
{
  "name": "Schedule Trigger",
  "type": "n8n-nodes-base.scheduleTrigger",
  "parameters": {
    "rule": {
      "interval": [
        {
          "field": "hours",
          "hoursInterval": 24
        }
      ]
    },
    "triggerTimes": [
      {
        "hour": 9,
        "minute": 0
      }
    ]
  }
}
```

**Best Practices:**
- Daily checks: 9-11 AM (business hours start)
- Weekly checks: Monday mornings
- Avoid overlapping schedules (stagger by 1 hour)

### 2. Webhook Trigger

**Purpose**: Trigger workflow via HTTP request (for manual triggers or integrations)

**Configuration:**
```json
{
  "name": "Webhook",
  "type": "n8n-nodes-base.webhook",
  "parameters": {
    "path": "timeframe-check",
    "httpMethod": "POST",
    "responseMode": "onReceived",
    "authentication": "headerAuth"
  }
}
```

**Invoke:**
```bash
curl -X POST https://n8n.company.com/webhook/timeframe-check \
  -H "Authorization: Bearer <token>" \
  -d '{"product_id": "123", "manager_id": "456"}'
```

### 3. Set Node

**Purpose**: Define scope variables, thresholds, and configuration

**Configuration:**
```json
{
  "name": "Set Scope",
  "type": "n8n-nodes-base.set",
  "parameters": {
    "mode": "manual",
    "values": {
      "product_filter": "PRODUCT_A_ID",
      "team_filter": "TEAM_X_ID",
      "owner_filter": "john@company.com",
      "alert_threshold": 5,
      "slack_channel": "#product-alerts",
      "jira_project": "ROADMAP"
    }
  }
}
```

**Expressions (dynamic values):**
```json
{
  "product_filter": "={{$node['Webhook'].json['product_id']}}"
}
```

### 4. HTTP Request (ProductBoard API)

**Purpose**: Fetch features, components, or other data from ProductBoard

**Configuration:**
```json
{
  "name": "Get Features",
  "type": "n8n-nodes-base.httpRequest",
  "credentials": {
    "httpHeaderAuth": {
      "id": "productboard_manager_x",
      "name": "ProductBoard - Manager X"
    }
  },
  "parameters": {
    "url": "https://api.productboard.com/features",
    "method": "GET",
    "qs": {
      "status[]": ["Discovery", "Backlog", "Planned for delivery"],
      "product_id": "={{$node['Set Scope'].json['product_filter']}}"
    },
    "options": {
      "response": {
        "response": {
          "fullResponse": false
        }
      }
    }
  }
}
```

**Pagination Handling:**
```json
{
  "options": {
    "pagination": {
      "pagination": true,
      "paginationCursorQueryParameter": "cursor",
      "paginationCursorResponsePath": "data.next"
    }
  }
}
```

### 5. Code Node (Validation Logic)

**Purpose**: Implement custom validation logic in JavaScript

**Configuration:**
```json
{
  "name": "Filter Violations",
  "type": "n8n-nodes-base.code",
  "parameters": {
    "mode": "runOnceForAllItems",
    "jsCode": "// JavaScript code here"
  }
}
```

**Example (Missing Timeframes):**
```javascript
// Get all features from previous node
const features = $input.all();

// Filter features without timeframes
const violations = features.filter(feature => {
  return !feature.json.timeframe ||
         !feature.json.timeframe.startDate ||
         !feature.json.timeframe.endDate;
});

// Group by owner
const byOwner = {};
violations.forEach(feature => {
  const owner = feature.json.owner?.email || 'unassigned';
  if (!byOwner[owner]) byOwner[owner] = [];
  byOwner[owner].push({
    id: feature.json.id,
    name: feature.json.name,
    status: feature.json.status.name
  });
});

// Return grouped violations
return Object.entries(byOwner).map(([owner, features]) => ({
  json: {
    owner,
    violation_count: features.length,
    features
  }
}));
```

### 6. If/Switch Node (Routing)

**Purpose**: Route to different actions based on conditions

**If Node:**
```json
{
  "name": "If Overload",
  "type": "n8n-nodes-base.if",
  "parameters": {
    "conditions": {
      "number": [
        {
          "value1": "={{$json['violation_count']}}",
          "operation": "larger",
          "value2": 5
        }
      ]
    }
  }
}
```

**Switch Node (multiple paths):**
```json
{
  "name": "Route by Severity",
  "type": "n8n-nodes-base.switch",
  "parameters": {
    "rules": {
      "rules": [
        {
          "name": "minor",
          "conditions": {"number": [{"value1": "={{$json['days']}}",  "operation": "smaller", "value2": 8}]}
        },
        {
          "name": "urgent",
          "conditions": {"number": [{"value1": "={{$json['days']}}",  "operation": "smallerEqual", "value2": 30}]}
        },
        {
          "name": "critical",
          "conditions": {"number": [{"value1": "={{$json['days']}}",  "operation": "larger", "value2": 30}]}
        }
      ]
    }
  }
}
```

### 7. Slack Alert

**Purpose**: Send notifications to Slack channels or users

**Configuration:**
```json
{
  "name": "Send Slack Alert",
  "type": "n8n-nodes-base.slack",
  "credentials": {
    "slackOAuth2Api": "slack_bot_token"
  },
  "parameters": {
    "resource": "message",
    "operation": "post",
    "channel": "={{$node['Set Scope'].json['slack_channel']}}",
    "text": "={{$json['alert_message']}}"
  }
}
```

**Rich Message with Blocks:**
```json
{
  "parameters": {
    "resource": "message",
    "operation": "post",
    "channel": "#product-alerts",
    "blocksUi": {
      "blocks": [
        {
          "type": "section",
          "text": {
            "type": "mrkdwn",
            "text": "*Alert:* Missing Timeframes"
          }
        },
        {
          "type": "section",
          "fields": [
            {"type": "mrkdwn", "text": "*Owner:*\n{{$json['owner']}}"},
            {"type": "mrkdwn", "text": "*Count:*\n{{$json['violation_count']}}"}
          ]
        }
      ]
    }
  }
}
```

### 8. HTTP Request (Jira API)

**Purpose**: Create Jira issues for escalation

**Configuration:**
```json
{
  "name": "Create Jira Issue",
  "type": "n8n-nodes-base.httpRequest",
  "credentials": {
    "jiraApi": "jira_manager_token"
  },
  "parameters": {
    "url": "https://your-domain.atlassian.net/rest/api/3/issue",
    "method": "POST",
    "body": {
      "fields": {
        "project": {"key": "={{$node['Set Scope'].json['jira_project']}}"},
        "issuetype": {"name": "Task"},
        "summary": "={{$json['issue_title']}}",
        "description": "={{$json['issue_description']}}",
        "priority": {"name": "High"},
        "labels": ["dependency-conflict", "automation"]
      }
    }
  }
}
```

### 9. HTTP Request (Neo4j)

**Purpose**: Log violations to Neo4j for analysis

**Configuration:**
```json
{
  "name": "Log to Neo4j",
  "type": "n8n-nodes-base.httpRequest",
  "credentials": {
    "httpBasicAuth": "neo4j_credentials"
  },
  "parameters": {
    "url": "https://neo4j.company.com/db/data/transaction/commit",
    "method": "POST",
    "body": {
      "statements": [
        {
          "statement": "CREATE (v:Violation {type: $type, date: datetime(), details: $details})",
          "parameters": {
            "type": "={{$json['violation_type']}}",
            "details": "={{$json}}"
          }
        }
      ]
    }
  }
}
```

---

## Credential Management

### Credential Types

1. **ProductBoard API Key** (HTTP Header Auth)
2. **Jira API Token** (HTTP Basic Auth or OAuth2)
3. **Slack Bot Token** (OAuth2)
4. **Neo4j Credentials** (HTTP Basic Auth)

### Creating Credentials in n8n

**ProductBoard API Key:**
1. Go to n8n Credentials → Add Credential → "Header Auth"
2. Name: `ProductBoard - Manager X`
3. Header Name: `Authorization`
4. Header Value: `Bearer <ProductBoard_API_Key>`

**Jira API Token:**
1. Go to n8n Credentials → Add Credential → "Jira Cloud API"
2. Name: `Jira - Manager X`
3. Email: `manager@company.com`
4. API Token: `<Jira_API_Token>` (from https://id.atlassian.com/manage/api-tokens)
5. Domain: `your-domain.atlassian.net`

**Slack Bot Token:**
1. Create Slack App: https://api.slack.com/apps
2. Add Bot Token Scopes: `chat:write`, `channels:read`
3. Install to Workspace
4. Go to n8n Credentials → Add Credential → "Slack OAuth2 API"
5. OAuth Token: `xoxb-...`

### Credential Scoping Strategy

**One credential per manager:**
- `ProductBoard - CEO`
- `ProductBoard - VP_ProductA`
- `ProductBoard - Manager_TeamX`

**Benefits:**
- Data access respects manager's permissions
- Audit trail (who ran what)
- Easy to revoke if manager leaves

---

## Building a Workflow

### Step 1: Create Template Workflow

1. Open n8n UI
2. Create new workflow
3. Name: `TIMEFRAME-01-MissingTimeframes-TEMPLATE`
4. Add nodes following the architecture pattern
5. **Do NOT bind credentials** in template
6. Use placeholders for scope variables
7. Test logic with sample data
8. Save template

### Step 2: Define Scope Variables

In Set Node, define all configurable parameters:

```json
{
  "product_filter": "PLACEHOLDER",
  "team_filter": "PLACEHOLDER",
  "owner_filter": "PLACEHOLDER",
  "alert_threshold": 5,
  "slack_channel": "PLACEHOLDER",
  "jira_project": "ROADMAP"
}
```

### Step 3: Parameterize API Calls

Use expressions to reference scope variables:

```
URL: /features?product_id={{$node['Set Scope'].json['product_filter']}}
```

### Step 4: Test with Sample Data

1. Manually trigger workflow
2. Inspect output at each node
3. Verify logic correctness
4. Check alert formatting
5. Validate Neo4j logging

### Step 5: Document the Workflow

Add workflow description:
- Purpose
- Scope variables
- Expected outputs
- Related principle document

---

## Deploying Scoped Instances

### Deployment Process

1. **Duplicate Template Workflow**
   - Name: `TIMEFRAME-01-CEO` (or appropriate scope)

2. **Bind Credentials**
   - HTTP Request (ProductBoard): Select `ProductBoard - CEO` credential
   - HTTP Request (Jira): Select `Jira - CEO` credential
   - Slack: Select `Slack Bot Token`

3. **Configure Scope Variables (Set Node)**
   ```json
   {
     "product_filter": "",  // Empty = all products
     "team_filter": "",      // Empty = all teams
     "owner_filter": "",     // Empty = all owners
     "alert_threshold": 5,
     "slack_channel": "#exec-alerts",
     "jira_project": "ROADMAP"
   }
   ```

4. **Configure Trigger**
   - Schedule: Daily at 9:00 AM
   - Timezone: Company timezone

5. **Test Execution**
   - Manual trigger
   - Verify data access (credentials work)
   - Check alert delivery
   - Confirm Neo4j logging

6. **Activate Workflow**
   - Toggle workflow active

7. **Monitor First Week**
   - Check execution logs daily
   - Verify no errors
   - Validate alert accuracy

### Scope Configuration Examples

**CEO Instance (All Products, All Teams):**
```json
{
  "product_filter": "",
  "team_filter": "",
  "owner_filter": "",
  "slack_channel": "#exec-roadmap-alerts"
}
```

**VP Instance (Single Product):**
```json
{
  "product_filter": "PRODUCT_A_ID",
  "team_filter": "",
  "owner_filter": "",
  "slack_channel": "#product-a-alerts"
}
```

**Manager Instance (Single Team):**
```json
{
  "product_filter": "",
  "team_filter": "TEAM_X_ID",
  "owner_filter": "",
  "slack_channel": "#team-x-alerts"
}
```

**Individual Owner Instance:**
```json
{
  "product_filter": "",
  "team_filter": "",
  "owner_filter": "john@company.com",
  "slack_channel": "@john"
}
```

---

## Testing and Validation

### Pre-Deployment Testing

**1. Dry Run Mode:**
- Add If node before enforcement actions
- Condition: `workflow_mode = 'dry_run'`
- True path: Log only (no alerts/updates)
- False path: Normal enforcement

**2. Test Data:**
- Create test features in ProductBoard (tagged "test")
- Run workflow
- Verify violations detected correctly
- Clean up test data

**3. Alert Validation:**
- Send test alerts to test Slack channel
- Review formatting and content
- Confirm links work
- Check recipient list

**4. Error Handling:**
- Test with missing data (no features found)
- Test with API failures (simulate 500 error)
- Verify graceful failures
- Check error notifications

### Post-Deployment Monitoring

**Daily (First Week):**
- Check n8n execution logs
- Review Slack alerts (any false positives?)
- Query Neo4j for violation counts
- Spot-check ProductBoard data

**Weekly (First Month):**
- Review violation trends
- Collect team feedback
- Tune thresholds if needed
- Optimize performance

**Monthly (Ongoing):**
- Review compliance metrics
- Update documentation
- Identify workflow improvements

---

## Monitoring and Maintenance

### N8N Execution Monitoring

**Key Metrics:**
- Execution success rate (target: 99%+)
- Execution duration (< 5 minutes)
- Error count (< 1% of executions)

**Access Logs:**
```
n8n UI → Executions → Filter by workflow
```

**Common Errors:**
- **401 Unauthorized**: Expired credentials, re-authenticate
- **429 Rate Limited**: API throttling, add delay nodes
- **500 Server Error**: ProductBoard downtime, retry with backoff

### Neo4j Monitoring

**Query Violation Trends:**
```cypher
MATCH (v:Violation)
WHERE v.date > datetime() - duration({days: 30})
RETURN v.type, count(*) AS count
ORDER BY count DESC
```

**Query Execution Health:**
```cypher
MATCH (e:WorkflowExecution)
WHERE e.date > datetime() - duration({days: 7})
RETURN e.workflow_name, e.success, count(*) AS executions
```

### Alert Fatigue Prevention

**Signs of Alert Fatigue:**
- Teams ignoring Slack alerts
- Low resolution rates
- Feedback: "Too many alerts"

**Solutions:**
- Increase thresholds (e.g., 5 → 7 features)
- Batch alerts (daily digest instead of real-time)
- Add "snooze" functionality
- Tune severity levels

### Workflow Optimization

**Performance Improvements:**
- Cache ProductBoard data (if queried multiple times)
- Parallelize independent operations
- Use pagination efficiently
- Reduce API calls (batch requests)

**Example: Parallel Enforcement:**
```
Switch Node (Route by Severity)
  ↓
  ├─> Slack Alert     (parallel)
  ├─> Jira Creation   (parallel)
  └─> Neo4j Logging   (parallel)
```

---

## Example Workflows

### Example 1: TIMEFRAME-01-MissingTimeframes

**JSON Export:** [See GitHub/Internal Repo]

**Key Nodes:**
1. Schedule Trigger (Daily 9 AM)
2. Set Scope (product, team, owner filters)
3. HTTP Request: GET /features
4. Code: Filter missing timeframes
5. Code: Group by owner
6. If: violation_count > 5
7. Slack: Alert owner
8. Slack: Alert manager (if > 5)
9. HTTP: Log to Neo4j

**Customization Points:**
- `alert_threshold` in Set node
- `slack_channel` in Set node
- Credentials (per manager)

### Example 2: TIMEFRAME-03-DependencyConflicts

**Key Nodes:**
1. Schedule Trigger (Daily 11 AM)
2. Set Scope + Jira config
3. HTTP Request: GET /features?has_dependencies=true
4. Code: Expand dependencies (fetch blocking features)
5. Code: Detect timeframe conflicts
6. Switch: Route by severity (minor/urgent/critical)
7a. Slack: Alert owners (minor)
7b. Slack: Alert + Create Jira (urgent)
7c. Slack: Alert + Jira + Exec notification (critical)
8. HTTP: Log to Neo4j

**Jira Integration:**
- Check if issue already exists (avoid duplicates)
- Link ProductBoard features to Jira issue
- Update issue when conflict resolved

---

## Best Practices

### Workflow Design

1. **Idempotency**: Running workflow multiple times should not create duplicate alerts/issues
2. **Error Handling**: Gracefully handle API failures, missing data
3. **Logging**: Log every execution to Neo4j for audit trail
4. **Notifications**: Only alert when actionable (avoid noise)
5. **Parameterization**: Use Set node for all configurable values

### Credential Security

1. **Never hardcode**: Use n8n credential system
2. **Rotate regularly**: Refresh API keys quarterly
3. **Least privilege**: Grant minimum required permissions
4. **Audit access**: Review who can edit workflows

### Documentation

1. **Inline comments**: Use n8n node notes feature
2. **External docs**: Link to principle documents
3. **Change log**: Track workflow changes over time
4. **Runbooks**: Document troubleshooting steps

---

## Troubleshooting

### Common Issues

**Issue: No data returned from ProductBoard**
- Check credentials are valid
- Verify filters (product_id, team_id) are correct
- Check ProductBoard UI: do features exist matching filters?

**Issue: Slack alerts not sending**
- Verify Slack bot token has `chat:write` scope
- Check channel name (include `#`)
- Test Slack node in isolation

**Issue: Jira issue creation fails**
- Verify Jira project key exists
- Check required fields (summary, description, issuetype)
- Test Jira credentials in Postman

**Issue: Neo4j logging fails**
- Check Neo4j connection (URL, credentials)
- Verify Cypher syntax
- Test query in Neo4j Browser

---

## Resources

- [n8n Documentation](https://docs.n8n.io/)
- [ProductBoard API Reference](https://developer.productboard.com/)
- [Jira Cloud REST API](https://developer.atlassian.com/cloud/jira/platform/rest/v3/)
- [Slack API](https://api.slack.com/)
- [Neo4j Cypher](https://neo4j.com/docs/cypher-manual/current/)

---

**Last Updated**: 2026-01-18
**Maintainer**: Platform/DevOps Team
