# Blueprints

The reminders themselves are driven by automations you create from these blueprints. Import each by its **URL** (Settings, Automations & Scenes, Blueprints, Import Blueprint, paste the URL, not the file contents), then create an automation from it. To update later, use the blueprint's three-dot menu, **Re-import**; automations made from it pick up the change and keep their inputs. A HACS integration update does **not** need a re-import; only re-import when a release note says the blueprint itself changed.

> The paste-the-YAML alternative is a single file, [`companion-automations.yaml`](https://github.com/magikh0e/ha-medication-reminder/blob/main/companion-automations.yaml). Pick one route, blueprints **or** the companion YAML, not both, or reminders are duplicated. See [[Troubleshooting]] if you hit the `!input` parse error.

Every blueprint that sends notifications has a **Fallback notify target** input, used only for a patient whose dose has no notify target of its own. (The auto-mark blueprint below sends nothing, so it has no such input.)

## Core (needed for reminders)

### Dose reminders and missed-dose escalation

`medication_reminder/medication_reminders.yaml`
[import URL](https://github.com/magikh0e/ha-medication-reminder/blob/main/blueprints/automation/medication_reminder/medication_reminders.yaml)

Sends a reminder when a dose is due and not given, nags every 15 minutes for 45 minutes, then escalates once as a time-sensitive "missed" alert. Reads each dose's **Reminder urgency** (the per-patient `alert_level` setting in the integration: `default` / `time_sensitive` / `critical`) and sets the due and missed notifications' push urgency from it, so a critical med can override Silent / Do Not Disturb while other reminders stay normal. One payload serves a mix of phones (iPhone reads interruption-level + critical sound; Android reads a high-importance channel). Re-import after upgrading so it picks up the setting. Inputs:

- **Fallback notify target** (`fallback_notify`)
- **Critical missed-dose alert** (`critical_missed`) - a global override that makes *every* missed alert critical regardless of per-patient urgency (a critical alert on iPhone, a high-importance channel on Android). Off by default; on iPhone also needs Critical Alerts allowed for the HA app. For per-patient control prefer the Reminder urgency setting above.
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

Sends a once-a-day refill reminder for anything at or below its low-stock threshold (or out of refills). On the Home Assistant mobile app the notification also carries a **"Refill &lt;med&gt;" button** for each low medication (up to three); tapping one presses that med's refill button, exactly like tapping it on the dashboard, and this same automation handles the tap. Other notify targets ignore the buttons and still get the text. Inputs:

- **Fallback notify target** (`fallback_notify`)
- **Check time** (`check_time`) - the time of day to run the check.
- **Open dashboard when the notification is tapped** (`dashboard_path`)
- **Refill buttons on the notification** (`add_refill_buttons`) - on by default; turn off to send plain text with no action buttons.

### Un-mark alert

`medication_reminder/unmark_alert.yaml`
[import URL](https://github.com/magikh0e/ha-medication-reminder/blob/main/blueprints/automation/medication_reminder/unmark_alert.yaml)

Notifies when a dose that was marked given is later un-marked, so an accidental or deliberate reversal is visible. Inputs:

- **Fallback notify target** (`fallback_notify`)
- **Open dashboard when the notification is tapped** (`dashboard_path`)

### Auto-mark doses as taken

`medication_reminder/auto_mark.yaml`
[import URL](https://github.com/magikh0e/ha-medication-reminder/blob/main/blueprints/automation/medication_reminder/auto_mark.yaml)

For supply-tracking setups where you do not want to tap each dose. On a one-minute time pattern it marks every scheduled dose given at (or after) its dose time, so the supply decrements on schedule with no manual action. It finds the dose switches by the integration's own attributes, so adding a medication needs no edit here.

Understand the trade-off before enabling it: an auto-marked dose always counts as taken, so the adherence side stops meaning anything for those doses. "Needs attention" / overdue never trips, "all doses given" is always satisfied, and the streak counts them whether or not they were actually taken. Use it when you want supply tracking with reminders effectively off, not when you rely on adherence. A dose you have already skipped for the day, or paused, is left alone, and so is anything not scheduled today. As-needed (PRN) and relative/interval doses are never auto-marked (PRN has no schedule to key off, and a relative dose is timed from when you actually take the previous one); mark those yourself. Inputs:

- **Patients to auto-mark** (`patients`) - comma-separated patient names, spelled as the integration shows them (for example `Alice, Bob`). Blank auto-marks every patient's scheduled doses, so scoping it to a patient also auto-covers any medication you add for them later.
- **Grace period (minutes)** (`grace_minutes`) - how long after a dose's scheduled time to wait before auto-marking, which leaves you a chance to mark it yourself first. `0` marks it right at the scheduled time.
