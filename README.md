# Salda Smarty (Modbus) for Home Assistant

A Home Assistant custom integration for Salda Smarty ventilation units (MCB controller) through a
Salda MB-Gateway (Modbus TCP). It replaces Home Assistant's built-in
[Salda Smarty](https://www.home-assistant.io/integrations/smarty/) integration and covers the unit's
everyday controls and user/adjuster settings. No extra Python packages.

An unofficial project, not affiliated with or endorsed by Salda.

## Screenshots

A dashboard built from the integration's entities (tile, history-graph and markdown cards).

| Overview | Settings |
|---|---|
| ![Overview: fan speed, boost, alarms, temperatures, airflow and 24-hour graphs](docs/overview.png) | ![Settings: setpoints, season, night cooling, fan power per speed, maintenance, weekly schedule and alarm log](docs/settings.png) |

## What you get compared with the built-in integration

| | Built-in Smarty | `salda_smarty` |
|---|---|---|
| Fan: Stand-by / speed 1-3 | yes | yes, plus **Boost** as a fan preset; turning on without a speed always starts at speed 1 |
| Boost switch, filter-timer reset | yes | yes |
| Temperatures | supply, extract, outdoor | same, plus required supply temperature; exhaust / after-HX if fitted |
| Fans | rpm | rpm, power %, airflow m³/h, target airflow per speed |
| Alarm / warning | on/off | on/off **with the active codes and texts**, an alarm count, and the **alarm log** |
| Unit state | – | Stand-by, Opening dampers, Boost, Night cooling… (17 states) |
| Setpoint per speed, energy saving on speeds 1-2, boost duration | – | numbers and switches |
| Season mode, winter dates, season temperature limit and correction | – | select and numbers |
| Night cooling: on/off, start/stop times, temperature limits, supply setpoint | – | switch, times, numbers |
| Weekly schedule (10 events), holidays (5) | – | sensors that list them, and actions to add, change and delete |
| Fan power per speed, sensor corrections (adjuster level) | – | numbers; the adjuster PIN can be saved in the options |
| Bypass damper: Auto, or held at a position by hand (adjuster level) | – | select (Auto / Manual) and a 0-100 % slider |
| Reset alarms, set the unit's clock | – | buttons; a "Clock drift" diagnostic shows when the clock needs setting |
| A missed poll | whole device goes unavailable | last values kept; unavailable only after **3 missed polls in a row** |
| Gateway load | every 30 s | every 15 s by default (adjustable 5-300 s), **6 requests per poll**, 5 more every 5 minutes |

Humidity, CO2 and pressure sensors are only created if the unit reports a value when Home Assistant
starts, and so are the humidity boost, dryness protection and humidity limit controls (they act on
extract humidity) and the exhaust / after-HX sensor corrections. Rotor speed, duct pressures, heat
recovery efficiency (reads 0 without an exhaust sensor), access level, working days, the unit clock
and the sensor corrections start disabled; enable them on the device page.

Service-level registers (HR600+) are left out entirely: wrong values there can stop the unit or
switch off its protections. So are PID tuning (HR500-523) and manual control (HR400-438), except
the bypass position (HR415, see [Bypass](#bypass)).

## Install

Home Assistant 2025.8 or newer (tested on 2026.10).

**HACS:** HACS → ⋮ → Custom repositories, add `https://github.com/sannylabs/hass-salda-smarty` as
type "Integration", install **Salda Smarty (Modbus)** and restart Home Assistant.

**By hand:** copy `custom_components/salda_smarty` into Home Assistant's config folder so you get
`/config/custom_components/salda_smarty/manifest.json` (for example with the Studio Code Server or
Samba app), then restart Home Assistant.

Then Settings → Devices & services → Add integration → **Salda Smarty (Modbus)**: the MB-Gateway's
host, port (502) and Modbus unit ID (1 by default). The integration's icon ships in
`custom_components/salda_smarty/brand/`; Home Assistant 2026.x shows it from there.

## Settings

On Settings → Devices & services → **Salda Smarty (Modbus)**:

| What | Where |
|---|---|
| Gateway host, port, Modbus unit ID | ⋮ on the entry → **Reconfigure** (checks the gateway answers before saving) |
| Polling interval, adjuster PIN | **Configure** (the gear) |

## Adjuster PIN

Fan power per speed, the sensor corrections and the bypass are adjuster-level settings. While the
unit reports access level Locked, changing them fails with "The unit is locked". Two ways to give
Home Assistant the PIN; with either, it re-enters the PIN whenever the unit has locked itself again:

- **Saved:** **Configure** → **Adjuster PIN** (a whole number 0-9999). Kept across restarts. It is
  stored in the config entry's options, so in Home Assistant's `.storage` and in backups, and the
  Configure form shows it pre-filled (masked), so saving the form unchanged keeps it. Empty the
  field to remove it.
- **For this session only:** run **Salda Smarty: Unlock** (`salda_smarty.unlock`, field `pin`). Kept
  in memory, overrides a saved PIN, and is forgotten on restart.

The unit refuses fan power that decreases from speed 1 to boost; so does the integration, before
writing anything.

## Bypass

**Bypass mode** (select) and **Bypass manual position** (slider, 0-100 %) drive HR415, the bypass item
of the unit's Manual Control, for example to let cool outdoor air in past the heat exchanger. The
**Bypass position** sensor is the damper's live position.

- Moving the slider holds the damper at that position, and the mode shows Manual.
- **Manual** holds the damper where it is now; choosing it again while already Manual does nothing.
- **Auto** (HR415 = −1) gives the damper back to the unit's own logic.
- In Auto the slider shows the damper's live position; in Manual, the position it is held at.

Manual stays until you choose Auto: Home Assistant never switches it back, and neither does
Stand-by. A power cut probably does: the controller manual says Manual Control values survive power
loss only if saved ("Save changes"), so don't save while a position is held unless you want the hold
to survive outages too. While held, the unit's own logic (temperature control and frost protection
through the bypass) leaves the damper alone, so set it back to Auto before frosty weather.

HR415 is read with the other settings: every 5 minutes, right after a change, and as soon as the unit
answers again after an outage (3 missed polls). If that one read fails, the mode keeps its last value
(unknown before the first read) and the read is tried again on the next poll; the rest of the unit is
unaffected.

## Weekly schedule and holidays

The **Weekly schedule events on** sensor counts the events that are on and lists all of them in its
`events` attribute (slot, on/off, time, days, speed, temperature `auto` / `eco` / °C). **Holidays on**
does the same for holidays (`holidays` attribute: slot, on/off, start and end as `MM-DD HH:00`, mode).

Change them with these actions (Developer tools → Actions, or from automations):

| Action | What it does |
|---|---|
| `salda_smarty.set_schedule_event` | Slot 1-10. An empty slot needs `time`, `days` and `speed`; for an existing event give only what changes (e.g. just `enabled: false`). |
| `salda_smarty.delete_schedule_event` | Empties a slot. |
| `salda_smarty.set_holiday` | Slot 1-5. An empty slot needs `start` and `end` (date and hour; the year is ignored). `mode` defaults to Building protection. |
| `salda_smarty.delete_holiday` | Empties a slot. |

```yaml
action: salda_smarty.set_schedule_event
data:
  event: 3
  time: "06:30"
  days: [mon, tue, wed, thu, fri]
  speed: 2
  temperature: auto
```

The unit runs the schedule on its own clock, so keep it set (button **Set unit clock**).

## Alarm log

**Last logged alarm** is the time of the newest entry in the unit's alarm log, with the alarm text in
its `alarm` attribute and the 10 newest entries in `history`. It is read every 5 minutes and as soon
as a new alarm becomes active. Older pages (up to 50 entries): `salda_smarty.get_alarm_history` with
`page: 1-5`, which returns the events as its response.

## Only one program should poll the gateway

The MB-Gateway serves one request at a time and does not queue requests from different connections;
overlapping requests go unanswered. So:

- **Remove the built-in Smarty integration** before adding this one. Running both means two pollers.
- Don't point other Modbus programs at the gateway at the same time, or put a Modbus proxy in front
  of it and point them all at the proxy (this integration accepts any host and port).
- The Salda Air app still works occasionally; a request that collides is retried, and up to two
  missed polls are absorbed.

## Switch over from the built-in integration

Take a Home Assistant backup first. Then:

1. Install `salda_smarty` as above and restart.
2. Delete the built-in **Salda Smarty** integration entry. This frees its entity ids and stops its
   polling. Entity history stays with the entity ids.
3. Add **Salda Smarty (Modbus)** with the same gateway address.
4. To keep the old entity ids, rename the new device to the old device's name and accept the offer to
   rename entity ids (e.g. `*.salda_smarty_*` become `*.smarty_*`; removing and re-adding the entities
   does not do this, the registry remembers their ids). Rename any others by hand (entity settings →
   Entity ID). Voice exposure (Assist) has to be set again on the new entities.
5. Automations that use **device actions** on the old device break when it is deleted, whatever the
   entity ids. Change them to entity actions on the new fan (`fan.turn_on` / `fan.turn_off` /
   `fan.set_percentage`; percentage 33 is still speed 1).
6. The filter sensor is now a number of days (the built-in one was a date).
7. Check the **Clock drift** diagnostic and press **Set unit clock** if needed: the unit does not
   follow summer-time changes by itself.

## Development

The tests replace the Modbus client with an in-memory fake unit and never touch a real one. They
need Python 3.14 (Home Assistant's requirement):

```bash
uv venv --python 3.14 .venv
```

```bash
uv pip install -p .venv -r requirements_test.txt
```

```bash
.venv/bin/pytest
```

Register addresses follow Salda's "MCB 1.30 Modbus table" and are used as-is (no -1 offset). Verified
on a Smarty 3X V: reads, the clock, mode/boost/night-cooling writes and the bypass. Weekly schedule,
holiday, fan power, calibration and PIN writes have only run against the fake unit.

## License

MIT, see [LICENSE](LICENSE).
