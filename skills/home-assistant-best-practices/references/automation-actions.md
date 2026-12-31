# Automation Actions

This document covers the `actions:` block of automations and scripts, plus `mode:` and `variables:`, and how to document and disable automations. For triggers and conditions, see [triggers-and-conditions](triggers-and-conditions.md).

## Table of Contents
1. [Wait Actions](#wait-actions)
2. [Automation Modes](#automation-modes)
3. [Continue on Error](#continue-on-error)
4. [Stopping a Sequence](#stopping-a-sequence)
5. [Variables](#variables)
6. [Capturing Action Responses](#capturing-action-responses)
7. [Repeat Actions](#repeat-actions)
8. [if/then vs choose](#ifthen-vs-choose)
9. [Parallel Actions](#parallel-actions)
10. [Documenting Automations & Scripts](#documenting-automations--scripts)
11. [Disabling Automations](#disabling-automations)
12. [Measuring Elapsed Time Across Automations](#measuring-elapsed-time-across-automations)
13. [Notify: Entity vs Action Namespace](#notify-entity-vs-action-namespace)
14. [Trace Retention](#trace-retention)

---

## Wait Actions

### wait_for_trigger

Waits for a trigger to fire after the wait starts. Use it to wait for an event or a transition. If the entity is already in the target state, a state trigger fires only after the entity leaves that state and re-enters it.

```yaml
# Wait for door to close
- wait_for_trigger:
    - trigger: state
      entity_id: binary_sensor.door
      to: "off"
  timeout:
    minutes: 5
  continue_on_timeout: false  # Stop automation if timeout

# Wait for any of multiple triggers
- wait_for_trigger:
    - trigger: state
      entity_id: binary_sensor.door
      to: "off"
    - trigger: event
      event_type: mobile_app_notification_action
      event_data:
        action: "CLOSE_DOOR"
```

### wait_template

Waits until the template is true. HA re-renders it when a referenced entity changes state, and at the start of every minute if it uses `now()`. **Immediately continues if already true.** Use it to wait for a condition that may already hold.

Entities the template names directly re-render it on every change. A template that iterates a domain, such as `states.light`, re-renders at most once per second, and one that iterates all states at most once per minute, so it can react late.

```yaml
# Continues at once if the temperature is already above 25
- wait_template: "{{ states('sensor.temperature') | float > 25 }}"
  timeout:
    minutes: 10
```

**Key difference:**
- `wait_for_trigger` waits for a **change** to occur
- `wait_template` waits for a **condition** to be true (passes immediately if already true)

### Checking Wait Results

Both waits set `wait.completed` and `wait.remaining`:

```yaml
- wait_for_trigger:
    - trigger: state
      entity_id: binary_sensor.door
      to: "off"
  timeout:
    minutes: 5

- if:
    - "{{ not wait.completed }}"
  then:
    - action: notify.mobile_app_phone
      data:
        message: "Door still open after 5 minutes!"
```

**`on_complete` / `on_timeout` (2027.1+)** replace that `if` block. Before 2027.1 HA rejects both keys, so keep the `wait.completed` check there:

```yaml
- wait_for_trigger:
    - trigger: state
      entity_id: binary_sensor.door
      to: "off"
  timeout:
    minutes: 5
  on_complete:                  # optional: the wait ended in time
    - action: light.turn_off
      target:
        entity_id: light.hallway
  on_timeout:                   # optional: the timeout passed first
    - action: notify.mobile_app_phone
      data:
        message: "Door still open after 5 minutes!"
```

- Both work on `wait_for_trigger` and `wait_template`, and both need `timeout`
- HA rejects them together with `continue_on_timeout: false`. To end the run on a timeout, put a `stop:` action in `on_timeout`
- The steps after the wait run after either branch

### delay

Pauses the sequence for a fixed time. Accepts a time string, a units dict, or a template. Prefer `wait_for_trigger` when waiting for an *event* rather than a fixed duration.

```yaml
- delay: "00:01:30"                 # HH:MM:SS
- delay: {minutes: 1, seconds: 30}  # units dict (combinable)
- delay: "{{ states('input_number.delay_seconds') | int }}"   # template → seconds
```

---

## Automation Modes

The `mode` determines what happens when an automation triggers while already running.

### single (Default)

New triggers are ignored while running. A warning is logged.

**Best for:** One-shot notifications, actions that shouldn't overlap.

```yaml
automation:
  - alias: "Doorbell notification"
    mode: single
    triggers:
      - trigger: state
        entity_id: binary_sensor.doorbell
        to: "on"
    actions:
      - action: notify.mobile_app_phone
        data:
          message: "Someone at the door!"
```

### restart

Stops the current run and starts fresh. Timer-based actions are reset.

**Best for:** Motion-activated lights with timeout, retriggerable delays.

```yaml
mode: restart  # Re-trigger resets the timer
```

See [examples.yaml](examples.yaml) Example 1 for a complete motion-light automation using restart + wait_template.

### queued

Queues new triggers to run after current run completes.

**Best for:** Sequential actions, door locks, garage doors.

```yaml
automation:
  - alias: "Garage door controller"
    mode: queued
    max: 5  # Running run plus queued runs
    triggers:
      - trigger: state
        entity_id: input_boolean.garage_door_trigger
        to: "on"
    actions:
      - action: cover.toggle
        target:
          entity_id: cover.garage_door
      - delay:
          seconds: 20  # Wait for door to fully open/close
```

### parallel

Runs multiple instances simultaneously.

**Best for:** Per-entity actions with `trigger.entity_id`, notifications that shouldn't block.

```yaml
automation:
  - alias: "Window open too long"
    mode: parallel
    max: 10  # Maximum parallel runs
    triggers:
      - trigger: state
        entity_id:
          - binary_sensor.window_bedroom
          - binary_sensor.window_kitchen
          - binary_sensor.window_living
        to: "on"
        for:
          minutes: 30
    actions:
      - action: notify.mobile_app_phone
        data:
          message: "{{ trigger.to_state.name }} has been open for 30 minutes"
```

### max_exceeded

Control logging when max runs are exceeded:

```yaml
automation:
  - alias: "Quiet automation"
    mode: single
    max_exceeded: silent  # No warning logged
```

---

## Continue on Error

Any automation action can be set to continue execution even if it fails, using the `continue_on_error` key. Since 2026.3, this is also configurable in the visual editor (three-dots menu on any action). It does not cover a missing action (`action not found`) or invalid action data: those still stop the run.

```yaml
actions:
  - action: light.turn_on
    target:
      entity_id: light.patio
    continue_on_error: true  # Automation proceeds even if this fails
  - action: notify.mobile_app_phone
    data:
      message: "Light action attempted"
```

**Use sparingly** — silently swallowing errors makes debugging harder. Best for non-critical actions (e.g., logging, optional notifications) where a failure shouldn't block the rest of the automation.

### Admin-only actions in user-started scripts

Some actions refuse a non-admin caller — since 2026.9 these include `update.install`, `update.skip` and `update.clear_skipped`. The check reads the user on the run's context:

| Started by | Admin-only action |
|---|---|
| An automation, however triggered (a manual run too), or a script it calls | Runs — every automation run gets a fresh context with no user |
| An admin (UI, dashboard button, their long-lived token) | Runs |
| A non-admin user (dashboard button, their long-lived token) | Fails with `Unauthorized` |

`continue_on_error: true` does not fix the non-admin row: it swallows `Unauthorized` like any other runtime error, so the script carries on without the update installed. By default, have an admin start the script. An automation can run the action for non-admins (the button calls `automation.trigger` on it, or changes a helper that triggers it), but this grants the admin-only action to every user who can control that automation or helper, with or without the button. By default that is every non-admin user, except those in the read-only group. Tell the user that and get their OK before you set it up.

---

## Stopping a Sequence

`stop:` halts the rest of the sequence cleanly — clearer than nesting everything inside a `choose`/`if` guard.

```yaml
- stop: "reason shown in the trace"

# Mark this run as aborted. A script or automation that called this one still continues:
- stop: "unexpected state"
  error: true

# Return a value from a script and halt:
- stop: "done"
  response_variable: my_result
```

---

## Variables

Compute a value once and reuse it — keeps sequences DRY and avoids repeating long templates.

```yaml
# Mid-sequence (scoped to the remaining steps of this run):
- variables:
    brightness: 100
    targets:
      - light.kitchen
      - light.living_room

# Automation/script top level (full templates; usable in conditions and actions):
variables:
  threshold: 25
```

`trigger_variables:` is a separate top-level key evaluated **before** triggers fire — it supports **limited templates only** (no `states()`/`state_attr()`), mainly for passing a blueprint `!input` into trigger options. Don't put state-based templates there.

### Keys render in order, one at a time

A `variables:` block renders one key at a time, each rendered result feeding the context for the next. A key that reads a name declared **further down the same block** reads it while it is still undefined.

```yaml
# WRONG — `total` is still undefined when `msg` renders
variables:
  msg: "Total: {{ total }}"
  total: "{{ states('sensor.a') | float(0) + states('sensor.b') | float(0) }}"

# RIGHT — declare before use
variables:
  total: "{{ states('sensor.a') | float(0) + states('sensor.b') | float(0) }}"
  msg: "Total: {{ total }}"
```

What the forward read costs depends on how the template uses the name (behavior as of 2026.7):

| Use of the undefined name | Result |
|---|---|
| `x.attr`, `x['k']`, arithmetic, `<`/`>`/`<=`/`>=`, `\| int`, `\| float` | Raises `UndefinedError`, logs ERROR — **aborts the run** |
| `{{ x }}`, `{% if x %}`, `{% for i in x %}`, `'p' ~ x` | Empty and falsy, logs WARNING — runs on into the else branch |
| `x \| length`, `x == y`, `x != y` | `0` / `False` / `True` — **no log and no trace entry** |

For the aborting row, [`continue_on_error:`](#continue-on-error) is no escape — it is an action option, a top-level block is not an action, and on a mid-sequence step it cannot suppress a render error. A default like `| int(0)` does not save it either: the default covers an unconvertible value, not an undefined name. In the silent row, watch `!=`: `{% if later != 'x' %}` on a name that is not defined yet takes the **then** branch, leaving nothing behind to explain why.

Not a problem when the name also exists in an enclosing scope — the reference then resolves outward to that value. The two placements diverge on that collision, though: a top-level `variables:` block **skips** a key already present in the incoming scope, so the incoming value stands and the block's own definition never takes effect for that run, while a mid-sequence `- variables:` step renders and **overwrites** it. Staging a computation across consecutive `variables:` steps is therefore mid-sequence only.

When an automation declares both `trigger_variables:` and `variables:`, the two render as one sequential mapping with `trigger_variables:` first, so a `variables:` key may read a `trigger_variables:` key but not the reverse. That holds for names declared in only one of the two: a name in both merges into a single entry that keeps the `trigger_variables:` position but takes the `variables:` template, so it renders early — before any `trigger_variables:` key declared after it. The separate attach-time render noted above happens before any `variables:` key exists.

---

## Capturing Action Responses

`response_variable` captures the data an action returns (e.g. `weather.get_forecasts`, `calendar.get_events`, `todo.get_items`) into a variable for later steps — the only native mechanism for response-aware actions.

```yaml
- action: weather.get_forecasts
  target:
    entity_id: weather.home
  data:
    type: daily
  response_variable: forecast
- action: notify.mobile_app_phone
  data:
    message: "High today: {{ forecast['weather.home'].forecast[0].temperature }}°"
```

**Past states: `recorder.get_history` (2026.12+).** Returns the recorded states of up to 100 entities, without attributes. More than 1,000 changes for one entity in the window is an error, unless `allow_truncation: true`, which drops the newest ones and lists the affected entities under `truncated`. An entity with no recorded states is missing from `history`. For a time total or count over a period use the `history_stats` helper instead, and for means or sums use `recorder.get_statistics`. Both `recorder` actions are admin-only (see [Admin-only actions](#admin-only-actions-in-user-started-scripts)).

```yaml
- action: recorder.get_history
  data:
    entity_id: binary_sensor.front_door
    start_time: "{{ now() - timedelta(hours=1) }}"
  response_variable: past
- variables:
    # Each entry has start, end (UTC, ISO 8601) and state.
    # false means no open state was recorded, also when the entity has no history at all
    open_recorded: "{{ past.history.get('binary_sensor.front_door', []) | selectattr('state', 'eq', 'on') | list | count > 0 }}"
```

---

## Repeat Actions

Four repeat variants are available:

```yaml
# Repeat N times
- repeat:
    count: 3
    sequence:
      - action: light.toggle
        target:
          entity_id: light.bedroom

# Repeat while condition is true
- repeat:
    while:
      - condition: state
        entity_id: binary_sensor.door
        state: "on"
    sequence:
      - action: notify.mobile_app_phone
        data:
          message: "Door still open"
      - delay:
          minutes: 5

# Repeat until condition is true
- repeat:
    until:
      - condition: numeric_state
        entity_id: sensor.temperature
        below: 25
    sequence:
      - delay:
          minutes: 1

# Repeat for each item in a list
- repeat:
    for_each:
      - "light.kitchen"
      - "light.bedroom"
      - "light.hallway"
    sequence:
      - action: light.turn_off
        target:
          entity_id: "{{ repeat.item }}"
```

Access `repeat.index` (1-based) and `repeat.item` (for `for_each`) inside the sequence.

---

## if/then vs choose

### if/then/else

Use for simple binary conditions:

```yaml
actions:
  - if:
      - condition: state
        entity_id: sun.sun
        state: "below_horizon"
    then:
      - action: light.turn_on
        target:
          entity_id: light.porch
    else:
      - action: light.turn_off
        target:
          entity_id: light.porch
```

### choose

Use for multiple branches (like switch/case):

```yaml
actions:
  - choose:
      - conditions:
          - condition: trigger
            id: "morning"
        sequence:
          - action: scene.turn_on
            target:
              entity_id: scene.morning

      - conditions:
          - condition: trigger
            id: "evening"
        sequence:
          - action: scene.turn_on
            target:
              entity_id: scene.evening

    default:
      - action: light.turn_off
        target:
          area_id: living_room
```

---

## Parallel Actions

The `parallel:` action runs a group of actions **concurrently** within one sequence. This is distinct from `mode: parallel` (see [Automation Modes](#automation-modes)), which controls concurrency of whole automation *runs*. Steps inside a nested `sequence:` still run in order.

```yaml
actions:
  - parallel:
      - action: notify.person1
        data:
          message: "Sent at the same time"
      - sequence:
          - wait_for_trigger:
              - trigger: state
                entity_id: binary_sensor.motion
                to: "on"
          - action: notify.person2
            data:
              message: "Motion detected"
```

---

## Documenting Automations & Scripts

Two fields document *intent* (the why, not the what):

- **`description:`** — a top-level automation/script field for the overall purpose.
- **`note:`** (2026.6) — a per-block annotation on any individual trigger, condition, or action (including `wait_*`, `choose` branches, `if`/`then`/`else`, `parallel`, `repeat`, and nested `sequence` steps). Scripts have no triggers, so notes there apply to sequence steps and conditions only. The YAML key is the **singular `note:`** (not `notes:`) — the editor surfaces it as a "Note" field, but the docs never show the key string, so don't guess the plural.

```yaml
description: "Turn on the porch light at dusk; skip if already on."
triggers:
  - trigger: sun
    event: sunset
    note: "Dusk, not full dark — sunset event is ~civil twilight."
actions:
  - action: light.turn_on
    target:
      entity_id: light.porch
    note: "Brightness intentionally left at last value."
```

`note:` is **stored documentation only** — it persists in the saved/edited config but is stripped from the running automation object at runtime, so don't rely on reading it back. Keep notes concise (intent, assumptions, why a threshold/mode/entity was chosen).

---

## Disabling Automations

Home Assistant provides two distinct ways to disable an automation, with different persistence and behavior.

### Method 1: Turn Off (Temporary, State Machine)

`automation.turn_off` disables the automation's configured triggers — it will not fire automatically. The entity remains in the state machine with state `off` and can still be invoked via the `automation.trigger` action.

```yaml
- action: automation.turn_off
  target:
    entity_id: automation.my_automation
  data:
    stop_actions: true  # default: true — stops currently running actions
```

| Attribute | Value |
| --- | --- |
| `stop_actions` | Optional. Stops currently active action runs. **Defaults to `true`.** |
| Survives reload? | Yes — state is stored in `core.restore_state` |
| Survives restart? | Yes, as long as the `entity_id` stays the same. Without an `id:` it comes from `alias:`, so a changed or conflicting alias loses the state |
| Entity in state machine? | Yes — state is `off` |
| Re-enable via | `automation.turn_on` |

**`initial_state` override:** If the automation YAML contains an explicit `initial_state` value, it overrides the stored state after a restart (`true` forces on, `false` forces off regardless of stored state).

### Method 2: Registry Disable (Permanent, via Entity Registry)

Disabling an automation via *Settings → Automations → open automation → ⋮ → Settings → Enabled toggle* sets `disabled_by: user` in `core.entity_registry`. The entity is removed from the state machine entirely.

| Attribute | Value |
| --- | --- |
| Survives reload? | Yes — stored in `core.entity_registry` |
| Survives restart? | Yes |
| Entity in state machine? | **No** — `GET /api/states/<entity_id>` returns 404 |
| Requires `id:` field? | Yes — the `id:` field in `automations.yaml` becomes the automation's `unique_id`, which is required for an entity registry entry |
| Re-enable via | UI toggle (*Settings → Automations → open automation → ⋮ → Settings → Enabled toggle*) or WebSocket API (`config/entity_registry/update` with `{"disabled_by": null}`) |

**Note:** The list toggle on the Automations page (`/config/automation/dashboard`) calls `automation.turn_on`/`turn_off` (Method 1). The *Enabled toggle* under *Settings → Automations → open automation → ⋮ → Settings → Enabled toggle* modifies the entity registry (Method 2). Both can be active simultaneously — an automation can be registry-enabled but in state `off`, or registry-disabled but with a stored `on` state.

### WRONG: `enabled: false` in automations.yaml

```yaml
# WRONG — enabled: is not a valid top-level key
- alias: My Automation
  enabled: false       # not a valid top-level key
  triggers: ...
```

`enabled:` is **not** a valid top-level key in `automations.yaml`. Home Assistant rejects unknown keys during schema validation, so the automation loads as `unavailable`.

```yaml
# RIGHT — disable temporarily via action (Method 1)
- action: automation.turn_off
  target:
    entity_id: automation.my_automation

# RIGHT — disable permanently via entity registry (Method 2)
# UI: Settings → Automations → open automation → ⋮ → Settings → Enabled toggle
# Or via WebSocket API: config/entity_registry/update (disabled_by: user)
```

### `enabled:` on individual triggers, conditions, and actions

While `enabled:` is not valid as a *top-level* automation key (above), it **is** valid on any individual trigger, condition, or action — as a boolean or a blueprint `!input`. A disabled element is skipped without disabling the whole automation. It also accepts a template, with different rules for each:

- **Trigger:** a limited template (no `states()`) that sees only `trigger_variables:` and `!input`, rendered when the triggers attach
- **Condition** (in `conditions:`, or inside `if`, `choose` and `and`/`or`/`not`): limited, and it sees no variables. Use only a boolean or `!input`: an undefined name there silently disables the condition
- **Action**, including a condition used as a step under `actions:`: since 2026.11 a full template with the run's variables, rendered each time the step runs. Before, limited and without variables

```yaml
triggers:
  - trigger: sun
    event: sunset
    enabled: false                       # statically disabled
  - trigger: time
    at: "15:30:00"
    enabled: "{{ enable_afternoon }}"    # must be in trigger_variables: or come from !input
actions:
  - action: notify.notify
    enabled: false
```

---

## Measuring Elapsed Time Across Automations

`this.attributes.last_triggered` is captured at trigger time, before the run stamps `last_triggered` —
so it holds the **previous** run and is the right source for a cooldown condition. A live read
(`state_attr(this.entity_id, 'last_triggered')`) still sees the previous run while the automation-level
`variables:` and `conditions:` evaluate (they run before the action script), but "now" inside the
actions, where the script has stamped `last_triggered` as it started: there it measures the elapsed time
since *this* run started, not the interval since the previous run.

`trigger.from_state.last_changed` is the timestamp of the entity's most recent state entry, so it is
correct for a normal intended transition; it does not measure a logical interval across a restart or a
momentary `unavailable`/`unknown` blip, both of which re-stamp it (see
[triggers-and-conditions #for-duration-resets-on-restart-and-on-unavailable](triggers-and-conditions.md#for-duration-resets-on-restart-and-on-unavailable)).

For a duration across automations — how long since a *different* automation ran — read that
automation's `last_triggered`, or stamp a persistent `input_datetime` when the condition begins (the
restart-proof idiom that same section documents):

```yaml
# RIGHT — duration since the companion automation last ran, not this one
- action: notify.mobile_app_phone
  data:
    message: >
      {{ state_attr('automation.fridge_door_opened', 'last_triggered') is not none
         and ((now() - state_attr('automation.fridge_door_opened', 'last_triggered')).total_seconds() | int) ~ ' s ago'
         or 'never triggered' }}
```

---

## Notify: Entity vs Action Namespace

Mobile App exposes each device twice, under two different `notify.*` names, and the two do not track
each other:

- **Entity** `notify.<device_name>` — the default entity id is the slugified device name (e.g.
  `notify.iphone`), renameable, and callable only via the `notify.send_message` **action** (named
  **service** before 2024.8) with `target:`.
- **Per-device action** `notify.mobile_app_<device_name>` — registered dynamically from the *slugified*
  device name (e.g. `notify.mobile_app_iphone`), callable directly.

The entity id and the action name are different strings even at the defaults, so `notify.iphone` is not
an action: `action: notify.iphone` fails with "action not found" regardless of any rename. Renaming the
entity moves its id further, but the rule does not depend on it.

```yaml
# WRONG — notify.iphone is the entity, not an action
- action: notify.iphone
  data:
    message: "door open"

# RIGHT — the slugified device-named action
- action: notify.mobile_app_iphone
  data:
    message: "door open"

# RIGHT — the entity, via notify.send_message
- action: notify.send_message
  target:
    entity_id: notify.iphone
  data:
    message: "door open"
```

---

## Trace Retention

Before 2027.1, Home Assistant keeps the last 5 traces of each automation, whatever their outcome. On
every version, a YAML automation without an `id` keeps none. Every run uses one, including a run that stops at a condition or takes no `choose` branch, so a
frequent trigger pushes out the run you need to debug: a `time_pattern` with `minutes: "/5"` replaces
all five within 25 minutes.

Since 2027.1 the limit applies to each outcome separately, so successful runs no longer push out a
failed one:

- **Finished:** includes a run ended by a plain `stop:` and a run that took no `choose` branch
- **Error**
- **Aborted:** a condition step inside `actions` was false, `stop:` with `error: true`, or a wait
  timed out with `continue_on_timeout: false`
- **Did not run:** the automation's own `conditions` were false, or its mode blocked the run

Runs in progress and cancelled runs (for example, replaced in `mode: restart`) are kept separately.
A frequent trigger still pushes out older runs with the same outcome.

If the poll only backs up a state change that a trigger could miss, replace it with change-driven
triggers (`homeassistant` `start`, a state trigger with only `to:`). Raise the limit only if the
poll has to stay on a schedule:

```yaml
trace:
  stored_traces: 20
```

"Did not trigger" traces (a trigger noticed a change but did not start the automation) are kept
separately and never replace the traces of real runs.
