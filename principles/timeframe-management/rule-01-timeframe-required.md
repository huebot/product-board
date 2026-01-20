# Rule 1: All Features Must Have Timeframes

**Initiative**: Timeframe Management Quality
**Status**: Active
**Workflow**: `TIMEFRAME-01-MissingTimeframes`
**Owner**: CEO/Executive

## Rule Statement

Every feature in non-archived statuses **must** have a timeframe with both `startDate` and `endDate` defined.

## Rationale

**Why This Matters:**
- Features without timeframes are **invisible** on timeline roadmaps
- Cannot plan capacity or dependencies without timeframes
- Prevents roadmap planning and stakeholder communication
- Indicates incomplete planning or orphaned features

**Business Impact:**
- Product teams cannot visualize the roadmap
- Executives lack visibility into delivery timelines
- Dependencies cannot be tracked or validated
- Resource planning becomes impossible

## Scope

**Applies To:**
- **Entity Type**: Features (not subfeatures, components, or products)
- **Statuses**: All non-archived statuses:
  - "Discovery"
  - "Backlog"
  - "Planned for delivery"
  - "In progress"
  - "Done" (optional but recommended)
- **Exclusions**:
  - Archived features (intentionally removed from active planning)
  - "New idea" status (exploratory, not yet vetted)

**Timeframe Requirements:**
- `startDate`: Required (ISO 8601 format)
- `endDate`: Required (ISO 8601 format)
- `granularity`: Any value (`year`, `quarter`, `month`, `day`) is acceptable

## Enforcement Type

**Primary**: Validate & Alert
**Secondary**: Report (weekly compliance metrics)

### Validation Logic

```pseudo
FOR EACH feature IN scope:
  IF feature.status IN ["Discovery", "Backlog", "Planned for delivery", "In progress", "Done"]
     AND feature.archived = false
     AND (feature.timeframe IS NULL
          OR feature.timeframe.startDate IS NULL
          OR feature.timeframe.endDate IS NULL)
  THEN
    violation_detected(feature)
```

### Alert Behavior

1. **Daily Check**: Runs every day at 9:00 AM
2. **Grouping**: Group violations by owner/team
3. **Notification Targets**:
   - **Owner**: Alert if they have 1+ features without timeframes
   - **Manager**: Alert if any team member has 5+ violations
   - **Executive**: Weekly rollup of all violations across organization

### Alert Content

**Slack Message Format:**
```
🚨 Timeframe Missing: [Feature Count] Features Need Timeframes

Hi [Owner Name],

The following features are missing timeframes:

1. [Feature Name] - Status: [Status] - [ProductBoard Link]
2. [Feature Name] - Status: [Status] - [ProductBoard Link]
...

⏰ Action Required: Add timeframes to these features today.

🔗 Quick Guide: [Link to timeframe documentation]
```

**Manager Escalation (if owner has 5+ violations):**
```
⚠️ Escalation: [Owner Name] has [Count] features without timeframes

Manager: [Manager Name]
Team: [Team Name]

This requires immediate attention. Please work with [Owner] to prioritize adding timeframes.

[Link to violation report]
```

## Associated Workflows

### Workflow: `TIMEFRAME-01-MissingTimeframes`

**Architecture:**
```
Schedule Trigger (Daily at 9:00 AM)
  ↓
Set Node: Define Scope Variables
  ├── product_filter (e.g., product_id=123)
  ├── team_filter (e.g., team_id=456)
  └── owner_filter (e.g., owner_email=john@company.com)
  ↓
HTTP Request: List Features from ProductBoard
  └── Auth: Manager-specific ProductBoard credential
  └── URL: /features?status[]=Discovery&status[]=Backlog&status[]=Planned&status[]=InProgress
  ↓
Code Node: Filter Features Missing Timeframes
  └── Check: timeframe IS NULL OR startDate IS NULL OR endDate IS NULL
  ↓
Code Node: Group by Owner
  └── Create: { owner_id: [feature1, feature2, ...] }
  ↓
Loop/Split: For Each Owner
  ↓
  ├─> IF violation_count >= 5:
  │     ├─> Slack: Alert Owner (urgent)
  │     └─> Slack: Alert Manager (escalation)
  └─> ELSE:
        └─> Slack: Alert Owner (normal)
  ↓
HTTP Request: Log to Neo4j
  └── CREATE violation record with metadata
```

### Scoped Instances

**Instance 1: CEO View**
- Name: `TIMEFRAME-01-CEO`
- Scope: All products, all teams
- Credential: CEO's ProductBoard API key
- Notification: Weekly rollup report

**Instance 2: VP Product A**
- Name: `TIMEFRAME-01-VP-ProductA`
- Scope: `product_id=PRODUCT_A_ID`
- Credential: VP's ProductBoard API key
- Notification: Daily summary for Product A

**Instance 3: Manager Team X**
- Name: `TIMEFRAME-01-Manager-TeamX`
- Scope: `team_id=TEAM_X_ID` OR `owner_email IN [team_x_members]`
- Credential: Manager's ProductBoard API key
- Notification: Daily alerts for Team X members

### Deployment Example (n8n JSON)

```json
{
  "nodes": [
    {
      "name": "Schedule Trigger",
      "type": "n8n-nodes-base.scheduleTrigger",
      "parameters": {
        "rule": {
          "interval": [{"field": "hours", "hoursInterval": 24}]
        },
        "triggerTimes": [{"hour": 9, "minute": 0}]
      }
    },
    {
      "name": "Set Scope",
      "type": "n8n-nodes-base.set",
      "parameters": {
        "values": {
          "product_filter": "PRODUCT_A_ID",
          "team_filter": "TEAM_X_ID",
          "manager_email": "manager@company.com"
        }
      }
    },
    {
      "name": "Get Features",
      "type": "n8n-nodes-base.httpRequest",
      "credentials": {
        "productBoardApi": "manager_productboard_key"
      },
      "parameters": {
        "url": "https://api.productboard.com/features",
        "qs": {
          "status[]": ["Discovery", "Backlog", "Planned for delivery", "In progress"],
          "product_id": "={{$node['Set Scope'].json.product_filter}}"
        }
      }
    }
  ]
}
```

## Success Metrics

### Target: <5% Features Missing Timeframes

**Measurement:**
```
compliance_rate = (features_with_timeframes / total_active_features) * 100
violation_rate = 100 - compliance_rate
```

**Baseline** (Before Enforcement):
- TBD: Measure current violation rate

**Weekly Targets:**
- Week 1: Establish baseline
- Week 2: <20% violation rate
- Week 3: <10% violation rate
- Week 4: <5% violation rate (target achieved)

### Monitoring Metrics

Track weekly:
- **Total active features** (in scope statuses)
- **Features missing timeframes** (count)
- **Violation rate** (percentage)
- **Violations by team** (breakdown)
- **Repeat violators** (owners with persistent violations)
- **Time to resolution** (days from alert to fix)

### Success Indicators

- Violation rate decreasing week-over-week
- <5 repeat violations per owner
- Managers report improved roadmap visibility
- Teams proactively add timeframes before alerts

## ProductBoard API Reference

### List Features Query

```http
GET /features?status[]=Discovery&status[]=Backlog&status[]=Planned&status[]=InProgress&archived=false
```

**Response Fields Needed:**
- `id` - Feature identifier
- `name` - Feature title
- `status.name` - Current status
- `timeframe.startDate` - Start date (check if null)
- `timeframe.endDate` - End date (check if null)
- `owner.email` - Owner identifier
- `teams[].name` - Team assignments

### Check for Missing Timeframe

```javascript
function hasMissingTimeframe(feature) {
  return (
    !feature.timeframe ||
    !feature.timeframe.startDate ||
    !feature.timeframe.endDate
  );
}
```

## Exceptions & Edge Cases

### Exception 1: Newly Created Features
**Scenario**: Feature just created, not yet planned
**Handling**: Grace period of 3 business days before alerting

### Exception 2: Blocked Features
**Scenario**: Feature blocked by dependencies, cannot estimate timeframe
**Handling**: Must have tentative timeframe or mark status as "Blocked" (custom status)

### Exception 3: Research/Spike Features
**Scenario**: Exploratory work without firm timelines
**Handling**: Use wide timeframe with `quarter` or `year` granularity, or keep in "New idea" status

### Exception 4: Long-Running Features
**Scenario**: Feature spans multiple quarters/years
**Handling**: Acceptable, but recommend breaking into subfeatures with narrower timeframes

## Remediation Guidance

### For Feature Owners

**Immediate Action:**
1. Review features flagged in Slack alert
2. For each feature:
   - If planned: Add realistic timeframe
   - If blocked: Document blocking items, add tentative timeframe
   - If no longer relevant: Archive or move to "New idea"
3. Reply to Slack thread when complete

**Best Practices:**
- Add timeframes during feature creation
- Update timeframes when priorities change
- Use appropriate granularity (see Rule 4)
- Coordinate with team on capacity (see Rule 5)

### For Managers

**When Escalated:**
1. Review violations for your team
2. Identify patterns:
   - Specific owner repeatedly missing timeframes?
   - Specific product area lacking timelines?
   - Workload issue (too many features)?
3. Schedule 1:1 with owner if needed
4. Escalate to leadership if systemic issue

## Related Principles

- **Rule 2 (Past Timeframes)**: Once timeframe is added, keep it current
- **Rule 4 (Granularity)**: Use appropriate granularity for distance
- **Rule 5 (Capacity)**: Don't overload owners when adding timeframes

## Change History

- **2026-01-18**: Initial version, rule activated
- **Future**: Track changes to thresholds, scope, or enforcement logic

---

**Last Updated**: 2026-01-18
**Next Review**: 2026-02-01
