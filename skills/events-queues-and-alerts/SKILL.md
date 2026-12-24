---
name: events-queues-and-alerts
description: The events domain of webtyp — typed publish/subscribe (events, events/inprocess), the security event vocabulary every layer reports through (securityevent), the durable queue of calls to other systems (externalcalls), retry delays (backoff), periodic tasks (schedule) and alerts with their delivery channels (notify) — its repos, who imports whom, each one's single job and the open defects. Use before publishing or listening to an event, reporting something suspicious, queueing a call to another system, retrying, running work on a schedule, or sending an alert.
---

# Events, queues and alerts

Map of the whole framework: [framework-map](../framework-map/SKILL.md). Last link: the code (`go doc webtyp.com/events`).

```mermaid
flowchart TD
    appkit[appkit: wires the broker, listens to security events] --> events
    appkit --> externalcalls
    appkit -->|logs every event, counts failures, raises alerts| securityevent
    appkit --> notify
    gate[server/httpd: 401/403 & /_csp-report, router/security: 413, crud: rejected write] --> securityevent
    app[app: BUILD/SECURITY view in webtyp dev & MCP] -.reads.-> appkit
    auth[auth, crud, rpc, mcp, sse, money] --> events
    authmodes[auth and its modes] --> securityevent
    securityevent[securityevent: what a security event is called and carries] --> events
    securityevent --> msgtype[msgtype: Info, Warning, Error]
    notify[notify: alerts, recipients, delivery channels] --> events
    notify --> msgtype
    externalcalls[externalcalls: durable queue of calls to other systems] --> backoff
    externalcalls --> orm[orm, ddl: its own table]
    outbox[outbox, sse, goflare, app] --> backoff
    backoff[backoff: how long to wait before the next retry] --> time
    appkit -->|starts one Runner on the server and one in the page| schedule
    modules[domain modules: Tasks] -.declare.-> schedule
    schedule[schedule: cron expressions and the Runner of periodic tasks] --> orm
    schedule --> time
    schedule --> calendar
    inprocess[events/inprocess: the broker inside one process] --> events
    events[events: Publisher, Subscriber, Event] --> model
```

| Repo | Its one job |
|---|---|
| `events` | the publish/subscribe contract (`Publisher`, `Subscriber`, `Event`); `events/inprocess` is the broker inside one process |
| `securityevent` | the one vocabulary of security events (16 `Kind`s with OWASP names and levels); `Reporter.Report` and `Listen`; never a secret |
| `externalcalls` | a durable queue of calls to other systems: record first, call later, retry with `backoff` |
| `backoff` | how long to wait before the next retry (doubles up to a longest delay); never sleeps |
| `schedule` | periodic tasks: `Task{Name, When, Run}`, `Cron("0 3 * * *")` in the installation's zone, and the `Runner` that remembers each last run (table `scheduled_task`) and catches up once after a shutdown; isomorphic (server and page) |
| `notify` | alerts (`Alert` with a `msgtype` severity), recipients and the channels that deliver them |
| `email` | Cloudflare Email Service delivery channel (`notify.Driver`) for `notify` |
| `whatsapp` | WhatsApp Business Cloud API delivery channel (`notify.Driver`) for `notify` |
| `alert_manager` | CRUD module over `notify`: stores tenant alerts (`alert_record`), per-person delivery inbox (`alert_delivery`), and channel retries |

## Rules

- A module publishes through `events.Publisher` and listens through `events.Subscriber`; it never imports a concrete broker.
- Anything suspicious is reported with `securityevent` (`Reporter.Report`), never as a printed line or a local event type.
- A call to another system goes through `externalcalls` (record, then call), never straight from a rule.
- A retry delay comes from `backoff`, never a hand-written loop.
- Periodic work is a `schedule.Task` the module declares (`Tasks()` on the server, `browser.Module.Tasks` in the page) and appkit runs; a module never starts a timer, ticker or goroutine itself.
  STATUS (remove this line when step 65 of EXECUTION_ORDER_MASTER_PLAN closes): `schedule` is being built, local only.
- A screen that must refresh when the server changes something listens to `view.BrowserDeps.Notices` (a topic, no data) and re-reads through its caller. The server sends it with `backend.Deps.Notices.Notify(userID, topic)`: appkit mounts `sse.UserNotices` at `appkit.NoticesPath`, one channel per signed-in user, nil in a Worker or without sign-in. A module declares its own one-method `Notifier`; a change in another module reaches it through the interface it already consumes (e.g. `WatchStaffAgenda`), never by naming that module's topic.
  STATUS (remove this line when CLINICAL_AGENDA_LIVE_MASTER_PLAN closes): local with `replace`, not published.

## Open defects (each leaves when fixed)

- `notify`: `appkit` raises security alerts on it and persists `Warning`/`Error` alerts to `logs.log` (`!wasm`, 7d / 1 MiB via `notify.NewCriticalFileLog`); external delivery (email/WhatsApp) is wired by the app on `notify.TopicAlert`.
