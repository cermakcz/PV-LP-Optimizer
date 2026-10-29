# EV Export Set-Point Correction Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Stop the home battery from draining into an EV while the planner defends a negative (export) grid set-point. The fix shrinks the written export set-point by however much the EV draws above what the LP planned.

**Architecture:** One pure, module-level function in `planner.py`, `ev_corrected_setpoint_w(setpoint_w, ev_measured_w, planned_ev_kw)`, holds the whole rule: export only, excess over plan, saturate at 0. `Planner.step()` calls it on the slot-0 set-point. The call sits after `setpoint_w` is read from the plan and before the existing `setpoint_tolerance_w` dead-band check. The plan series (`_attach_physical_soc`) is left untouched, so it keeps showing pure LP intent. Only the value written to the inverter is corrected.

**Tech Stack:** Python 3.11+, plain dataclasses, PuLP (via `optimizer.solve`), pytest. Home Assistant only at the edges. Nothing in this plan touches HA code.

**Spec:** `docs/superpowers/specs/2026-09-17-ev-export-setpoint-correction-design.md`

---

## Background an engineer needs before starting

**What the set-point does.** The planner writes `number.set_value` on a Victron Multiplus grid set-point. That number commands the **grid meter**, not the battery. Positive means import and negative means export. The inverter holds the meter at that value whatever happens on the AC side, so the battery is the only free variable left. `0` is *passive*: the inverter runs its own self-consumption logic. See PRD §8.1 and the table in README *Active vs passive control*.

**What is broken.** The LP sizes `p_sell` against `load_kw[0]`. That value comes from a median load forecaster built to ignore EV spikes (PRD §4.2), so the LP cannot see an unplanned EV draw. Example with force-PV-export on: PV 6 kW, house 1 kW, LP plans to sell 5 kW, set-point `-5000`. Plug in a 4 kW car and the inverter still exports 5 kW, so the battery discharges 4 kW to cover it. Force-discharge slots fail the same way.

**The fix, in one line:** for a negative set-point only, `setpoint = min(0, setpoint + max(0, ev_measured_w − p_ev_chg_kw[0]·1000))`.

**Why each piece of the rule exists. Do not "simplify" any of them away:**
- *Excess over plan.* When the user sets an EV target and a deadline, the LP already models EV charging (`p_ev_chg_kw`), so `p_sell` already accounts for it. Subtracting the full measured draw would count the planned part twice.
- *Export only (`setpoint_w < 0`).* A `0` set-point must stay `0`. Otherwise passive turns into a forced import of the EV's power. A positive set-point must stay untouched. Adding the EV on top of a planned import could blow the main fuse (spec §2.1).
- *Saturate at 0.* When the car draws more than the whole export target, hand control back to the inverter (passive). Never cross into a forced import.

**Codebase conventions to follow:**
- `planner.py` owns state, the clock, and HA reads/writes through `self.reader` / `self.caller`. Pure helpers live at module level, e.g. `ev_replan_trigger_entities`, `naive_utc_to_iso`, `_attach_physical_soc`.
- `self._read_charging_power_w(entity_id)` already exists (`planner.py:1068`). It returns watts, converts when the entity's `unit_of_measurement` is `kW`, and returns `0.0` for a missing, unavailable or unparseable state. Reuse it. Do not write a new reader.
- `tests/test_planner.py` drives the real LP through `Planner(cfg, FakeReader(states), FakeCaller()).step(NOW)` and asserts on `cycle.applied_setpoint_w`. Mid-function `from ... import EVConfig` imports are an established convention in that file's EV tests.
- Run tests with `.venv/bin/python -m pytest`.
- Commit style: Conventional Commits with an `ev` scope (`feat(ev): ...`, `docs(ev): ...`). End every commit message with `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.

**Numbers the real LP produces for the end-to-end fixtures in Task 2.** These were checked against the solver before this plan was written, so you can rely on them:

| Scenario | slot 0 `p_sell_kw` | slot 0 `p_ev_chg_kw` | slot 0 `setpoint_w` |
|---|---|---|---|
| Force-export on, PV 5 kW all hours, load 1 kW, EV config, no target | 4.0 | 0.0 | −4000 |
| Same, plus a 2 kWh EV target with a deadline 2 h after `NOW` | 2.0 | 2.0 | −2000 |
| Force-discharge fixture (`load_w=500`, slot-0 buy 5.0 / sell 1.0), EV config, no target | 3.5 | 0.0 | −3500 |

---

## File Structure

| File | Responsibility | Change |
|---|---|---|
| `custom_components/pv_optimizer/planner.py` | State, clock, HA reads/writes; module-level pure helpers | **Modify**: add `ev_corrected_setpoint_w`, call it from `Planner.step()` |
| `tests/test_planner.py` | Planner tests | **Modify**: pure-rule tests and end-to-end wiring tests |
| `PRD.md` | Product spec | **Modify**: new §8.7, correct the `setpoint_w` note in §10 |
| `README.md` | User docs | **Modify**: note under *Active vs passive control*, correct the *Diagnostic sensors* `setpoint_w` paragraph |

No new files and no config knobs (spec §4).

**One deviation from the spec, on purpose:** spec §9 lists ten end-to-end tests. Most of them need exact LP outputs, such as `-5000` with `p_ev_chg_kw = 3.0`, that are hard to make a real solve produce. So the arithmetic cases (spec §9 cases 1–6) are tested against the pure function in Task 1. Task 2 then proves the wiring end to end against real solves: the excess-over-plan path, one-sidedness, passive, saturation, force-discharge, no EV, unavailable sensor, and dead-band. Every spec §9 case is covered and all tests still live in `tests/test_planner.py`, as the spec requires.

---

## Task 1: `ev_corrected_setpoint_w` pure rule

**Files:**
- Modify: `custom_components/pv_optimizer/planner.py` (new module-level function, placed directly above `def _attach_physical_soc`)
- Test: `tests/test_planner.py` (top-level import block, plus a new section appended at the end of the file)

- [ ] **Step 1: Add the import**

In `tests/test_planner.py`, extend the existing top-level import block (currently lines 15–20):

```python
from custom_components.pv_optimizer.planner import (
    Planner,
    PlannerConfig,
    StateView,
    ev_corrected_setpoint_w,
    naive_utc_to_iso,
)
```

- [ ] **Step 2: Write the failing tests**

Append to the end of `tests/test_planner.py`:

```python
# ---------------------------------------------------------------------------
# EV export set-point correction (PRD §8.7). The grid set-point commands the
# meter, so an EV draw the LP did not plan for is otherwise covered by the
# battery. The pure rule is tested here; wiring tests follow below.
# ---------------------------------------------------------------------------


def test_ev_correction_shrinks_export_by_unplanned_draw() -> None:
    assert ev_corrected_setpoint_w(-5000.0, 4000.0, 0.0) == pytest.approx(-1000.0)


def test_ev_correction_subtracts_only_excess_over_plan() -> None:
    # The LP already sized p_sell around 3 kW of planned EV charging;
    # subtracting the full 4 kW would double-count it.
    assert ev_corrected_setpoint_w(-5000.0, 4000.0, 3.0) == pytest.approx(-4000.0)


def test_ev_correction_is_one_sided() -> None:
    # EV under plan: the spare PV charges the battery. Benign; never
    # speculate the export upward.
    assert ev_corrected_setpoint_w(-5000.0, 2000.0, 3.0) == pytest.approx(-5000.0)


def test_ev_correction_leaves_passive_setpoint_passive() -> None:
    # The trap a `!= 0` gate would fall into: 0 -> +4000 would force a 4 kW
    # import and break the hand-off to the inverter.
    assert ev_corrected_setpoint_w(0.0, 4000.0, 0.0) == 0.0


def test_ev_correction_leaves_import_setpoint_untouched() -> None:
    # Breaker safety: grid draw stays at the planned import, the battery
    # absorbs the EV. Correcting would draw p_buy + EV from the grid.
    assert ev_corrected_setpoint_w(3000.0, 4000.0, 0.0) == pytest.approx(3000.0)


def test_ev_correction_saturates_at_zero_never_imports() -> None:
    sp = ev_corrected_setpoint_w(-2000.0, 6000.0, 0.0)
    assert sp == 0.0
    assert sp <= 0.0


def test_ev_correction_ignores_negative_meter_reading() -> None:
    # Some meters report a few W negative while idle; that is not EV draw.
    assert ev_corrected_setpoint_w(-5000.0, -30.0, 0.0) == pytest.approx(-5000.0)
```

- [ ] **Step 3: Run tests to verify they fail**

Run: `.venv/bin/python -m pytest tests/test_planner.py -q`
Expected: collection ERROR, `ImportError: cannot import name 'ev_corrected_setpoint_w'`.

- [ ] **Step 4: Write the implementation**

In `custom_components/pv_optimizer/planner.py`, insert directly above `def _attach_physical_soc(`:

```python
def ev_corrected_setpoint_w(setpoint_w: float, ev_measured_w: float,
                            planned_ev_kw: float) -> float:
    """Shrink an export set-point by the EV draw the LP did not plan for.

    The set-point commands the grid meter, so the battery covers any load
    the LP didn't see. Slot-0 load comes from a median forecaster that
    rejects EV spikes (PRD §4.2), so an unplanned EV draw is exactly such a
    load. See PRD §8.7.

    - Export only: ``0`` must stay passive, and correcting an import would
      add the EV on top of the planned grid draw (breaker risk).
    - Excess over ``planned_ev_kw``: the LP already sized ``p_sell`` around
      planned EV charging.
    - One-sided: an EV under plan leaves the set-point alone.
    - Saturates at ``0`` (passive) rather than crossing into import.
    """
    if setpoint_w >= 0.0:
        return setpoint_w
    ev_excess_w = max(0.0, ev_measured_w - planned_ev_kw * 1000.0)
    return min(0.0, setpoint_w + ev_excess_w)
```

- [ ] **Step 5: Run tests to verify they pass**

Run: `.venv/bin/python -m pytest tests/test_planner.py -q -k ev_correction`
Expected: 7 passed.

Run: `.venv/bin/python -m pytest -q`
Expected: all pass (nothing calls the function yet).

- [ ] **Step 6: Commit**

```bash
git add custom_components/pv_optimizer/planner.py tests/test_planner.py
git commit -m "$(cat <<'MSG'
feat(ev): add the export set-point EV correction rule

Pure helper: shrink a negative set-point by the EV draw in excess of
the LP's plan, saturating at 0. Positive and passive set-points pass
through untouched -- the import side's uncorrected behaviour is the
breaker-safe one.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
MSG
)"
```

---

## Task 2: Wire the correction into `Planner.step()`

**Files:**
- Modify: `custom_components/pv_optimizer/planner.py` (`Planner.step`, the block that reads `first.setpoint_w`, currently lines 312–320)
- Test: `tests/test_planner.py` (append after the Task 1 tests)

- [ ] **Step 1: Write the failing tests**

Append to `tests/test_planner.py`:

```python
def _export_ev_cfg():
    from custom_components.pv_optimizer.planner import EVConfig
    from custom_components.pv_optimizer.models import EVParams
    return EVConfig(
        params=EVParams(
            max_charging_power_kw=7.2, max_charging_current_a=32.0,
            min_charging_current_a=6.0, car_battery_kwh=60.0),
        charger_state_entity="sensor.ev_state",
        charging_power_entity="sensor.ev_power",
        max_current_entity="number.ev_max_current",
        mode_entity="select.pv_optimizer_ev_mode",
        target_kwh_entity="number.pv_optimizer_ev_target_kwh",
        deadline_entity="datetime.pv_optimizer_ev_deadline",
    )


def _add_ev_states(states: dict[str, StateView], *, ev_power: str,
                   target_kwh: str = "0", deadline: str = "") -> dict[str, StateView]:
    states["sensor.ev_state"] = StateView(state="Charging")
    states["sensor.ev_power"] = StateView(state=ev_power)
    states["number.ev_max_current"] = StateView(state="16")
    states["select.pv_optimizer_ev_mode"] = StateView(state="auto")
    states["number.pv_optimizer_ev_target_kwh"] = StateView(state=target_kwh)
    states["datetime.pv_optimizer_ev_deadline"] = StateView(state=deadline)
    return states


def _force_export_states(*, ev_power: str, target_kwh: str = "0",
                         deadline: str = "") -> dict[str, StateView]:
    # PV 5 kW every hour vs 1 kW load, toggle on -> LP sells 4 kW with the
    # battery idle -> set-point -4000 (see the plan's fixture table).
    pv_forecast = {(NOW + timedelta(hours=h)).strftime("%Y-%m-%dT%H:00:00"): 5000.0
                   for h in range(4)}
    states = _states(pv_forecast=pv_forecast)
    states["input_boolean.force_export"] = StateView(state="on", attributes={})
    return _add_ev_states(states, ev_power=ev_power,
                          target_kwh=target_kwh, deadline=deadline)


def _force_export_cfg(**overrides) -> PlannerConfig:
    return _config(force_pv_export_entity="input_boolean.force_export",
                   ev=_export_ev_cfg(), **overrides)


def _grid_setpoint_writes(caller: FakeCaller) -> list[float]:
    return [c[2]["value"] for c in caller.calls
            if c[2].get("entity_id") == "number.grid_setpoint"]


def test_step_corrects_export_setpoint_by_unplanned_ev_draw() -> None:
    caller = FakeCaller()
    cycle = Planner(_force_export_cfg(), FakeReader(_force_export_states(ev_power="3000")),
                    caller).step(NOW)

    first = cycle.result.slots[0]
    assert first.p_ev_chg_kw == pytest.approx(0.0, abs=1e-3)   # no target -> LP knew nothing
    assert cycle.applied_setpoint_w == pytest.approx(-1000.0, abs=1e-3)
    assert _grid_setpoint_writes(caller) == [pytest.approx(-1000.0, abs=1e-3)]


def test_step_keeps_plan_series_as_lp_intent() -> None:
    # Spec §2.2: only the written value is corrected. The plan attribute
    # stays pure LP intent so the chart series isn't smeared by a live read.
    cycle = Planner(_force_export_cfg(), FakeReader(_force_export_states(ev_power="3000")),
                    FakeCaller()).step(NOW)
    assert cycle.result.slots[0].setpoint_w == pytest.approx(-4000.0, abs=1e-3)
    assert cycle.applied_setpoint_w == pytest.approx(-1000.0, abs=1e-3)


def test_step_reads_ev_power_in_kw() -> None:
    states = _force_export_states(ev_power="3")
    states["sensor.ev_power"] = StateView(state="3",
                                          attributes={"unit_of_measurement": "kW"})
    cycle = Planner(_force_export_cfg(), FakeReader(states), FakeCaller()).step(NOW)
    assert cycle.applied_setpoint_w == pytest.approx(-1000.0, abs=1e-3)


def test_step_subtracts_only_ev_draw_above_lp_plan() -> None:
    # 2 kWh target due in 2 h -> LP plans 2 kW of EV in slot 0 and sells
    # 2 kW (set-point -2000). The car draws 3 kW: only the 1 kW excess
    # is unplanned.
    deadline = (NOW + timedelta(hours=2)).isoformat() + "+00:00"
    states = _force_export_states(ev_power="3000", target_kwh="2", deadline=deadline)
    cycle = Planner(_force_export_cfg(), FakeReader(states), FakeCaller()).step(NOW)

    first = cycle.result.slots[0]
    assert first.p_ev_chg_kw == pytest.approx(2.0, abs=1e-3)
    assert first.setpoint_w == pytest.approx(-2000.0, abs=1e-3)
    assert cycle.applied_setpoint_w == pytest.approx(-1000.0, abs=1e-3)


def test_step_leaves_export_alone_when_ev_draws_under_plan() -> None:
    deadline = (NOW + timedelta(hours=2)).isoformat() + "+00:00"
    states = _force_export_states(ev_power="1500", target_kwh="2", deadline=deadline)
    cycle = Planner(_force_export_cfg(), FakeReader(states), FakeCaller()).step(NOW)

    assert cycle.result.slots[0].p_ev_chg_kw == pytest.approx(2.0, abs=1e-3)
    assert cycle.applied_setpoint_w == pytest.approx(-2000.0, abs=1e-3)


def test_step_saturates_to_passive_and_keeps_feedin_on() -> None:
    # EV eats more than the 4 kW export target -> set-point 0 (passive).
    # Feed-in follows the LP's p_sell, not the corrected set-point, so it
    # stays on and passive mode can still spill genuine surplus.
    cycle = Planner(_force_export_cfg(), FakeReader(_force_export_states(ev_power="6000")),
                    FakeCaller()).step(NOW)
    assert cycle.applied_setpoint_w == 0.0
    assert cycle.applied_feedin is True


def test_step_passive_setpoint_stays_passive_with_ev_drawing() -> None:
    # Same surplus, toggle off -> passive slot (set-point 0). A drawing EV
    # must not turn it into a forced import.
    pv_forecast = {(NOW + timedelta(hours=h)).strftime("%Y-%m-%dT%H:00:00"): 5000.0
                   for h in range(4)}
    states = _add_ev_states(_states(pv_forecast=pv_forecast), ev_power="4000")
    cycle = Planner(_config(ev=_export_ev_cfg()), FakeReader(states),
                    FakeCaller()).step(NOW)
    assert cycle.result.slots[0].setpoint_w == pytest.approx(0.0, abs=1e-3)
    assert cycle.applied_setpoint_w == pytest.approx(0.0, abs=1e-3)


def test_step_leaves_import_setpoint_untouched_with_ev_drawing() -> None:
    # Default fixture: no PV, 1 kW load -> force-hold-import +1000.
    states = _add_ev_states(_states(), ev_power="4000")
    cycle = Planner(_config(ev=_export_ev_cfg()), FakeReader(states),
                    FakeCaller()).step(NOW)
    assert cycle.applied_setpoint_w == pytest.approx(1000.0, abs=1e-3)


def test_step_corrects_force_discharge_like_force_export() -> None:
    # The correction keys off the set-point sign alone, not on which §8.1
    # branch produced it. Force-discharge fixture -> -3500; EV 1 kW -> -2500.
    states = _states(
        load_w=500.0,
        buy=_hourly(value_at_noon=5.0, value_elsewhere=0.01),
        sell=_hourly(value_at_noon=1.0, value_elsewhere=0.0),
    )
    _add_ev_states(states, ev_power="1000")
    cycle = Planner(_config(ev=_export_ev_cfg()), FakeReader(states),
                    FakeCaller()).step(NOW)

    first = cycle.result.slots[0]
    assert first.p_dis_kw > 1e-3 and first.p_sell_kw > 1e-3
    assert first.setpoint_w == pytest.approx(-3500.0, abs=1e-3)
    assert cycle.applied_setpoint_w == pytest.approx(-2500.0, abs=1e-3)


def test_step_without_ev_config_is_uncorrected() -> None:
    # cfg.ev is None: the EV power sensor isn't read at all, even if present.
    states = _force_export_states(ev_power="3000")
    cfg = _config(force_pv_export_entity="input_boolean.force_export")
    cycle = Planner(cfg, FakeReader(states), FakeCaller()).step(NOW)
    assert cycle.applied_setpoint_w == pytest.approx(-4000.0, abs=1e-3)


def test_step_unavailable_ev_power_leaves_setpoint_uncorrected() -> None:
    states = _force_export_states(ev_power="unavailable")
    cycle = Planner(_force_export_cfg(), FakeReader(states), FakeCaller()).step(NOW)
    assert cycle.applied_setpoint_w == pytest.approx(-4000.0, abs=1e-3)


def test_step_dead_band_applies_to_corrected_setpoint() -> None:
    states = _force_export_states(ev_power="0")
    caller = FakeCaller()
    planner = Planner(_force_export_cfg(setpoint_tolerance_w=200.0),
                      FakeReader(states), caller)

    planner.step(NOW)
    assert _grid_setpoint_writes(caller) == [pytest.approx(-4000.0, abs=1e-3)]

    # A ramping EV moves the corrected value by 100 W < 200 W: no rewrite.
    states["sensor.ev_power"] = StateView(state="100")
    cycle = planner.step(NOW + timedelta(minutes=5))
    assert len(_grid_setpoint_writes(caller)) == 1
    assert cycle.applied_setpoint_w == pytest.approx(-4000.0, abs=1e-3)

    # A real step past the band is written.
    states["sensor.ev_power"] = StateView(state="3000")
    cycle = planner.step(NOW + timedelta(minutes=10))
    assert _grid_setpoint_writes(caller)[-1] == pytest.approx(-1000.0, abs=1e-3)
    assert cycle.applied_setpoint_w == pytest.approx(-1000.0, abs=1e-3)
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `.venv/bin/python -m pytest tests/test_planner.py -q -k "test_step_"`
Expected: FAIL on the tests that expect a corrected value. For example `test_step_corrects_export_setpoint_by_unplanned_ev_draw` gets `-4000.0` where it expects `-1000.0`, and the same for `..._plan_series_as_lp_intent`, `..._in_kw`, `..._above_lp_plan`, `..._saturates_to_passive...`, `..._force_discharge...`, and the third step of `..._dead_band...`. The guard tests (`..._under_plan`, `..._passive...`, `..._import...`, `..._without_ev_config...`, `..._unavailable...`) pass already. That is expected: they pin behaviour that must *not* change.

- [ ] **Step 3: Write the implementation**

In `custom_components/pv_optimizer/planner.py`, `Planner.step()`, replace:

```python
        first = result.slots[0]
        setpoint_w = first.setpoint_w if first.setpoint_w is not None else 0.0
        feedin = first.p_sell_kw > _FORCE_EPS
```

with:

```python
        first = result.slots[0]
        setpoint_w = first.setpoint_w if first.setpoint_w is not None else 0.0
        # PRD §8.7: an export target was sized against a load forecast that
        # can't see an unplanned EV draw, and the inverter would discharge
        # the battery to defend it. Corrected here, not in
        # ``_attach_physical_soc``, so the plan series stays LP intent. Own
        # read because ``_apply_ev`` runs after the set-point write.
        if self.config.ev is not None:
            setpoint_w = ev_corrected_setpoint_w(
                setpoint_w,
                self._read_charging_power_w(self.config.ev.charging_power_entity),
                first.p_ev_chg_kw,
            )
        feedin = first.p_sell_kw > _FORCE_EPS
```

Leave the dead-band block that follows exactly as it is. It must run on the corrected value. Do not touch `_apply_ev` either.

- [ ] **Step 4: Run tests to verify they pass**

Run: `.venv/bin/python -m pytest tests/test_planner.py -q -k "test_step_ or ev_correction"`
Expected: all pass.

Run: `.venv/bin/python -m pytest -q`
Expected: all pass. If an older EV test now fails, check whether its fixture combines a negative set-point with a non-zero `sensor.ev_power`. If it does, the old assertion encoded the bug. Report it rather than weakening the new rule.

- [ ] **Step 5: Commit**

```bash
git add custom_components/pv_optimizer/planner.py tests/test_planner.py
git commit -m "$(cat <<'MSG'
fix(ev): correct the export set-point for unplanned EV draw

The grid set-point commands the meter, and slot-0 load comes from a
median forecaster that rejects EV spikes, so an unplanned EV draw was
covered by the battery. Apply the export-only correction to the value
written in step(); the plan series keeps pure LP intent. Also stops
decide_reactive's back-add compounding under a pinned export target.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
MSG
)"
```

---

## Task 3: Documentation

**Files:**
- Modify: `PRD.md` (new §8.7 after §8.6, which ends just before `## 9. EV Charging`; the `setpoint_w` bullet under `sensor.pv_optimizer_plan` in §10)
- Modify: `README.md` (*Active vs passive control*, the *Diagnostic sensors* `setpoint_w` paragraph)

- [ ] **Step 1: Add PRD §8.7**

In `PRD.md`, insert directly before the line `## 9. EV Charging`:

```markdown
### 8.7 EV export set-point correction
The set-point commands the grid meter, so whatever load the LP didn't
plan for is covered by the battery. Slot-0 load comes from the §4.2
median forecaster, which deliberately rejects EV spikes, so an unplanned
EV draw is invisible to the export target the inverter defends: the
battery discharges to keep exporting the planned `p_sell`.

For the value written in slot 0 only, a negative set-point is corrected:

```
if setpoint < 0:
    ev_excess = max(0, ev_measured_w − p_ev_chg_kw[0] · 1000)
    setpoint  = min(0, setpoint + ev_excess)
```

- **Excess over plan.** With a target and deadline set, the LP already
  models `p_ev_chg`, so only the draw above plan is unplanned.
- **One-sided.** An EV drawing less than planned leaves the set-point
  alone; the spare PV charges the battery.
- **Saturates at 0.** A car eating the whole export target hands control
  back to the inverter (passive), never a forced import.
- **Export only.** A positive set-point is never corrected: adding the
  EV on top of a planned import could exceed the main fuse. Passive `0`
  stays `0`.

The plan series (`setpoint_w` per slot) stays pure LP intent; only the
written value is corrected. For the current slot the plan's `setpoint_w`
can therefore show a larger export than
`sensor.pv_optimizer_planned_grid_setpoint` while an EV draws above plan.
The correction runs at planner cadence, so up to one `update_seconds`
cycle of drain is accepted per plug-in. Non-EV unplanned load (oven,
heat pump) is not corrected: an hourly LP slot can't be planned off an
instantaneous reading.

**Known gap: negative-price cheap-grid collision.** At the default
`buy_price_threshold = 0`, the reactive path (§9.4) commands max EV
current whenever `price_buy <= 0`, which is exactly when the LP
force-charges the battery hardest. With no EV target, and auto-mode
history stripping EV out of the load forecast, the EV draw is invisible
to the positive set-point and the battery discharges into the car while
the plan believes it is charging. The fix is current-side and is
deliberately out of scope here.
```

- [ ] **Step 2: Correct PRD §10**

In `PRD.md`, in the `sensor.pv_optimizer_plan` bullet, replace:

```markdown
    `soc_physical_kwh`, `setpoint_w` (the §8.1 set-point the planner
    *would* write for that slot — slot 0 matches the realised
    `planned_grid_setpoint`; the rest is what the planner would write
    next if the LP plan holds, suitable as a chart series without
    re-implementing the predicates).
```

with:

```markdown
    `soc_physical_kwh`, `setpoint_w` (the §8.1 set-point the planner
    *would* write for that slot — slot 0 matches the realised
    `planned_grid_setpoint` except while the §8.7 EV correction is
    shrinking an export; the rest is what the planner would write
    next if the LP plan holds, suitable as a chart series without
    re-implementing the predicates).
```

- [ ] **Step 3: Add the README note**

In `README.md`, *Active vs passive control*, insert after the paragraph that ends `"do nothing" means (see *Force-hold-import* below).` and before `### Force-PV-export toggle`:

```markdown
**EV drawing more than planned.** A negative (export) set-point is
reduced by however much the EV draws above what the LP planned for it,
and stops at `0` (passive) rather than turning into an import. Without
this the inverter would discharge the battery into the car to keep
exporting the planned amount. Import set-points are never adjusted, so
a car can't push grid draw past the planned import (and the main fuse).
```

- [ ] **Step 4: Correct the README diagnostic-sensors paragraph**

In `README.md`, replace:

```markdown
negative = export; `0` = passive / hand control to the EMS). For the
current slot it matches `sensor.pv_optimizer_planned_grid_setpoint`; the
rest of the horizon is what the planner would write next if the LP plan
holds.
```

with:

```markdown
negative = export; `0` = passive / hand control to the EMS). For the
current slot it is the LP's intent and matches
`sensor.pv_optimizer_planned_grid_setpoint`, except while an EV draws
more than planned: then the sensor shows the smaller export actually
written (see *EV drawing more than planned*). The rest of the horizon is
what the planner would write next if the LP plan holds.
```

- [ ] **Step 5: Verify**

Run: `grep -n "8.7" PRD.md`
Expected: the new heading plus the §10 reference.

Run: `grep -n "EV drawing more than planned" README.md`
Expected: two hits, the note and the cross-reference.

Run: `.venv/bin/python -m pytest -q`
Expected: all pass (docs-only change, sanity check).

- [ ] **Step 6: Commit**

```bash
git add PRD.md README.md
git commit -m "$(cat <<'MSG'
docs(ev): document the export set-point EV correction

PRD gains §8.7 with the rule, the export-only breaker rationale and the
plan-vs-sensor divergence, plus the negative-price collision as a
recorded gap. README notes the behaviour and stops claiming the plan's
slot-0 set-point always matches the sensor.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
MSG
)"
```

---

## Task 4: Full-suite verification

- [ ] **Step 1: Run everything**

```bash
.venv/bin/python -m pytest -q
```

Expected: all tests pass, no errors.

- [ ] **Step 2: Confirm no pre-existing test was edited**

Tasks 1–3 produce three commits:

```bash
git diff HEAD~3 -- tests/test_planner.py | grep -E "^-" | grep -v "^---"
```

Expected: no output. Every test change is an addition, including the one-line import extension (it adds a line and removes none). Any removed line means an existing assertion changed. Investigate before finishing.

- [ ] **Step 3: Confirm the plan series was not touched**

```bash
git diff HEAD~3 -- custom_components/pv_optimizer/planner.py | grep -n "_attach_physical_soc\|_apply_ev"
```

Expected: at most the context line naming `_attach_physical_soc` as the insertion anchor for the new function, plus the comment in `step()`. No `+`/`-` lines inside either function's body.

---

## Self-review notes

**Spec coverage.** §2 rule → Task 1 (pure) and Task 2 (`step()` placement before the dead-band). §2.1 export only → `..._leaves_import_setpoint_untouched` in both tasks. §2.2 plan series untouched → `test_step_keeps_plan_series_as_lp_intent` plus Task 4 Step 3. §3 feed-in unchanged → `test_step_saturates_to_passive_and_keeps_feedin_on`. §3 dead-band → `test_step_dead_band_applies_to_corrected_setpoint`. §3 read ordering → own read in `step()`, `_apply_ev` untouched. §3 probe exclusivity → no code needed (by construction). §4 no knobs → none added. §5 cases 1–6 → `..._without_ev_config`, `..._unavailable_ev_power`, `..._passive...`, `..._import...`, `..._saturates...`; case 6 (meter lag) needs no code. §8 docs → Task 3. §9 tests 1–10 → Tasks 1 and 2 (deviation noted under File Structure). §1.1 reactive runaway → removed as a consequence of the correction. Not unit-tested, because the fake reader can't model grid power responding to EV draw. Mentioned in the Task 2 commit message.

**Type consistency.** `ev_corrected_setpoint_w(setpoint_w: float, ev_measured_w: float, planned_ev_kw: float) -> float` has the same argument order in the Task 1 definition, the Task 1 tests, and the Task 2 call site (`setpoint_w`, the read, `first.p_ev_chg_kw`). `SlotPlan.p_ev_chg_kw` defaults to `0.0`, so it is never `None`.
