# Entity reference

Every entity the integration creates, grouped by what it belongs to. Entity ids follow `<domain>.<patient>_<name>`; the exact id is always on the patient's device page (Settings, Devices & Services, the entry, the device). `<meds>` and `<med>` are slugified medication names; `<time>` is the dose time.

For the service calls and events these entities use, see [[Services-and-events]].

## One per patient

- **`binary_sensor.<patient>_all_doses_given`** - on when every one of that patient's doses is **handled** today (given or skipped). Attributes: `total`, `given`, `skipped`, `skipped_doses`, `remaining`, `pending`.
- **`binary_sensor.<patient>_needs_attention`** (device class `problem`) - **red when a dose is overdue** (past its time by the nag window and still not given or skipped). Re-evaluates on a 60-second timer and fails safe toward red. Attributes: `overdue`, `overdue_count`.
- **`binary_sensor.<patient>_supplies_low`** (device class `problem`) - **red when any of the patient's supplies hits its threshold, or a tracked prescription runs out of refills**. Attributes: `low` (list), `refills_out` (list), `refills_out_count`.
- **`binary_sensor.<patient>_supplies_expiring`** (device class `problem`) - only created when at least one of the patient's supplies has an expiry date. **Red when any of those supplies is expired or within its warning window** (per-supply, default 30 days). Re-checks on a 60-second timer so it trips on the date alone. Attributes: `expired` (list), `expired_count`, `expiring_soon` (list, each with how long is left, e.g. `Aspirin (in 9 days)`), `expiring_count`, and a readable `reason` line.
- **`sensor.<patient>_next_dose`** (device class `timestamp`) - the next upcoming dose time, with the medications as an attribute.
- **`sensor.<patient>_medications`** - state is the count of distinct medications the patient takes. The `medications` attribute holds each one's optional detail (full name, strength, brand, prescribed-for, dosage); the `summary` attribute is a ready-to-share "current medications" list.
- **`sensor.<patient>_pill_box_plan`** ("Pill-box plan") - the per-day plan the dashboard plan card draws, rows of medication by time-slot quantity.
- **`sensor.<patient>_adherence_streak`** ("Adherence streak") - the run of days with all doses handled.
- **`number.<patient>_plan_day_offset_from_today`** ("Plan day (offset from today)") - shifts the pill-box plan view to another day.
- **`calendar.<patient>_medication`** - the whole schedule laid out as calendar events, which makes every-N-days and on/off-cycle doses easy to see.

## One per dose

- **`switch.<patient>_<time>_<meds>`** - the dose. Scheduled and relative doses read `switch.<patient>_<time>_<meds>`; turning it on marks the dose given, and the daily reset turns all off. The as-needed (PRN) mark-given switch `switch.<patient>_<meds>_as_needed` is **deprecated**: since v0.50.0 it is disabled by default for new PRN doses, because it never tracked anything for a PRN dose. Log PRN intake with the **Log dose** and **Undo last dose** buttons (see below) instead. Existing PRN doses keep their switch until a future major release removes it. Attributes: `patient`, `patient_type`, `dose_time`, `medications`, `dose_units`, `days`, `schedule_type`, `interval_days`, `anchor_date`, `cycle_on`, `cycle_off`, `month_days`, `scheduled_today`, `skipped`, `skipped_today`, `snooze_until`, `paused`, `ask_units`, `marked_units`, `notify_service`, `nag_minutes`, `nag_interval`, `time_format`, `alert_level`, `given_at`. A dose is only reminded, counted, or flagged overdue when `scheduled_today` is true. `alert_level` (`default` / `time_sensitive` / `critical`) is the per-patient reminder urgency the reminders blueprint reads to set the notification's push interruption-level (iOS) and channel/importance (Android).
- **`number.<patient>_<time>_<meds>_amount`** - only when **Ask for amount when marking** is on for the dose. Set it to the amount about to be taken; the supply then decrements by that instead of the configured amount.
- **`button.<patient>_<time>_<meds>_skip_<med>`** ("Mark given, skip &lt;med&gt;") - only when **Partial-dose skip buttons** is on, one per med in a scheduled dose that groups two or more meds. Marks the dose given with just that med skipped.
- **`switch.<patient>_pause_<time>_<meds>`** ("Pause &lt;time&gt; &lt;meds&gt;") - only when **Pause switches** is on, for scheduled doses. On suspends the dose (no reminders, not overdue, not in the day summary, no supply counted) until switched off.

## One per tracked supply

- **`number.<patient>_<med>_supply`** - units on hand, settable. Decrements when a dose containing that medication is marked given (once per dose per day, restart-safe, never on the daily reset); un-marking adds the units back. Attributes: `doses_left`, `est_runout_date`; with a cost per unit also `value_on_hand`, `cost_per_dose`, `est_monthly_cost`; with refills set also `refills_remaining`, `refills_configured`, `refills_out`; with a unit/form label also `unit`; with an expiry date also `expiry_date`, `days_until_expiry`, `expired`, `expiring_soon`, `expiry_warn_days` (and `lot` for the batch/LOT, if set), which the `supplies_expiring` sensor reads.
- **`button.<patient>_<med>_refill`** - one-tap restock. By default sets the supply to its refill amount; with **Add on refill** it adds instead (capped at max). Attributes: `refill_mode` (`set` or `add`), `refill_amount`, `patient`, `medication`. Fires `medication_reminder_supply_refill`.

## One per as-needed (PRN) dose

PRN doses have no schedule, so they do not use the daily on/off switch. These track their intake instead:

- **`button.<patient>_log_<meds>_dose`** ("Log &lt;meds&gt; dose") - logs one dose and decrements the matching supply, with **no** once-a-day limit. Fires `medication_reminder_dose_logged`. The `log_dose` service does the same with an optional earlier `taken_at`.
- **`button.<patient>_undo_last_<meds>_dose`** ("Undo last &lt;meds&gt; dose") - walks back the most recent log for that med, for an accidental tap: the supply is put back by exactly what the log removed, the doses-today and days-this-month counts step down, and the over-dose guard rolls back a step. Does nothing when nothing is logged. The `unlog_dose` service does the same. Internally it fires `medication_reminder_dose_unlog_request`, which the last-taken sensor answers with `medication_reminder_dose_unlogged`.
- **`sensor.<patient>_<med>_last_taken`** (device class `timestamp`) - when the med was last logged. Restart-safe. Drives the dashboard "last taken" line and the over-dose guard. Owns the undo history: a bounded `log_history` attribute of recent logs (time + amount), persisted so an undo restores the exact previous time.
- **`sensor.<patient>_<med>_doses_today`** - how many doses were logged so far today, resetting at the patient's daily reset. Restart-safe.
- **`sensor.<patient>_<med>_days_this_month`** - how many distinct days in the rolling last 30 the med was logged (for a days-per-month limit, e.g. acute pain or migraine meds). The `dates` attribute lists which days; the window rolls forward on its own. A `date_counts` attribute keeps per-day tallies (persisted) so an undo is exact: two doses on a day then one undo keeps the day. Restart-safe.
- **`binary_sensor.<patient>_<med>_dose_guard`** (device class `problem`) - only for a PRN dose that sets a minimum interval and/or a cap. **Red when another dose now would be too soon or over the cap**; it warns, never blocks. Attributes: `too_soon`, `over_cap`, `next_allowed`, `last_taken`, `doses_today`, `remaining_today`, `min_interval_hours`, `max_per_day`. The cap is counted per day by default. If the dose sets a **cap window (hours)**, the cap is counted over a rolling window of that many hours instead (no more than the cap in any N hours), `doses_today` / `remaining_today` then refer to that window, and the guard also exposes `cap_window_hours`, `next_reset` (when the oldest dose in the window ages out, so the count drops and a slot frees), and `window_log` (the dose times still counting).
