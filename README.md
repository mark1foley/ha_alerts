# Home Assistant Alert & Notification Framework

This framework is a stepping stone towards a custom integration that will replace the Home Assistant (HA) [Alert integration](https://www.home-assistant.io/integrations/alert/). It is being used to test concepts and refine the requirements for that development. The work started out of frustration with the limitations of the existing alert features, particularly:

* **Dependency on text files.** Alert entities have to be maintained in a YAML file.
* **Restart required.** HA has to be restarted for changes to take effect.
* **Multiple integrations.** To send alerts you need to understand and use several integrations, including [Alert](https://www.home-assistant.io/integrations/alert/) and [Notify](https://www.home-assistant.io/integrations/notify), and how the [Companion App](https://companion.home-assistant.io/) interacts with them. You also need to know the difference between the `notify.notify` and `notify.persistent_notification` actions.
* **Automations for alerts.** The Alert integration can't configure the more advanced Companion App features, such as [critical notifications](https://companion.home-assistant.io/docs/notifications/critical-notifications/) and [actionable notifications](https://companion.home-assistant.io/docs/notifications/actionable-notifications/), so an automation is needed. Repeat notifications are difficult to do in an automation.
* **No alert classification.** Attributes such as repeat interval, whether an alert can be acknowledged, actions and notification settings are set per alert or automation. There is no framework to classify alerts and give a consistent user experience.
* **Alert counts.** There is no built-in way to sync the alert count to the badge on the iOS Companion App. The Android client takes a slightly different approach to badge counts.

In its current state this framework addresses most of these issues. It is built from blueprints, template sensors, automations and scripts, so it still requires solid HA knowledge to install and maintain: there are YAML files to edit and automations to write. Those ease-of-use gaps are what the custom integration is meant to close, so for now the framework is unsuitable for the HA novice.

### What it does

You define an alert once and give it a severity, and the framework handles the rest of its life:

* **Consistent severity levels.** Six levels (info, minor, action, major, security, critical) each have a fixed notification behaviour. Major uses the iOS "time-sensitive" level, and critical and security use "critical". Each level goes to its own audience (a notify group), so you choose once who hears about what.
* **Repeats until dealt with.** Action alerts repeat hourly, major every 15 minutes and critical every 5 minutes, without a repeat automation of your own.
* **Acknowledge from the notification.** The Acknowledge button stops the repeats and clears the notification from the phone's tray. Alerts can instead have custom action buttons that run a service, such as closing a door.
* **Clears itself.** When the condition resolves, the alert resets and its notifications are removed.
* **A visible lifecycle.** A status helper per alert records where it is: idle, skipped, suppressed, notified, actioned or acknowledged.
* **Suppression while someone is home.** A single switch silences alerts marked as suppressible while someone is home. Safety alerts, such as smoke or flood, can opt out.
* **Presence-aware severity.** An alert can use a different severity when nobody is home, for example minor at home and major when away.
* **Skip the first notification.** For repeating alerts, `skip_first` ignores a brief blip and notifies at the next repeat only if the condition is still active.
* **Startup protection.** For two minutes after HA starts, alert processing is paused so integrations that briefly report `unavailable` don't cause an alert storm. Alerts still active afterwards are then re-notified.
* **Counts and dashboards.** A count of active alerts (security excluded), a "someone home" sensor, an example dashboard card, and on iOS an app-icon badge kept in sync with the count.
* **Per-alert extras.** An image, a dashboard link and up to two action buttons.

Android support is partial; see [Platform notes](docs/design-reference.md#platform-notes-ios-and-android). The design reference lists known issues and limitations.

### Feedback wanted

Anyone is welcome to use this framework. It is a prototype, so the YAML structure will change. The most useful feedback is on behaviour: does the alert lifecycle match how you'd want alerts to work, and what do you do today that this doesn't cover? Please post bugs and ideas on the [Issues](https://github.com/mark1foley/ha_alerts/issues) page.

## Installing

Follow [INSTALL.md](INSTALL.md). It is a step-by-step manual install, with `curl` commands for each file.

## Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Severity levels](#severity-levels)
- [More documentation](#more-documentation)

## Overview

Each alert is a template binary sensor created from a blueprint, which enforces a consistent set of attributes (severity, title, message, tag, status helper and so on). Everything else (notifications, repeats, clearing, dashboard) reads those attributes, so adding an alert never means writing new automations.

Key design principles:

- Alert state and metadata live in template binary sensors, which are the single source of truth for all framework components.
- Template binary sensors are created from a blueprint that enforces a consistent attribute schema.
- `binary_sensor.automated_alert_sensors` is a UI-created group and is the registry of all alert sensors.
- No device references in scripts or automations. Audiences are managed through notify groups.
- Six shared automations handle all alerts, however many are defined.
- The `alert:` integration is not used.

What it gives you:

- Six severities (info, minor, action, major, security, critical) with different channels, interruption levels and repeat intervals.
- Acknowledge button on notifications, plus up to two custom action buttons per alert.
- Suppression when someone is home (the "silencer"), per alert.
- `skip_first`, to delay the first notification until the first repeat.
- `not_home_severity`, to raise or lower an alert's severity when nobody is home.
- Startup gating, so a Home Assistant restart doesn't produce false alerts.
- App badge count sync on iOS.
- An example dashboard card with severity colours, message and status.

## Architecture

| Component                                 | What it does                                                                                                                                                                                    | Implementation                                                                                                                                                                                 | File                                                     |
| ----------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| Alert binary sensor                       | Source of truth for alert state. Carries all metadata as attributes, including severity, title, message, tag, status_helper, skip_first, not_home_severity, is_suppressible and trigger_entity. | Template blueprint instance. Entity ID derived from the tag. A restart is needed after blueprint file changes.                                                                                 | `template-sensors/binary-sensor-blueprint_alerts.yaml` |
| `alert_binary_sensor_blueprint`         | Enforces a consistent attribute schema. Generates the entity ID and name from the tag. Only `trigger_entity` is used in the state template.                                                   | Template domain blueprint, instantiated with `use_blueprint`.                                                                                                                                | `blueprints/template/mark1foley/`                      |
| `binary_sensor.automated_alert_sensors` | Registry of all alert binary sensors, used by all framework automations.                                                                                                                        | UI-created binary sensor group helper.                                                                                                                                                         | Settings > Helpers                                       |
| `script.alert_notify`                   | Central routing. Dispatches to persistent notification, mobile push and TTS based on severity. Sets the status helper to `notified` (`idle` for security).                                  | Reads severity to choose channels, priority levels and action buttons.                                                                                                                         | `alert_notify_script.yaml` (in `scripts.yaml`)       |
| `script.alert_clear`                    | Dismisses the persistent notification and clears the mobile tray. Sets the status helper to `idle` or `acknowledged`.                                                                       | Called by the State Change and Acknowledge automations.                                                                                                                                        | `alert_clear_script.yaml` (in `scripts.yaml`)        |
| Alert Framework: State Change             | Triggered by `sensor.automated_alert_active_count`. Handles activate (notify, skip or suppress) and resolve (clear). Computes the effective severity from `not_home_severity`.              | Queued mode. Checks `startup_complete`, the suppressor and `skip_first`.                                                                                                                   | `automations.yaml`                                     |
| Alert Framework: Repeat                   | Re-notifies active alerts. Triggered every 5 minutes and when `binary_sensor.automated_alert_home` changes. Handles suppressed-state transitions and `not_home_severity` changes.           | Action 60 min, major 15 min, critical 5 min. Minor and security only on suppression recovery or a home change.                                                                                 | `automations.yaml`                                     |
| Alert Framework: Acknowledge              | Handles notification button presses (`ACK_<TAG>`, `ACTION1_<TAG>`, `ACTION2_<TAG>`).                                                                                                      | Listens for `mobile_app_notification_action` events.                                                                                                                                         | `automations.yaml`                                     |
| Alert Framework: Badge Sync               | Silently updates the badge count on active-count change and at startup. iOS only.                                                                                                               | State trigger on `sensor.automated_alert_active_count`. Sends to `notify.badge_audience`.                                                                                                  | `automations.yaml`                                     |
| Alert Framework: Startup                  | Turns off `startup_complete`, waits 2 minutes, re-notifies active alerts, then turns it back on.                                                                                              | Prevents false alerts on restart.                                                                                                                                                              | `automations.yaml`                                     |
| Alert Framework: Periodic Badge Sync      | Resyncs the badge count every 10 minutes. iOS only.                                                                                                                                             | `time_pattern` trigger every 10 minutes.                                                                                                                                                     | `automations.yaml`                                     |
| `sensor.automated_alert_active_count`   | Drives the app badge count. Excludes security alerts.                                                                                                                                           | Template sensor counting group members that are `on`. Created as a UI helper (YAML alternative: `alert_counter_sensor.yaml`).                                                              | Settings > Helpers                                       |
| Notify groups                             | Audience management per severity.                                                                                                                                                               | `notify.minor_audience`, `notify.action_audience`, `notify.major_audience`, `notify.security_audience`, `notify.critical_audience` and `notify.badge_audience` (iOS devices only). | `alert_notify_groups.yaml`                             |

## Severity levels

![Severity levels and behaviour](docs/images/severity-table.svg)

<details>
<summary>Text version of the table</summary>

| Behaviour               | INFO          | MINOR                     | ACTION                     | MAJOR                     | SECURITY                     | CRITICAL                     |
| ----------------------- | ------------- | ------------------------- | -------------------------- | ------------------------- | ---------------------------- | ---------------------------- |
| Use case                | Passive / FYI | Needs attention soon      | Task reminder              | Needs prompt attention    | Immediate security action    | Immediate action required    |
| Persistent notification | yes           | yes                       | yes                        | yes                       | no                           | yes                          |
| Mobile push             | no            | yes                       | yes                        | yes                       | yes                          | yes                          |
| iOS interruption level  | n/a           | active                    | active                     | time-sensitive            | critical                     | critical                     |
| Android channel         | n/a           | minor                     | action                     | major                     | security                     | critical                     |
| TTS announcement        | no            | no                        | no                         | no                        | yes                          | yes (if `tts_target` set)  |
| Repeat while active     | no            | no                        | yes                        | yes                       | no                           | yes                          |
| Repeat interval         | n/a           | n/a                       | 60 min                     | 15 min                    | n/a                          | 5 min                        |
| Badge count (iOS only)  | no            | yes                       | yes                        | yes                       | no                           | yes                          |
| Acknowledgeable         | no            | no                        | yes                        | yes                       | yes                          | yes                          |
| Ack stops repeating     | n/a           | n/a                       | yes                        | yes                       | n/a                          | yes                          |
| Ack clears mobile tray  | n/a           | n/a                       | yes                        | yes                       | yes                          | yes                          |
| Ack clears persistent   | n/a           | n/a                       | no, stays until resolved   | no, stays until resolved  | n/a                          | no, stays until resolved     |
| Auto-clear on resolve   | yes           | yes                       | no (manual Done)           | yes                       | no (manual Done)             | yes                          |
| Notify group            | n/a           | `notify.minor_audience` | `notify.action_audience` | `notify.major_audience` | `notify.security_audience` | `notify.critical_audience` |

</details>

Notes:

- Security severity uses `notify.security_audience`. Create that group in `alert_notify_groups.yaml` and restart Home Assistant before using security alerts.
- Repeat intervals are fixed per severity in the Repeat automation, not per alert. Acknowledging is the escape valve if a repeat is too aggressive in a given situation.
- Acknowledging an `action` alert is documented to clear the mobile tray, but the clear currently skips `notify.action_audience`. See [Known issues](docs/design-reference.md#known-issues-and-limitations).

## More documentation

The full design reference is in [docs/design-reference.md](docs/design-reference.md):

- [Adding a new alert](docs/design-reference.md#adding-a-new-alert)
- [Alert lifecycle](docs/design-reference.md#alert-lifecycle)
- [Status helper states](docs/design-reference.md#status-helper-states)
- [Alert binary sensor schema](docs/design-reference.md#alert-binary-sensor-schema)
- [Presence-based severity](docs/design-reference.md#presence-based-severity)
- [Silencer (suppressor)](docs/design-reference.md#silencer-suppressor)
- [Complex alert triggers](docs/design-reference.md#complex-alert-triggers)
- [Acknowledgement](docs/design-reference.md#acknowledgement)
- [Custom action buttons](docs/design-reference.md#custom-action-buttons)
- [Badge count](docs/design-reference.md#badge-count)
- [Platform notes (iOS and Android)](docs/design-reference.md#platform-notes-ios-and-android)
- [Framework constants](docs/design-reference.md#framework-constants)
- [Example dashboard card](docs/design-reference.md#example-dashboard-card)
- [Known issues and limitations](docs/design-reference.md#known-issues-and-limitations)
- [Future enhancements](docs/design-reference.md#future-enhancements)
- [File structure](docs/design-reference.md#file-structure)
