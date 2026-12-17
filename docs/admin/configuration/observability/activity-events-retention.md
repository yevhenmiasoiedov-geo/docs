---
id: activity-events-retention
title: Activity Events Retention
sidebar_label: Activity Events Retention
sidebar_position: 3
pagination_prev: admin/configuration/observability/observability-overview
pagination_next: null
---

This page describes how to configure retention periods for activity event records to meet audit and compliance requirements.

## Overview

Activity events record user actions such as budget changes, project membership updates, role assignments, and login activity. Recording is **enabled by default** in new deployments.

A daily cleanup job removes records older than their configured retention period. Retention can be set per record group (budgets, users, projects) and per individual event type (for example, login and logout).

---

## Retention Periods by Record Group

Different record groups have different retention requirements. Financial and governance records are kept longer than session activity.

| Record Group              | Default Retention | Examples                                                      |
| ------------------------- | ----------------- | ------------------------------------------------------------- |
| Budgets                   | 7 years           | Budget created, updated, deleted, threshold changed           |
| Users                     | 7 years           | User created, role changed, project membership added, removed |
| Projects                  | 7 years           | Project created, deleted, owner changed, settings updated     |
| Platform Settings         | 90 days           | System configuration changes                                  |
| Marketplace               | 90 days           | Marketplace item installed, removed, updated                  |
| Assistants                | 90 days           | Assistant created, modified, deleted                          |
| Hosted Applications       | 90 days           | Application deployed, updated, removed                        |
| Login/Logout (individual) | 90 days           | User login, logout events (overrides Users group retention)   |

:::info
Retention periods are configured via environment variables. Groups not explicitly configured use the global default of 90 days.
:::

---

## Configuration

### Enable or Disable Recording

Activity event recording is enabled by default. Set `ACTIVITY_EVENTS_ENABLED` to `false` to disable recording entirely (for example, in test or demo environments).

```bash
ACTIVITY_EVENTS_ENABLED=true  # default: enabled
```

### Set Global Default Retention

The global default applies to any record group without an explicit retention period.

```bash
ACTIVITY_EVENTS_RETENTION_DAYS=90  # default: 90 days
```

### Set Retention per Record Group

Use `ACTIVITY_EVENTS_RETENTION_DAYS_BY_DOMAIN` to specify retention for each record group. This takes priority over the global default.

```bash
ACTIVITY_EVENTS_RETENTION_DAYS_BY_DOMAIN={"budgets": 2555, "users": 2555, "projects": 2555, "platform_settings": 90, "marketplace": 90, "assistants": 90, "hosted_applications": 90}
```

**Note:** 2555 days = approximately 7 years.

### Set Retention per Event Type

Use `ACTIVITY_EVENTS_RETENTION_DAYS_BY_EVENT_TYPE` to override retention for specific event types. This takes priority over both the global default and the record group setting.

```python
ACTIVITY_EVENTS_RETENTION_DAYS_BY_EVENT_TYPE={"USER_LOGIN": 90, "USER_LOGOUT": 90}
```

This example keeps login and logout records for 90 days even though other users-group records are kept for 7 years.

---

## Configuration Priority

When the cleanup job runs, it determines each record's retention period by checking these settings in order:

1. **Event type override** (`ACTIVITY_EVENTS_RETENTION_DAYS_BY_EVENT_TYPE`) — highest priority
2. **Record group setting** (`ACTIVITY_EVENTS_RETENTION_DAYS_BY_DOMAIN`)
3. **Global default** (`ACTIVITY_EVENTS_RETENTION_DAYS`) — lowest priority

**Example:**

```bash
ACTIVITY_EVENTS_ENABLED=true
ACTIVITY_EVENTS_RETENTION_DAYS=90
ACTIVITY_EVENTS_RETENTION_DAYS_BY_DOMAIN={"budgets": 2555, "users": 2555}
ACTIVITY_EVENTS_RETENTION_DAYS_BY_EVENT_TYPE={"USER_LOGIN": 90, "USER_LOGOUT": 90}
```

With this configuration:

- Budget records → kept 2555 days (from domain setting)
- User role change → kept 2555 days (from domain setting)
- Login/logout → kept 90 days (from event type override, despite users domain = 2555)
- Assistant created → kept 90 days (from global default, no domain setting for assistants)

---

## Monitoring Failed Saves

When saving an activity record fails, the business change (for example, a budget update) is not rolled back. The failure is logged and counted for monitoring.

### Metrics

Failed saves increment a monitoring counter exposed on the Prometheus metrics endpoint. The counter is scoped by record group, allowing alerts to be configured for critical areas such as budgets.

**Counter name:** `activity_events_save_failures_total`

**Labels:** `domain` (record group name, for example, `budgets`)

### Logs

Failed saves generate an error-level log entry that includes:

- The action type
- The user who performed the action
- The affected item (for example, budget ID, project name)

Check application logs for entries matching `activity.*save.*failed` or the configured log format.

:::warning
Failed saves do not block the business change. If an audit trail gap is unacceptable, monitor the failure counter and investigate errors immediately.
:::

---

## Related

- [Observability Overview](./index.md) — overview of the full observability stack
- [API Configuration](../codemie/api-configuration.md) — full environment variable reference
