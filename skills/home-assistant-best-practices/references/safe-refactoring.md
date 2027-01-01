# Safe Refactoring Workflow

Follow this workflow whenever you modify existing Home Assistant configuration: renaming entities, replacing template sensors with helpers, converting device triggers, restructuring automations, or removing unavailable entities.

**Core rule:** Search all consumers BEFORE changing anything. Verify zero stale references AFTER.

## Table of Contents
1. [Universal Workflow](#universal-workflow)
2. [Entity Renames](#entity-renames)
3. [Helper Replacements](#helper-replacements)
4. [Trigger Restructuring](#trigger-restructuring)
5. [Config-Entry-Groups](#config-entry-groups)
6. [Config-Entry Data — Blind Spots for entity registry renames](#config-entry-data--blind-spots-for-entity-registry-renames)
7. [Storage-Mode-Dashboards (`.storage/lovelace.*`)](#storage-mode-dashboards-storagelovelace)
8. [Removing Unavailable Entities](#removing-unavailable-entities)

---

## Universal Workflow

The order holds when you hand the steps to the user instead of running them: their instructions open with the consumer search (Step 2), and the rename comes after it. Two checks need UI steps the user can follow: open each dashboard edited in the UI and look for the old entity ID, since a rename does not update them; and open each Min/Max, Template and Bayesian helper and UI group that uses the entity, and select or type the new ID.

### Step 1: Identify the full scope of change

Answer three questions before touching anything:

1. **What changes?** Entity ID, automation structure, sensor type, or trigger semantics.
2. **What sibling entities share the same device?** Query the device to list every entity it owns (battery sensor, update entity, diagnostic button). Plan changes for all siblings together.
   - List the device's entities: `POST /api/template` with `{"template": "{{ device_entities(device_id('sensor.x')) }}"}`, or `config/entity_registry/list` over WebSocket (it takes no filter and returns every entry; keep the ones whose `device_id` matches), or inspect Settings > Devices. A device can have child devices with entities of their own (→ see [Entity Renames](#entity-renames)). `GET /api/states/<entity_id>` returns one entity's state with no device field.
3. **Rename one entity or all device entities?** Devices bundle 2-6 entities. Renaming the primary but leaving siblings with the old naming scheme creates inconsistency.

### Step 2: Search ALL consumers

Search every component type that references entity IDs. Do not limit searches to the component you are editing.

| Component | How to search |
|-----------|---------------|
| Automations | Search automations for the entity ID via the HA API or grep `automations.yaml` |
| Dashboards | Search dashboard configs for the entity ID via the HA API or grep `.storage/lovelace*`, `ui-lovelace.yaml`. A rename does not update storage-mode (UI-edited) dashboards (→ see [Storage-Mode-Dashboards](#storage-mode-dashboards-storagelovelace)) |
| Scripts | grep `scripts.yaml` |
| Scenes | grep `scenes.yaml` |
| Config-Entry-based groups | `GET /api/config/config_entries/entry?domain=group` lists the group entries but not their members. Read each group's members from its Options Flow; entity registry renames do NOT update them (→ see Config-Entry-Groups section) |
| Config-Entry integrations (Min/Max Helper and custom integrations) | The entry list has no `data` or `options` field. Read `options` from the Options Flow of each entry with `supports_options: true`, and `data` from a reconfigure flow when the entry has `supports_reconfigure: true`. Entity registry renames do NOT update Min/Max. Single-source helpers (Threshold, Generic Thermostat, Derivative, ...) update themselves (→ see Config-Entry-Data section) |
| Other | Check AppDaemon apps, Node-RED flows, Pyscript scripts, or any custom integration that references entity IDs |

Record every location found. This list becomes your update checklist for Step 4.

**No search proves an entity is unused.** An integration can keep an entity ID in its config entry's `data` (for example in a template), which the entry list does not show. When you report an entity as unused or safe to rename, list what you searched and say that integration config entries were not covered. Do not tell the user to delete an entity on the search result alone.

### Step 3: Make the change

If the search did not cover integration config entries, tell the user before making the change. Then rename the entity, replace the template sensor, or restructure the automation.

### Step 4: Update every consumer

Work through each location from your Step 2 checklist. Update every reference to the new entity ID, helper entity, or automation structure.

### Step 5: Verify

1. **Search for the OLD identifier** across all component types. Expect zero results. Zero results does not cover integration config entries (→ see Step 2).
   - Search for the old entity ID via the HA API or grep all config files.
2. **Search for the NEW identifier** to confirm all expected locations reference it.
3. **Reload or check dashboards** if entity IDs changed.
4. **If stale references remain that you cannot update**, rename the entity back to its original ID to restore functionality, then report the blocking locations to the user.

---

## Entity Renames

Additional requirements beyond the universal workflow:

**Device-sibling discovery (Step 1):**
HA devices bundle multiple entities. A smart plug might expose `switch.*`, `sensor.*_energy`, and `update.*`. A multi-sensor exposes motion, temperature, illuminance, and battery entities. Rename all siblings to match.

> **One device entry per config entry (2026.8+).** HA used to merge a physical device set up
> through two config entries into a single device entry; each now keeps its own, and
> previously-merged devices were split automatically on upgrade. The boundary is the config
> entry, not the integration — two config entries of the same integration split too. So a
> single device query can return only *part* of a physical device's entities — a bulb
> reachable over both Matter and its vendor integration appears twice. Search by the shared
> name or identifier, not by one device entry, before concluding you have found every sibling.

> **Child devices (2026.11+).** Many integrations give each part of a multi-part device (outlet,
> channel, port, endpoint) its own child device: Tuya, Z-Wave, MQTT and ESPHome since 2026.11,
> ZHA, Matter, Shelly, HomeKit Device and UniFi Network since 2026.12, and others. Check
> `parent_device_id` instead of relying on the integration name. `device_entities()` returns
> only the entities of the one device you pass, never those of its parent or children. List the
> devices with `config/device_registry/list` over WebSocket: a child has `parent_device_id` set
> to its parent's `id`. Query the parent and every child. A `target` with the parent's
> `device_id` does include the children's entities.

Example — renaming a smart plug's entities from manufacturer defaults to room-based names:

| Domain | Old entity ID | New entity ID |
|---|---|---|
| switch | `switch.shellyplug_s_a1b2c3d4e5f6` | `switch.office_heater` |
| sensor | `sensor.shellyplug_s_a1b2c3d4e5f6_energy` | `sensor.office_heater_energy` |
| update | `update.shellyplug_s_a1b2c3d4e5f6` | `update.office_heater` |

**Dashboard reference locations (Step 2):**
Dashboard cards reference entities in multiple places. Search all of these:

- `entity:` field
- `tap_action` and `hold_action` targets
- Conditional card conditions
- Template card Jinja2 blocks
- `views[n].badges` — badge rows per view; badges are siblings of the cards array, not children, so any card-focused search will miss them — always search the full dashboard config
- `views[n].header.card` — sections view only (HA 2025.3+); the view header accepts a Markdown card that supports Jinja2 templates and may contain entity references; it is a sibling of the cards array and is not reachable via card-focused search
- `views[n].footer.card`: sections view only (HA 2026.3+); the view footer accepts a card that may contain entity references; like the header it is a sibling of the cards array and is not reachable via card-focused search

**Display names are a separate field (Step 3):**

`entity_id` and display name are stored independently, and renaming in the UI writes a *user override* rather than changing the value the integration supplied. The registry keeps both:

| Registry | Integration-supplied | User override |
|---|---|---|
| entity | `original_name` | `name` |
| device | `name` | `name_by_user` |

The override takes precedence for as long as it is set. If the integration later reports a corrected name — the device is renamed in its vendor app, a firmware update fixes a typo — the new value lands in the integration-supplied field and never reaches the UI, so the stale override looks like an integration bug to whoever finds it later.

Rename at the source when the source is what is wrong, and reserve the override for names HA itself owns. To annotate without shadowing — marking an entity unused, grouping for a dashboard — use labels or areas, which live in their own fields and survive a source-side rename. Clearing the override restores the inherited name.

---

## Helper Replacements

When replacing a template sensor with a built-in helper (`min_max`, `threshold`, `derivative`):

**New entity ID (Step 1):**
The helper creates a new entity with a different entity_id. The old template sensor's entity_id stops existing. Update every consumer of the old entity_id to reference the new one.

**Test equivalence (Step 5):**
Verify the new helper produces the same values as the old template sensor. Check units, precision, and unavailable-state handling.

---

## Trigger Restructuring

When converting `device_id` triggers to `entity_id` triggers, or replacing `wait_template` with `wait_for_trigger`:

**Behavioral equivalence (Step 1):**
`wait_for_trigger` waits for a state *change*; `wait_template` checks the *current state* and re-renders when a referenced entity changes. These differ when the target state is already true at wait start: `wait_for_trigger` waits for the next matching trigger (the entity must leave the state and re-enter it), or for the timeout if one is set; `wait_template` returns immediately.

**Automation callers (Step 2):**
Search for scripts or other automations that call the automation you are restructuring via `automation.trigger` or `automation.turn_on`. Splitting an automation creates new entity IDs and breaks these callers. Changing the alias changes the entity ID only when the automation has no `id`.

---

## Config-Entry-Groups

When renaming entities that are members of a HA **group** created via the UI (Config-Entry-based group, platform: `group`):

**Entity registry renames do NOT update group members automatically.**

Group member entity IDs are stored in `options.entities` of the group's Config Entry — not in the entity registry. A registry rename leaves the group referencing the old (now non-existent) entity ID, silently breaking it.

**Detection (Step 2):**
List all Config-Entry-based groups to get their `entry_id` values:

```http
GET /api/config/config_entries/entry?domain=group
```

The list returns each entry's `entry_id`, `title` and `state`, but no `options`, so it
does not show members. To inspect current members of a specific group, initiate an Options Flow and read
`suggested_value` in the returned `data_schema.entities` field:

```http
POST /api/config/config_entries/options/flow
{"handler": "<group_config_entry_id>"}
```

> Close a flow you opened only to read:
>
> ```http
> DELETE /api/config/config_entries/options/flow/<flow_id>
> ```

**Fix (Step 4):**
After the registry rename, update group membership via the Options Flow.

1. Initiate a new fix flow. Read the current option values from `suggested_value`. Note the `flow_id`:

```http
POST /api/config/config_entries/options/flow
{"handler": "<group_config_entry_id>"}
```

2. Submit the updated member list, preserving existing `hide_members` value.
   Include `all` only if it was present in the step 1 `data_schema` response — only
   `light`, `switch`, and `binary_sensor` groups support it. For all other group types
   (fan, lock, media_player, sensor, etc.) omit `all` entirely:

```http
POST /api/config/config_entries/options/flow/<flow_id>
{"entities": ["new.entity_id_1", "new.entity_id_2"], "hide_members": <suggested_value>}
```

   If the group type supports `all`, add it explicitly:

```http
POST /api/config/config_entries/options/flow/<flow_id>
{"entities": ["new.entity_id_1", "new.entity_id_2"], "hide_members": <suggested_value>, "all": <suggested_value>}
```

   For a `sensor` group, resubmit `type` and `ignore_non_numeric` with their current values.
   `type` is required, and leaving out `ignore_non_numeric` sets it to `false`: one
   unavailable member then makes the whole group `unknown`
   (`unavailable` when every member is unavailable).

> **Safe rule:** Always derive field presence from the step 1 `data_schema` response —
> never hardcode fields. Submitting unknown fields may result in a validation error.

**Verify (Step 5):**
Re-initiate the Options Flow for the group's `entry_id` and confirm that `suggested_value`
for `entities` contains only the updated entity IDs. The REST endpoint
`GET /api/config/config_entries/entry` does not expose `options.entities` — the Options
Flow is the only way to read current group members.


## Config-Entry Data — Blind Spots for entity registry renames

**Only some integrations follow a rename.** Integrations that collect entity_ids during their setup flow store them in the Config Entry — not in YAML and not in the Entity Registry. A helper built on one source entity listens for registry renames, rewrites its own `options` and reloads (Threshold has done so since 2025.6). Min/Max helpers, UI groups, Bayesian observations and the text of templates do not, so their references keep pointing to the old (now non-existent) entity ID. A custom integration may or may not follow a rename: check it.

| Integration | Storage field | Fields containing entity_ids | Follows a rename (2026.9) |
|---|---|---|---|
| Threshold Helper | `options` | `entity_id` | ✅ |
| Generic Thermostat | `options` | `heater`, `target_sensor` | ✅ |
| Generic Hygrostat | `options` | `humidifier`, `target_sensor` | ✅ |
| Derivative, Integration, Statistics, Trend, Utility Meter, Switch-as-X | `options` | the source entity | ✅ |
| Proximity | `options` | `tracked_entities` | ✅ options only: reload the entry after each rename |
| Min/Max Helper | `options` | `entity_ids` | ❌ |
| Template helper, and History Stats `start`/`end` | `options` | entity IDs inside templates | ❌ |
| Bayesian | subentry data | `entity_id`, `value_template` of each observation | ❌ |

UI groups keep their members in `options.entities` and do not follow a rename either (→ see [Config-Entry-Groups](#config-entry-groups)).

**Symptom:** Integration reports "associated entity missing" or behaves incorrectly after restart.

**Timing:** Patch Config-Entry data fields **before the HA restart**. An integration that starts with stale entity_ids can cause integration setup failures on restart.

**Scan:** `GET /api/config/config_entries/entry` lists `entry_id`, `domain`, `title`, `state`, `supports_options` and `supports_reconfigure`, but no `data` or `options`, for every integration. Four ways to see stored values, each partial:

- `options`: when the entry has `supports_options: true`, open its Options Flow and read `suggested_value` or `default` in `data_schema` (pattern in [Config-Entry-Groups](#config-entry-groups)).
- `data`: when the entry has `supports_reconfigure: true`, open its reconfigure flow and read `suggested_value` or `default` the same way:

```http
POST /api/config/config_entries/flow
{"handler": "<domain>", "entry_id": "<entry_id>"}
```

- Subentries (Bayesian observations; its Options Flow does not show them): `config_entries/subentries/list` over WebSocket gives the `subentry_id` values but no data. Open each one, read `suggested_value`, and submit the new ID to the same flow:

```http
POST /api/config/config_entries/subentries/flow
{"handler": ["<entry_id>", "observation"], "subentry_id": "<subentry_id>"}
```

- Diagnostics: `GET /api/diagnostics/config_entry/<entry_id>` returns what the integration's diagnostics include, when it has diagnostics. Some include `data`, with the values the integration chooses redacted.

Abandon each flow you open only to read (`DELETE /api/config/config_entries/options/flow/<flow_id>` or `DELETE /api/config/config_entries/flow/<flow_id>`). A form with several steps shows only its first step's values.

**Fix:**

For Min/Max and Template helpers, or a custom integration that keeps entity_ids in `options`: use the Options Flow. See the Config-Entry-Groups section above for the full Options Flow pattern. Integrations marked ✅ need no patch; after the rename, check that their options show the new ID.

For an integration that keeps an entity ID in `data` and has neither an Options Flow nor a reconfigure flow that edits it, no API-based fix path exists. Document this limitation to the user before proceeding with a rename. This is the one operation in this guide that a fetch-before-write rollback cannot undo, so treat the rename as irreversible: offer the user a full backup, and before renaming wait for their answer on the backup and their go-ahead for the rename itself — see [backups #when-a-full-backup-earns-its-cost](backups.md#when-a-full-backup-earns-its-cost).

---


## Storage-Mode-Dashboards (`.storage/lovelace.*`)

**Entity registry renames do NOT update Lovelace storage dashboards.**

**Recommended fix — no restart required:**

Use the Lovelace WebSocket API (`lovelace/config` to read, `lovelace/config/save` to write):

```
1. Read dashboard config:
   WebSocket: {"type": "lovelace/config", "url_path": "<dashboard_url_path>"}
   Note: the default (Overview) dashboard requires `"url_path": null`; custom dashboards use their string path.
   → returns full dashboard config (JSON)

2. Replace entity IDs (Python — JSON-aware, boundary-safe):
   import re
   def entity_pattern(old_id):
       # Matches `sensor.x` as a value, and `states.sensor.x` object notation.
       # `(?<![\w.])` before BOTH branches stops `sensor.x` matching inside
       # `sensor.x_backup` / `binary_sensor.x`, and stops the `states.` branch
       # firing on a lookalike prefix such as `other_states.sensor.x`.
       e = re.escape(old_id)
       return re.compile(rf"(?<![\w.])(states\.){e}(?![\w])|(?<![\w.]){e}(?![\w.])")

   def _replace_ids(obj, old_id, new_id, pat=None):
       pat = pat or entity_pattern(old_id)
       sub = lambda m: (m.group(1) or "") + new_id   # keep the `states.` prefix
       if isinstance(obj, str):  return pat.sub(sub, obj)
       if isinstance(obj, list): return [_replace_ids(i, old_id, new_id, pat) for i in obj]
       if isinstance(obj, dict):
           out = {}
           for k, v in obj.items():
               nk = _replace_ids(k, old_id, new_id, pat)
               # Both ids present as keys (scene entity maps, card entity dicts)
               # would silently collapse into one and drop the other's settings.
               if nk in out:
                   raise ValueError(f"rename collides on key {nk!r}; resolve by hand")
               out[nk] = _replace_ids(v, old_id, new_id, pat)
           return out
       return obj

   pat = entity_pattern("old.entity_id")          # reuse this in step 4
   new_config = _replace_ids(config, "old.entity_id", "new.entity_id", pat)
   # An exact whole-string match (obj == old_id) is NOT enough: it silently skips
   # every reference inside a Markdown card's Jinja ({{ states('sensor.old') }}),
   # which Step 2 explicitly tells you to search for. Plain string replace over
   # json.dumps() is the opposite failure — it has no boundaries at all.

3. Write dashboard config:
   WebSocket: {"type": "lovelace/config/save", "url_path": "<dashboard_url_path>", "config": new_config}
   Note: use `"url_path": null` for the default (Overview) dashboard; use the string path for custom dashboards.
   → takes effect immediately, no restart required

4. Verify against the WRITTEN config, not the source you edited:
   re-read via `lovelace/config` and run `pat.search()` (the same compiled
   pattern from step 2) over the serialized
   result — reuse the same boundary-aware pattern, not a plain substring test.
   A substring test reports `sensor.old_backup` as a stale `sensor.old`, and
   Step 5.4 then tells you to roll back a rename that actually succeeded.
   Verifying the object you built in memory proves nothing about what the
   dashboard now holds.
```



**List all storage dashboards:**
WebSocket: `{"type": "lovelace/dashboards/list"}` → returns all dashboards with their url_path.

---

## Removing Unavailable Entities

**`restored: true` does not mean orphaned.** HA gives a registry entity the state `unavailable` with `restored: true` whenever no running integration has added it: at startup, and when its config entry unloads. An integration that is retrying setup because its device is off looks exactly like one that dropped the entity. Both show the status "Not provided" under Settings → Entities. Before 2027.1 the entity dialog also shows the same text for both. Since 2027.1 it says whether the integration cannot connect, failed to set up, is not loaded, or does not provide the entity.

Before removing a restored entity, read its `config_entry_id` (`config/entity_registry/get` over WebSocket) and that entry's `state` (`GET /api/config/config_entries/entry`). In the UI, an integration that is not running shows "Failed setup, will retry" or a setup error on its card under Settings → Devices & services.

| Owning config entry `state` | Meaning | Action |
|---|---|---|
| `loaded` | The integration runs, but the entity may still come back: one platform can fail or retry on its own while the entry stays `loaded`, and MQTT entities stay unavailable until their discovery message arrives | Keep it if the log shows `Error while setting up <platform> platform` or `Platform <name> not ready yet`, or if its MQTT device has not reported since the restart. Otherwise run the consumer search in [Step 2](#universal-workflow), and remove it (`config/entity_registry/remove`) only once its references are fixed or the user accepts losing them |
| `setup_retry`, `setup_error`, `not_loaded`, `migration_error` | The integration is not running | Keep it and fix the integration (device power, network, credentials). Removing it does nothing useful: since 2025.7, when the integration loads again, the entity comes back with its name, area and labels, and its old entity ID if no other entity has taken it |
| No `config_entry_id` | A YAML platform entity | Check the log for the platform's setup error. If there is one, keep the entity and fix the platform, as for `setup_error` above |
