# YAML-Only Integrations

Use managed YAML config editing (with backup, validation, and `check_config` verification) for integrations that have no config flow and no REST/WebSocket API for creation.

This does NOT apply to:

- Automations/scripts/scenes (use config APIs)
- `.storage/` files (use REST/WebSocket APIs)
- `http` (2026.8+): moved to a storage-backed store with a WebSocket API (`http/config/configure` restarts HA at once when the config changes, so ask first. After the restart, `revert_at` from `http/config` says when HA restarts again and reverts, about 5 minutes later. Before then, have the user check that they can still reach HA in every way they use, and only then call `http/config/promote`: it cancels the revert. No `revert_at` means there is nothing to promote. If `pending` then has an `error`, the new settings failed and HA runs the old ones: report the error), managed from Settings → System → Network. A `configuration.yaml` `http:` block is imported once and then ignored, and HA raises a repair issue asking the user to remove it
- UI-configured integrations and helpers (config flow): `input_*` helpers, the UI Group Helper (Settings → Devices & Services → Helpers → Group), and most modern notify integrations — **unless the helper's flow has no field for the config you need**, which is a real and common case: see the `YAML-only:` lines in [helper-selection](helper-selection.md)

Old-style YAML `group:` blocks are still YAML-only and appear in the table below — only the UI Group Helper is excluded.

For sending notifications, prefer config-flow notify integrations (Mobile App, Telegram bot, etc.), not a YAML `notify:` platform definition. Many expose a notify entity: call `notify.send_message` with that entity as `target`. Others register their own action (e.g. `notify.mobile_app_phone`). Check which one exists.

## YAML-Only Integration Types

| Integration type | Post-edit action | Notes |
|---|---|---|
| `template` | `template.reload` | Simple template entities: prefer the Template Helper. Trigger-based templates, `attributes:`, and multi-entity blocks (shared triggers/variables) still require YAML. |
| `command_line` | `command_line.reload` | Sensors, switches, binary sensors via shell commands |
| `rest` | `rest.reload` | REST sensors, binary sensors |
| `shell_command` | `shell_command.reload` | Named shell command definitions |
| `mqtt` (manual entities) | `mqtt.reload` | Top-level `mqtt:` → `- sensor:` / `- switch:` / … (never `- platform: mqtt`, which HA refuses). MQTT Discovery and MQTT device config entries are non-YAML alternatives for auto-published devices |
| `utility_meter` | `homeassistant.restart` | Top-level `utility_meter:` → slug → fields (no `platform:`). Needed for `cron` reset schedules, which the config flow cannot express |
| `group` (YAML-defined) | `group.reload` | Old-style YAML groups. Prefer the UI Group Helper (Settings → Devices & Services → Helpers → Group) for new groups |
| `sensor` / `binary_sensor` (platform-style) | `<platform>.reload` if it exists, otherwise `homeassistant.restart` | Platform-style YAML — a top-level `sensor:` (or `binary_sensor:`) key with a block sequence of `- platform: <name>` entries — for platforms without a config flow. Many platforms now have config flows — check the integration's docs before assuming YAML is required |
| `switch` / `light` / `fan` / `cover` / `climate` / `humidifier` (platform-style) | `<platform>.reload` if it exists, otherwise `homeassistant.restart` | Platform-style YAML — a top-level `switch:` / `light:` / etc. key with a block sequence of `- platform: <name>` entries — only for platforms that have no config flow. Check the integration's docs before assuming YAML is required |

## Post-Edit Actions

A YAML edit changes nothing until the integration re-reads the file. Which action applies is the second column above:

- **`<domain>.reload`** — where the integration offers one. It reloads that domain only; nothing else is interrupted. The action may exist only once the integration is loaded: if it is missing after you add the first YAML block, restart instead. Restart too when the entries of one `- platform:` have different `scan_interval` values: the reload resets only one group of them.
- **`homeassistant.restart`** — the fallback when no reload action exists. Some platforms have one (`filter`, `statistics`, `bayesian`, `generic_thermostat`, `rest` and others, see [helper-selection](helper-selection.md)). **Confirm with the user first:** it briefly interrupts every automation and integration, not just the one you edited.

Run `homeassistant.check_config` first. `homeassistant.restart` validates the config itself and refuses to restart when it fails, so the risk isn't a broken instance — it's that a reload silently leaves the old config running, or that you spend the user's restart to discover a typo.

`template.reload` does not reload `custom_templates` macros; call `homeassistant.reload_custom_templates` (see [Reloading Custom Templates Macros](template-guidelines.md#reloading-custom-templates-macros)).
