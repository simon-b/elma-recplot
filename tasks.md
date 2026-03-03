# Code Quality Tasks

Identified areas for improvement, grouped by priority.

---

## Bugs

### 1. Object colors always `None` (`plot.py:237`)

`OBJ_COLORS` uses `ObjType` enum keys, but the `object_type` column in the DataFrame
contains plain `int` values. `OBJ_COLORS.get(1)` returns `None` because `1 != ObjType.EXIT`
for a standard Python `Enum`. As a result, all level objects (apples, exit, killers, player
starts) are drawn with `None` as their color.

**Fix:** convert the integer to `ObjType` before the lookup:

```python
# Before
pl.col("object_type").map_elements(OBJ_COLORS.get, return_dtype=str)

# After
pl.col("object_type").map_elements(lambda t: OBJ_COLORS.get(ObjType(t)), return_dtype=str)
```

---

### 2. Dead code in volt event loop (`plot.py:138-139`)

`events_to_draw` is filtered to only volt events before the loop, so the subsequent
`if event_type not in {EventType.VOLT_LEFT, EventType.VOLT_RIGHT}: continue` branch is
unreachable.

**Fix:** remove the redundant check.

---

### 3. `get_latest_replays` bypasses the cached session (`eol_tools.py:35`)

All other API functions use `sess` (CacheControl session), but `get_latest_replays` calls
bare `requests.get`, skipping caching entirely. Likely unintentional.

**Fix:** use `sess.get` consistently.

---

## Code Quality

### 4. Module-level session with hardcoded cache path (`eol_tools.py:9-13`)

The `sess` object is created at module import time with a hardcoded `.eol_cache` path
relative to the current working directory. This makes the cache location depend on where the
CLI is invoked from, and makes testing without monkeypatching module globals awkward.

**Fix:** initialise the session lazily, or accept the cache directory via a parameter or
environment variable.

---

### 5. URL formatting inconsistency (`eol_tools.py:18,27`)

Two URLs use `.format()` while the rest of the codebase uses f-strings.

```python
# Before
"https://api.elma.online/dl/level/{lev_id}".format(lev_id=lev_id)

# After
f"https://api.elma.online/dl/level/{lev_id}"
```

---

### 6. Duplicated gas-wheel trace logic (`plot.py:86-120`)

The left-wheel and right-wheel gas overlay traces are structurally identical, differing only
in column names, gas condition, colour, and trace name. Extract a small helper to remove the
duplication, e.g.:

```python
def _add_gas_wheel_trace(fig, frames, wheel_x, wheel_y, gas_col, color, name): ...
```

---

### 7. `_rec_link` defined as inner function but closes over nothing (`page_creation.py:49-50`)

```python
def _rec_link(rec):
    return f"[{rec}](recs/{rec})"
```

This function does not reference any variable from the enclosing scope. Move it to
module level, or inline it.

---

### 8. Missing type annotations

Several public functions lack parameter or return type hints:

| Function | File | Missing |
|---|---|---|
| `add_rec_to_fig(rec, fig)` | `plot.py` | both params |
| `add_lev_to_fig(lev, fig)` | `plot.py` | both params |
| `_add_circle(fig, x, y, color, ...)` | `plot.py` | all params |
| `get_latest_replays(page, num)` | `eol_tools.py` | `page` type |

---

### 9. `map_elements` missing `return_dtype` (`page_creation.py:58`)

```python
# Before — return type inferred
pl.col("rec_base").alias("Static rec").map_elements(_rec_link)

# After — explicit, consistent with all other map_elements calls in the codebase
pl.col("rec_base").alias("Static rec").map_elements(_rec_link, return_dtype=str)
```

---

## Architecture

### 10. No tests

The most significant gap. None of the binary parsing logic (`load_rec`, `load_lev`),
coordinate transformations, or visualisation helpers have any test coverage.

Suggested starting points:
- Unit tests for `load_rec` / `load_lev` using small fixture `.rec` / `.lev` files
- Tests for the `_poly_area` calculation
- Tests for the `dir_and_throttle` bitfield decoding (also flagged as needing validation
  in a TODO comment)
