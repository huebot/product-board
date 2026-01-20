# Phase 2: Ready for Manual Deployment 🚀

**Status**: ✅ **READY FOR DEPLOYMENT**
**Date**: 2026-01-20
**N8N Instance**: https://n8n.xsolla.com (✅ Connected & Healthy)

---

## Quick Start

**You are ready to deploy workflows to production!**

### 📋 Prerequisites Checklist

- [  ] Access to n8n instance: https://n8n.xsolla.com
- [  ] ProductBoard API keys (one per manager)
- [  ] Slack Bot Token with `chat:write` permission
- [  ] Neo4j credentials (host, username, password)
- [  ] Jira API token (for TIMEFRAME-03 only)
- [  ] Jira project permissions to create PBGOV project

### 🎯 Deployment Steps (30-60 minutes per workflow)

1. **Create Credentials** in n8n (one-time setup):
   - ProductBoard API Keys (HTTP Header Auth)
   - Slack OAuth2 Token
   - Neo4j Basic Auth
   - Jira Basic Auth (optional, for TIMEFRAME-03)

2. **Import First Workflow**:
   - File: `/workflows/TIMEFRAME-01-MissingTimeframes.json`
   - **Manually move to "Productivity" project** (workaround for n8n API bug)
   - Bind credentials
   - Configure scope variables
   - Test execution
   - Activate

3. **Repeat for 4 Remaining Workflows**:
   - TIMEFRAME-02-StaleTimeframes.json
   - TIMEFRAME-03-DependencyConflicts.json
   - TIMEFRAME-04-GranularityValidation.json
   - TIMEFRAME-05-CapacityCheck.json

4. **Create Scoped Instances** (optional but recommended):
   - Duplicate each workflow for different manager hierarchies
   - CEO instance (no filters)
   - VP instances (filtered by product)
   - Manager instances (filtered by team)

5. **Set Up Jira Project**:
   - Follow: `/docs/jira-setup-guide.md`
   - Create PBGOV project
   - Create Epic PBGOV-1
   - Create tickets PBGOV-2 through PBGOV-6

6. **Coordinate with Neo4j Team**:
   - Share: `/home/shurick/projects/neo4j-ontology/tasks/productboard-label-mapping.md`
   - Await approval of canonical labels

---

## 📚 Complete Documentation

### Deployment Guides

| Document | Purpose | Time to Read |
|----------|---------|--------------|
| **[phase-2-deployment-status.md](/docs/phase-2-deployment-status.md)** | **START HERE** - Complete deployment guide with step-by-step instructions | 15 min |
| [workflows/README.md](/workflows/README.md) | Workflow deployment and configuration guide | 10 min |
| [docs/jira-setup-guide.md](/docs/jira-setup-guide.md) | Manual Jira project creation (PBGOV) | 10 min |
| [docs/n8n-workflow-templates.md](/docs/n8n-workflow-templates.md) | Workflow architecture and node patterns | 15 min |
| [docs/manager-scoping-guide.md](/docs/manager-scoping-guide.md) | How to create scoped instances | 10 min |

### Principle Documentation

| Document | Purpose |
|----------|---------|
| [principles/README.md](/principles/README.md) | Principles repository overview |
| [principles/timeframe-management/README.md](/principles/timeframe-management/README.md) | Timeframe Management initiative overview |
| [principles/timeframe-management/rule-01-timeframe-required.md](/principles/timeframe-management/rule-01-timeframe-required.md) | Rule 1: All features must have timeframes |
| [principles/timeframe-management/rule-02-past-timeframes.md](/principles/timeframe-management/rule-02-past-timeframes.md) | Rule 2: Past timeframes require action |
| [principles/timeframe-management/rule-03-blocking-dependencies.md](/principles/timeframe-management/rule-03-blocking-dependencies.md) | Rule 3: Blocking dependencies must precede blocked items |
| [principles/timeframe-management/rule-04-granularity-distance.md](/principles/timeframe-management/rule-04-granularity-distance.md) | Rule 4: Timeframe granularity matches distance |
| [principles/timeframe-management/rule-05-capacity-limits.md](/principles/timeframe-management/rule-05-capacity-limits.md) | Rule 5: No owner/team overload in same timeframe |

### Workflow Files

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| [TIMEFRAME-01-MissingTimeframes.json](/workflows/TIMEFRAME-01-MissingTimeframes.json) | Daily 9:00 AM | Detects features without timeframes |
| [TIMEFRAME-02-StaleTimeframes.json](/workflows/TIMEFRAME-02-StaleTimeframes.json) | Daily 10:00 AM | Identifies features with past end dates |
| [TIMEFRAME-03-DependencyConflicts.json](/workflows/TIMEFRAME-03-DependencyConflicts.json) | Daily 11:00 AM | Detects dependency timeframe conflicts |
| [TIMEFRAME-04-GranularityValidation.json](/workflows/TIMEFRAME-04-GranularityValidation.json) | Weekly Monday 9:00 AM | Validates timeframe granularity rules |
| [TIMEFRAME-05-CapacityCheck.json](/workflows/TIMEFRAME-05-CapacityCheck.json) | Daily 2:00 PM | Detects owner/team capacity overload |

### Contribution & Support

| Document | Purpose |
|----------|---------|
| [CONTRIBUTING.md](/CONTRIBUTING.md) | How to contribute new principles and workflows |
| [n8n-mcp-bug-report.md](/n8n-mcp-bug-report.md) | Known n8n API bug (projectId issue) and workaround |

---

## ⚠️ Known Issues & Workarounds

### N8N ProjectId Bug

**Issue**: Workflows created via n8n API are placed in personal space instead of the specified project.

**Bug Report**: [n8n-mcp-bug-report.md](/n8n-mcp-bug-report.md)

**Workaround**: **Manually move workflows** to "Productivity" project via n8n UI after import:
1. Click workflow name dropdown at top
2. Select "Move to project"
3. Choose "Productivity" project (ID: tWoo5bWDTIwfdvTX)
4. Confirm move

**Status**: Bug reported to n8n-mcp team (Issue #AILIENS-1)

---

## 🎯 Success Criteria

### Phase 2 Completion

Phase 2 will be complete when:

- [  ] All 5 workflows deployed to https://n8n.xsolla.com
- [  ] All 5 workflows moved to "Productivity" project
- [  ] All credentials bound and tested
- [  ] At least 1 scoped instance per workflow activated
- [  ] Jira project PBGOV created with Epic PBGOV-1 and tickets PBGOV-2 to PBGOV-6
- [  ] Neo4j ontology team acknowledged task request
- [  ] All workflows pass manual execution tests (no errors)
- [  ] Slack alerts received and formatted correctly
- [  ] Neo4j violations logged with correct canonical labels
- [  ] No execution failures in first 3 runs of each workflow

### Compliance Targets (After 2 Weeks)

**Measure baseline before activating workflows, then track improvement:**

| Rule | Target | Current Baseline |
|------|--------|------------------|
| **Rule 1**: Missing Timeframes | <5% features | ❓ (measure before deployment) |
| **Rule 2**: Stale Timeframes | <2% features | ❓ (measure before deployment) |
| **Rule 3**: Dependency Conflicts | 0 conflicts >7 days old | ❓ (measure before deployment) |
| **Rule 4**: Granularity Violations | >90% compliance | ❓ (measure before deployment) |
| **Rule 5**: Capacity Overload | <10% owners/teams | ❓ (measure before deployment) |

---

## 📞 Need Help?

### Prior Automation Experts

Contact these experts for guidance:

- **Denis Desiatov**: Created 15+ ProductBoard workflows (2023-2024)
  - Expertise: N8N patterns, ProductBoard API, alert design
  - Add as Jira watcher or mention in Slack

- **Andrew Petrov**: Data integration specialist
  - Expertise: ProductBoard-Jira sync, data consistency workflows
  - Add as Jira watcher for integration questions

- **Process Automation Team**: Platform maintainers
  - Expertise: N8N instance management, infrastructure
  - Contact for n8n access, credential management, platform issues

### Documentation & Support

- **Primary Guide**: [phase-2-deployment-status.md](/docs/phase-2-deployment-status.md) ← **Start here**
- **Contribution Guidelines**: [CONTRIBUTING.md](/CONTRIBUTING.md)
- **Troubleshooting**: Check workflow deployment guide for common issues
- **Questions**: Create Jira issue in PBGOV project with label `question`

---

## 🏁 What's Next?

### Immediate Actions (Today)

1. **Read**: [phase-2-deployment-status.md](/docs/phase-2-deployment-status.md) (15 minutes)
2. **Prepare**: Gather all credentials (ProductBoard, Slack, Neo4j, Jira)
3. **Create Jira Project**: Follow [jira-setup-guide.md](/docs/jira-setup-guide.md)
4. **Deploy First Workflow**: Import TIMEFRAME-01, bind credentials, test, activate

### This Week

1. **Deploy All 5 Workflows**: Complete deployment and testing
2. **Create Scoped Instances**: At least 1 additional instance per workflow
3. **Update Jira Tickets**: Document test results for each workflow
4. **Coordinate with Neo4j**: Share ontology task and await approval

### Next 2 Weeks (Phase 3: Monitoring)

1. **Monitor Daily**: Check n8n execution logs, review alerts
2. **Measure Compliance**: Query Neo4j for violation trends
3. **Collect Feedback**: Survey teams on alert usefulness
4. **Tune Thresholds**: Adjust based on alert fatigue or false positives

---

## 📊 Project Status

| Phase | Status | Completion Date |
|-------|--------|-----------------|
| **Phase 0**: Documentation | ✅ Complete | 2026-01-18 |
| **Phase 1**: JSON Workflow Generation | ✅ Complete | 2026-01-18 |
| **Phase 2**: Deployment & Testing | 🔄 **Ready to Start** | Target: 2026-01-22 |
| **Phase 3**: Monitoring & Optimization | ⏳ Pending | Target: 2026-01-25+ |

---

**🚀 You're ready to deploy! Start with [phase-2-deployment-status.md](/docs/phase-2-deployment-status.md)**

---

**Project**: ProductBoard Governance Automation
**Owner**: CEO/Executive
**Technical Leads**: Denis Desiatov, Andrew Petrov, Process Automation Team
**Last Updated**: 2026-01-20
