# KeepUp blueprint setup and behavior

See [README.md](README.md) for the exact active/legacy filenames, display names and Import Blueprint instructions. Install the KeepUp integration separately and choose real targets before enabling an automation.

## Important behavior

- Scheduled reports tag their fetch with `keepup.scheduled_reminder_report`. Assist-list and filtered-mobile event listeners require a non-empty matching `action_id`; they ignore unrelated or untagged fetches.
- Smart-home light, TTS and mobile-notification actions are independent parallel channels. A missing light target disables that channel; a blank TTS service disables speech. Blank reminder keywords intentionally match all titles. Set `only_after_sunset` to gate the light channel only.
- Assist timezone fields are passed through `keepup_reminder.format_datetime`; invalid zone names fall back to Home Assistant's configured zone.
- Calendar import uses `calendar.get_events`, `keepup_reminder.import_calendar_event`, and `keepup_reminder.reconcile_calendar_events`. It requires a stable `uid` or `id`; `recurrence_id` distinguishes recurring instances. Events without an identifier are skipped, and reconciliation is disabled for that scan instead of inventing mutable title/time identities. A successful identifiable scan can mark vanished calendar-owned imports completed within its offset-adjusted window; it does not delete them.
- Overdue escalation separates configured age buckets. Optional priority promotion and fallback notification blocks are schema-valid; an unselected light does not prevent importing the automation.
- Phone notification group is visual grouping, not a list of recipients. Android channels are independent of grouping; iOS does not use Android notification channels.

## Overdue escalation routing

The gentle, warning, urgent and critical age buckets are evaluated as independent top-level actions, so a warning-, urgent- or critical-only overdue set is not gated by the presence of a gentle reminder. A focused regression exercises each bucket with a synthetic reminder at its default threshold range. This verifies local routing conditions, not real notification delivery, backend priority updates or device behavior on a live Home Assistant installation.

## Version and validation scope

The release checks use Home Assistant 2026.12.3/Python 3.14 and PyYAML. Generic YAML parsing alone is not an automation validation: the tests also substitute declared defaults/required synthetic inputs and check Core's expanded automation schema. Scheduled custom-trigger and configured-light profiles are covered separately. Existing per-blueprint minimum-version metadata has not been raised merely to match the test environment.

No real Home Assistant instance, automation, service, device or notification is started by these offline checks. Validate each configured automation on your installation before relying on it. The two historical blueprints are kept under `blueprints/automation/keepup_reminder/DEPRECIATED/` for existing users, not recommended as the first choice for new installations.
