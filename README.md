# KeepUp Reminder — Home Assistant blueprints

Nine current automation templates, maintained by **Vasatismart**.

## Import

Install the KeepUp backend and integration first. In Home Assistant, open **Settings → Automations & Scenes → Blueprints → Import Blueprint**. Paste the desired file's GitHub URL from `https://github.com/vasatismart/Keepup-Reminder-Home-Assistant-Blueprints/blob/main/blueprints/automation/keepup_reminder/`, import it, then create and configure an automation from it. Each YAML contains its exact `source_url` for updating after publication.

Use the individual **Import** buttons below. They pre-fill the blueprint import dialog with that YAML file’s URL; the files must be published on GitHub first. There is no whole-repository import action here. Review the documented known issues before creating an automation.

| File | Home Assistant display name | Status | Import |
|---|---|---|---|
| [keepup_assist_add_reminder.yaml](blueprints/automation/keepup_reminder/keepup_assist_add_reminder.yaml) | `KeepUp: Add Reminders with Assist` | Active | [![Import keepup_assist_add_reminder.yaml](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fvasatismart%2FKeepup-Reminder-Home-Assistant-Blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fkeepup_reminder%2Fkeepup_assist_add_reminder.yaml) |
| [keepup_assist_due_announcements.yaml](blueprints/automation/keepup_reminder/keepup_assist_due_announcements.yaml) | `KeepUp: Announce Due Reminders with Assist` | Active | [![Import keepup_assist_due_announcements.yaml](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fvasatismart%2FKeepup-Reminder-Home-Assistant-Blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fkeepup_reminder%2Fkeepup_assist_due_announcements.yaml) |
| [keepup_assist_reminder_list.yaml](blueprints/automation/keepup_reminder/keepup_assist_reminder_list.yaml) | `KeepUp: Announce a Reminder List with Assist` | Active | [![Import keepup_assist_reminder_list.yaml](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fvasatismart%2FKeepup-Reminder-Home-Assistant-Blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fkeepup_reminder%2Fkeepup_assist_reminder_list.yaml) |
| [keepup_calendar_event_import.yaml](blueprints/automation/keepup_reminder/keepup_calendar_event_import.yaml) | `KeepUp: Import Calendar Events` | Active | [![Import keepup_calendar_event_import.yaml](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fvasatismart%2FKeepup-Reminder-Home-Assistant-Blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fkeepup_reminder%2Fkeepup_calendar_event_import.yaml) |
| [keepup_mobile_due_reminder_notifications.yaml](blueprints/automation/keepup_reminder/keepup_mobile_due_reminder_notifications.yaml) | `KeepUp: Mobile Notifications for Due Reminders` | Active | [![Import keepup_mobile_due_reminder_notifications.yaml](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fvasatismart%2FKeepup-Reminder-Home-Assistant-Blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fkeepup_reminder%2Fkeepup_mobile_due_reminder_notifications.yaml) |
| [keepup_mobile_filtered_notifications.yaml](blueprints/automation/keepup_reminder/keepup_mobile_filtered_notifications.yaml) | `KeepUp: Filtered Mobile Reminder Notifications` | Active | [![Import keepup_mobile_filtered_notifications.yaml](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fvasatismart%2FKeepup-Reminder-Home-Assistant-Blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fkeepup_reminder%2Fkeepup_mobile_filtered_notifications.yaml) |
| [keepup_overdue_reminder_escalation.yaml](blueprints/automation/keepup_reminder/keepup_overdue_reminder_escalation.yaml) | `KeepUp: Escalate Overdue Reminders` | Active | [![Import keepup_overdue_reminder_escalation.yaml](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fvasatismart%2FKeepup-Reminder-Home-Assistant-Blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fkeepup_reminder%2Fkeepup_overdue_reminder_escalation.yaml) |
| [keepup_scheduled_reminder_report.yaml](blueprints/automation/keepup_reminder/keepup_scheduled_reminder_report.yaml) | `KeepUp Reminder Report` | Active | [![Import keepup_scheduled_reminder_report.yaml](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fvasatismart%2FKeepup-Reminder-Home-Assistant-Blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fkeepup_reminder%2Fkeepup_scheduled_reminder_report.yaml) |
| [keepup_smart_home_reminder_actions.yaml](blueprints/automation/keepup_reminder/keepup_smart_home_reminder_actions.yaml) | `KeepUp: Smart-Home Actions for Reminders` | Active | [![Import keepup_smart_home_reminder_actions.yaml](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fvasatismart%2FKeepup-Reminder-Home-Assistant-Blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fkeepup_reminder%2Fkeepup_smart_home_reminder_actions.yaml) |

Prefer the active blueprints. Configure your actual notification devices, Assist targets, calendars, people and tags; examples are not real device IDs.

- [Behavior/setup notes](DOCUMENTATION.md)
- [Conditional-template guide](CONDITIONAL_TEMPLATE_GUIDE.md)
- Example automations are under `examples/`.
- **Vasatismart's Home Assistant Apps**: `https://github.com/vasatismart/Home-Assistant-Apps`
- Integration: `https://github.com/vasatismart/Keepup-Reminder-Home-Assistant-Integration`

## Validation and license

The shared tests are in `Home-Assistant-Apps/tests/`, with this and the integration repositories checked out as siblings. Run the suite from that repository as documented there. It parses every YAML and expands each through Home Assistant's automation schemas using synthetic inputs; this does not run automations or prove real device, calendar, voice or notification delivery.

Original blueprints: **GPL-3.0-or-later**, copyright **Vasatismart**. See [LICENSE](LICENSE) and [third-party notices](THIRD_PARTY_NOTICES.md).
