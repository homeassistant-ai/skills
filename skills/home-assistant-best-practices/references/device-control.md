# Device Control Patterns

> **The YAML below shows config shape, not a file to hand-edit.** Create and update these through the HA config API, which validates the config and needs no restart. Actions and triggers are submitted as part of an automation or script object.

Best practices for controlling devices, triggering from buttons and remotes, and structuring actions.

> **Check for a purpose-specific trigger first.** Since 2026.7 the default building block is
> a purpose-specific trigger/condition — `motion.detected`, `door.opened`,
> `switch.turned_on`, `temperature.crossed_threshold` — aimed at a `target:` that accepts an
> area, floor, or label instead of a list of entity IDs. The generic `state` patterns in this
> file remain correct and are the right answer when no purpose-specific block matches, but
> check for one before reaching for them; see
> [triggers-and-conditions #purpose-specific-triggers--conditions-default-since-20267](triggers-and-conditions.md#purpose-specific-triggers--conditions-default-since-20267).
>
> This does not soften the entity-over-device rule below — it strengthens it. A
> purpose-specific `target:` takes `entity_id` / `area_id` / `floor_id` / `label_id` (and
> `device_id`, which you should still avoid), and targeting an area is what removes the stale
> entity list *and* the `device_id` at once.

## Table of Contents
1. [Entity ID vs Device ID](#entity-id-vs-device-id)
2. [Action Best Practices](#action-best-practices)
3. [Button/Remote Patterns](#buttonremote-patterns)
4. [Domain-Specific Patterns](#domain-specific-patterns)
5. [Vacuum Control](#vacuum-control)
6. [Response Data](#response-data)
7. [Common Mistakes](#common-mistakes)
8. [Quick Reference: Action Structure](#quick-reference-action-structure)
9. [Quick Reference: Trigger Types for Devices](#quick-reference-trigger-types-for-devices)

---

## Entity ID vs Device ID

### The Core Problem

`device_id` is an opaque Home Assistant identifier that nobody can edit. HA gives a device its old ID back when it is re-added with the same identifiers (within 30 days if its integration was removed). Some devices return with new ones, such as a Matter device without a usable serial number, and **replaced hardware gets a new ID**. Every automation that uses the old ID must then be changed.

`entity_id` is user-controllable: give the new device's entity the old ID, and every automation works again.

### Device Triggers vs State Triggers

```yaml
# WRONG — device_id changes when the device is replaced
triggers:
  - trigger: device
    device_id: abc123def456
    domain: binary_sensor
    type: motion

# RIGHT — entity_id is stable and renameable
#    (generic fallback — check motion.detected with an area target first)
triggers:
  - trigger: state
    entity_id: binary_sensor.hallway_motion
    to: "on"
```

### When Device ID is Acceptable

The only cases where `device_id` might be acceptable:

1. **Device-only triggers** - Some devices expose triggers without entities (see Zigbee section)
2. **Temporary automations** - Quick tests you'll delete
3. **Existing UI-created automations** - Older ones often use device triggers; convert to entity triggers for production

---

## Action Best Practices

### Use target: Structure

Modern Home Assistant actions use the `target:` key to specify entities, areas, or devices:

```yaml
actions:
  - action: light.turn_on
    target:
      entity_id: light.living_room
    data:
      brightness_pct: 100
```

### Target Types

| Type | Use case | Persistence |
|------|----------|-------------|
| `entity_id` | Specific entities | ✅ Stable (recommended) |
| `area_id` | All entities in a room | ✅ Stable |
| `device_id` | All entities on a device | ❌ Changes when the device is replaced |

### Multiple Targets

```yaml
# Multiple entities
target:
  entity_id:
    - light.living_room
    - light.kitchen
    - light.bedroom

# Area targeting (all lights in living room)
target:
  area_id: living_room

# Combined (entities + areas)
target:
  entity_id: light.hallway
  area_id:
    - bedroom
    - bathroom
```

### Template in Targets

```yaml
# Dynamic entity selection
target:
  entity_id: "{{ state_attr('sensor.motion_zone', 'light_entity') }}"

# All lights currently on (advanced)
target:
  entity_id: >
    {{ states.light
       | selectattr('state', 'eq', 'on')
       | map(attribute='entity_id')
       | list }}
```

---

## Button/Remote Patterns

### First: does the integration expose an `event.*` entity?

Many integrations now represent a stateless button press as an **event entity** rather than
a bus event or a device trigger. Where one exists and is stable, it is the best target — a
normal entity, so it can be renamed, is reachable by area or label, and survives a device
re-add as long as the integration assigns a stable unique ID.

Which trigger to use depends on the values in the entity's `event_types` attribute. Read
them off the entity rather than guessing.

Two Zigbee stacks need a check first:

- **ZHA creates button `event.*` entities with standard event types since 2026.12, for
  most remotes and wall switches.** Check the device's entities first: use the `button`
  triggers below if one is there, otherwise the [`zha_event` pattern](#zha-zigbee-home-automation).
- **Zigbee2MQTT's event entities are experimental and off by default.** They need
  `homeassistant: {experimental_event_entities: true}`, and Z2M documents both the feature
  and its event-type names as subject to change. Prefer its autodiscovered `device` trigger
  or an `mqtt` trigger unless the user has already opted in. There, `1_single` on a multi-button
  remote becomes `event_type: single` plus a `button` attribute: add a condition on
  `trigger.to_state.attributes.button`, or the trigger fires for every button.

**Matter remotes and buttons have two `event.*` entities since 2027.1.** The new one reports the
standard event types below. The old one, with types such as `multi_press_2`, is deprecated and
will be removed in 2027.7. It stays enabled where it already existed and is disabled by default on
new devices. Move automations to the new entity. Exceptions:

- A rotary control's new entity reports `rotation` (attributes `direction`, `steps`): use `event.received`
- A latching switch has only the old entity, which is not deprecated there
- A doorbell has a single entity that reports `ring`

### Standard event types: `button.*` triggers (2026.12+)

The standard event types are exactly these six strings: `single_press`, `multi_press`
(with a `press_count` attribute), `press_start`, `press_end`, `long_press_start`,
`long_press_end`. Names that look alike, such as Shelly's `double_push` or Hue's
`long_press`, are not standard. If the `event_types` of an `event` entity with
`device_class: button` has standard values, use the `button` triggers.

Go by the entity's `event_types` and `device_class`, not by its integration, and decide for each
gesture. Each device declares only some of the six types, so check them against the table.
Examples from 2026.12:

| Integration | Reports | Use |
|---|---|---|
| ZHA, ISY994 | Standard types for presses and holds | `button` triggers |
| Bosch SHC | Standard types, without `multi_press` | `button` triggers, no double press |
| Lutron Caséta, OpenDisplay | `press_start`, `press_end` | `button.pressed` for a single press only |
| HomeKit Device | `single_press` next to its own `double_press`, `long_press` | `button.pressed` for a single press, `event.received` for the others |
| Lutron (not Caséta) | `single_press` on some keypads, but no `device_class` | `event.received` |
| Hue, Shelly | Only their own types | `event.received` |

`single_press` and `multi_press` became standard types in 2026.12. Before 2026.12, `multi_press` was
named `multi_press_end` and the `press_count` attribute was named `multi_press_count`.
ISY994 renamed its types in 2026.12 (`press_end` to `single_press`, `multi_press_end` to
`multi_press`), so an ISY994 automation that matches the old values must be updated.

| Goal | Trigger / condition | Needs in `event_types` |
|---|---|---|
| Single press | `button.pressed` | `single_press`, `press_end` or `press_start`; uses the first of these, in this order, that the entity has |
| Double/triple press | `button.pressed`, `options.press_count: 2` | `multi_press` |
| Hold (once, or repeat with `options.interval` < 30 s) | `button.held` | `long_press_start` or `long_press_end`; repeat needs both |
| Release after a hold | `button.hold_ended` | `long_press_start` and `long_press_end` |
| "Shift key": other button held now | condition `button.is_being_held` (`options.for` < 30 s) | `long_press_start` and `long_press_end` |

```yaml
triggers:
  - trigger: button.pressed
    target:
      entity_id: event.hallway_switch_button_1
    options:
      press_count: 2            # omit for a single press
    id: double
  - trigger: button.held
    target:
      entity_id: event.hallway_switch_button_1
    options:
      interval:
        milliseconds: 500       # fires again every 0.5 s while held; trigger.repeat_count is 0, then 1, 2, ...
    id: dim
```

- A `button` trigger never fires on an entity that lacks the type it needs or has no
  `device_class: button`. For a missing type, the trace records **Did not trigger**. If
  `event_types` has any value for that gesture, use `event.received` with it. If it has none,
  check the integration's device triggers or bus event (Lutron Caséta reports `multi_tap` only
  there). If those lack it too, say so instead of writing a trigger that cannot fire.
- A button that reports both `single_press` and `multi_press` waits briefly before
  `single_press`, so a single-press automation starts after a short delay.
- `button.pressed` with `press_count` above 1 never fires for `button` and `input_button`
  entities. `button.held`, `button.hold_ended` and `button.is_being_held` ignore `button`
  and `input_button` entities, because those cannot report a hold.
- After 30 seconds of holding, `button.held` stops repeating and `button.is_being_held`
  turns false. `button.hold_ended` does not fire then; it needs a real release.

### Integration-specific event types: `event.received`

If the entity has no `device_class: button`, or its `event_types` has no standard value for the
gesture (Hue reports only its own `initial_press`, `short_release`, `long_press`, ... in
2026.12), the `button` triggers never fire for it. Use `event.received`:

```yaml
triggers:
  - trigger: event.received
    target:
      entity_id: event.living_room_remote_button
    options:
      event_type:
        - short_release   # values are integration-defined; read them off the entity
```

A plain `state` trigger on the entity fires on *any* event type, and also when the entity
becomes `unavailable` and when it comes back, as if the button had been pressed. To react to
every type, list them all in `event.received`, or add `not_from: unavailable` and
`not_to: [unavailable, unknown]`. Do not put `unknown` in `not_from`: it is the state before
the first press.

No double-press value in `event_types` means the entity does not report one. Check the
integration's device triggers and bus event before saying the device cannot. For example, HA's
Hue integration leaves `double_short_release` out of every Hue button's `event_types`. Say
so, and offer to count two presses within a short window instead of inventing a value.

### ZHA (Zigbee Home Automation)

ZHA buttons fire `zha_event` events. When the device has no `event.*` entity, use **event triggers** with `device_ieee` (the device's IEEE address), which is **persistent** across re-adds.

```yaml
# RIGHT — device_ieee is persistent across re-adds
#    (fallback: use the button triggers if the device has an event.* entity)
triggers:
  - trigger: event
    event_type: zha_event
    event_data:
      device_ieee: "00:15:8d:00:07:26:f2:8a"
      command: "toggle"
```

This trigger does not link the automation to the device, so the device page does not list it:
HA links an `event` trigger to a device only through a `device_id` in its `event_data`. HA turns a ZHA `device` trigger
(`domain: zha`, `type: remote_button_short_press`, ...) into this same `zha_event` +
`device_ieee` match, and that one is listed, but it is keyed on the `device_id` (see
[Entity ID vs Device ID](#entity-id-vs-device-id)). The missing entry is expected and is not a
reason to switch.

For a complete multi-button remote with trigger_id + choose, see [examples.yaml](examples.yaml) Example 2.

#### Finding ZHA Event Data

1. Go to **Tools → Events** (named **Developer Tools** before 2026.8)
2. Subscribe to `zha_event`
3. Press your button
4. Copy the `device_ieee` and `command` values

### Zigbee2MQTT (Z2M)

Z2M creates **MQTT device triggers** that are autodiscovered. These are acceptable because Z2M manages the device-to-trigger mapping.

```yaml
# RIGHT — Z2M device_id is managed by autodiscovery
triggers:
  - trigger: device
    device_id: abc123def456  # OK for Z2M, managed by autodiscovery
    domain: mqtt
    type: action
    subtype: single

# Alternative: MQTT topic trigger (more explicit)
triggers:
  - trigger: mqtt
    topic: "zigbee2mqtt/Bedroom Button/action"
    payload: "single"
```

#### Z2M Device Trigger Discovery

1. Press every button once, in each way (single, double, hold). Z2M announces a trigger only after its first use
2. In the automation editor, add a trigger, choose **Device**, and pick the remote
3. The list shows the valid trigger types and subtypes

### Z2M vs ZHA Comparison

| Aspect | ZHA | Zigbee2MQTT |
|--------|-----|-------------|
| `event.*` entities | Most remotes since 2026.12, standard event types | Experimental, off by default |
| Trigger type | `button.*` triggers; `event` trigger when no `event.*` entity | `device` trigger or `mqtt` trigger |
| Identifier | `device_ieee` (persistent) | `device_id` (autodiscovered) |
| Event name | `zha_event` | MQTT device trigger |
| Button actions | `command` field | `type` and `subtype` |

---

## Domain-Specific Patterns

### Lights

**Color temperature:** Always use `color_temp_kelvin` (e.g., `3000`). The legacy `color_temp` parameter (in mireds) was removed in 2026.3. When migrating, convert the value: Kelvin = 1,000,000 ÷ mireds (500 mireds = 2000 K).

```yaml
# Turn on with brightness and transition
actions:
  - action: light.turn_on
    target:
      entity_id: light.living_room
    data:
      brightness_pct: 80
      transition: 2
      color_temp_kelvin: 3000

# Turn on multiple lights differently
actions:
  - action: light.turn_on
    target:
      entity_id: light.main
    data:
      brightness_pct: 100
  - action: light.turn_on
    target:
      entity_id: light.accent
    data:
      brightness_pct: 30
      rgb_color: [255, 147, 41]
```

### Climate

```yaml
# Set HVAC mode and temperature. Two actions: some integrations (Shelly, deCONZ)
# silently ignore hvac_mode in climate.set_temperature
actions:
  - action: climate.set_hvac_mode
    target:
      entity_id: climate.living_room
    data:
      hvac_mode: heat
  - action: climate.set_temperature
    target:
      entity_id: climate.living_room
    data:
      temperature: 22

# Set preset mode
actions:
  - action: climate.set_preset_mode
    target:
      entity_id: climate.living_room
    data:
      preset_mode: away
```

### Covers (Blinds/Shades)

```yaml
# Set to specific position (0 = closed, 100 = open)
actions:
  - action: cover.set_cover_position
    target:
      entity_id: cover.living_room_blinds
    data:
      position: 50

# Tilt control
actions:
  - action: cover.set_cover_tilt_position
    target:
      entity_id: cover.living_room_blinds
    data:
      tilt_position: 75
```

**Speed (2026.9+):** `cover.open_cover`, `cover.close_cover` and `cover.set_cover_position`
take an optional `speed`. The values are per entity: read its `supported_speeds` attribute and
pass one of those strings. A value outside that list is ignored and the cover moves at its normal speed (2026.9 and 2026.10 raised a validation error). A cover with no
`supported_speeds` ignores the option and moves at its normal speed.

```yaml
actions:
  - action: cover.set_cover_position
    target:
      entity_id: cover.living_room_blinds
    data:
      position: 50
      speed: fast          # one of the entity's supported_speeds
```

### Media Players

```yaml
# Play media
actions:
  - action: media_player.play_media
    target:
      entity_id: media_player.living_room_speaker
    data:
      media_content_id: "https://example.com/audio.mp3"
      media_content_type: music

# Set volume (0.0 to 1.0)
actions:
  - action: media_player.volume_set
    target:
      entity_id: media_player.living_room_speaker
    data:
      volume_level: 0.5
```

### Notifications

```yaml
# Mobile app notification
actions:
  - action: notify.mobile_app_phone
    data:
      title: "Motion Detected"
      message: "Motion in {{ area_name(trigger.entity_id) or device_name(trigger.entity_id) }}"
      data:
        tag: "motion-alert"
        actions:
          - action: "DISMISS"
            title: "Dismiss"
          - action: "VIEW_CAMERA"
            title: "View Camera"

# Persistent notification
actions:
  - action: notify.persistent_notification
    data:
      title: "Reminder"
      message: "Check the laundry"
      data:
        notification_id: "laundry_reminder"   # nested: a top-level key is rejected
```

---

## Vacuum Control

```yaml
# Start cleaning
actions:
  - action: vacuum.start
    target:
      entity_id: vacuum.roborock

# Return to dock
actions:
  - action: vacuum.return_to_base
    target:
      entity_id: vacuum.roborock

# Clean specific areas (2026.3+ — uses HA areas, not vendor room IDs)
# Requires mapping vacuum segments to HA areas in entity settings first
# Supported integrations include Matter, Ecovacs, Roborock (list may grow)
actions:
  - action: vacuum.clean_area
    target:
      entity_id: vacuum.roborock
    data:
      cleaning_area_id:           # NOT area_id: under data: that is read as a target
        - kitchen
        - living_room
```

**Prefer `vacuum.clean_area`** when the user has mapped vacuum segments to HA areas (entity settings). It works across supported integrations without vendor lock-in.

**Fallback:** When the integration doesn't support `clean_area` or segments aren't mapped, use `vacuum.send_command` with integration-specific parameters:

```yaml
# Integration-specific room cleaning (fallback)
actions:
  - action: vacuum.send_command
    target:
      entity_id: vacuum.roborock
    data:
      command: app_segment_clean
      params:
        - 16  # Vendor-specific room ID
        - 17
```

Suggest the user configure segment-to-area mapping when possible to avoid vendor lock-in.

---

## Response Data

Some actions return data. Use `response_variable` to capture it:

```yaml
actions:
  - action: weather.get_forecasts
    target:
      entity_id: weather.home
    data:
      type: hourly
    response_variable: forecast
  - action: notify.mobile_app_phone
    data:
      message: "Next hour: {{ forecast['weather.home'].forecast[0].temperature }}{{ state_attr('weather.home', 'temperature_unit') }}"
```

---

## Common Mistakes

### Using entity_id in data instead of target

```yaml
# WRONG — entity_id inside data: is the old form (HA still accepts it)
actions:
  - action: light.turn_on
    data:
      entity_id: light.living_room
      brightness: 255

# RIGHT — entities go in target:, parameters in data:
actions:
  - action: light.turn_on
    target:
      entity_id: light.living_room
    data:
      brightness: 255
```

### Hardcoding device_id for regular devices

```yaml
# WRONG — breaks when the device is replaced
actions:
  - action: light.turn_on
    target:
      device_id: abc123def456

# RIGHT — entity_id can be moved to the replacement device
actions:
  - action: light.turn_on
    target:
      entity_id: light.living_room
```

### Forgetting action data structure

```yaml
# WRONG — brightness_pct at wrong level
actions:
  - action: light.turn_on
    target:
      entity_id: light.living_room
    brightness_pct: 100

# RIGHT — brightness_pct inside data
actions:
  - action: light.turn_on
    target:
      entity_id: light.living_room
    data:
      brightness_pct: 100
```

---

## Quick Reference: Action Structure

```yaml
actions:
  - action: <domain>.<name>       # Required
    target:                       # Optional but recommended
      entity_id: entity.id        # Single or list
      area_id: area_name          # Single or list
      device_id: device_id        # Avoid except for Z2M
    data:                         # Action-specific parameters
      parameter: value
    response_variable: result     # Capture response (if needed)
```

## Quick Reference: Trigger Types for Devices

Read left to right and stop at the first column that applies.

| Device type | Purpose-specific (check first) | Generic fallback | Zigbee specifics |
|-------------|-------------------------------|------------------|------------------|
| Button/Remote | `button.pressed` / `button.held` / `button.hold_ended` when the entity has `device_class: button` and `event_types` has the standard type for that gesture (2026.12+), otherwise `event.received` with the gesture's own value from `event_types`; if there is none, check the integration's device triggers or bus event before calling the gesture unavailable | `state` on the `event.*` entity with `not_from: unavailable` and `not_to: [unavailable, unknown]` (any event type) | ZHA without an `event.*` entity: `event` trigger on `zha_event` + `device_ieee`. Z2M: `device` or `mqtt` trigger |
| Motion sensor | `motion.detected` / `motion.cleared` | `state` | — |
| Door/Window | `door.opened` / `door.closed`, `window.opened` / `window.closed` | `state` | — |
| Temperature | `temperature.crossed_threshold` / `temperature.changed` | `numeric_state` or `state` | — |
| Switch | `switch.turned_on` / `switch.turned_off` | `state` | — |
| Battery (low flag, `binary_sensor`) | `battery.became_low` / `battery.no_longer_low` | `state` | — |
| Battery (percentage, `sensor`) | `battery.level_crossed_threshold` / `battery.level_changed` | `numeric_state` | — |

`battery.level_changed` fires on every level change while the reading is inside its
threshold. For a one-time "dropped below N%" alert use `battery.level_crossed_threshold`: it
fires only on the crossing, and ignores changes coming from `unavailable`/`unknown`, so a
restart does not fire it again.

Two rules survive whichever column you land in: **don't key a trigger off a `device_id`**
outside the cases in [When Device ID is Acceptable](#when-device-id-is-acceptable), and
**prefer a `target:` over a list of entity IDs** when the automation is really about "this
area" rather than these specific entities — the area keeps working as devices are added,
swapped, or removed.
