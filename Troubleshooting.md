# Troubleshooting

The common "it is set up but not behaving" cases, and what fixes each. If yours is not here, open an [issue](https://github.com/magikh0e/ha-medication-reminder/issues) or [discussion](https://github.com/magikh0e/ha-medication-reminder/discussions).

## No reminders arrive

The integration creates the entities; the reminders are driven by **automations**, which you add separately. If nothing is arriving:

1. **Did you add the reminder automations?** See [Add the reminder automations](https://github.com/magikh0e/ha-medication-reminder/blob/main/README.md#3-add-the-reminder-automations). You need at least the two core blueprints: the **dose reminders** blueprint and the **notification actions** blueprint.
2. **Is a notify target set?** Each patient's reminders go to the notify target chosen in the UI (the switch's `notify_service` attribute). If a dose has none, it falls back to the `caretakers` group, which only works if you defined one. See [[Recipes]] for a fallback group example.
3. **Is the dose actually due today?** A dose is only reminded when its `scheduled_today` attribute is true, which respects day-of-week, every-N-days, on/off cycles, and day-of-month schedules. Check the switch's attributes.
4. **Is the dose paused or already handled?** A paused dose, a dose marked given, and a dose skipped for the day all go quiet by design.

## Error: `unknown scalar tag !` or "could not determine a constructor for the tag !input"

You pasted a **blueprint's contents** into `automations.yaml`, `configuration.yaml`, or a YAML editor. The blueprint files (`medication_reminders.yaml`, `mark_given.yaml`, `early_dose.yaml`, `low_supply.yaml`, `unmark_alert.yaml`) use Home Assistant's `!input` tag and **only work when imported by URL** through the Blueprint importer. Only the importer resolves `!input`.

- To use blueprints: **Settings, Automations & Scenes, Blueprints, Import Blueprint**, and paste the **URL** of the file, not its contents.
- To paste YAML instead: use only [`companion-automations.yaml`](https://github.com/magikh0e/ha-medication-reminder/blob/main/companion-automations.yaml), which has no `!input` and drops straight into `automations.yaml`.

## Reminders arrive twice (duplicates)

You have **both** routes active: the imported blueprints **and** the pasted `companion-automations.yaml`. Pick one route, not both. Delete whichever set you are not keeping.

## The "Mark given" button is missing on my iPhone

It is there, just tucked away. On iPhone, **long-press (or pull down) the notification** to reveal the action buttons. On Android they show on the notification directly. It works the same either way.

## New buttons (Skip today, Remind me later, partial-skip) are missing from notifications

These actions were added to the blueprints over time. **Re-import the blueprint** (its three-dot menu, **Re-import**) to pick them up; automations created from it keep their inputs. A HACS integration update alone does not add them; only a blueprint re-import does.

## Critical/missed alerts do not override Silent or Do Not Disturb

The override is opt-in:

1. Turn on the **Critical missed-dose alert** input on the reminders blueprint (or the `critical_missed` variable in the companion automation), then **re-import** the blueprint.
2. On iPhones, also allow **Critical Alerts** for the Home Assistant app in iOS settings.

## A PRN (as-needed) dose has no amount field

Two things to check:

- **Turn on "Ask for amount when marking"** on that dose (Add/Edit a dose). The amount control only exists for opted-in doses.
- **Update to 0.48.2 or newer.** Before that, a PRN dose stored the setting but never created the amount control. See the [changelog](https://github.com/magikh0e/ha-medication-reminder/blob/main/CHANGELOG.md).

## A supply never goes down

- **The supply's medication name must match a medication in a dose**, by exact name. If it matches no dose it can never decrement, and the integration raises a **Repairs** warning to tell you. Fix the name so they match.
- **PRN doses do not decrement on a schedule.** An as-needed dose has no daily on/off switch, so its supply tracks through the **Log dose** button (or the `log_dose` service), once per press, with no once-a-day limit.
- A scheduled dose decrements **once per dose per day** when marked given, and never on the daily reset. Marking the same dose again the same day does not double-count.

## A supply went down by the wrong amount

- A dose with **"Ask for amount when marking"** on deducts the amount you entered (`marked_units`), not the configured per-dose amount.
- A dose can override the supply's per-dose amount with its own **Units consumed (this dose)** field. A med taken as half a pill some days and a whole pill others is tracked from one supply by adding two doses with the same medication, one per schedule.
- Un-marking a dose (undo, or toggling the switch off) **adds the units back**. You can also set the supply number by hand any time to correct a miscount.

## A medication name got split into two (or a combo drug split apart)

Dose `meds` strings are split into individual medications on `&`, `+`, a comma, or a slash **with spaces around it** (` / `). A **bare** slash is kept, so `Carbimazol 5mg (1/2)`, `TMP/SMX`, and `5mg/ml` stay intact. If a name is splitting when it should not, remove the separating spaces around the slash; if two names should be separate but are not, use one of the separators above.

## Dashboard cards for a feature I enabled are not showing

Some cards only appear once their feature is on, and the dashboards are pasted snapshots, so after you enable a feature you **re-paste (or re-import) the dashboard** to pick up its card. This applies to the **Dose amounts** card (ask-for-amount), the **Took most of it** card (partial-dose skip buttons), the **pill-box plan** view, and the **Prescription refills** card. See [Dashboards](https://github.com/magikh0e/ha-medication-reminder/tree/main/dashboards).

## The "Current medications" card is blank

If you keep a patient but remove all of their doses, older copies of the example dashboards render the whole **Current medications** card as a blank card. The card's template hit a strict-rendering error on a patient with no doses, which took the card down for everyone on it (and Developer Tools, Template did not show the error, because it is not strict). Fixed in **v0.50.0**: update the integration and **re-paste (or re-import) the dashboard** to pick up the corrected card, which now skips a patient who has no doses. See [Dashboards](https://github.com/magikh0e/ha-medication-reminder/tree/main/dashboards).

## "Needs attention" is red and will not clear

`binary_sensor.<patient>_needs_attention` is a `problem` sensor that goes red when a dose is past its time by the nag window and still not given or skipped. It re-evaluates on a 60-second timer and **fails safe toward red** when state is uncertain. Mark the dose given, or skip it for the day, and it clears on the next evaluation. A deliberately skipped dose counts as handled and does not alarm.

## The integration does not appear in HACS

It is in the **default HACS store**, but a fresh listing can take a few hours to propagate. Until then, add `https://github.com/magikh0e/ha-medication-reminder` as an **Integration** under HACS, **Custom repositories**, install, and restart. (Or copy `custom_components/medication_reminder/` into your HA `config/custom_components/` and restart.)

## Some labels show in English on a translated instance

That is expected and safe. Any string a locale has not translated yet falls back to English, so a partial translation never breaks anything. See [[Upgrade-notes]] and the [translations tracker](https://github.com/magikh0e/ha-medication-reminder/issues/13).

## Getting diagnostics

The integration entry offers **downloadable diagnostics** on its device page (Settings, Devices & Services, the entry, the device, Download diagnostics). Attach that to an issue when reporting a problem; it captures the configured doses, supplies, and entity state without any notification content.
