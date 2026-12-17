# How do I configure activity events retention periods?

Activity events retention is configured via environment variables in the backend deployment. Three levels of configuration control how long records are kept:

**Global default** (`ACTIVITY_EVENTS_RETENTION_DAYS`): Sets the baseline retention for all record groups. Default is 90 days.

**Per record group** (`ACTIVITY_EVENTS_RETENTION_DAYS_BY_DOMAIN`): Overrides the global default for specific groups such as budgets, users, or projects. For example, financial and governance records can be kept for 7 years (2555 days).

**Per event type** (`ACTIVITY_EVENTS_RETENTION_DAYS_BY_EVENT_TYPE`): Overrides both the global and group settings for individual event types. This is useful for keeping login/logout records for 90 days while other user records are kept for 7 years.

The configuration follows a priority hierarchy: event type > record group > global default. When the daily cleanup runs, it checks these settings in order to determine each record's retention period.

## Sources

- [Activity Events Retention](https://docs.codemie.ai/admin/configuration/observability/activity-events-retention)
