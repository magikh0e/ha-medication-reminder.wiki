# Upgrade notes

What updating does and does not touch, and the few times you need to do more than restart. Version-by-version history is in the [changelog](https://github.com/magikh0e/ha-medication-reminder/blob/main/CHANGELOG.md).

## Updating the integration

In HACS, open **Medication Reminder**, use the three-dot menu, **Redownload**, choose the latest version, then **restart Home Assistant**. Your patients, doses, schedules, supplies, and medication detail are all preserved; the config lives in the integration entry, not in the code you updated. Core changes (new events, new attributes, behavior fixes) apply automatically after the restart.

So the normal upgrade is: redownload, restart, done.

## When you need to re-import a blueprint

Only when a **release note says a blueprint changed**, for example a new notification button (Skip today, Remind me later, partial-skip) or a new toggle (Critical missed, Strict reminders). Then open the blueprint, three-dot menu, **Re-import**; automations made from it pick up the change and keep their inputs.

A HACS integration update on its own does **not** need a blueprint re-import. If a notification is missing an action you expected, a re-import is usually the fix (see [[Troubleshooting]]).

## When you need to re-paste the companion YAML

Only if you use the **pasted-YAML route** (not blueprints) and a release updates [`companion-automations.yaml`](https://github.com/magikh0e/ha-medication-reminder/blob/main/companion-automations.yaml). Re-paste the updated file, and **replace** your existing `medication_reminder_*` automations rather than adding a second copy, so reminders are not duplicated. Reload automations afterward.

Do not run both routes at once (imported blueprints **and** the companion YAML); pick one.

## When you need to re-paste or re-import a dashboard

The bundled dashboards are snapshots you paste in, so they do not update themselves. Re-paste (or re-import) the dashboard when:

- You **enable a feature whose card is new**: the **Dose amounts** card (ask-for-amount), the **Took most of it** card (partial-dose skip buttons), the **pill-box plan** view, or the **Prescription refills** card. The card only appears after you re-paste.
- A **release updates the dashboards** and you want the new layout.

The dashboards and screenshots are in [`dashboards/`](https://github.com/magikh0e/ha-medication-reminder/tree/main/dashboards).

## Moving from pasted YAML to blueprints

Optional, and a good idea if you want one-click updates. Delete your old pasted `medication_reminder_*` automations, then import the blueprints (see [[Blueprints]]). This swaps hand-managed YAML for automations you update by re-import.

## Languages after an update

New config strings in a release start out English for a locale until that locale is topped up. Any untranslated string falls back to English, so an update never breaks a translated instance; some new labels just show in English until the locale catches up. Coverage is tracked in [#13](https://github.com/magikh0e/ha-medication-reminder/issues/13).
