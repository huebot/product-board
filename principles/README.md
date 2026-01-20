# ProductBoard Governance Principles

This directory contains the **principle-driven governance system** for ProductBoard automation.

## Purpose

Document organizational policies, rules, and principles that govern how ProductBoard should be used, and map each principle to automated n8n workflows that enforce, validate, or report on compliance.

## Structure

Principles are organized by **initiative** (thematic groups of related policies):

```
/principles/
  ├── README.md (this file)
  ├── timeframe-management/
  │   ├── README.md
  │   ├── rule-01-timeframe-required.md
  │   ├── rule-02-past-timeframes.md
  │   ├── rule-03-blocking-dependencies.md
  │   ├── rule-04-granularity-distance.md
  │   └── rule-05-capacity-limits.md
  ├── data-quality/
  │   └── README.md (future)
  └── workflow-governance/
      └── README.md (future)
```

## How It Works

### The Pattern

```
Initiative → Principles/Rules → n8n Workflows → Enforcement
```

1. **Initiative**: A thematic area of governance (e.g., "Timeframe Management Quality")
2. **Principles/Rules**: Specific, measurable requirements (e.g., "All features must have timeframes")
3. **n8n Workflows**: Automated checks, validations, alerts, and corrections
4. **Enforcement**: Workflows execute daily/weekly, alert violations, escalate to managers

### Scoped Workflow Instances

Each principle's workflow is implemented as a **template** that can be deployed multiple times with different:
- **Credentials**: Manager-specific ProductBoard/Jira API keys
- **Scope filters**: Product, team, or owner restrictions
- **Alert targets**: Slack channels or email addresses

**Example:**
- Principle: "All features must have timeframes"
- Workflow template: `TIMEFRAME-01-MissingTimeframes`
- Instances:
  - `TIMEFRAME-01-CEO` (all products, no filters)
  - `TIMEFRAME-01-VP-ProductA` (filtered to Product A)
  - `TIMEFRAME-01-Manager-TeamX` (filtered to Team X)

## Principle Document Template

Each principle document should include:

- **Rule Statement**: Clear, specific requirement
- **Rationale**: Why this principle matters (business impact)
- **Scope**: What entities it applies to (features, components, products, etc.)
- **Enforcement Type**: How it's enforced
  - Validate & Alert: Detect violations and notify
  - Auto-correct: Automatically fix violations
  - Report: Generate compliance reports
  - Escalate: Notify managers for persistent violations
- **Associated Workflows**: List of n8n workflows implementing this principle
- **Success Metrics**: How to measure compliance (e.g., "<5% features missing timeframes")
- **Owner**: Who is responsible for this principle

## Current Initiatives

### 1. Timeframe Management Quality

**Status**: Active
**Principles**: 5 rules
**Goal**: Ensure all ProductBoard items have accurate, realistic timeframes that respect dependencies and team capacity.

[View Initiative →](./timeframe-management/README.md)

### 2. Data Quality

**Status**: Planned
**Principles**: TBD
**Goal**: Ensure data integrity across ProductBoard entities (parent relationships, required fields, consistency).

### 3. Workflow Governance

**Status**: Planned
**Principles**: TBD
**Goal**: Enforce proper status transitions, approval gates, and ownership requirements.

## How to Contribute

### Adding New Principles

We welcome proposals for new governance principles! To add a new principle:

1. **Identify the initiative** it belongs to (or create a new one)
2. **Create Jira issue** in PBGOV project with label `new-principle`
3. **Document the problem**: What governance issue are we solving?
4. **Draft principle document** using the [template above](#principle-document-template)
5. **Design n8n workflow** to enforce the principle (see [N8N Workflow Templates Guide](../docs/n8n-workflow-templates.md))
6. **Submit for review**: Add Denis Desiatov, Andrew Petrov, and Process Automation Team as watchers
7. **Deploy scoped instances** for each manager/team after approval
8. **Measure baseline compliance** before enforcement
9. **Monitor and tune** alert thresholds based on feedback

**See [CONTRIBUTING.md](../CONTRIBUTING.md) for detailed contribution guidelines.**

### Proposing Improvements

Have ideas for improving existing principles or workflows?

- **Report Issues**: Create Jira ticket with label `bug` or `improvement`
- **Suggest Threshold Changes**: Based on alert fatigue or false positives
- **Share Feedback**: Via Slack, Confluence, or Jira comments
- **Analyze Data**: Query Neo4j for trends and propose optimizations

## Workflow Naming Convention

```
[Initiative]-[Rule#]-[Scope]-[Manager]
```

Examples:
- `TIMEFRAME-01-CEO` (all products)
- `TIMEFRAME-01-ProductA-VPA` (Product A, VP A's credentials)
- `TIMEFRAME-03-TeamX-ManagerY` (Team X, Manager Y's credentials)

## Documentation References

- [N8N Workflow Templates Guide](../docs/n8n-workflow-templates.md)
- [Manager Scoping Guide](../docs/manager-scoping-guide.md)
- [Implementation Plan](../.claude/plans/lucky-coalescing-tulip.md)

## Success Metrics

Track compliance across all principles:

- **Quantitative**: % features compliant, violation counts, time-to-resolution
- **Qualitative**: Team feedback, adoption rates, actionability of alerts

## Contact & Support

### Prior Automation Experts

We have experienced contributors who can help:

- **Denis Desiatov**: Created 15+ ProductBoard automation workflows (2023-2024)
  - **Expertise**: N8N patterns, ProductBoard API, alert design
  - **Contact**: Add as Jira watcher or mention in Slack

- **Andrew Petrov**: Data integration specialist
  - **Expertise**: ProductBoard-Jira sync, data consistency workflows (VSD-432, VSD-433)
  - **Contact**: Add as Jira watcher for integration questions

- **Process Automation Team**: Platform maintainers
  - **Expertise**: N8N instance management, infrastructure, best practices
  - **Contact**: For n8n access, credential management, platform issues

### Getting Help

**For Questions:**
- Create Jira issue with label `question` in PBGOV project
- Add relevant watchers (Denis, Andrew, or Process Automation Team)
- Check [CONTRIBUTING.md](../CONTRIBUTING.md) for common scenarios

**For Urgent Issues:**
- Mention in Slack + create Jira bug
- Tag workflow owner or Process Automation Team

## Contributor Recognition

Contributors are recognized through:

- **Documentation Credits**: Listed in principle documents and workflow metadata
- **Jira Attribution**: Reporter and assignee tracking, `major-contribution` label
- **Team Shoutouts**: Monthly updates highlight key contributors
- **Hall of Fame**: Top contributors listed in [CONTRIBUTING.md](../CONTRIBUTING.md)

**Want to contribute?** See [CONTRIBUTING.md](../CONTRIBUTING.md) to get started! 🚀

## Maintenance

This is an **evergreen project**:
- Add new initiatives as organizational needs evolve
- Refine existing principles based on team feedback
- Update workflow templates as patterns emerge
- Archive obsolete principles when business priorities change

---

**Last Updated**: 2026-01-18
**Project Owner**: CEO/Executive
**Technical Lead**: TBD
**Jira Project**: PBGOV (https://xsolla.atlassian.net/browse/PBGOV)
