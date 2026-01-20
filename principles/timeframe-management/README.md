# Timeframe Management Quality Initiative

**Status**: Active
**Owner**: CEO/Executive
**Started**: 2026-01-18

## Initiative Overview

Ensure all ProductBoard items have **accurate, realistic timeframes** that respect dependencies and team capacity. Poor timeframe management leads to unrealistic roadmaps, dependency conflicts, and team overcommitment.

## Business Impact

**Problems Addressed:**
- Features without timeframes → invisible on roadmaps
- Past-dated active features → stale data, unclear status
- Dependency conflicts → blocked work, cascading delays
- Wrong granularity → false precision (far future) or vagueness (near term)
- Capacity overload → burnout, missed deadlines, quality issues

**Expected Benefits:**
- Clear, actionable roadmaps
- Early conflict detection
- Realistic capacity planning
- Proactive issue escalation
- Data-driven prioritization

## Principles

This initiative includes **5 principles**, each enforced by dedicated n8n workflows:

### Rule 1: All Features Must Have Timeframes
**Status**: Active
**Workflow**: `TIMEFRAME-01-MissingTimeframes`

Every feature in non-archived statuses must have a timeframe (startDate and endDate).

[View detailed specification →](./rule-01-timeframe-required.md)

---

### Rule 2: Past Timeframes Require Action
**Status**: Active
**Workflow**: `TIMEFRAME-02-StaleTimeframes`

Features with past end dates must either be in "Done" status OR have timeframes updated to future dates.

[View detailed specification →](./rule-02-past-timeframes.md)

---

### Rule 3: Blocking Dependencies Must Precede Blocked Items
**Status**: Active
**Workflow**: `TIMEFRAME-03-DependencyConflicts`

If Feature A blocks Feature B, then Feature A's endDate must be <= Feature B's startDate.

[View detailed specification →](./rule-03-blocking-dependencies.md)

---

### Rule 4: Timeframe Granularity Matches Distance
**Status**: Active
**Workflow**: `TIMEFRAME-04-GranularityValidation`

Near-term items need precise scheduling (day), far-future items should stay flexible (quarter/year).

[View detailed specification →](./rule-04-granularity-distance.md)

---

### Rule 5: No Owner/Team Overload in Same Timeframe
**Status**: Active
**Workflow**: `TIMEFRAME-05-CapacityCheck`

No owner should have >5 features in the same month; no team should have >15 features.

[View detailed specification →](./rule-05-capacity-limits.md)

---

## Workflow Architecture

All workflows follow the same pattern:

```
Schedule Trigger (Daily/Weekly)
  ↓
Set Node: Define Scope
  ├── manager_id
  ├── product_filter
  ├── team_filter
  └── owner_filter
  ↓
API: Get ProductBoard Features
  └── Auth: Manager-specific credential
  ↓
Validation Logic
  └── If/Switch nodes check rule
  ↓
Enforcement Action
  ├── Alert (Slack/Email)
  ├── Auto-correct (if applicable)
  ├── Report (to Neo4j/Confluence)
  └── Escalate (to manager)
```

## Scoped Instances

Each workflow is deployed multiple times for different scopes:

**Example for Rule 1 (Missing Timeframes):**
- `TIMEFRAME-01-CEO`: No filters, sees all products
- `TIMEFRAME-01-VP-ProductA`: Filtered to Product A only
- `TIMEFRAME-01-Manager-TeamX`: Filtered to Team X only

Each instance uses the manager's ProductBoard credentials, ensuring data access respects permissions.

## Success Metrics

### Baseline (Before Enforcement)
- TBD: Measure current violation rates

### Targets (After 2 Weeks)
- **Rule 1**: <5% features missing timeframes
- **Rule 2**: <2% features with stale past timeframes
- **Rule 3**: 0 unresolved dependency conflicts >7 days old
- **Rule 4**: >90% features follow granularity rules
- **Rule 5**: <10% owners/teams exceed capacity limits

### Monitoring
- Weekly compliance reports
- Workflow execution success rates (target: 99%+)
- Team feedback surveys (quarterly)

## Implementation Status

### Phase 1: Foundation (Week 1)
- [x] Document initiative and principles
- [ ] Build `TIMEFRAME-01` workflow
- [ ] Deploy 3 test instances
- [ ] Validate alerting end-to-end

### Phase 2: Complete Initiative (Week 2)
- [ ] Build workflows 02-05
- [ ] Deploy all scoped instances
- [ ] Integrate Jira (Rule 3)
- [ ] Integrate Neo4j (logging)
- [ ] Weekly summary reports

### Phase 3: Optimization (Ongoing)
- [ ] Monitor compliance trends
- [ ] Tune alert thresholds
- [ ] Gather team feedback
- [ ] Refine workflows

## ProductBoard Data Model Reference

**Timeframe Structure:**
```json
{
  "timeframe": {
    "startDate": "2026-02-01",
    "endDate": "2026-03-31",
    "granularity": "month"
  }
}
```

**Statuses (workspace-specific):**
- "New idea", "Discovery", "Backlog", "Planned for delivery", "In progress", "Done"

**Dependency Relationships:**
- `isBlockedBy`: Array of feature IDs
- `isBlocking`: Array of feature IDs
- ProductBoard displays conflicts in red when timeframes overlap

**Owner/Team Fields:**
- `owner`: Single member (id or email)
- `teams`: Array of team objects (id, name)

## Integration Points

- **ProductBoard**: Read features, update timeframes (auto-correct)
- **Jira**: Create issues for persistent violations
- **Neo4j**: Log violations for pattern analysis
- **Slack**: Alert owners/managers, weekly summaries

## Contributing to This Initiative

### Request New Rules

Have an idea for a new timeframe-related governance rule?

**How to Propose:**
1. Create Jira issue in **PBGOV** project
2. Label: `new-principle`, `timeframe-management`
3. Include:
   - **Problem**: What timeframe issue needs governance?
   - **Rule Statement**: Clear, measurable requirement
   - **Expected Impact**: How will this improve compliance?
4. Add watchers: Denis Desiatov, Andrew Petrov, Process Automation Team

**Examples of Future Rules:**
- "Timeframes must not overlap for same owner"
- "Long-running features (>3 months) must have milestone checkpoints"
- "Blocked features must have risk mitigation plans"

### Improve Existing Workflows

**Report Issues:**
- False positives in alerts (provide examples)
- Workflow execution errors (check n8n logs)
- Alert format improvements

**Suggest Threshold Changes:**
- Based on alert fatigue feedback
- Based on team capacity changes
- Based on compliance trends in Neo4j

**How to Report:**
1. Create Jira bug in **PBGOV** project
2. Specify which rule (e.g., TIMEFRAME-01)
3. Attach screenshots, execution logs, or Neo4j queries
4. Suggest fix or threshold adjustment

### Analyze Compliance Data

Query Neo4j to understand trends:

**Example: Rule 1 Compliance Over Time**
```cypher
MATCH (v:TimeframeViolation:Violation)
WHERE v.rule = "TIMEFRAME-01-MissingTimeframes"
  AND v.detected_at > datetime() - duration({days: 30})
RETURN date(v.detected_at) AS day,
       sum(v.violation_count) AS total_violations
ORDER BY day DESC
```

**Example: Top Violators**
```cypher
MATCH (v:Violation)
WHERE v.detected_at > datetime() - duration({days: 14})
RETURN v.owner_name, count(*) AS violation_instances,
       sum(v.violation_count) AS total_features
ORDER BY total_features DESC
LIMIT 10
```

Share insights with the team to improve compliance!

## Contact & Support

### For This Initiative

**Initiative Owner**: CEO/Executive (overall strategy)
**Technical Leads**:
- Denis Desiatov (workflow implementation)
- Andrew Petrov (integration patterns)
- Process Automation Team (infrastructure)

### Getting Help

**Workflow Issues:**
- Create Jira bug in PBGOV project
- Add Denis Desiatov or Process Automation Team as watchers
- Include workflow name (e.g., TIMEFRAME-03) and n8n execution ID

**Alert Quality Issues:**
- Report false positives in Jira with examples
- Tag workflow owner
- Suggest threshold adjustments

**Neo4j Queries:**
- Check [neo4j-ontology project](../../../neo4j-ontology/) for label references
- Contact Neo4j Ontology Team for schema questions

**Urgent Issues:**
- Mention in Slack + create Jira ticket
- Tag Process Automation Team

## References

- [Main Principles README](../README.md)
- [N8N Workflow Templates Guide](../../docs/n8n-workflow-templates.md)
- [Manager Scoping Guide](../../docs/manager-scoping-guide.md)
- [CONTRIBUTING.md](../../CONTRIBUTING.md)
- [Workflow Deployment Guide](../../workflows/README.md)
- [Jira Project](https://xsolla.atlassian.net/browse/PBGOV)

---

**Last Updated**: 2026-01-18
**Jira Epic**: PBGOV-1 (Timeframe Management Initiative Launch)
