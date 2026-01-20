# Rule 2: Past Timeframes Require Action

**Initiative**: Timeframe Management Quality
**Status**: Active
**Workflow**: `TIMEFRAME-02-StaleTimeframes`
**Owner**: CEO/Executive

## Rule Statement

Features with **past end dates** (endDate < today) must either be:
1. In "Done" status, OR
2. Have timeframes updated to future dates

## Rationale

**Why This Matters:**
- Past-dated features in active statuses indicate **stale data** or **missed deadlines**
- Roadmaps appear outdated and untrustworthy
- Prevents accurate status reporting to stakeholders
- Hides real progress (should be marked "Done") or delays (should be rescheduled)

**Business Impact:**
- Lost credibility with stakeholders ("Why is Q1 work still 'In Progress' in Q3?")
- Inability to measure actual vs. planned velocity
- Misleading dependency tracking (blocked items waiting on "overdue" features)
- Unclear what work is actually happening vs. abandoned

## Scope

**Applies To:**
- **Entity Type**: Features
- **Statuses**: Active, non-complete statuses:
  - "Discovery"
  - "Backlog"
  - "Planned for delivery"
  - "In progress"
- **Timeframe Condition**: `feature.timeframe.endDate < today()`
- **Exclusions**:
  - Features in "Done" status (already completed)
  - Features in "New idea" status (exploratory, dates are tentative)
  - Archived features

## Enforcement Type

**Primary**: Validate & Alert
**Secondary**: Auto-correct (for severely stale features >30 days old)
**Tertiary**: Report (weekly stale feature report)

### Validation Logic

```pseudo
today = current_date()

FOR EACH feature IN scope:
  IF feature.status IN ["Discovery", "Backlog", "Planned for delivery", "In progress"]
     AND feature.archived = false
     AND feature.timeframe.endDate < today
  THEN
    days_overdue = today - feature.timeframe.endDate
    last_updated = today - feature.last_modified_date

    IF last_updated > 30 THEN
      action = "auto_archive"  # Severely stale
    ELSE IF days_overdue > 7 THEN
      action = "alert_urgent"  # Overdue, needs immediate update
    ELSE
      action = "alert_normal"  # Recently overdue, gentle reminder
    ENDIF

    violation_detected(feature, action)
  ENDIF
```

### Alert Behavior

1. **Daily Check**: Runs every day at 10:00 AM
2. **Severity Levels**:
   - **Normal** (0-7 days overdue): Gentle reminder to owner
   - **Urgent** (8-30 days overdue): Alert owner + manager
   - **Critical** (30+ days overdue, not updated in 30 days): Auto-archive OR alert executive

### Alert Content

**Normal Alert (Owner):**
```
⏰ Timeframe Update Needed: [Feature Name]

Hi [Owner],

This feature ended [X] days ago but is still in "[Status]" status:

📋 Feature: [Feature Name]
📅 End Date: [EndDate] ([X] days ago)
🏷️ Status: [Status]
🔗 Link: [ProductBoard URL]

Please take action:
1. If complete → Change status to "Done"
2. If delayed → Update timeframe to realistic future dates
3. If abandoned → Archive the feature

💡 Tip: Keep timeframes current to maintain roadmap accuracy.
```

**Urgent Alert (Owner + Manager):**
```
🚨 URGENT: Stale Feature Needs Immediate Action

Feature: [Feature Name]
End Date: [EndDate] ([X] days overdue)
Status: [Status]
Owner: [Owner Name]
Last Updated: [Y] days ago

This feature has been overdue for over a week. Immediate action required:

[Same action items as above]

cc: [Manager Name]
```

**Critical Alert (Executive):**
```
⚠️ AUTO-ARCHIVE CANDIDATE: [Feature Name]

This feature has been:
- Overdue for 30+ days
- Not updated in 30+ days
- Still in active status

Recommended Action: AUTO-ARCHIVE

To prevent auto-archiving:
- Update status to "Done" if complete
- Update timeframe if still relevant
- Respond to this alert within 48 hours

[Link to feature]
```

## Associated Workflows

### Workflow: `TIMEFRAME-02-StaleTimeframes`

**Architecture:**
```
Schedule Trigger (Daily at 10:00 AM)
  ↓
Set Node: Define Scope & Thresholds
  ├── product_filter
  ├── team_filter
  ├── owner_filter
  ├── normal_threshold = 7 days
  ├── urgent_threshold = 30 days
  └── auto_archive_enabled = true/false
  ↓
HTTP Request: List Features from ProductBoard
  └── URL: /features?status[]=Discovery&status[]=Backlog&status[]=Planned&status[]=InProgress
  ↓
Code Node: Filter Past End Dates
  └── Filter: feature.timeframe.endDate < today()
  ↓
Code Node: Calculate Severity
  └── For each feature:
       days_overdue = today - endDate
       last_updated = today - lastModified
       severity = determine_severity(days_overdue, last_updated)
  ↓
Switch Node: Route by Severity
  ├─> [Normal] → Slack Alert (Owner only)
  ├─> [Urgent] → Slack Alert (Owner + Manager)
  └─> [Critical] → IF auto_archive_enabled:
                      ├─> HTTP Request: Archive Feature in ProductBoard
                      └─> Slack Alert (Executive notification)
                   ELSE:
                      └─> Slack Alert (Executive approval required)
  ↓
HTTP Request: Log to Neo4j
  └── CREATE violation record with severity, action taken
  ↓
Weekly Report Node (runs on Fridays)
  └─> Aggregate: violations by team, severity distribution
  └─> Slack: Send weekly stale features report to executives
```

### Scoped Instances

**Instance 1: CEO View (Auto-archive Enabled)**
- Name: `TIMEFRAME-02-CEO`
- Scope: All products
- Auto-archive: Enabled (after 30 days)
- Notification: Weekly rollup + critical alerts

**Instance 2: VP Product A (Auto-archive Disabled)**
- Name: `TIMEFRAME-02-VP-ProductA`
- Scope: `product_id=PRODUCT_A_ID`
- Auto-archive: Disabled (manual review)
- Notification: Daily summary

**Instance 3: Manager Team X (Auto-archive Disabled)**
- Name: `TIMEFRAME-02-Manager-TeamX`
- Scope: `team_id=TEAM_X_ID`
- Auto-archive: Disabled
- Notification: Urgent alerts only

## Success Metrics

### Target: <2% Features with Stale Past Timeframes

**Measurement:**
```
stale_features = features with endDate < today AND status != Done
total_active_features = features in active statuses
stale_rate = (stale_features / total_active_features) * 100
```

**Targets:**
- **Week 1**: Establish baseline, no auto-archive
- **Week 2**: <10% stale rate
- **Week 3**: <5% stale rate
- **Week 4**: <2% stale rate (target achieved)
- **Ongoing**: Maintain <2%

### Monitoring Metrics

Track weekly:
- **Total stale features** (count)
- **Stale rate** (percentage)
- **Severity distribution** (normal/urgent/critical)
- **Auto-archived count** (if enabled)
- **Time to resolution** (alert → fix, in days)
- **Repeat violators** (owners with recurring stale features)

### Success Indicators

- Stale rate decreasing week-over-week
- Avg resolution time <3 days for normal, <1 day for urgent
- <5 features reach critical severity per month
- Teams proactively update timeframes before alerts

## ProductBoard API Reference

### List Features with Past End Dates

```http
GET /features?status[]=Discovery&status[]=Backlog&status[]=Planned&status[]=InProgress
```

**Filter Logic (in n8n Code Node):**
```javascript
const today = new Date().toISOString().split('T')[0];

const staleFeatures = features.filter(feature => {
  if (!feature.timeframe || !feature.timeframe.endDate) return false;
  return feature.timeframe.endDate < today;
});
```

### Update Feature Status to Done

```http
PATCH /features/:featureId
Content-Type: application/json

{
  "status": {"name": "Done"}
}
```

### Update Feature Timeframe

```http
PATCH /features/:featureId
Content-Type: application/json

{
  "timeframe": {
    "startDate": "2026-02-01",
    "endDate": "2026-03-31",
    "granularity": "month"
  }
}
```

### Archive Feature

```http
PATCH /features/:featureId
Content-Type: application/json

{
  "archived": true
}
```

## Exceptions & Edge Cases

### Exception 1: Long-Running Features
**Scenario**: Feature spans multiple quarters, end date passed but work continues
**Handling**: Update timeframe with realistic extended end date, add comment explaining delay

### Exception 2: Dependency-Blocked Features
**Scenario**: Feature overdue because blocking dependency delayed
**Handling**: Update timeframe to reflect new reality, link to blocking feature (see Rule 3)

### Exception 3: Paused/On-Hold Features
**Scenario**: Feature postponed indefinitely due to priority change
**Handling**: Archive OR move to "Backlog" with far-future timeframe (Q4 or next year)

### Exception 4: Completed but Not Marked Done
**Scenario**: Feature actually shipped, owner forgot to update status
**Handling**: Change status to "Done", add comment with actual completion date

### Exception 5: Off-by-One Date Issues
**Scenario**: Feature end date is today or yesterday, work wrapping up
**Handling**: Grace period of 2 business days before alerting

## Auto-Archive Policy

### When Auto-Archive Triggers

Auto-archive is **optional** and controlled per scoped instance. When enabled:

**Conditions:**
- Feature endDate > 30 days in the past
- Feature not modified in last 30 days
- Feature status is NOT "Done"
- Feature has NO active dependencies (not blocking other features)

**Action:**
1. Set `archived = true` via API
2. Add comment: "Auto-archived due to stale timeframe (30+ days overdue, no recent updates)"
3. Notify executive via Slack
4. Log to Neo4j for audit trail

**Notification:**
```
🗄️ AUTO-ARCHIVED: [Feature Name]

Reason: Stale timeframe (30+ days overdue, no updates)

Feature: [Name]
Original End Date: [Date]
Status at Archive: [Status]
Owner: [Owner Name]

To restore:
1. Unarchive in ProductBoard
2. Update timeframe to realistic dates
3. Update status appropriately

[Link to feature]
```

### Disabling Auto-Archive

For scoped instances where auto-archive is too aggressive:
- Set `auto_archive_enabled = false` in workflow Set node
- Critical alerts will still fire but no automatic action taken
- Executive must manually review and decide

## Remediation Guidance

### For Feature Owners

**When Alerted:**
1. Review the feature in ProductBoard
2. Determine actual status:
   - ✅ **If complete**: Change status to "Done"
   - ⏰ **If delayed**: Update timeframe to realistic future dates, add comment explaining delay
   - 🗑️ **If abandoned**: Archive the feature
   - 🚫 **If blocked**: Update timeframe, link to blocking feature, add comment
3. Reply to Slack thread confirming action taken

**Best Practices:**
- Update status promptly when work completes
- If delays occur, update timeframes proactively (don't wait for alert)
- Add comments explaining significant date changes
- Communicate delays to stakeholders early

### For Managers

**When Escalated (Urgent/Critical):**
1. Review team's stale features
2. Identify patterns:
   - Underestimating effort?
   - Blocked by dependencies?
   - Scope creep?
   - Abandoned work not cleaned up?
3. Schedule 1:1 with owner if needed
4. Approve auto-archive for truly abandoned features
5. Escalate to leadership if systemic issue (chronic delays)

### For Executives

**Weekly Stale Features Report:**
- Review stale rate trends
- Identify teams with chronic issues
- Approve/reject auto-archive candidates
- Address systemic planning issues (chronic underestimation, dependency management, etc.)

## Related Principles

- **Rule 1 (Timeframe Required)**: Must have timeframe before this rule applies
- **Rule 3 (Blocking Dependencies)**: Delays in blocking features cause downstream delays
- **Rule 4 (Granularity)**: Update granularity when rescheduling (far future = wider granularity)

## Change History

- **2026-01-18**: Initial version, rule activated
- **Future**: Track changes to thresholds (7/30 days), auto-archive policy, alert frequency

---

**Last Updated**: 2026-01-18
**Next Review**: 2026-02-01
