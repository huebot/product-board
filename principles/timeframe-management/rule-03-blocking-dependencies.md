# Rule 3: Blocking Dependencies Must Precede Blocked Items

**Initiative**: Timeframe Management Quality
**Status**: Active
**Workflow**: `TIMEFRAME-03-DependencyConflicts`
**Owner**: CEO/Executive

## Rule Statement

If **Feature A blocks Feature B**, then **Feature A's endDate must be ≤ Feature B's startDate**.

In other words: blocking features must finish **before or when** the blocked features start.

## Rationale

**Why This Matters:**
- Dependency conflicts create **impossible schedules** (blocked work cannot start before blocker finishes)
- Causes cascading delays across the roadmap
- Teams waste time planning work that's blocked
- Stakeholders get unrealistic delivery expectations

**Business Impact:**
- Blocked features start before dependencies ready → work stalls, team idle
- Roadmaps show optimistic timelines that cannot be met
- Engineering teams blocked, context-switching to other work
- Product launches delayed due to unforeseen dependency issues
- Lost trust with stakeholders due to missed commitments

**ProductBoard Native Support:**
- ProductBoard automatically **flags conflicts in red** on roadmaps
- This workflow adds proactive alerting and escalation
- Creates Jira issues for tracking resolution

## Scope

**Applies To:**
- **Entity Type**: Features with dependency relationships
- **Relationship Types**:
  - `isBlockedBy`: Feature has blocking dependencies
  - `isBlocking`: Feature is blocking other features
- **Timeframe Requirement**: Both features must have timeframes defined
- **Exclusions**:
  - Features without dependencies (no relationships)
  - Features without timeframes (handled by Rule 1)
  - Archived features

## Enforcement Type

**Primary**: Validate & Alert
**Secondary**: Create Jira Issue (for conflicts >7 days old)
**Tertiary**: Log to Neo4j (for pattern analysis)

### Validation Logic

```pseudo
FOR EACH feature_b WITH isBlockedBy relationships:
  FOR EACH feature_a IN feature_b.isBlockedBy:
    IF feature_a.timeframe AND feature_b.timeframe THEN
      conflict = feature_a.timeframe.endDate > feature_b.timeframe.startDate

      IF conflict THEN
        days_overlap = feature_a.endDate - feature_b.startDate
        conflict_age = today - MIN(feature_a.lastModified, feature_b.lastModified)

        IF conflict_age > 7 days THEN
          action = "create_jira_issue"
        ELSE
          action = "alert_owners"
        ENDIF

        violation_detected(feature_a, feature_b, days_overlap, action)
      ENDIF
    ENDIF
  ENDFOR
ENDFOR
```

### Conflict Severity Levels

1. **Minor** (1-7 days overlap): Likely planning oversight, alert owners
2. **Moderate** (8-30 days overlap): Significant scheduling issue, alert + escalate to managers
3. **Severe** (30+ days overlap): Major roadmap problem, create Jira issue + executive notification

### Alert Behavior

1. **Daily Check**: Runs every day at 11:00 AM
2. **Alert Both Owners**: Both blocking and blocked feature owners notified
3. **Escalation**: If conflict >7 days old, create Jira issue and alert managers
4. **Neo4j Logging**: Track conflicts for pattern analysis (repeat offenders, teams with chronic issues)

### Alert Content

**Minor Conflict Alert (Owners):**
```
⚠️ Dependency Conflict Detected

Hi [Owner A] and [Owner B],

There's a scheduling conflict between these features:

🚧 **Blocking Feature**: [Feature A Name]
   End Date: [A EndDate]
   Owner: [Owner A]
   Status: [Status A]
   🔗 [Link to Feature A]

⏸️ **Blocked Feature**: [Feature B Name]
   Start Date: [B StartDate]
   Owner: [Owner B]
   Status: [Status B]
   🔗 [Link to Feature B]

❌ **Conflict**: Feature B starts [X] days before Feature A finishes.

**Action Required** (choose one):
1. Delay Feature B's start date to after [A EndDate]
2. Move Feature A's end date earlier (if possible)
3. Remove dependency if not truly blocking

💡 Tip: ProductBoard shows this conflict in red on timeline roadmaps.

Please coordinate and resolve within 7 days to avoid Jira escalation.
```

**Moderate/Severe Conflict Alert (Owners + Managers):**
```
🚨 URGENT: Long-Standing Dependency Conflict

This conflict has existed for [Y] days and requires immediate resolution.

[Same conflict details as above, plus:]

**Impact**:
- [X] days of overlap = impossible schedule
- Feature B team will be blocked

**Escalation**:
- Jira issue created: [JIRA-123]
- Manager review required

cc: [Manager A], [Manager B]
```

**Jira Issue Creation:**
```
Title: [CONFLICT] Feature dependency scheduling conflict

Description:
Dependency conflict detected between:

Blocking Feature: [Feature A Name] ([Link])
  - End Date: [Date]
  - Owner: [Owner A]

Blocked Feature: [Feature B Name] ([Link])
  - Start Date: [Date]
  - Owner: [Owner B]

Conflict: [X] days overlap (blocked feature starts before blocker finishes)

ProductBoard shows this conflict in red on timeline roadmaps.

Action Required:
- Adjust one or both timeframes
- Remove dependency if not truly blocking
- Coordinate between owners

Labels: dependency-conflict, timeframe-issue
Priority: High
```

## Associated Workflows

### Workflow: `TIMEFRAME-03-DependencyConflicts`

**Architecture:**
```
Schedule Trigger (Daily at 11:00 AM)
  ↓
Set Node: Define Scope & Thresholds
  ├── product_filter
  ├── team_filter
  ├── jira_escalation_days = 7
  └── jira_project_key = "ROADMAP"
  ↓
HTTP Request: List Features with Dependencies
  └── URL: /features?has_dependencies=true
  ↓
Code Node: Expand Dependency Relationships
  └── For each feature with isBlockedBy:
       Fetch blocking feature details
       Store: {blocked_feature, blocking_feature}
  ↓
Code Node: Detect Conflicts
  └── For each dependency pair:
       IF blocking.endDate > blocked.startDate:
         conflict = {
           blocking_feature,
           blocked_feature,
           days_overlap: calculate_overlap(),
           severity: determine_severity(days_overlap),
           conflict_age: calculate_age()
         }
  ↓
Switch Node: Route by Severity
  ├─> [Minor] → Slack Alert (Both Owners)
  ├─> [Moderate] → Slack Alert (Owners + Managers)
  └─> [Severe] →
       ├─> Check if Jira issue already exists (query by conflict ID)
       ├─> IF NOT exists:
       │     └─> HTTP Request: Create Jira Issue
       └─> Slack Alert (Owners + Managers + link to Jira)
  ↓
HTTP Request: Log to Neo4j
  └── CREATE conflict_violation node with:
       - blocking_feature_id
       - blocked_feature_id
       - days_overlap
       - detected_date
       - severity
       - jira_issue_id (if created)
  ↓
Weekly Report Node (Fridays)
  └─> Neo4j Query: Aggregate conflicts by team, identify patterns
  └─> Slack: Send dependency health report to executives
```

### Scoped Instances

**Instance 1: CEO View**
- Name: `TIMEFRAME-03-CEO`
- Scope: All products
- Jira Creation: Enabled
- Notification: Weekly rollup + severe conflicts

**Instance 2: VP Product A**
- Name: `TIMEFRAME-03-VP-ProductA`
- Scope: `product_id=PRODUCT_A_ID` (both features in dependency)
- Jira Creation: Enabled
- Notification: Daily summary

**Instance 3: Manager Team X**
- Name: `TIMEFRAME-03-Manager-TeamX`
- Scope: `team_id=TEAM_X_ID` (either feature owned by Team X)
- Jira Creation: Disabled (managers resolve directly)
- Notification: Immediate alerts

## Success Metrics

### Target: 0 Unresolved Dependency Conflicts >7 Days Old

**Measurement:**
```
total_conflicts = count of features with overlapping dependency timeframes
unresolved_7day = conflicts detected >7 days ago, not yet fixed
unresolved_rate = (unresolved_7day / total_conflicts) * 100
```

**Targets:**
- **Week 1**: Establish baseline, identify all conflicts
- **Week 2**: Resolve 50% of conflicts
- **Week 3**: Resolve 80% of conflicts
- **Week 4**: 0 conflicts >7 days old (target achieved)
- **Ongoing**: Maintain 0 long-standing conflicts

### Monitoring Metrics

Track weekly:
- **Total conflicts detected** (count)
- **Conflicts by severity** (minor/moderate/severe)
- **Unresolved conflicts >7 days** (count)
- **Avg time to resolution** (days from alert to fix)
- **Jira issues created** (count)
- **Repeat conflict patterns** (same feature pairs recurring)
- **Teams with most conflicts** (identify systemic issues)

### Success Indicators

- New conflicts resolved within 3 days on average
- <5 Jira issues created per month (indicates proactive resolution)
- Teams coordinate timeframes before conflicts appear
- Managers report improved dependency management

## ProductBoard API Reference

### Query Features with Dependencies

```http
GET /features?expand=isBlockedBy,isBlocking
```

**Response Fields Needed:**
- `id` - Feature identifier
- `name` - Feature title
- `status.name` - Current status
- `timeframe.startDate` - Start date
- `timeframe.endDate` - End date
- `owner.email` - Owner identifier
- `isBlockedBy[]` - Array of blocking feature IDs
- `isBlocking[]` - Array of blocked feature IDs

### Detect Conflict Logic

```javascript
function hasConflict(blockingFeature, blockedFeature) {
  if (!blockingFeature.timeframe || !blockedFeature.timeframe) return false;
  if (!blockingFeature.timeframe.endDate || !blockedFeature.timeframe.startDate) return false;

  const blockingEnd = new Date(blockingFeature.timeframe.endDate);
  const blockedStart = new Date(blockedFeature.timeframe.startDate);

  return blockingEnd > blockedStart;
}

function calculateOverlap(blockingEnd, blockedStart) {
  const diffTime = Math.abs(blockingEnd - blockedStart);
  const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24));
  return diffDays;
}
```

### Update Feature Timeframe to Resolve

```http
PATCH /features/:featureId
Content-Type: application/json

{
  "timeframe": {
    "startDate": "2026-04-01",  // Delayed to after blocker finishes
    "endDate": "2026-05-31",
    "granularity": "month"
  }
}
```

### Remove Dependency

```http
PATCH /features/:featureId
Content-Type: application/json

{
  "isBlockedBy": []  // Clear all blocking dependencies
}
```

## Jira Integration

### Create Conflict Issue

```http
POST https://your-domain.atlassian.net/rest/api/3/issue
Authorization: Bearer {jira_token}
Content-Type: application/json

{
  "fields": {
    "project": {"key": "ROADMAP"},
    "issuetype": {"name": "Task"},
    "summary": "[CONFLICT] Dependency scheduling conflict: [Feature A] blocks [Feature B]",
    "description": {
      "type": "doc",
      "version": 1,
      "content": [
        {
          "type": "paragraph",
          "content": [{"type": "text", "text": "[Conflict details as markdown]"}]
        }
      ]
    },
    "priority": {"name": "High"},
    "labels": ["dependency-conflict", "timeframe-issue"],
    "customfield_10001": "https://app.productboard.com/feature/123"  // ProductBoard link
  }
}
```

### Check if Issue Already Exists

Query Jira by labels and feature IDs to avoid duplicate issues:

```http
GET /rest/api/3/search?jql=labels=dependency-conflict AND text~"[Feature A ID]" AND text~"[Feature B ID]" AND status!=Done
```

## Neo4j Pattern Analysis

### Log Conflict to Graph

```cypher
MERGE (blocking:Feature {id: $blocking_feature_id})
MERGE (blocked:Feature {id: $blocked_feature_id})
CREATE (conflict:DependencyConflict {
  detected_date: datetime(),
  days_overlap: $days_overlap,
  severity: $severity,
  jira_issue_id: $jira_issue_id
})
CREATE (blocking)-[:BLOCKS]->(blocked)
CREATE (conflict)-[:INVOLVES_BLOCKING]->(blocking)
CREATE (conflict)-[:INVOLVES_BLOCKED]->(blocked)
```

### Query Repeat Offenders

```cypher
MATCH (f:Feature)-[:BLOCKS]->(blocked)
WHERE f.conflict_count > 3
RETURN f.id, f.name, f.owner, f.conflict_count
ORDER BY f.conflict_count DESC
LIMIT 10
```

### Query Team Patterns

```cypher
MATCH (conflict:DependencyConflict)-[:INVOLVES_BLOCKING|INVOLVES_BLOCKED]->(f:Feature)
WHERE f.team = $team_id
RETURN count(conflict) AS team_conflicts
```

## Exceptions & Edge Cases

### Exception 1: Soft Dependencies
**Scenario**: Dependency is "nice to have" but not strictly blocking
**Handling**: Remove formal `isBlockedBy` relationship, use tags or comments instead

### Exception 2: Parallel Work
**Scenario**: Features overlap but teams can work in parallel (e.g., frontend/backend)
**Handling**: Remove dependency or adjust timeframes to reflect parallel work

### Exception 3: Partial Blocking
**Scenario**: Feature B can start before A fully completes (e.g., A finishes design, B starts implementation)
**Handling**: Break A into subfeatures, only link the truly blocking subfeature

### Exception 4: Same-Day Boundary
**Scenario**: Blocking feature ends on same day blocked feature starts
**Handling**: No conflict (endDate == startDate is acceptable)

### Exception 5: Cross-Team Dependencies
**Scenario**: Dependency between teams with different planning horizons
**Handling**: Requires coordination at manager/VP level, may need buffer time

## Remediation Guidance

### For Feature Owners

**When Alerted:**
1. Review both features in ProductBoard
2. Verify dependency is still valid:
   - Is Feature A truly blocking Feature B?
   - Can work happen in parallel?
3. Coordinate with other owner:
   - Can A finish earlier?
   - Can B start later?
   - Can dependency be removed?
4. Update timeframes or dependencies in ProductBoard
5. Confirm resolution in Slack thread

**Best Practices:**
- Add dependencies early in planning
- Review dependency timeframes weekly
- Add buffer time for cross-team dependencies
- Communicate changes to dependent feature owners
- Use ProductBoard's timeline view to visualize dependencies

### For Managers

**When Escalated:**
1. Review Jira issue and ProductBoard roadmap
2. Convene both owners to align on resolution
3. Identify root cause:
   - Underestimating blocker effort?
   - Overly optimistic blocked start date?
   - Invalid dependency?
4. Facilitate decision:
   - Adjust timelines (which feature moves?)
   - Remove dependency if appropriate
   - Add resources to unblock faster?
5. Update Jira issue with resolution plan
6. Monitor for recurrence

### For Executives

**Weekly Dependency Health Report:**
- Review total conflicts and trends
- Identify teams with chronic dependency issues
- Address systemic problems:
  - Poor cross-team coordination?
  - Unrealistic planning assumptions?
  - Missing technical architecture clarity?
- Escalate to leadership if blocking major initiatives

## Related Principles

- **Rule 1 (Timeframe Required)**: Both features need timeframes for this rule to apply
- **Rule 2 (Past Timeframes)**: Overdue blockers cause downstream delays
- **Rule 5 (Capacity)**: Resolving conflicts may require adjusting team capacity

## Change History

- **2026-01-18**: Initial version, rule activated
- **Future**: Track changes to overlap thresholds, Jira integration, Neo4j queries

---

**Last Updated**: 2026-01-18
**Next Review**: 2026-02-01
