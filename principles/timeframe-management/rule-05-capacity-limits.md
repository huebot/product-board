# Rule 5: No Owner/Team Overload in Same Timeframe

**Initiative**: Timeframe Management Quality
**Status**: Active
**Workflow**: `TIMEFRAME-05-CapacityCheck`
**Owner**: CEO/Executive

## Rule Statement

To prevent capacity overcommitment:

- **Per Owner**: No owner should have >5 features planned in the same month
- **Per Team**: No team should have >15 features planned in the same month

Features counted must:
- Have day or month granularity timeframes
- Be in "Planned for delivery" or "In progress" status
- Overlap with the evaluated month (startDate or endDate falls within month)

## Rationale

**Why This Matters:**
- **Prevent burnout**: Too many concurrent features overwhelm individuals
- **Realistic planning**: Helps teams say "no" to overcommitment
- **Quality over quantity**: Fewer concurrent features = better focus and quality
- **Early warning system**: Identifies capacity issues before they become crises

**Business Impact:**
- Overcommitted owners → missed deadlines, rushed work, burnout
- Overcommitted teams → quality issues, technical debt, morale problems
- Unrealistic roadmaps → stakeholder disappointment, lost credibility
- Hidden capacity constraints → last-minute scrambles to replan

## Scope

**Applies To:**
- **Entity Type**: Features with timeframes
- **Statuses**: Active execution statuses:
  - "Planned for delivery"
  - "In progress"
- **Timeframe Requirements**:
  - Granularity: `day` or `month` (excludes `quarter` and `year` as too vague)
  - Timeframe overlaps with evaluated month
- **Exclusions**:
  - Features in "Discovery", "Backlog", "Done" (not actively being worked)
  - Features with quarter/year granularity (tentative, not committed)
  - Subfeatures (counted under parent feature)
  - Archived features

## Enforcement Type

**Primary**: Validate & Alert
**Secondary**: Report (capacity heatmap for managers)
**Tertiary**: Recommendations (suggest spreading work across timeframes)

### Validation Logic

```pseudo
# Check owner capacity
FOR EACH owner:
  FOR EACH month IN next_6_months:
    features_in_month = COUNT features WHERE:
      - owner = current_owner
      - status IN ["Planned for delivery", "In progress"]
      - granularity IN ["day", "month"]
      - (startDate in month OR endDate in month)

    IF features_in_month > 5 THEN
      violation_detected(owner, month, features_in_month, "owner_overload")
    ENDIF
  ENDFOR
ENDFOR

# Check team capacity
FOR EACH team:
  FOR EACH month IN next_6_months:
    features_in_month = COUNT features WHERE:
      - team = current_team
      - status IN ["Planned for delivery", "In progress"]
      - granularity IN ["day", "month"]
      - (startDate in month OR endDate in month)

    IF features_in_month > 15 THEN
      violation_detected(team, month, features_in_month, "team_overload")
    ENDIF
  ENDFOR
ENDFOR
```

### Capacity Thresholds

**Owner Limits:**
- **Comfortable**: ≤3 features per month (green)
- **At Capacity**: 4-5 features per month (yellow)
- **Overloaded**: >5 features per month (red, alert triggered)

**Team Limits:**
- **Comfortable**: ≤10 features per month (green)
- **At Capacity**: 11-15 features per month (yellow)
- **Overloaded**: >15 features per month (red, alert triggered)

**Rationale for Thresholds:**
- Assumes average feature = 1-2 weeks of work
- Owner can handle 2-3 features actively, buffer for meetings/interruptions
- Team of 5 = ~10-15 features total (2-3 per person)

### Alert Behavior

1. **Daily Check**: Runs every day at 2:00 PM
2. **Look-Ahead**: Check next 6 months (rolling window)
3. **Alert Targets**:
   - **Owner**: If personally overloaded
   - **Manager**: If team member or team overloaded
   - **Executive**: Monthly capacity health report

### Alert Content

**Owner Overload Alert:**
```
⚠️ Capacity Warning: [Month] is Overloaded

Hi [Owner],

You have [Count] features planned for [Month YYYY], exceeding the recommended limit of 5.

**Features in [Month]:**
1. [Feature Name] - [StartDate] to [EndDate] - Status: [Status] 🔗
2. [Feature Name] - [StartDate] to [EndDate] - Status: [Status] 🔗
...

**Recommendations:**
1. Defer lower-priority features to later months
2. Discuss with manager if workload is unsustainable
3. Break large features into subfeatures across multiple months
4. Delegate or share ownership if possible

💡 Realistic capacity planning helps maintain quality and prevent burnout.

[Link to capacity view in ProductBoard]
```

**Team Overload Alert (Manager):**
```
🚨 Team Capacity Warning: [Month] Overload

Team: [Team Name]
Manager: [Manager Name]
Month: [Month YYYY]
Feature Count: [Count] (limit: 15)

**Capacity Breakdown by Owner:**
- [Owner 1]: [Count] features
- [Owner 2]: [Count] features
- [Owner 3]: [Count] features
...

**Recommendations:**
1. Review priorities with team
2. Defer lower-priority features
3. Discuss with product/leadership if all work is critical
4. Consider adding capacity or reducing scope

**Next Steps:**
- Schedule capacity planning discussion
- Update feature timeframes in ProductBoard
- Communicate changes to stakeholders

[Link to team capacity heatmap]
```

**Monthly Capacity Health Report (Executive):**
```
📊 Monthly Capacity Health Report

Period: [Month YYYY]
Generated: [Date]

**Overall Health:**
- Teams at or over capacity: [Count] / [Total Teams]
- Owners overloaded: [Count] / [Total Owners]
- Avg features per owner: [Number]
- Avg features per team: [Number]

**Teams Over Capacity:**
| Team | Feature Count | Status |
|------|--------------|--------|
| Team A | 22 | 🔴 Critical |
| Team B | 17 | 🔴 Overloaded |
| Team C | 14 | 🟡 At Capacity |

**Owners Over Capacity:**
| Owner | Team | Feature Count | Status |
|-------|------|--------------|--------|
| John Doe | Team A | 8 | 🔴 Critical |
| Jane Smith | Team A | 7 | 🔴 Overloaded |
| ... | ... | ... | ... |

**Trends:**
- [Improving/Worsening/Stable] compared to last month
- [Team X] consistently overloaded (3 months)

**Recommendations:**
- Address Team A capacity (22 features, 7+ months overload)
- Review hiring needs for overloaded teams
- Audit feature scope (are features too small?)

[Link to detailed capacity dashboard]
```

## Associated Workflows

### Workflow: `TIMEFRAME-05-CapacityCheck`

**Architecture:**
```
Schedule Trigger (Daily at 2:00 PM)
  ↓
Set Node: Define Scope & Thresholds
  ├── product_filter
  ├── team_filter
  ├── look_ahead_months = 6
  ├── owner_limit = 5
  └── team_limit = 15
  ↓
HTTP Request: List Features in Active Statuses
  └── URL: /features?status[]=Planned&status[]=InProgress&granularity[]=day&granularity[]=month
  ↓
Code Node: Group Features by Owner + Month
  └── For each feature:
       FOR month IN months_overlapping(feature.timeframe):
         owner_month_map[owner][month].push(feature)
       ENDFOR
  ↓
Code Node: Group Features by Team + Month
  └── Similar logic for teams
  ↓
Code Node: Detect Overload
  └── For each owner_month:
       IF count > owner_limit:
         overload_violations.push({owner, month, count, features})
  └── For each team_month:
       IF count > team_limit:
         overload_violations.push({team, month, count, features})
  ↓
Switch Node: Route by Violation Type
  ├─> [Owner Overload] → Slack Alert (Owner + Manager)
  └─> [Team Overload] → Slack Alert (Manager + Executive if critical)
  ↓
HTTP Request: Log to Neo4j
  └── CREATE capacity_violation records
  └── CREATE capacity_snapshot (monthly aggregate)
  ↓
Monthly Report Node (1st of each month)
  └─> Neo4j Query: Aggregate capacity trends (6-month view)
  └─> Generate Capacity Heatmap (CSV/JSON)
  └─> Slack: Send executive capacity health report
```

### Scoped Instances

**Instance 1: CEO View**
- Name: `TIMEFRAME-05-CEO`
- Scope: All products, all teams
- Notification: Monthly executive report only

**Instance 2: VP Product A**
- Name: `TIMEFRAME-05-VP-ProductA`
- Scope: `product_id=PRODUCT_A_ID`
- Notification: Weekly team overload alerts

**Instance 3: Manager Team X**
- Name: `TIMEFRAME-05-Manager-TeamX`
- Scope: `team_id=TEAM_X_ID`
- Notification: Daily owner/team alerts

## Success Metrics

### Target: <10% Owners/Teams Exceed Capacity Limits

**Measurement:**
```
overloaded_owners = count of owners exceeding 5 features in any month (next 6 months)
total_active_owners = count of owners with features in active statuses
owner_overload_rate = (overloaded_owners / total_active_owners) * 100

# Similar for teams
overloaded_teams = count of teams exceeding 15 features in any month
team_overload_rate = (overloaded_teams / total_teams) * 100
```

**Targets:**
- **Week 1**: Establish baseline
- **Week 4**: <30% overload rate
- **Week 8**: <20% overload rate
- **Week 12**: <10% overload rate (target achieved)
- **Ongoing**: Maintain <10%

### Monitoring Metrics

Track weekly:
- **Owner overload rate** (percentage)
- **Team overload rate** (percentage)
- **Avg features per owner** (per month)
- **Avg features per team** (per month)
- **Peak capacity months** (which months have most overload)
- **Chronic offenders** (owners/teams repeatedly overloaded)
- **Capacity distribution** (histogram of features per owner)

Track monthly:
- **Capacity trends** (6-month rolling view)
- **Correlation with missed deadlines** (overload → delays?)
- **Team feedback** (workload surveys)

### Success Indicators

- Overload rate decreasing month-over-month
- Teams proactively spread work across timeframes
- Managers use capacity data for planning decisions
- Reduced last-minute timeline changes
- Improved team morale and quality

## ProductBoard API Reference

### Query Features in Active Statuses

```http
GET /features?status[]=Planned+for+delivery&status[]=In+progress&expand=owner,teams,timeframe
```

**Response Fields Needed:**
- `id` - Feature identifier
- `name` - Feature title
- `status.name` - Current status
- `timeframe.startDate` - ISO 8601 date
- `timeframe.endDate` - ISO 8601 date
- `timeframe.granularity` - Must be `day` or `month`
- `owner.email` - Owner identifier
- `teams[].id` - Team identifiers

### Calculate Month Overlap

```javascript
function getOverlappingMonths(startDate, endDate) {
  const months = [];
  let current = new Date(startDate);
  const end = new Date(endDate);

  while (current <= end) {
    const yearMonth = `${current.getFullYear()}-${String(current.getMonth() + 1).padStart(2, '0')}`;
    if (!months.includes(yearMonth)) {
      months.push(yearMonth);
    }
    current.setMonth(current.getMonth() + 1);
  }

  return months;
}
```

### Group Features by Owner and Month

```javascript
function groupByOwnerMonth(features) {
  const ownerMonthMap = {};

  features.forEach(feature => {
    if (!feature.owner || !feature.timeframe) return;
    if (!['day', 'month'].includes(feature.timeframe.granularity)) return;

    const owner = feature.owner.email;
    const months = getOverlappingMonths(
      feature.timeframe.startDate,
      feature.timeframe.endDate
    );

    months.forEach(month => {
      if (!ownerMonthMap[owner]) ownerMonthMap[owner] = {};
      if (!ownerMonthMap[owner][month]) ownerMonthMap[owner][month] = [];
      ownerMonthMap[owner][month].push(feature);
    });
  });

  return ownerMonthMap;
}
```

### Detect Overload

```javascript
function detectOwnerOverload(ownerMonthMap, limit = 5) {
  const violations = [];

  Object.entries(ownerMonthMap).forEach(([owner, months]) => {
    Object.entries(months).forEach(([month, features]) => {
      if (features.length > limit) {
        violations.push({
          owner,
          month,
          featureCount: features.length,
          features: features.map(f => ({id: f.id, name: f.name}))
        });
      }
    });
  });

  return violations;
}
```

## Neo4j Capacity Analysis

### Log Capacity Violation

```cypher
MERGE (owner:Owner {email: $owner_email})
CREATE (violation:CapacityViolation {
  month: $month,
  feature_count: $feature_count,
  detected_date: datetime(),
  limit: $limit,
  type: 'owner_overload'
})
CREATE (owner)-[:HAS_VIOLATION]->(violation)

FOREACH (feature_id IN $feature_ids |
  MERGE (f:Feature {id: feature_id})
  CREATE (violation)-[:INVOLVES_FEATURE]->(f)
)
```

### Create Monthly Capacity Snapshot

```cypher
MERGE (snapshot:CapacitySnapshot {month: $month, created: date()})
SET snapshot.total_owners = $total_owners,
    snapshot.overloaded_owners = $overloaded_owners,
    snapshot.total_teams = $total_teams,
    snapshot.overloaded_teams = $overloaded_teams,
    snapshot.avg_features_per_owner = $avg_features_per_owner
```

### Query Chronic Overload

```cypher
MATCH (owner:Owner)-[:HAS_VIOLATION]->(v:CapacityViolation)
WHERE v.detected_date > datetime() - duration({months: 3})
WITH owner, count(v) AS violation_count
WHERE violation_count >= 3
RETURN owner.email, violation_count
ORDER BY violation_count DESC
```

### Generate Capacity Heatmap

```cypher
MATCH (snapshot:CapacitySnapshot)
WHERE snapshot.month >= $start_month AND snapshot.month <= $end_month
RETURN snapshot.month AS month,
       snapshot.overloaded_owners AS overloaded_owners,
       snapshot.overloaded_teams AS overloaded_teams,
       snapshot.avg_features_per_owner AS avg_per_owner
ORDER BY snapshot.month
```

## Exceptions & Edge Cases

### Exception 1: Shared Ownership
**Scenario**: Multiple owners collaborate on single feature (e.g., frontend + backend)
**Handling**: Count feature for each owner, OR use custom "effort %" field if available

### Exception 2: Small Features
**Scenario**: Features are very small (1-2 days), 5/month limit too restrictive
**Handling**: Adjust thresholds per team (e.g., Team X limit = 10), OR use effort/size field instead of count

### Exception 3: Long-Running Features
**Scenario**: Feature spans 6 months, counted in every month
**Handling**: Expected behavior (feature consumes capacity across all months), OR break into subfeatures

### Exception 4: Unplanned Work
**Scenario**: Bugs, urgent requests, support work not tracked in ProductBoard
**Handling**: Capacity limits account for ~40% unplanned work buffer (5 features = ~60% planned capacity)

### Exception 5: Part-Time Team Members
**Scenario**: Owner is part-time or split across teams
**Handling**: Adjust individual thresholds (e.g., 50% time = 2-3 feature limit)

### Exception 6: Research/Discovery Work
**Scenario**: "Features" in Discovery status consuming significant time
**Handling**: Excluded from Rule 5 scope, OR add custom "Discovery capacity" check

## Remediation Guidance

### For Feature Owners

**When Alerted:**
1. Review features planned for overloaded month
2. Identify deferrable features:
   - Which are lower priority?
   - Which can move to adjacent months?
   - Which can be descoped or delegated?
3. Coordinate with manager:
   - If all work is critical, request help or scope reduction
   - If deferrable, update timeframes in ProductBoard
4. Update ProductBoard:
   - Move features to later months
   - Adjust timeframes to spread work
5. Confirm resolution in Slack thread

**Best Practices:**
- Review capacity during sprint/quarterly planning
- Push back on new commitments when at capacity
- Break large features into smaller, sequential pieces
- Communicate capacity constraints early

### For Managers

**When Team/Owner Overloaded:**
1. Review capacity alert details
2. Convene capacity planning discussion:
   - Are all features truly necessary in that month?
   - Can priorities be adjusted?
   - Is team understaffed for workload?
3. Facilitate decisions:
   - Defer lower-priority features
   - Add capacity (hire, borrow from other team)
   - Reduce scope (MVP approach)
   - Push back on stakeholder requests
4. Update ProductBoard roadmap
5. Communicate changes to stakeholders
6. Monitor for recurrence (chronic overload = structural issue)

### For Executives

**Monthly Capacity Health Review:**
1. Review teams consistently overloaded
2. Identify root causes:
   - Under-resourced teams?
   - Over-optimistic planning?
   - Scope creep?
   - Unrealistic stakeholder demands?
3. Strategic interventions:
   - Hire for overloaded teams
   - Reprioritize organizational goals
   - Improve estimation and planning processes
   - Empower teams to say "no"
4. Celebrate teams with healthy capacity

## Capacity Planning Best Practices

### Healthy Capacity Distribution

**Ideal State:**
- 60% planned feature work (tracked in ProductBoard)
- 20% unplanned work (bugs, urgent requests)
- 20% buffer (meetings, learning, documentation, interruptions)

**Rule 5 Enforces:**
- ≤5 features/month per owner ≈ 60% planned capacity
- Leaves room for unplanned work and buffer

### Spreading Work Across Timeframes

**Instead of:**
```
Month 1: 8 features
Month 2: 0 features
Month 3: 7 features
```

**Aim for:**
```
Month 1: 4 features
Month 2: 5 features
Month 3: 4 features
```

**Benefits:**
- Sustainable pace
- Easier to handle unplanned work
- Better quality outcomes
- Reduced context switching

### Using Capacity Data for Planning

**During Sprint/Quarterly Planning:**
1. Check current capacity (use ProductBoard timeline view)
2. Identify overloaded months
3. Adjust priorities and timeframes before committing
4. Get manager approval for changes
5. Communicate to stakeholders

**During Roadmap Reviews:**
1. Use capacity heatmap to assess feasibility
2. Identify under-utilized months (opportunity to pull work forward)
3. Balance workload across teams and time
4. Make data-driven staffing decisions

## Related Principles

- **Rule 1 (Timeframe Required)**: Must have timeframes before capacity can be assessed
- **Rule 3 (Blocking Dependencies)**: Dependencies affect when work can actually be done
- **Rule 4 (Granularity)**: Only day/month granularity features count toward capacity (committed work)

## Customization by Team

Different teams may need different thresholds:

| Team Type | Owner Limit | Team Limit | Rationale |
|-----------|-------------|------------|-----------|
| Backend Engineering | 5 | 15 | Default (complex features) |
| Frontend Engineering | 7 | 20 | Smaller, faster features |
| Design | 4 | 10 | Fewer concurrent projects |
| Data Science | 3 | 8 | Research-heavy, long features |

Adjust thresholds in workflow Set node per scoped instance.

## Change History

- **2026-01-18**: Initial version, rule activated
  - Owner limit: 5 features/month
  - Team limit: 15 features/month
  - Only day/month granularity features counted
- **Future**: Track threshold adjustments per team, effort-based capacity (if available)

---

**Last Updated**: 2026-01-18
**Next Review**: 2026-03-01 (allow 6 weeks for adoption before tuning)
