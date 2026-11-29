# Blueprints

The reminders themselves are driven by automations you create from these blueprints. Import each by its **URL** (Settings, Automations & Scenes, Blueprints, Import Blueprint, paste the URL, not the file contents), then create an automation from it. To update later, use the blueprint's three-dot menu, **Re-import**; automations made from it pick up the change and keep their inputs. A HACS integration update does **not** need a re-import; only re-import when a release note says the blueprint itself changed.

> The paste-the-YAML alternative is a single file, [`companion-automations.yaml`](https://github.com/magikh0e/ha-medication-reminder/blob/main/companion-automations.yaml). Pick one route, blueprints **or** the companion YAML, not both, or reminders are duplicated. See [[Troubleshooting]] if you hit the `!input` parse error.

Every blueprint has a **Fallback notify target** input, used only for a patient whose dose has no notify target of its own.

## Core (needed for reminders)

### Dose reminders and missed-dose escalation

`medication_reminder/medication_reminders.yaml`
[import URL](https://github.com/magikh0e/ha-medication-reminder/blob/main/blueprints/automation/medication_reminder/medication_reminders.yaml)

Sends a reminder when a dose is due and not given, nags every 15 minutes for 45 minutes, then escalates once as a time-sensitive "missed" alert. Inputs:

- **Fallback notify target** (`fallback_notify`)
- **Critical missed-dose alert** (`critical_missed`) - makes the missed alert override Silent and Do Not Disturb (a critical alert on iPhone, a high-importance channel on Android). Off by default; on iPhone also needs Critical Alerts allowed for the HA app.
- **Group reminders at the same time** (`group_reminders`) - combine several doses due for one patient at the same time into one notification. On by default.
- **Strict reminders** (`strict_reminders`) - leave only **Mark given** on the reminder and missed notifications, dropping Skip today and Remind me later, so a critical dose cannot be deferred or skipped from the phone. Off by default.
- **Open dashboard when the notification is tapped** (`dashboard_path`) - a Lovelace path such as `/lovelace-meds/0`.

### Notification actions (mark given / skip / snooze)

`medication_reminder/mark_given.yaml`
[import URL](https://github.com/magikh0e/ha-medication-reminder/blob/main/blueprints/automation/medication_reminder/mark_given.yaml)

Pairs with the reminders blueprint; handles the **Mark given**, **Skip today**, and **Remind me later** buttons on the notifications. Inputs:

- **Fallback notify target** (`fallback_notify`)
- **Snooze delay** (`snooze_minutes`) - how long "Remind me later" defers the dose.

## Optional

### Early-dose warning

`medication_reminder/early_dose.yaml`
[import URL](https://github.com/magikh0e/ha-medication-reminder/blob/main/blueprints/automation/medication_reminder/early_dose.yaml)

Warns the caretaker when a dose is marked given well before its scheduled time, with an **undo** button that turns the dose back off. Inputs:

- **Fallback notify target** (`fallback_notify`)
- **Grace minutes** (`grace_minutes`) - how early a dose has to be to trigger the warning.

### Low-supply refill reminder

`medication_reminder/low_supply.yaml`
[import URL](https://github.com/magikh0e/ha-medication-reminder/blob/main/blueprints/automation/medication_reminder/low_supply.yaml)

Sends a once-a-day refill reminder for anything at or below its low-stock threshold (or out of refills). Inputs:

- **Fallback notify target** (`fallback_notify`)
- **Check time** (`check_time`) - the time of day to run the check.
- **Open dashboard when the notification is tapped** (`dashboard_path`)

### Un-mark alert

`medication_reminder/unmark_alert.yaml`
[import URL](https://github.com/magikh0e/ha-medication-reminder/blob/main/blueprints/automation/medication_reminder/unmark_alert.yaml)

Notifies when a dose that was marked given is later un-marked, so an accidental or deliberate reversal is visible. Inputs:

- **Fallback notify target** (`fallback_notify`)
- **Open dashboard when the notification is tapped** (`dashboard_path`)
