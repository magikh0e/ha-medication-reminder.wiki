# Services and events

What you call to act on a dose, and what the integration fires so your own automations can react. For worked examples see [[Recipes]]; for the entities these act on see [[Entities]].

## Services

`mark_given`, `skip_today` and `snooze` target a dose **switch**; the as-needed logging pair, `log_dose` and `unlog_dose`, target a PRN **button**.

### `medication_reminder.mark_given`

Mark a dose given, optionally at a specific time, with a specific amount, or with some meds skipped. The plain switch toggle is "take now"; this service is the "specify time / amount" equivalent.

- `given_at` (optional) - the real taken-time. Correcting the time on an already-given dose just updates the timestamp; it does not re-warn or decrement supply again.
- `units` (optional) - the amount taken, for a variable dose. Decrements the supply by this instead of the configured amount. (Same effect as setting the dose's amount number first.)
- `skipped` (optional, list) - medications in a grouped dose that were **not** taken this time. The dose is still marked given, but each skipped med's supply is left alone.

### `medication_reminder.log_dose`

Log one dose of an **as-needed (PRN)** medication. Decrements the matching supply with no once-a-day limit.

- `taken_at` (optional) - record a dose taken earlier than now.

### `medication_reminder.unlog_dose`

Undo the most recent log of an **as-needed (PRN)** medication, for an accidental press. The supply is put back by exactly what that log removed, and the doses-today count, days-this-month tally, and over-dose guard each roll back a step, so a mistaken log stops reading as too soon or over the cap. With nothing logged, it does nothing. Target an Undo dose button; no fields.

### `medication_reminder.skip_today`

Clear a dose for the current day without taking it. Reminders and missed-dose alerts stop, but it is **not** recorded as given and no supply is deducted. It is a third state (`skipped_today`), so "needs attention" does not flag it overdue and "all doses given" counts it as handled. Resets at the daily reset.

### `medication_reminder.snooze`

Defer a dose's reminder without marking it given or skipped.

- `minutes` (optional, default 30) - how long to defer. The whole nag window and the missed-dose escalation move to the later of the dose time and the snooze. The escalation is deferred, not cancelled.

## Events

Fire on the Home Assistant event bus; use them as automation triggers (`platform: event`, `event_type: ...`).

- **`medication_reminder_dose_given`** - a dose was marked given. Data: `patient`, `dose_time`, `medications`, `scheduled_today`, `minutes_early`, `skipped`, `units`, `notify_service`. (`minutes_early` powers the early-dose warning.)
- **`medication_reminder_dose_undone`** - a dose was un-marked. Restores that dose's supply count.
- **`medication_reminder_dose_logged`** - one as-needed (PRN) dose was logged (Log dose button or `log_dose`). Decrements the supply and advances the over-dose guard.
- **`medication_reminder_dose_unlog_request`** - the Undo button (or `unlog_dose`) asked to walk back the last PRN log. Data: `patient`, `medications`. The last-taken sensor owns the history and answers it; usually you trigger automations off `dose_unlogged` below, not this request.
- **`medication_reminder_dose_unlogged`** - the authoritative PRN undo: the last log was removed. Data: `patient`, `medications`, `dose_units`, `logged_at` (the removed dose's time), `previous_logged_at` (the one before it, now current). The supply, counts, and guard reverse off this.
- **`medication_reminder_dose_skipped`** - a dose was skipped for the day. Data: `patient`, `dose_time`, `medications`, `notify_service`. The mark-given blueprint uses it to clear the reminder.
- **`medication_reminder_dose_snoozed`** - a dose reminder was snoozed. Carries `snooze_until`. Clears the current reminder notification.
- **`medication_reminder_supply_refill`** - a supply's refill button was pressed. The supply number listens for this.

Example trigger:

```yaml
trigger:
  - platform: event
    event_type: medication_reminder_dose_given
condition:
  - "{{ trigger.event.data.minutes_early > 60 }}"
action:
  - action: notify.caretakers
    data:
      message: >
        {{ trigger.event.data.medications }} for {{ trigger.event.data.patient }}
        was marked {{ trigger.event.data.minutes_early }} minutes early.
```
