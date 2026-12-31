> **Prefer a Template Helper over YAML.**
> Before writing any `template:` block, create a Template Helper through the HA config flow
> (programmatically, or in the UI: Settings → Devices & Services → Helpers → Create Helper →
> Template). It is UI-editable; a `template:` YAML entry needs a `template.reload` and is not.
>
> **Write `template:` YAML when** the user asks for it, when neither path is available, or when
> the entity needs something the flow has no field for — **trigger-based templates**,
> **`attributes:`**, a platform feature the form lacks, or several entities in one block. Those cases are real and are marked
> *YAML-only* throughout this file; see
> [helper-selection #template-helpers](helper-selection.md#template-helpers) for the full list.
> The YAML blocks below show **config shape**. Where one is the thing to write, use managed
> YAML editing ([yaml-only-integrations](yaml-only-integrations.md)) — never an unchecked
> hand-edit.

# Template Guidelines

This document covers when templates ARE the right choice in Home Assistant, and best practices for writing reliable templates.

## Table of Contents
1. [When Templates Are Appropriate](#when-templates-are-appropriate)
2. [When to Avoid Templates](#when-to-avoid-templates)
3. [Template Sensor Best Practices](#template-sensor-best-practices)
4. [Automation Template Best Practices](#automation-template-best-practices)
5. [Common Patterns](#common-patterns)
6. [Error Handling](#error-handling)
7. [Performance Considerations](#performance-considerations)
8. [Reusable Macros](#reusable-macros)

---

## When Templates Are Appropriate

Templates are the RIGHT choice when:

### 1. Dynamic Action Data

You need to pass dynamic values to actions based on entity states or trigger context.

```yaml
actions:
  - action: light.turn_on
    target:
      entity_id: light.bedroom
    data:
      brightness_pct: "{{ states('input_number.default_brightness') | int }}"
      color_temp_kelvin: "{{ 6500 if is_state('binary_sensor.daytime', 'on') else 2700 }}"
```

### 2. Dynamic Notification Messages

Messages that include runtime information:

```yaml
actions:
  - action: notify.mobile_app_phone
    data:
      message: >
        {{ trigger.to_state.name }} has been {{ trigger.to_state.state }}
        for {{ trigger.for.total_seconds() | int // 60 }} minutes.
```

### 3. Processing Raw Data Sources

MQTT, REST, and command line sensors often provide raw data that needs transformation:

```yaml
# REST sensor with JSON response
rest:
  - resource: "http://api.example.com/data"
    sensor:
      - name: "Temperature"
        value_template: "{{ value_json.current.temperature }}"
        unit_of_measurement: "°C"
```

### 4. Accessing Trigger Context

Using `trigger.` variables in automations:

```yaml
actions:
  - action: notify.mobile_app_phone
    data:
      message: >
        {{ trigger.to_state.name }} changed from
        {{ trigger.from_state.state }} to {{ trigger.to_state.state }}
```

### 5. Complex String Formatting

When you need formatted output that can't be achieved with native constructs:

```yaml
template:
  - sensor:
      - name: "Friendly Uptime"
        state: >
          {% set uptime = states('sensor.system_uptime') | float(0) %}
          {% set days = (uptime // 86400) | int %}
          {% set hours = ((uptime % 86400) // 3600) | int %}
          {% set minutes = ((uptime % 3600) // 60) | int %}
          {{ days }}d {{ hours }}h {{ minutes }}m
```

### 6. Attribute Extraction

Creating sensors from entity attributes:

```yaml
template:
  - sensor:
      - name: "Current Song Artist"
        state: "{{ state_attr('media_player.spotify', 'media_artist') }}"
```

### 7. Complex Conditional State

When the state depends on multiple factors that can't be expressed with native conditions:

```yaml
template:
  - sensor:
      - name: "Comfort Level"
        state: >
          {% set temp = states('sensor.temperature') | float(20) %}
          {% set humidity = states('sensor.humidity') | float(50) %}
          {% if temp >= 20 and temp <= 24 and humidity >= 40 and humidity <= 60 %}
            Comfortable
          {% elif temp < 18 or humidity < 30 %}
            Too Cold/Dry
          {% elif temp > 26 or humidity > 70 %}
            Too Hot/Humid
          {% else %}
            Acceptable
          {% endif %}
```

### 8. Entity Iteration

Processing multiple entities dynamically:

```yaml
template:
  - sensor:
      - name: "Open Windows Count"
        state: >
          {{ states.binary_sensor
             | selectattr('attributes.device_class', 'eq', 'window')
             | selectattr('state', 'eq', 'on')
             | list
             | count }}
```

### 9. Date/Time Calculations

Time differences, formatting, and calculations:

```yaml
template:
  - sensor:
      - name: "Days Until Event"
        state: >
          {% set event_date = as_datetime(states('input_datetime.event')) | as_local %}
          {% set today = now().replace(hour=0, minute=0, second=0, microsecond=0) %}
          {{ ((event_date - today).days) }}
        unit_of_measurement: "days"
```

---

## When to Avoid Templates

Do NOT use templates when a native alternative exists:

| Don't Use Template | Use Native |
|-------------------|------------|
| `{{ states('x') in ['a', 'b'] }}` | `condition: state` with `state: ["a", "b"]` |
| `{{ states('x') \| float > 25 }}` | `condition: numeric_state` with `above: 25` |
| `{{ now().hour >= 9 }}` | `condition: time` with `after: "09:00:00"` |
| `{{ is_state('sun.sun', 'below_horizon') }}` | `condition: state` on `sun.sun` with `state: below_horizon` (`condition: sun` with only `after: sunset` ends at midnight) |
| Template sensor summing values | `min_max` helper with `type: sum` |
| Template binary sensor with threshold | `threshold` helper |
| Template sensor averaging over time | `statistics` helper |

See [triggers-and-conditions](triggers-and-conditions.md), [automation-actions](automation-actions.md) and [helper-selection](helper-selection.md) for comprehensive alternatives.

---

## Template Sensor Best Practices

### Always Include unique_id — in YAML blocks only

A `unique_id` is what gives the entity a registry entry, so the UI can rename it, assign it
to an area, and customize it — and so a later rename sticks instead of being regenerated from
`name` on the next reload. **Every `template:` YAML entity needs one.**

```yaml
template:
  - sensor:
      - name: "My Sensor"
        unique_id: my_custom_sensor  # Enables UI customization
        state: "{{ states('sensor.source') }}"
```

**Do not submit `unique_id` to the Template Helper flow** — it is not a field there; the
config entry supplies one. This is the single most common key to wrongly carry over when
converting a YAML block into a helper.

### Always Define Availability

Prevent errors and unknown states:

```yaml
template:
  - sensor:
      - name: "Safe Sensor"
        unique_id: safe_sensor
        availability: >
          {{ has_value('sensor.source_a') and
             has_value('sensor.source_b') }}
        state: >
          {{ states('sensor.source_a') | float +
             states('sensor.source_b') | float }}
```

### Use Appropriate Device Class

Helps with unit conversion and graph display:

```yaml
template:
  - sensor:
      - name: "Calculated Temperature"
        device_class: temperature
        unit_of_measurement: "°C"
        state_class: measurement
        state: "{{ states('sensor.raw_temp') | float / 10 }}"
```

### Use state_class for Long-Term Statistics (Recommended for Numeric Sensors)

**If long-term statistics are needed, set `state_class`.** Without it, HA writes no
long-term statistics — the sensor has no `statistics_meta` entry, and its history ends when the recorder purges it.
`state_class` is optional for diagnostic or one-shot sensors where statistics are not required.
(Verified on HA 2026.3: `statistics_meta` empty without `state_class`, entry created after adding it.)

> **Energy Dashboard note:** set the matching `device_class` too (`energy`, `power`, `gas`,
> `water`). Without it, gas and water sensors cannot be selected, and electricity sensors
> raise a validation warning. Energy, gas and water also need `state_class: total_increasing`
> or `total`, not `measurement`.

Also mirror `device_class` from the source sensor where applicable (e.g., `duration`, `temperature`, `energy`).

```yaml
template:
  - sensor:
      - name: "Power Usage"
        device_class: power
        unit_of_measurement: "W"
        state_class: measurement  # enables long-term statistics (omit if not needed)
        state: "{{ states('sensor.amps') | float * 230 }}"
```

### Use Trigger-Based to Capture Trigger Context

Trigger-based templates re-evaluate only when their trigger fires, and are the **only**
template form with access to the `trigger` variable. That second property is the real reason
to reach for them: a state-based template is recomputed from current states and therefore
cannot know *which* entity changed, or what the previous value was.

```yaml
# Trigger-based: records WHICH sensor fired — impossible in a state-based template
template:
  - triggers:                    # Recommended plural form (HA 2024.10+)
      - trigger: state
        entity_id:
          - binary_sensor.motion_hall
          - binary_sensor.motion_kitchen
        to: "on"
    sensor:
      - name: "Last Motion"
        unique_id: last_motion
        state: "{{ trigger.to_state.name }}"
        attributes:
          entity_id: "{{ trigger.entity_id }}"
          at: "{{ now().isoformat() }}"
```

**Trigger-based blocks are YAML-only** — the Template Helper flow has no trigger step, and
no `attributes:` field. This example uses both.

**Two 2026.9 additions to the YAML shape:**
- `attributes:` works on every template platform, trigger-based or not. Before 2026.9 only
  `sensor`, `binary_sensor`, `image`, `event` and `vacuum` took it. It accepts a map of
  templates, as above, or one template that renders a whole map. You cannot set an attribute
  the entity already owns, such as `brightness` on a template light or `latitude` on a template
  device_tracker: most platforms reject the config, the rest drop it at runtime with a logged
  error. Exception: until 2027.6, `sensor`, `binary_sensor`, `event` and `vacuum` still accept
  some of their own attributes in the map form (see
  [Template options deprecated in 2026.12](#template-options-deprecated-in-202612)).
- `conditions:` can sit on a single entity, gating that entity's update after the block's
  triggers fire. The older block-level `conditions:` gates every entity in the block. Put both
  on a trigger block only: HA refuses a per-entity `conditions:` when the block has no trigger.

```yaml
# Per-entity conditions: this sensor updates only while someone is home
template:
  - triggers:
      - trigger: state
        entity_id: sensor.power_meter
    sensor:
      - name: "Power While Home"
        unique_id: power_while_home
        conditions:
          - condition: state
            entity_id: binary_sensor.occupancy
            state: "on"
        state: "{{ trigger.to_state.state }}"
        unit_of_measurement: "W"
        device_class: power
        state_class: measurement
```

**Use trigger-based when you need:**
- The `trigger` variable — which entity fired, `from_state` / `to_state`, event data
- A value captured at an instant rather than recomputed (timestamps, "last X")
- A deliberately throttled update (a `time_pattern` trigger over an expensive template)

**Do not** reach for it to average or sum entities — that is a `min_max` helper, not a
template, whether or not a trigger is involved. See
[helper-selection #numeric-aggregation](helper-selection.md#numeric-aggregation).

### Template options deprecated in 2026.12

These `template:` YAML options raise a repair issue since 2026.12 and stop working in 2027.6.
The Kelvin options do not exist before 2026.12.

| Entity | Deprecated | Use |
|---|---|---|
| `light` | `temperature` (mireds) | `temperature_kelvin`, with the template changed to render Kelvin: `(1000000 / mireds) \| int`. Without `int`, 153 mireds gives 6535.9, above the default maximum of 6535 |
| `light` | `min_mireds` / `max_mireds` | `max_kelvin` / `min_kelvin`, converted the same way. The bounds swap: the lowest mireds value is the highest Kelvin value. Replace both in one edit, because HA rejects a mix of mireds and Kelvin bounds |
| `weather` | `condition_template`, `temperature_template` and every other `*_template` key | The same key without `_template`. Change every key of the entity in one edit: HA rejects a mix |
| `sensor` | `device_class`, `state_class`, `last_reset` under `attributes:` | The option of the same name on the entity |
| `binary_sensor` | `device_class` under `attributes:` | `device_class` on the entity |
| `event` | `device_class`, `event_type`, `event_types` under `attributes:` | The option of the same name on the entity |
| `vacuum` | `fan_speed`, `fan_speed_list` under `attributes:` | `fan_speed`, `fan_speeds` on the entity |

On the entity, `device_class`, `state_class` and `fan_speeds` take fixed values, not templates.
`last_reset` needs `state_class: total`. `fan_speed` must render a value listed in `fan_speeds`.

Some options without their matching action are deprecated on the same schedule:

| Entity | Option | Needs |
|---|---|---|
| `light` | `level`, `hs`, `rgb`, `rgbw`, `rgbww`, `xy` | `set_<option>` |
| `light` | `temperature_kelvin` | `set_temperature` |
| `cover` | `tilt` | `set_cover_tilt_position` |
| `fan` | Any of `preset_mode`, `preset_modes`, `set_preset_mode` | Both `preset_modes` and `set_preset_mode` |
| `vacuum` | Any of `fan_speed`, `fan_speeds`, `set_fan_speed` | Both `fan_speeds` and `set_fan_speed` |

### YAML Block Structure Conventions (HA 2024.10+)

**Use plural keys in trigger-based template blocks.** Since HA 2024.10 the recommended syntax
uses `triggers:` and `actions:` (plural). The singular forms still work — there is no deprecation
and no warnings — but all official HA docs now use plural. Write new templates in plural form.

**Consolidate state-based entities of the same type in one block.** Multiple state-based
`sensor` or `binary_sensor` entries without individual triggers belong in a single block —
not in separate blocks per entity. Trigger-based blocks (with their own `triggers:` section)
must be separate regardless of entity type, since each block defines its own trigger context:

```yaml
# RIGHT — state-based sensors: one block, multiple entries:
template:
  - binary_sensor:
      - name: "Motion Room A"
        unique_id: motion_room_a
        state: "{{ ... }}"
      - name: "Motion Room B"
        unique_id: motion_room_b
        state: "{{ ... }}"

# WRONG — state-based sensors split across separate blocks:
template:
  - binary_sensor:
      - name: "Motion Room A"
        unique_id: motion_room_a_avoid
        state: "{{ ... }}"
  - binary_sensor:
      - name: "Motion Room B"
        unique_id: motion_room_b_avoid
        state: "{{ ... }}"
```

> **Trigger-based blocks are always separate** — a block with `triggers:` defines its own
> update context and cannot share a block with entries of a different trigger configuration.
> Only consolidate entries that share the same trigger context (or are all state-based).

**Follow HA's 2-space indentation rule ([HA YAML Style Guide](https://developers.home-assistant.io/docs/documenting/yaml-style-guide/)).** In template blocks, list items under `sensor:` / `binary_sensor:` are indented 2 spaces relative to the key — which, combined with the `- ` sequence marker, results in 4 visual columns from the parent dash. This is the style used consistently in the official HA template integration documentation.

```yaml
# Standard — 2-space indent per level (HA Style Guide, matches official docs):
- binary_sensor:
    - name: "My Sensor"
      state: "{{ ... }}"

# Non-standard — compact notation (valid YAML, but absent from official HA docs):
- binary_sensor:
  - name: "My Sensor"
```

---

## Automation Template Best Practices

### Use Shorthand Syntax

For template conditions, use the shorthand:

```yaml
# Shorthand (preferred)
conditions:
  - "{{ trigger.to_state.attributes.brightness | int(0) > 100 }}"

# Long form (equivalent but verbose)
conditions:
  - condition: template
    value_template: "{{ trigger.to_state.attributes.brightness | int(0) > 100 }}"
```

### Use Multiline Strings

For readability in complex templates:

```yaml
actions:
  - action: notify.mobile_app_phone
    data:
      message: >
        {% if is_state('binary_sensor.door', 'on') %}
          Warning: Door is open!
        {% else %}
          All secure.
        {% endif %}
```

### Access Trigger Context Properly

```yaml
automation:
  - triggers:
      - trigger: state
        entity_id: light.bedroom
    actions:
      - action: notify.mobile_app_phone
        data:
          message: >
            Light changed from {{ trigger.from_state.state }}
            to {{ trigger.to_state.state }}
            Entity: {{ trigger.entity_id }}
            Brightness: {{ trigger.to_state.attributes.brightness | default('N/A', true) }}
```

---

## Common Patterns

### Safe State Access

Always use `states()` function, not `states.sensor.x.state`:

```yaml
# RIGHT — Returns 'unknown' if entity doesn't exist
{{ states('sensor.temperature') }}

# WRONG — Renders empty and logs a warning if entity doesn't exist
{{ states.sensor.temperature.state }}
```

### Safe Numeric Conversion

```yaml
# RIGHT — Default value if conversion fails
{{ states('sensor.temperature') | float(0) }}

# WRONG — Errors if state is 'unavailable' or 'unknown'
{{ states('sensor.temperature') | float }}
```

States are text even when they look numeric, so `selectattr('state', 'lt', '20')`, `max` and `sort` over states compare them as text (`'100' < '20'`); over a list, filter with `is_number` and convert first: `{{ states.sensor | selectattr('state', 'is_number') | map(attribute='state') | map('float') | select('lt', 20) | list }}`.

### Check for Valid State

```yaml
{% if has_value('sensor.temperature') %}
  Temperature is {{ states('sensor.temperature') }}°C
{% else %}
  Temperature unavailable
{% endif %}
```

### Multiple States Check

```yaml
{% if is_state('light.a', 'on') and is_state('light.b', 'on') %}
  Both lights on
{% endif %}
```

### List of States

```yaml
{% if states('alarm_control_panel.home') in ['armed_home', 'armed_away', 'armed_night'] %}
  Alarm is armed
{% endif %}
```

### Attribute Access with Default

`state_attr` returns `None` when the attribute is absent or null (the `brightness` of a light
that is off) or the entity does not exist. Jinja's `default` substitutes only for an
**undefined** name, and `None` is defined — so it passes straight through and the template
renders the string `None`.

```yaml
# WRONG — renders "None" while the light is off
{{ state_attr('light.bedroom', 'brightness') | default(0) }}

# RIGHT — the second argument makes default replace any falsy value, None included
{{ state_attr('light.bedroom', 'brightness') | default(0, true) }}

# RIGHT — a type filter's default covers None and converts in one step
{{ state_attr('light.bedroom', 'brightness') | int(0) }}
```

The same trap applies to `| default(...)` after anything that can yield `None`
(`state_attr`, `.get()`, an attribute that exists but is null) — pass `true` or use
`int()`/`float()` — but they are not equivalent. `default(x, true)` replaces **any** falsy
value, so a real `0`, `False` or `''` becomes the default too; `int(x)`/`float(x)` fall back
only when the **conversion fails**, so a real `0` stays `0` and `False` converts to `0`.
Where a falsy value is meaningful, use the conversion filter, or test explicitly — see
[Handle None Attributes](#handle-none-attributes).

### Time Since State Change

```yaml
{% set last_changed = states.binary_sensor.motion.last_changed %}
{% set seconds = (now() - last_changed).total_seconds() %}
{{ (seconds / 60) | round(0) }} minutes ago
```

### Filter Entities by Attribute

```yaml
{% set open_windows = states.binary_sensor
   | selectattr('attributes.device_class', 'defined')
   | selectattr('attributes.device_class', 'eq', 'window')
   | selectattr('state', 'eq', 'on')
   | list %}
{{ open_windows | count }} windows open
```

### Iterate with Index

```yaml
{% for light in states.light %}
  {{ loop.index }}: {{ light.name }} is {{ light.state }}
{% endfor %}
```

### Format Lists Human-Readable

```yaml
{% set items = ['apples', 'oranges', 'bananas'] %}
{{ items[:-1] | join(', ') }} and {{ items[-1] }}
{# Output: apples, oranges and bananas #}
```

---

## Error Handling

### Default Values

```yaml
# For numeric operations
{{ states('sensor.x') | float(default=0) }}
{{ states('sensor.x') | int(default=-1) }}

# For attribute access - `true` is required, because state_attr returns None
{{ state_attr('light.x', 'brightness') | default(100, true) }}

# For a missing or unavailable entity - test it; no default filter will catch it
{{ states('sensor.missing') if has_value('sensor.missing') else 'Unknown' }}
```

**A default filter cannot rescue a missing entity.** `states()` returns the *string*
`"unknown"` for an entity that does not exist (and `"unavailable"` for one that is
offline). Both are non-empty strings, so both are truthy: `| default('Unknown', true)`
leaves them untouched and the template renders `unknown`. `has_value()` is the test that
covers missing, `unknown`, and `unavailable` in one call — in a full template. Limited
template contexts (`trigger_variables:`, and `enabled:` on a trigger or in `conditions:`) have no
`states()` or `has_value()`; see [blueprint-guide #referencing-inputs-input-and-templating](blueprint-guide.md#referencing-inputs-input-and-templating).

### Availability Template

```yaml
template:
  - sensor:
      - name: "Calculated Value"
        availability: "{{ has_value('sensor.input') }}"
        state: "{{ states('sensor.input') | float * 2 }}"
```

### Check Before Use

```yaml
{% if is_state_attr('media_player.tv', 'is_volume_muted', false) %}
  Volume: {{ state_attr('media_player.tv', 'volume_level') | float * 100 }}%
{% else %}
  Muted
{% endif %}
```

### Handle None Attributes

```yaml
{% set attr = state_attr('sensor.x', 'some_attr') %}
{% if attr is not none %}
  Attribute value: {{ attr }}
{% else %}
  Attribute not available
{% endif %}
```

---

## Performance Considerations

### Avoid Expensive Operations in Value Templates

Templates in `value_template` for sensors update on EVERY state change of the source entity.

```yaml
# EXPENSIVE - Renders every entity; HA limits it to once per minute, so it also lags
template:
  - sensor:
      - name: "Expensive Sensor"
        state: >
          {% for entity in states %}  {# Iterates ALL entities #}
            ...
          {% endfor %}
```

> The legacy per-domain template-sensor form (`sensor:` → `- platform:` → `sensors:` → `value_template:`, i.e. a `template` platform nested under a domain key) was **removed in HA 2026.6** and no longer loads. Use the top-level `template:` integration key with `state:`, as above.

### Throttle an Expensive Template With a Time Trigger

A `time_pattern` trigger caps how often an expensive template runs, regardless of how often
its sources change. Use it for genuinely expensive work — not for aggregation, which is a
[`min_max`](helper-selection.md#numeric-aggregation) helper.

```yaml
# Runs every 5 minutes instead of on every source change
template:
  - triggers:
      - trigger: time_pattern
        minutes: "/5"
    sensor:
      - name: "Grid Import Cost Today"
        unique_id: grid_import_cost_today
        state: >
          {{ (states('sensor.grid_import_today') | float(0)
              * states('input_number.tariff_rate') | float(0)) | round(2) }}
        unit_of_measurement: "EUR"
        device_class: monetary
```

### Cache Complex Calculations

If you need the same value in multiple places, create one template sensor and reference it:

```yaml
# ONE template sensor
template:
  - sensor:
      - name: "House Occupancy Count"
        state: >
          {{ states.person | selectattr('state', 'eq', 'home') | list | count }}

# Reference it elsewhere, e.g. in an automation's conditions
conditions:
  - condition: numeric_state
    entity_id: sensor.house_occupancy_count
    above: 0
```

### Use Variables for Repeated Access

```yaml
{% set temp = states('sensor.temperature') | float(0) %}
{% set humidity = states('sensor.humidity') | float(0) %}

{% if temp > 25 and humidity > 70 %}
  Hot and humid
{% elif temp > 25 %}
  Hot (temp: {{ temp }}°C)
{% endif %}
```

---

## Reusable Macros

Jinja macros live in `config/custom_templates/` and let several templates share one definition. Reach for them only once a template is already the right tool — a native trigger/condition and a built-in helper ruled out (see [When to Avoid Templates](#when-to-avoid-templates)). A macro de-duplicates templates you were going to write anyway; it is not a reason to write more of them. HA's own bar: once the same template appears in two or three places, save it once and reuse it.

| Situation | Use |
|-----------|-----|
| One template needs the value | A `{% set %}` variable in that template |
| Several templates need the same *value* | One cached template sensor the others reference (see [Cache Complex Calculations](#cache-complex-calculations)) |
| Several templates apply the same *logic* to different entities (battery-level thresholds, occupancy rules, unit conversion) | A macro |

### Macro Setup

The `.jinja` file requires filesystem access to the config directory — there is no UI or config-flow path for it. Without file access, hand the user the file content and the reload step instead of working around it. The consuming template is unaffected: the same `{% from %}` import works inside a Template Helper's state template, so preferring a Template Helper over a `template:` YAML block still applies.

| Step | Detail |
|------|--------|
| Create `config/custom_templates/` | HA does not create it; a missing directory is not an error, it just yields no macros |
| Add a `*.jinja` file | Subdirectories are scanned too; only the `.jinja` extension is loaded |
| Import by path relative to `custom_templates/` | `battery.jinja`, or `sensors/battery.jinja` for a file in a subdirectory |
| Call `homeassistant.reload_custom_templates` | Admin action, no restart. Required after every edit — it swaps in the new sources but re-renders nothing; each consumer shows the change at its next render (template entity) or execution (automation/script). `homeassistant.reload_all` includes it |


```jinja
{# config/custom_templates/battery.jinja #}
{% macro battery_state(entity_id) -%}
  {%- set level = states(entity_id) | int(-1) -%}
  {%- if level < 0 -%}unknown
  {%- elif level <= 15 -%}critical
  {%- elif level <= 30 -%}low
  {%- else -%}ok
  {%- endif -%}
{%- endmacro %}
```

```yaml
template:
  - sensor:
      - name: "Phone Battery Status"
        unique_id: phone_battery_status
        state: >
          {% from 'battery.jinja' import battery_state %}
          {{ battery_state('sensor.phone_battery') }}
```

The import goes inside every template that uses the macro — imports are per-template, not global.

### Reloading Custom Templates Macros

- `homeassistant.reload_custom_templates` re-reads the `*.jinja` files **and** invalidates cached
  imports — it replaces the loader's sources and bumps its reload counter.
- `template.reload` does **not** reload `custom_templates` — it reloads the `template:` YAML entities
  only.
- Reload swaps the sources but re-renders nothing — any consumer (a template entity, an automation, or
  a script) shows the new macro at its next render or execution. To check a reload,
  render the macro through the template API. A state-based template entity writes nothing when the
  result is the same, so neither `last_changed` nor `last_reported` moves.

### Imports Do Not Carry the Caller's Context

The costliest mistake. An imported macro sees the template environment's globals, but none of the calling template's variables — a missing one renders empty and logs `Template variable warning: ... is undefined`, while attribute access on it (`trigger.entity_id`) fails the render outright.

| Available inside an imported macro | NOT available |
|------------------------------------|---------------|
| `states`, `state_attr`, `is_state`, `is_state_attr`, `expand`, `has_value`, `now()` and the rest of HA's template functions and filters | `trigger`, `this`, `value_json`, variables bound from a Blueprint `!input`, `repeat`, and anything `{% set %}` in the calling template |

```jinja
{# WRONG — `this` and `trigger` are undefined here; the attribute access errors #}
{% macro describe() -%}
  {{ this.entity_id }} fired from {{ trigger.entity_id }}
{%- endmacro %}

{# RIGHT — the caller passes them in #}
{% macro describe(entity_id, source) -%}
  {{ entity_id }} fired from {{ source }}
{%- endmacro %}
```

`{% from 'battery.jinja' import battery_state with context %}` does expose the caller's variables, but ties the macro to one caller's variable names. Pass arguments instead.

### Macros That Return Values

A macro produces **text**. A macro meant to yield a number, boolean, or list returns a string of one instead, so `{{ battery_level('sensor.phone') | float }}` silently parses its own output rather than passing a number through.

For a real return value, give the macro a `returns` argument and convert it with the `as_function` filter:

```jinja
{# config/custom_templates/battery.jinja #}
{% macro macro_is_low(entity_id, returns) -%}
  {%- set level = states(entity_id) | int(-1) -%}
  {% do returns(level >= 0 and level <= 15) %}
{%- endmacro %}
```

```jinja
{% from 'battery.jinja' import macro_is_low %}
{% set is_low = macro_is_low | as_function %}
{{ 'charge it' if is_low('sensor.phone_battery') else 'fine' }}
```

`as_function` strips a leading `macro_` from the name — hence the convention of prefixing the macro and dropping it on the function.

### State Tracking Is Unaffected

`states()` and the other state functions called inside an imported macro register their entities as dependencies exactly as they would inline, so template sensors still update on state changes. No extra wiring needed.

### Macro Pitfalls

| Symptom | Cause |
|---------|-------|
| `TemplateNotFound` | File is not under `config/custom_templates/`, does not end in `.jinja`, or `reload_custom_templates` has not run since it was added |
| Edits have no effect | Call `homeassistant.reload_custom_templates`; the consumer shows the change at its next render/execution |
| Empty output where a caller variable should be, or `'trigger' is undefined` in the log | Context does not cross an import — pass it as a macro argument |

---

## Quick Reference: Functions and Filters

### State Functions

| Function | Purpose |
|----------|---------|
| `states('entity_id')` | Get entity state (string) |
| `state_attr('entity_id', 'attr')` | Get attribute value |
| `is_state('entity_id', 'state')` | Check if entity has state |
| `is_state_attr('entity_id', 'attr', 'value')` | Check attribute value |
| `has_value('entity_id')` | True if not unknown/unavailable |
| `entity_name('entity_id')` | Entity's own name without its device name; empty for a device's main entity unless `fallback=true` (2026.11+). Combine with `device_name()` (2026.4+) |
| `state_attr_translated('entity_id', 'attr')` | Get translated attribute value, e.g., fan modes, HVAC actions (2026.4+) |

### Common Filters

| Filter | Purpose |
|--------|---------|
| `float(default)` | Convert to float |
| `int(default)` | Convert to int |
| `round(precision)` | Round number |
| `default(value, true)` | Fallback; the `true` is what catches `None` |
| `timestamp_custom(format)` | Format timestamp |
| `from_json` | Parse JSON string |
| `to_json` | Convert to JSON string |
| `regex_match(pattern)` | Regex match |
| `regex_replace(find, replace)` | Regex replace |

### Time Functions

| Function | Purpose |
|----------|---------|
| `now()` | Current datetime |
| `utcnow()` | Current UTC datetime |
| `today_at('HH:MM')` | Today at specific time |
| `as_timestamp(dt)` | Convert to Unix timestamp. A value without a time zone, such as an `input_datetime` state, is read in HA's configured time zone since 2027.1. Before, it was read in the host system's time zone. Remove any offset a template adds to correct for that |
| `as_datetime(ts)` | Convert a timestamp or date string. A string without a time zone gives a naive datetime: add `\| as_local` before comparing with `now()` |
| `as_timedelta(string)` | Parse duration string |

### Collection Filters

| Filter | Purpose |
|--------|---------|
| `selectattr('attr', 'eq', 'value')` | Filter by attribute |
| `rejectattr('attr', 'eq', 'value')` | Exclude by attribute |
| `map(attribute='state')` | Extract attribute from list |
| `list` | Convert to list |
| `count` | Count items |
| `first` / `last` | Get first/last item |
| `sum` / `min` / `max` | Aggregate values |
