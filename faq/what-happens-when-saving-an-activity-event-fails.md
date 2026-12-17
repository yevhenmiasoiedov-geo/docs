# What happens when saving an activity event fails?

When saving an activity event fails, the business change itself is not rolled back or blocked. For example, if a budget update succeeds but recording the activity event fails, the budget change remains in effect.

The failure generates two signals for monitoring and investigation:

**Prometheus counter**: A monitoring metric increments under the name `activity_events_save_failures_total`, labeled by record group (domain). This counter allows alerting to be configured for critical areas such as budgets.

**Error log**: An error-level log entry is written that includes the action type, the person who performed the action, and the affected item (for example, budget ID or project name).

This design ensures that operational workflows are not disrupted by temporary issues with the activity events system, while still providing visibility into failures so administrators can detect and investigate gaps in the audit trail.

## Sources

- [Activity Events Retention](https://docs.codemie.ai/admin/configuration/observability/activity-events-retention)
