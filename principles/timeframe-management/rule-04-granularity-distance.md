# Rule 4: Timeframe Granularity Matches Distance

**Initiative**: Timeframe Management Quality
**Status**: Active
**Workflow**: `TIMEFRAME-04-GranularityValidation`
**Owner**: CEO/Executive

## Rule Statement

Timeframe granularity must match the distance from today:

- **Near-term** (starting within 1 quarter / 3 months): Use `day` granularity
- **Mid-term** (starting within 6 months): Use `month` granularity
- **Far-future** (starting >6 months): Use `quarter` or `year` granularity

## Rationale

**Why This Matters:**
- **Near-term precision**: Upcoming work needs specific dates for sprint planning, resource allocation, and coordination
- **Far-future flexibility**: Distant work is uncertain, false precision creates misleading commitments
- **Cognitive overhead**: Day-level dates for Q4 next year add noise without value
- **Roadmap clarity**: Appropriate granularity helps stakeholders understand confidence level

**Business Impact:**
- Wrong granularity → unrealistic expectations
- Day-level dates for distant features → teams feel locked into premature commitments
- Quarter-level dates for near work → insufficient planning detail for execution
- Roadmaps appear either overly vague or falsely precise

## Scope

**Applies To:**
- **Entity Type**: Features with timeframes
- **Statuses**: All statuses with timeframes (not just active)
- **Exclusions**:
  - Features without timeframes (handled by Rule 1)
  - Archived features

## Enforcement Type

**Primary**: Validate & Alert
**Secondary**: Report (weekly granularity compliance)

### Validation Logic

```pseudo
today = current_date()

FOR EACH feature WITH timeframe:
  days_until_start = feature.timeframe.startDate - today

  # Determine expected granularity based on distance
  IF days_until_start <= 90 THEN  # Within 1 quarter
    expected_granularity = "day"
  ELSE IF days_until_start <= 180 THEN  # Within 6 months
    expected_granularity = "month"
  ELSE  # > 6 months
    expected_granularity IN ["quarter", "year"]
  ENDIF

  actual_granularity = feature.timeframe.granularity

  IF actual_granularity != expected_granularity THEN
    severity = determine_severity(days_until_start, actual_granularity)
    violation_detected(feature, expected_granularity, actual_granularity, severity)
  ENDIF
ENDFOR
```

### Violation Severity

1. **Minor**:
   - Far-future using `month` instead of `quarter` (acceptable, just suboptimal)
   - Near-term using `month` instead of `day` (within 30 days of start)

2. **Moderate**:
   - Near-term (starting this quarter) using `quarter` or `year`
   - Mid-term using `day` or `year`

3. **Severe**:
   - Near-term (starting this month) using `quarter` or `year` (way too vague)
   - Far-future (>1 year) using `day` (way too precise)

### Alert Behavior

1. **Weekly Check**: Runs every Monday at 9:00 AM (not daily, low urgency)
2. **Batch Alerts**: Group violations by owner, send one alert per owner per week
3. **Educational Tone**: Focus on explaining "why" granularity matters
4. **No Escalation**: Violations don't escalate to managers (unless repeat offender)

### Alert Content

**Violation Alert (Owner):**
```
💡 Timeframe Granularity Recommendation

Hi [Owner],

[Count] of your features could benefit from granularity adjustments:

---
**Near-term features (need day-level dates):**

📅 [Feature Name]
   Current: [StartDate] to [EndDate] (quarter granularity)
   Recommendation: Update to day-level dates
   Why: Starting in [X] days, team needs specific dates for sprint planning
   🔗 [Link]

---
**Far-future features (consider quarter/year level):**

📅 [Feature Name]
   Current: [StartDate] to [EndDate] (day granularity)
   Recommendation: Update to quarter or year level
   Why: Starting in [X] months, day-level dates create false precision
   🔗 [Link]

---

**Granularity Guidelines:**
- Starting within 3 months → day granularity
- Starting within 6 months → month granularity
- Starting >6 months → quarter or year granularity

💡 This helps teams focus on near-term details while keeping far-future plans flexible.

Questions? Reach out to [Manager/Product Ops]
```

**Weekly Report (Managers):**
```
📊 Weekly Timeframe Granularity Report

Team: [Team Name]
Week: [Date Range]

**Summary:**
- Total features reviewed: [Count]
- Granularity violations: [Count] ([%]%)
- Trends: [Increasing/Decreasing/Stable]

**Breakdown:**
- Near-term needing day-level: [Count]
- Far-future needing quarter/year: [Count]

**Action Items:**
- Review features with owners during planning
- Update ProductBoard roadmap views

[Link to detailed report]
```

## Associated Workflows

### Workflow: `TIMEFRAME-04-GranularityValidation`

**Architecture:**
```
Schedule Trigger (Weekly: Monday at 9:00 AM)
  ↓
Set Node: Define Scope & Thresholds
  ├── product_filter
  ├── team_filter
  ├── owner_filter
  ├── near_term_days = 90  # 3 months
  ├── mid_term_days = 180  # 6 months
  └── batch_alerts = true  # Group by owner
  ↓
HTTP Request: List Features with Timeframes
  └── URL: /features?has_timeframe=true
  ↓
Code Node: Calculate Days Until Start
  └── For each feature:
       days_until_start = startDate - today
       expected_granularity = map_distance_to_granularity(days_until_start)
       actual_granularity = feature.timeframe.granularity
  ↓
Code Node: Detect Granularity Violations
  └── Filter: actual_granularity != expected_granularity
  └── Categorize by severity (minor/moderate/severe)
  ↓
Code Node: Group by Owner
  └── Create: {
       owner_id: {
         near_term_needing_day: [...],
         far_future_needing_quarter: [...]
       }
     }
  ↓
Loop: For Each Owner with Violations
  └─> Slack Alert (Educational, with recommendations)
  ↓
HTTP Request: Log to Neo4j
  └── CREATE granularity_violation records
  ↓
Weekly Report Node
  └─> Aggregate: violations by team, severity distribution
  └─> Slack: Send weekly granularity health report to managers
```

### Scoped Instances

**Instance 1: CEO View**
- Name: `TIMEFRAME-04-CEO`
- Scope: All products
- Notification: Monthly executive summary only

**Instance 2: VP Product A**
- Name: `TIMEFRAME-04-VP-ProductA`
- Scope: `product_id=PRODUCT_A_ID`
- Notification: Weekly team summary

**Instance 3: Manager Team X**
- Name: `TIMEFRAME-04-Manager-TeamX`
- Scope: `team_id=TEAM_X_ID`
- Notification: Weekly alerts to owners

## Success Metrics

### Target: >90% Features Follow Granularity Rules

**Measurement:**
```
total_features_with_timeframes = count of features with timeframes
correct_granularity = count of features with appropriate granularity
compliance_rate = (correct_granularity / total_features_with_timeframes) * 100
```

**Targets:**
- **Week 1**: Establish baseline
- **Week 4**: >70% compliance
- **Week 8**: >90% compliance (target achieved)
- **Ongoing**: Maintain >90%

### Monitoring Metrics

Track weekly:
- **Compliance rate** (percentage)
- **Violations by type**:
  - Near-term needing day-level
  - Mid-term needing month-level
  - Far-future needing quarter/year-level
- **Teams with highest compliance** (recognize good practices)
- **Teams needing support** (offer training)

### Success Indicators

- Compliance improving week-over-week
- Teams update granularity when features move into near-term
- Roadmaps easier to read (less clutter in far-future)
- Stakeholders understand confidence levels better

## ProductBoard API Reference

### Query Features with Timeframes

```http
GET /features?expand=timeframe
```

**Response Fields Needed:**
- `id` - Feature identifier
- `name` - Feature title
- `timeframe.startDate` - ISO 8601 date
- `timeframe.endDate` - ISO 8601 date
- `timeframe.granularity` - `day`, `month`, `quarter`, `year`
- `owner.email` - Owner identifier

### Calculate Days Until Start

```javascript
function daysUntilStart(startDate) {
  const today = new Date();
  const start = new Date(startDate);
  const diffTime = start - today;
  const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24));
  return diffDays;
}
```

### Determine Expected Granularity

```javascript
function expectedGranularity(daysUntilStart) {
  if (daysUntilStart <= 90) return "day";        // Within 3 months
  if (daysUntilStart <= 180) return "month";     // Within 6 months
  return ["quarter", "year"];                     // > 6 months
}
```

### Update Feature Timeframe Granularity

```http
PATCH /features/:featureId
Content-Type: application/json

{
  "timeframe": {
    "startDate": "2026-02-01",
    "endDate": "2026-02-28",
    "granularity": "day"  # Update to appropriate granularity
  }
}
```

**Note**: Changing granularity may require adjusting date precision:
- `day` → specific dates like "2026-02-15"
- `month` → first day of month like "2026-02-01"
- `quarter` → first day of quarter like "2026-04-01"
- `year` → first day of year like "2026-01-01"

## Exceptions & Edge Cases

### Exception 1: Fixed Deadline Features
**Scenario**: Far-future feature with hard external deadline (conference, contract, regulatory)
**Handling**: Allow `day` granularity even if >6 months out, add tag "fixed-deadline"

### Exception 2: Long-Running Features
**Scenario**: Feature spans multiple quarters, starts soon
**Handling**: Use `day` granularity for start date, `month` or `quarter` for end date

### Exception 3: Dependency-Driven Dates
**Scenario**: Feature timeframe depends on blocker, which has wider granularity
**Handling**: Match blocker's granularity or use wider, add comment explaining dependency

### Exception 4: Rolling Wave Planning
**Scenario**: Team plans 1 quarter ahead at day level, rest at quarter level
**Handling**: Acceptable strategy, update granularity as features move into near-term

### Exception 5: Transitioning Granularity
**Scenario**: Feature moves from far-future to near-term, granularity not yet updated
**Handling**: Alert triggers, owner updates during normal planning cycles

## Remediation Guidance

### For Feature Owners

**When Alerted:**
1. Review features flagged in Slack alert
2. For each feature:
   - **If near-term (starting soon)**: Update to day-level dates
     - Coordinate with team on specific sprint dates
     - Consider dependencies and team capacity
   - **If far-future (starting later)**: Update to quarter/year-level
     - Remove false precision
     - Mark as tentative in roadmap
3. Update ProductBoard timeframes
4. Confirm resolution in Slack thread (optional)

**Best Practices:**
- Start with `quarter` granularity for new features
- Update to `month` when feature reaches 6-month horizon
- Update to `day` when feature reaches 3-month horizon
- Review timeframes during sprint/quarterly planning
- Use ProductBoard's timeline view to visualize granularity

### For Managers

**Weekly Granularity Report Review:**
1. Review team compliance trends
2. Identify patterns:
   - Team over-committing with day-level dates too early?
   - Team under-planning with vague near-term dates?
3. Educate team on granularity guidelines
4. Incorporate granularity check into planning rituals
5. Celebrate teams with high compliance

### For Product Operations

**Support Teams:**
- Create granularity guidelines documentation
- Offer ProductBoard training on timeframe management
- Build roadmap templates with appropriate granularity examples
- Monitor cross-team patterns, share best practices

## Granularity Best Practices

### When to Use Each Granularity

**Day Granularity:**
- ✅ Features starting within 3 months
- ✅ Features with firm external deadlines
- ✅ Features in "Planned for delivery" or "In progress"
- ❌ Exploratory features >6 months out

**Month Granularity:**
- ✅ Features starting in 3-6 months
- ✅ Features in "Backlog" status
- ✅ Multi-month features with flexible timing
- ❌ Features in current sprint

**Quarter Granularity:**
- ✅ Features starting >6 months out
- ✅ Strategic initiatives with flexible timing
- ✅ Features in "Discovery" status
- ❌ Features with hard external deadlines

**Year Granularity:**
- ✅ Features starting >1 year out
- ✅ Long-term vision items
- ✅ Features in "New idea" status
- ❌ Features with any urgency

### Transitioning Granularity

**Recommended Workflow:**
```
New Feature Created → year/quarter granularity
  ↓ (Moves into Discovery)
  ↓
6 months before start → Update to quarter granularity
  ↓ (Moves into Backlog)
  ↓
3 months before start → Update to month granularity
  ↓ (Moves into Planned for Delivery)
  ↓
1 month before start → Update to day granularity
  ↓ (Moves into In Progress)
  ↓
Feature starts → Refine day-level dates as work progresses
```

## Related Principles

- **Rule 1 (Timeframe Required)**: Must have timeframe before granularity applies
- **Rule 2 (Past Timeframes)**: Update granularity when rescheduling delayed features
- **Rule 3 (Blocking Dependencies)**: Match granularity to blocker's granularity
- **Rule 5 (Capacity)**: Day-level dates enable accurate capacity planning

## Change History

- **2026-01-18**: Initial version, rule activated
  - Near-term: ≤90 days → day granularity
  - Mid-term: 90-180 days → month granularity
  - Far-future: >180 days → quarter/year granularity
- **Future**: Track adjustments to distance thresholds based on team feedback

---

**Last Updated**: 2026-01-18
**Next Review**: 2026-03-01 (allow 6 weeks for adoption before tuning)
