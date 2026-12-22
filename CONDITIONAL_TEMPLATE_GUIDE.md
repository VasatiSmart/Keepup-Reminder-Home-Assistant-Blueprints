# Conditional-template inputs

The shipped KeepUp templates that expose `condition_template` default to an explicit true expression. A blank template is not a reliable replacement for that default.

```yaml
condition_template:
  name: Condition Template
  description: Optional condition; keep the default expression to allow the automation.
  default: "{{ true }}"
  selector:
    text: {}
```

Pass that input to a template condition in a `choose` action. Use `default:` as a sibling of `choose` for fallback actions—not as a property of a `repeat` step or a branch.

```yaml
action:
  - choose:
      - conditions:
          - condition: template
            value_template: !input condition_template
        sequence:
          - action: persistent_notification.create
            data:
              message: Condition matched
    default:
      - action: persistent_notification.create
        data:
          message: Condition did not match
```

Convert string-valued states before numeric comparisons, for example `{{ states('sensor.keepup_due_today') | int(0) > 0 }}`. Boolean states can use `{{ is_state('input_boolean.work_mode', 'on') }}`. Keep your configured entity names accurate; these examples are placeholders.

## Shipped users of this input

- `keepup_reminder_daily_summary.yaml`
- `keepup_reminder_weekly_report.yaml`
- `keepup_assist_due_announcements.yaml`
- `keepup_assist_reminder_list.yaml`
- `keepup_mobile_due_reminder_notifications.yaml`
- `keepup_mobile_filtered_notifications.yaml`
- `keepup_overdue_reminder_escalation.yaml`
- `keepup_scheduled_reminder_report.yaml`
- `keepup_smart_home_reminder_actions.yaml`

See README.md for exact paths and import instructions. This guide explains the shipped pattern; it does not modify an existing automation automatically.
