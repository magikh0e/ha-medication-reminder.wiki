# Recipes

Short, practical snippets for common tasks. They use the entities and services the integration publishes; see [[Entities]] and [[Services-and-events]] for the full reference.

Throughout, replace the example `entity_id`s with your own. A dose switch is `switch.<patient>_<time>_<meds>` (for example `switch.bella_8_00_am_apoquel`), and an as-needed dose is `switch.<patient>_<meds>_as_needed`.

## Mark a dose given from an NFC tag, contact sensor, or button

A dose is just a switch, so anything in Home Assistant can mark it. Turn the switch on, or call `mark_given` to also record the real taken-time:

```yaml
trigger:
  - platform: state
    entity_id: binary_sensor.pill_box_lid   # your tag, sensor, or button
    to: "on"
action:
  - action: medication_reminder.mark_given
    target:
      entity_id: switch.bella_8_00_am_apoquel
    data:
      given_at: "{{ now() }}"
```

This clears the reminder, decrements the medication's supply, updates the last-taken time, and feeds the over-dose guard, exactly like tapping **Mark given**. If a trigger could cover more than one dose a day, point it at the switch whose `dose_time` is closest to now.

## Log a PRN (as-needed) dose, including one taken earlier

Press the **Log dose** button (`button.<patient>_log_<meds>_dose`), or from an automation:

```yaml
action: medication_reminder.log_dose
target:
  entity_id: switch.bella_tramadol_as_needed
data:
  taken_at: "{{ now() - timedelta(hours=2) }}"   # optional; omit for "now"
```

Each call logs one dose and decrements the matching supply, with no once-a-day limit, so a med taken several times a day is counted each time.

## Record a scheduled dose taken at a different time

The plain switch is "take now". To log a specific time (the "specify time" equivalent):

```yaml
action: medication_reminder.mark_given
target:
  entity_id: switch.bella_8_00_am_apoquel
data:
  given_at: "2026-01-15 07:40:00"
```

Correcting the time on an already-given dose just updates the timestamp; it does not re-warn or decrement supply again.

## Skip a dose for the day

Clears the dose for today without taking it: reminders and missed-dose alerts stop, but it is not recorded as given and no supply is deducted. It resets at the daily reset.

```yaml
action: medication_reminder.skip_today
target:
  entity_id: switch.bella_8_00_am_apoquel
```

## Snooze a reminder ("remind me later")

Defers a dose's reminder without marking it given or skipped. The whole nag window and the missed-dose escalation move to the later of the dose time and the snooze, so it goes quiet and comes back once if still not handled.

```yaml
action: medication_reminder.snooze
target:
  entity_id: switch.bella_8_00_am_apoquel
data:
  minutes: 45   # optional; default 30
```

## Mark a grouped dose given but skip one medication

For a dose that groups several meds, mark it given while leaving one med's supply alone (no need to split a sometimes-missing med into its own dose):

```yaml
action: medication_reminder.mark_given
target:
  entity_id: switch.bella_8_00_am_apoquel_vitamin_d
data:
  skipped:
    - Vitamin D
```

For a one-tap version, turn on **Partial-dose skip buttons** in Reminder settings; each multi-med scheduled dose then gets a `button.<patient>_<time>_<meds>_skip_<med>` per med.

## Deduct a variable amount at mark time

Turn on **Ask for amount when marking** on the dose. That creates `number.<patient>_<time>_<meds>_amount`. Set it, then mark given any way, and the supply decrements by that amount. From an automation you can pass it directly:

```yaml
action: medication_reminder.mark_given
target:
  entity_id: switch.bella_8_00_am_insulin
data:
  units: 6
```

## Pause a medication (hold without deleting it)

Turn on the dose's pause switch (created when **Pause switches** is enabled in Reminder settings). Its name is "Pause &lt;time&gt; &lt;meds&gt;", so the entity is `switch.<patient>_pause_<time>_<meds>`; find the exact id on the patient's device page.

```yaml
action: switch.turn_on
target:
  entity_id: switch.bella_pause_08_00_apoquel
```

While paused the dose does not remind, does not flag overdue, does not count toward "all doses given", and does not decrement supply. Turn the pause switch off to resume from where it was, no re-setup. Good for "the vet says stop for now" or a gap between prescriptions.

## A fallback notify group

Reminders use each dose's own notify target. The `caretakers` fallback only fires for a dose with no target set, and only if you define the group:

```yaml
notify:
  - platform: group
    name: caretakers
    services:
      - service: mobile_app_your_phone
```

## An across-the-room alert for an overdue dose

`binary_sensor.<patient>_needs_attention` goes red on an overdue dose. Wire it to a light, siren, or pager:

```yaml
trigger:
  - platform: state
    entity_id: binary_sensor.bella_needs_attention
    to: "on"
    for: "00:05:00"
action:
  - action: light.turn_on
    target:
      entity_id: light.kitchen
    data:
      color_name: red
```

## Preview the notifications on demand

To see each notification type without waiting for a dose time (handy for a screenshot), add [`examples/simulate-reminder.yaml`](https://github.com/magikh0e/ha-medication-reminder/blob/main/examples/simulate-reminder.yaml) and run the `script.simulate_med_reminder` action.
