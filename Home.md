# Medication Reminder wiki

A Home Assistant custom integration for UI-managed medication dose tracking, for pets and people, with companion reminder automations.

This wiki is the **companion reference**: troubleshooting, practical recipes, and a full entity, service, and blueprint reference. It complements the main guide rather than repeating it.

## Start here

If you are installing or setting up for the first time, the **[README](https://github.com/magikh0e/ha-medication-reminder/blob/main/README.md)** is the canonical guide: install, add patients and doses, add the reminder automations, dashboards, settings, supply tracking, and the full "how marking works" contract. Come back here when something is not behaving, or when you want to look up an entity, service, event, or blueprint.

## Pages

- **[[Troubleshooting]]** - the common "it is not working" cases and their fixes (no reminders, the `!input` parse error, duplicate reminders, missing buttons, supply not decrementing, and more).
- **[[Recipes]]** - practical how-to snippets: mark a dose from an NFC tag or sensor, log a PRN dose taken earlier, skip or snooze from an automation, variable amounts, pausing a med, wiring an across-the-room alert.
- **[[Entities]]** - every entity the integration creates, its `entity_id` pattern, what it does, and its key attributes.
- **[[Services & events|Services-and-events]]** - the `medication_reminder.*` service calls and the `medication_reminder_*` events you can automate against.
- **[[Blueprints]]** - the five reminder blueprints, what each is for, and their inputs.
- **[[Upgrade notes|Upgrade-notes]]** - what updating does and does not touch, and the few times you need to re-import a blueprint or re-paste a dashboard.
- **[[Feature requests|Feature-requests]]** - how requests get prioritized, what the `needs-votes` label means, and how to help the ideas you want.

## Links

- [Repository](https://github.com/magikh0e/ha-medication-reminder)
- [Changelog](https://github.com/magikh0e/ha-medication-reminder/blob/main/CHANGELOG.md)
- [Issues](https://github.com/magikh0e/ha-medication-reminder/issues) and [Discussions](https://github.com/magikh0e/ha-medication-reminder/discussions)

> This is a reminder aid, not a medical device. Every guard warns; none of them block. See [Safety & fail-safes](https://github.com/magikh0e/ha-medication-reminder/blob/main/README.md#safety--fail-safes) in the README.
