# CLAUDE.md — ha_elvia

This file provides guidance for AI assistants working on the `ha_elvia` Home Assistant integration codebase.

## Project Overview

**ha_elvia** is a Home Assistant custom integration for [Elvia](https://www.elvia.no/), Norway's largest electricity grid operator. It retrieves real-time grid usage data and costs from Elvia's cloud API and exposes them as Home Assistant sensor entities.

**Domain:** `elvia`  
**Version:** `0.5.7`  
**IoT Class:** `cloud_polling` (polls every 15 minutes)  
**External dependency:** `pyElvia>=0.0.9` (PyPI package, provides the API client)

## Repository Structure

```
ha_elvia/
├── custom_components/
│   └── elvia/
│       ├── __init__.py        # Integration entry point; async_setup_entry
│       ├── config_flow.py     # User-facing setup UI and token validation
│       ├── const.py           # All string constants/keys
│       ├── manifest.json      # HA integration metadata
│       ├── sensor.py          # All sensor entities + coordinator (646 lines)
│       ├── strings.json       # UI string keys (referenced by HA)
│       └── translations/
│           ├── en.json        # English UI strings
│           └── no.json        # Norwegian UI strings
├── hacs.json                  # HACS (Home Assistant Community Store) config
├── README.md                  # Minimal project readme
└── CLAUDE.md                  # This file
```

No test suite, CI, or Makefile exists in this repository.

## Key Concepts

### Elvia Grid Billing (Norwegian Context)

Norwegian grid tariffs use **peak-hour pricing**: the monthly fixed grid cost is based on the average of the **3 highest hourly consumption values** in the billing period. The integration tracks these peaks, calculates the grid level (0–5), and exposes grid cost periods (day/night/weekend rates in NOK/kWh).

### Sensor Features (user-configurable)

| Sensor | Constant | Default | Description |
|--------|----------|---------|-------------|
| Max Hour Peak (×3) | `MAX_HOURS` | `True` | Top 3 peak hours in billing period |
| Max Hour Fixed Level | `MAX_HOURS` | `True` | Average of the 3 peak hours (kWh) |
| Fixed Grid Level | `MAX_HOURS` | `True` | Monthly grid level (0–5) |
| Meter Reading | `METER_READING` | `False` | Accumulated daily consumption (kWh) |
| Grid Cost Period | `COST_PERIOD` | `True` | Current tariff rate (NOK/kWh) |

All sensor variants except Grid Cost Period are created **per metering point** (a user may have multiple meters).

## Architecture

### Data Flow

```
User Token (ConfigFlow)
    │
    ▼
ElviaApi (pyElvia)  ──► get_meters() at startup → stored in hass.data[METER]
    │
    ▼
ElviaCoordinator (DataUpdateCoordinator, 15-min poll)
    ├── get_max_hours()      → data_max_hours: MaxHours
    └── get_meter_values()   → data_meter_reading: MeterValues
         │
         ▼
    Sensor entities (CoordinatorEntity)
    ├── ElviaMaxHourPeakSensor          (peak_index 0/1/2, per meter)
    ├── ElviaMaxHourFixedLevelSensor    (per meter)
    ├── ElviaFixedGridLevelSensor       (per meter)
    └── ElviaMeterReadingLevelSensor    (per meter, if METER_READING enabled)

ElviaEnergyFixedLinkSensor  (global, not coordinator-based, self-updating)
```

### `hass.data` Keys

These are set in `__init__.py:async_setup_entry` and read in `sensor.py:async_setup_entry`:

| Key (constant) | Config key string | Type |
|----------------|-------------------|------|
| `TOKEN` | `"access_token"` | `str` |
| `MAX_HOURS` | `"max_hours"` | `bool` |
| `METER_READING` | `"meter_reading"` | `bool` |
| `COST_PERIOD` | `"grid_cost_period"` | `bool` |
| `METER` | `"meter"` | `Meter` (pyElvia) |

### Class Hierarchy

```
SensorEntity
└── ElviaSensor                        (base: _attr_has_entity_name, extra_attrs)
    ├── ElviaMeterSensor               (CoordinatorEntity mixin; adds meter_id, coordinator)
    │   ├── ElviaMaxHourPeakSensor     (peak_index 0/1/2)
    │   ├── ElviaMaxHourFixedLevelSensor
    │   ├── ElviaFixedGridLevelSensor
    │   └── ElviaMeterReadingLevelSensor
    └── ElviaValueSensor               (non-coordinator sensors)
        └── ElviaEnergyFixedLinkSensor
```

## Code Conventions

### Naming

- Constants: `UPPER_SNAKE_CASE` in `const.py`
- Classes: `PascalCase` prefixed with `Elvia`
- Methods: `snake_case`; async methods prefixed `async_`
- HA entity attributes: `_attr_*` prefix (Home Assistant convention)
- Internal fields: `_underscore_prefix`

### Typing

- All files use `from __future__ import annotations`
- Full type hints on all methods and class fields
- Union types written as `str | None` (not `Optional[str]`)
- Collections typed as `list[T]`, `dict[K, V]`

### Error Handling

- Custom exception classes in `config_flow.py`:
  - `InvalidAuthenticationToken` — HTTP 401 from Elvia API
  - `RequestForbidden` — HTTP 403
  - `CannotConnect` — network failure
- `ConfigEntryNotReady` raised on `asyncio.TimeoutError` in `__init__.py` so HA retries setup automatically
- Sensor `_handle_coordinator_update` methods use early returns (guard clauses) on `None` data — never raise

### Coordinator Updates

Sensors that extend `CoordinatorEntity` override `_handle_coordinator_update` (decorated with `@callback`) to update `_attr_native_value` and `_attr_extra_state_attributes`, then call `super()._handle_coordinator_update()`.

`ElviaEnergyFixedLinkSensor` is **not** coordinator-based — it overrides `async_update` and computes values from the `Elvia()` helper directly (no network call; uses local time-based logic).

### Meter Reading Special Logic

`ElviaMeterReadingLevelSensor._handle_coordinator_update` has several guard conditions to prevent false state resets:

1. **Empty response guard:** If the API returns empty timeseries for a date that already has recorded data, the update is ignored.
2. **Late-in-hour guard:** If `datetime.now().minute > 55`, the update is skipped (avoids partial-hour data).
3. **Day reset:** If the new accumulated value is lower than the stored value (new day), the sensor resets to 0 first, then writes the new value.

### Logging

```python
_LOGGER = logging.getLogger(__name__)
```

Use `_LOGGER.debug` for detailed data, `_LOGGER.info` for entity lifecycle events, `_LOGGER.warning` for ignored/skipped updates, `_LOGGER.error` for unexpected missing data.

### Time Handling

- Meter reading period resets at **01:30** (not midnight), to allow Elvia time to finalize the previous day's data.
- Datetime format string used throughout: `"%Y-%m-%dT%H:%M:%S%z"`
- Always use `dt_util.now()` (from `homeassistant.util.dt`) for timezone-aware current time in entity context; use `datetime.now()` only in the coordinator where tz-awareness is not critical.

## External API (pyElvia)

The integration relies entirely on the `pyElvia` package. Key imports:

```python
from elvia.elvia import ElviaApi, Elvia, Meter, CostTimeSpan
from elvia.elvia_schema import MaxHours, MeterValues, maxHour, maxHourAggregate, meteringPointV2
```

**`ElviaApi(token)`** methods used:
- `.get_meters()` → `Meter` (list of metering point IDs)
- `.get_max_hours()` → result with `.data: MaxHours`
- `.get_meter_values(start_time, end_time)` → result with `.data: MeterValues`

**`Elvia()`** utility methods:
- `.extract_max_hours(meter_id, mtrpoints)` → `meteringPointV2 | None`
- `.extract_max_hours_current(mtrpoint)` → `maxHourAggregate`
- `.get_grid_level(value)` → `int` (0–5)
- `.get_cost_period_now(now)` → `CostTimeSpan | None`
- `.get_cost_periods()` → `dict` with keys `"day"`, `"night"`, `"weekend"`

If `pyElvia` is updated and its API changes, all usages in `sensor.py` and `config_flow.py` must be updated accordingly.

## Configuration Flow

The `ConfigFlow` (`config_flow.py`) implements a single `async_step_user` step:

1. Presents `STEP_USER_DATA_SCHEMA` with fields: `TOKEN` (required), `INCLUDE_PRODUCTION_TO_GRID`, `COST_PERIOD`, `MAX_HOURS`, `METER_READING`
2. Calls `validate_input()` which hits `ElviaApi.get_meters()` and checks HTTP status codes
3. On success, creates a config entry with the raw user data dict

The stored config entry `data` dict is accessed in `__init__.py:async_setup_entry` using the same constant keys from `const.py`.

## Adding New Sensors

1. Define the sensor class in `sensor.py`, extending `ElviaMeterSensor` (coordinator-based, per-meter) or `ElviaValueSensor` (standalone)
2. Implement `_handle_coordinator_update` (for coordinator sensors) or `async_update` (for standalone)
3. Set `_attr_native_unit_of_measurement`, `_attr_state_class`, optionally `_attr_device_class`
4. Instantiate and append to `entities` in `async_setup_entry`
5. If the sensor should be user-configurable, add a boolean constant in `const.py`, add the field to `STEP_USER_DATA_SCHEMA` in `config_flow.py`, store it in `hass.data` in `__init__.py`, and add labels/descriptions in `strings.json` and both translation files

## Known Issues / Technical Debt

- `entity_exists()` in `sensor.py:44` contains a `print()` statement that should use `_LOGGER.debug` instead
- Some commented-out entity registry deduplication code remains in `async_setup_entry` (lines 66–104)
- `validate_input` in `config_flow.py:68` raises a bare `Exception` for unexpected status codes; should use `CannotConnect`
- No automated tests exist; there is no test directory or test runner configuration
- No CI/CD pipeline (no `.github/workflows/`)
- The `INCLUDE_PRODUCTION_TO_GRID` config option is collected in the config flow but never used in `__init__.py` or `sensor.py`

## Development Setup

This is a HACS-compatible custom component. To develop locally:

1. Install Home Assistant Core in a development environment
2. Symlink or copy `custom_components/elvia/` into your HA config's `custom_components/` directory
3. Install the pyElvia dependency: `pip install "pyElvia>=0.0.9"`
4. Obtain an Elvia API access token from [Elvia's developer portal](https://developer.elvia.no/)
5. Add the integration through the Home Assistant UI (Settings → Integrations → Add Integration → Elvia)

There is no `Makefile`, linting config, or test runner. Code style follows standard Home Assistant conventions (implicit PEP 8 + type hints).
