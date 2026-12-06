# Roku TV: HDMI needs permission

Parental control for the HDMI inputs on a Roku TV, using Home Assistant.

- On HDMI with no time granted: the TV goes to the Roku Home screen. It stays on.
- Streaming apps, Live TV and AV are not restricted.
- Grant 15 minutes, 30 minutes, 1 hour, 2 hours or the rest of the day.
- Optional Telegram message with approval buttons when someone switches a running TV to HDMI.
  Powering on straight into HDMI, or time running out, is silent.

## Screenshot

This is the dashboard from my own setup, which these blueprints were adapted from. The sample
card further down is simpler: it has no TV details or input picker.

![Basement TV dashboard with time left, TV status, input picker and grant buttons](dashboard.png)

## How this was made

I had AI (Claude Code) do this. It configured my Home Assistant by running commands against
the Kubernetes pod it runs in: reading the existing config, editing the YAML, checking it and
restarting Home Assistant. It then wrote these blueprints and this guide, published the
repository, and used browser automation to take the screenshot above. The setup itself was
not done by clicking through the browser.

## Requirements

- Home Assistant 2025.11 or newer
- The Roku integration
- Optional: the Telegram bot integration, set to polling or webhooks (broadcast cannot receive buttons)

## Status

Early release. Both blueprints pass the Home Assistant 2025.11.1 configuration check. These
blueprint versions have not yet been run against a real TV, and newer releases are untested.
They are adapted from a working setup on one TCL Roku TV.

## Setup

1. In Home Assistant, go to Settings > Automations & scenes > Blueprints > **Import blueprint**
   and import each of these URLs:

   ```
   https://github.com/milagrofrost/ha-roku-hdmi-permission/blob/main/roku_tv_allow.yaml
   ```

   ```
   https://github.com/milagrofrost/ha-roku-hdmi-permission/blob/main/roku_hdmi_permission.yaml
   ```
2. Create a timer helper (Settings > Devices & services > Helpers > Timer) with **Restore** on.
3. Create a script from **Roku TV: grant HDMI time**.
4. Create an automation from **Roku TV: HDMI needs permission**, picking the same TV and timer
   and the script from step 3.
5. Add the dashboard card below.

## Dashboard card

Replace `script.tv_grant` and `timer.tv_allowance` with your own entity IDs.

```yaml
type: vertical-stack
cards:
  - type: tile
    entity: timer.tv_allowance
    name: Time left
  - type: grid
    columns: 2
    square: false
    cards:
      - type: button
        name: 15 min
        icon: mdi:timer-play
        tap_action: {action: perform-action, perform_action: script.tv_grant, data: {minutes: 15}}
      - type: button
        name: 30 min
        icon: mdi:timer-play
        tap_action: {action: perform-action, perform_action: script.tv_grant, data: {minutes: 30}}
      - type: button
        name: 1 hour
        icon: mdi:timer-play
        tap_action: {action: perform-action, perform_action: script.tv_grant, data: {minutes: 60}}
      - type: button
        name: 2 hours
        icon: mdi:timer-play
        tap_action: {action: perform-action, perform_action: script.tv_grant, data: {minutes: 120}}
      - type: button
        name: Rest of day
        icon: mdi:weather-night
        tap_action: {action: perform-action, perform_action: script.tv_grant, data: {rest_of_day: true}}
      - type: button
        name: Stop now
        icon: mdi:television-off
        tap_action: {action: perform-action, perform_action: script.tv_grant, data: {stop: true}}
```

## Limits

- This is a deterrent, not a lock. Anyone who can use your Home Assistant can grant time or
  turn the automation off, and unplugging the TV's network stops enforcement.
- The Roku is polled, so blocking can take several seconds.
- A new grant replaces the time left. The timer keeps running while the TV is off.
- If you have another automation that powers the TV off on a schedule, make it check that the
  allowance timer is idle.
- Tapping Stop while a grant is still switching inputs can trigger one blocked message.
