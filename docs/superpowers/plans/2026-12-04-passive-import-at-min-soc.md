# Passive Import at Minimum SoC Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add an opt-in option that writes set-point `0` instead of a forced import when the LP plans pure load coverage from the grid and the battery is at minimum SoC.

**Architecture:** The force-hold-import predicate in `_attach_physical_soc` (`planner.py`) gains one condition: with the option on, a slot whose projected SoC at slot start is within 1 percentage point of `soc_min` is not forced, so it takes the existing passive branch. The option is a boolean on `PlannerConfig`, exposed in the Solver step of the config/options flow.

**Tech Stack:** Python 3.11+, PuLP + HiGHS, pytest, Home Assistant config flow (voluptuous).

**Spec:** `docs/superpowers/specs/2026-12-04-passive-import-at-min-soc-design.md`

**Branch:** `ocermak/passive_import_at_min_soc` (already created; the spec is committed there).

**Test command:** `.venv/bin/python -m pytest -q` from the repository root.

**Baseline warning:** 21 tests in `tests/test_planner.py` fail on `main` in the local venv before this work (PV-surplus scenarios; the solver returns an equal-cost alternative plan). They are not part of this work. "Pass" in this plan means: the new tests pass and the set of failing tests is the same as the baseline.

**Deviation from the spec:** the spec says the config field description states the precondition. The integration has no `strings.json` / translations, so config fields show their raw keys and have no description. The precondition is documented in a code comment in `config_flow.py` and in the README instead.

---

## File map

| File | Change |
|---|---|
| `custom_components/pv_optimizer/planner.py` | Margin constant, `PlannerConfig.passive_import_at_min_soc`, new keyword on `_attach_physical_soc`, pass-through in `Planner.step` |
| `tests/test_planner.py` | Five new tests after the existing force-hold-import tests |
| `custom_components/pv_optimizer/const.py` | `CONF_PASSIVE_IMPORT_AT_MIN_SOC`, `DEFAULT_PASSIVE_IMPORT_AT_MIN_SOC` |
| `custom_components/pv_optimizer/config_flow.py` | Boolean field in `_SOLVER_SCHEMA` |
| `custom_components/pv_optimizer/__init__.py` | Pass the option into `PlannerConfig` |
| `PRD.md`, `README.md` | Document the option; correct the "same as set-point 0" claim |

---

### Task 0: Record the test baseline

- [ ] **Step 1: Save the list of currently failing tests**

```bash
.venv/bin/python -m pytest -q 2>&1 | grep '^FAILED' | sed 's/ - .*//' | sort > /tmp/pvlp_baseline_failures.txt
wc -l /tmp/pvlp_baseline_failures.txt
```

Expected: `21 /tmp/pvlp_baseline_failures.txt`

---

### Task 1: Planner rule

**Files:**
- Modify: `custom_components/pv_optimizer/planner.py`
- Test: `tests/test_planner.py`

- [ ] **Step 1: Write the tests**

Insert in `tests/test_planner.py` directly after `test_force_hold_import_dormant_when_lp_discharges_battery` (it ends with `assert cycle.applied_setpoint_w == pytest.approx(0.0, abs=1e-3)`), before `test_planner_config_ev_optional_when_unset`:

```python
# ---------------------------------------------------------------------------
# Passive import at minimum SoC (opt-in exception to force-hold-import).
# At the floor the battery cannot discharge, so a forced import target only
# adds forecast error: when the real load is below the forecast the inverter
# charges the battery from the grid to defend the target. With the option on,
# such a slot is passive (set-point 0) and the inverter imports what the load
# needs. Fixture battery: 10 kWh, soc_min 1.0 kWh (10 %), margin 1 pp = 0.1 kWh.
# ---------------------------------------------------------------------------


def _hold_config(**overrides) -> PlannerConfig:
    # Non-zero cycle cost makes "battery idle" strictly cheaper than an
    # equal-energy round-trip, so the LP plan is unique.
    cfg = _config(**overrides)
    return replace(cfg, battery=replace(cfg.battery, cycle_cost_per_kwh=0.05))


def test_hold_import_at_min_soc_still_forced_when_option_off() -> None:
    states = _states(soc_pct=10.0, load_w=1500.0)
    cycle = Planner(_hold_config(), FakeReader(states), FakeCaller()).step(NOW)

    assert cycle.applied_setpoint_w == pytest.approx(1500.0, abs=1e-3)


def test_passive_import_at_min_soc_writes_zero_setpoint() -> None:
    states = _states(soc_pct=10.0, load_w=1500.0)
    cfg = _hold_config(passive_import_at_min_soc=True)
    cycle = Planner(cfg, FakeReader(states), FakeCaller()).step(NOW)

    # The LP plan is unchanged: buy for the load, battery idle.
    first = cycle.result.slots[0]
    assert first.p_buy_kw == pytest.approx(1.5, abs=1e-3)
    assert first.p_chg_kw == pytest.approx(0.0, abs=1e-3)
    assert first.p_dis_kw == pytest.approx(0.0, abs=1e-3)
    # Only the set-point translation differs, for the whole horizon.
    assert cycle.applied_setpoint_w == pytest.approx(0.0, abs=1e-3)
    assert cycle.applied_feedin is False
    for s in cycle.result.slots:
        assert s.setpoint_w == pytest.approx(0.0, abs=1e-3)
        assert s.soc_physical_kwh == pytest.approx(1.0, abs=1e-3)


def test_passive_import_within_margin_drains_to_min_soc() -> None:
    # 11 % is one sensor step above soc_min and exactly on the margin.
    states = _states(soc_pct=11.0, load_w=1500.0)
    cfg = _hold_config(passive_import_at_min_soc=True)
    cycle = Planner(cfg, FakeReader(states), FakeCaller()).step(NOW)

    slots = cycle.result.slots
    assert cycle.applied_setpoint_w == pytest.approx(0.0, abs=1e-3)
    assert slots[0].soc_physical_kwh == pytest.approx(1.1, abs=1e-3)
    # Passive slot: the inverter spends the margin on the load first.
    assert slots[1].soc_physical_kwh == pytest.approx(1.0, abs=1e-3)


def test_passive_import_option_keeps_hold_above_margin() -> None:
    # 12 % is above the margin: the LP holds that energy on purpose, so the
    # forced import must stay.
    states = _states(soc_pct=12.0, load_w=1500.0)
    cfg = _hold_config(passive_import_at_min_soc=True)
    cycle = Planner(cfg, FakeReader(states), FakeCaller()).step(NOW)

    slots = cycle.result.slots
    assert cycle.applied_setpoint_w == pytest.approx(1500.0, abs=1e-3)
    assert slots[1].soc_physical_kwh == pytest.approx(1.2, abs=1e-3)


def test_passive_import_option_keeps_force_charge_at_min_soc() -> None:
    # Slot 0 is very cheap, the rest is very expensive: the LP buys to charge.
    # That is a deliberate grid→battery transfer, not load coverage.
    states = _states(
        soc_pct=10.0, load_w=1000.0,
        buy=_hourly(value_at_noon=0.01, value_elsewhere=5.0),
        sell=[0.0] * 24,
    )
    cfg = _hold_config(passive_import_at_min_soc=True)
    cycle = Planner(cfg, FakeReader(states), FakeCaller()).step(NOW)

    first = cycle.result.slots[0]
    assert first.p_chg_kw > 1e-3
    assert cycle.applied_setpoint_w > 1000.0
    assert cycle.applied_setpoint_w == pytest.approx(
        (first.p_buy_kw - first.p_sell_kw) * 1000.0, abs=1e-3,
    )
```

`_hourly` is defined later in the same module; that is fine because it is resolved at call time.

- [ ] **Step 2: Run the tests and confirm they fail**

```bash
.venv/bin/python -m pytest -q tests/test_planner.py -k "min_soc or passive_import" 2>&1 | grep -E "passed|failed|Error"
```

Expected: `test_hold_import_at_min_soc_still_forced_when_option_off` passes (it guards existing behaviour). The other four fail with `TypeError: PlannerConfig.__init__() got an unexpected keyword argument 'passive_import_at_min_soc'`.

- [ ] **Step 3: Add the margin constant**

In `custom_components/pv_optimizer/planner.py`, directly after the line `_FORCE_EPS = 1e-3`:

```python

# Margin above ``soc_min``, as a fraction of capacity, within which the
# battery counts as "at minimum" for ``passive_import_at_min_soc``. One
# percentage point covers integer-% SoC sensors and the small rise left by
# an earlier over-import or a little PV. Not configurable on purpose.
_MIN_SOC_MARGIN_FRAC = 0.01
```

- [ ] **Step 4: Add the config field**

In `PlannerConfig`, directly after the line `min_sell_price_per_kwh: float = 0.0`:

```python
    # Opt-in exception to force-hold-import (PRD §8.6). When on, a slot in
    # which the LP covers the load from the grid with the battery idle is
    # left passive (set-point 0) if the SoC at slot start is within
    # ``_MIN_SOC_MARGIN_FRAC`` of ``soc_min``. Enable only if the inverter
    # itself stops discharging at the configured ``soc_min``.
    passive_import_at_min_soc: bool = False
```

- [ ] **Step 5: Pass the option from `Planner.step`**

Replace:

```python
        result = replace(result,
                         slots=_attach_physical_soc(
                             inputs, result.slots, _FORCE_EPS,
                             force_pv_export_enabled=force_pv_export_enabled))
```

with:

```python
        result = replace(result,
                         slots=_attach_physical_soc(
                             inputs, result.slots, _FORCE_EPS,
                             force_pv_export_enabled=force_pv_export_enabled,
                             passive_import_at_min_soc=(
                                 self.config.passive_import_at_min_soc)))
```

- [ ] **Step 6: Implement the rule in `_attach_physical_soc`**

Change the signature from:

```python
def _attach_physical_soc(inputs: OptimizerInputs,
                         plan_slots: list[SlotPlan],
                         eps: float,
                         *,
                         force_pv_export_enabled: bool = False) -> list[SlotPlan]:
```

to:

```python
def _attach_physical_soc(inputs: OptimizerInputs,
                         plan_slots: list[SlotPlan],
                         eps: float,
                         *,
                         force_pv_export_enabled: bool = False,
                         passive_import_at_min_soc: bool = False) -> list[SlotPlan]:
```

In the docstring, replace the last two sentences of the Force-hold-import bullet:

```
      setpoint to the planned import. When the predicate doesn't fire
      (e.g. battery already at the hard floor) the forced positive
      setpoint produces the same physical behaviour as setpoint 0.
```

with:

```
      setpoint to the planned import. The import target is the *forecast*
      net load, so at the floor it only adds forecast error: a real load
      below the forecast makes the inverter charge the battery from the
      grid. ``passive_import_at_min_soc`` (opt-in) therefore leaves such
      a slot passive when the SoC at slot start is within
      ``_MIN_SOC_MARGIN_FRAC`` of ``soc_min``.
```

In the body, replace:

```python
    bat = inputs.battery
    soc = inputs.initial_soc_kwh
    out: list[SlotPlan] = []
```

with:

```python
    bat = inputs.battery
    soc = inputs.initial_soc_kwh
    # Highest SoC that still counts as "at minimum". The 1e-9 absorbs
    # float noise so a reading exactly on the margin (e.g. 11 % with
    # soc_min 10 %) is inside it.
    at_min_ceiling_kwh = (bat.soc_min_kwh
                          + _MIN_SOC_MARGIN_FRAC * bat.capacity_kwh + 1e-9)
    out: list[SlotPlan] = []
```

and replace:

```python
        force_hold_import = (sp.p_buy_kw > eps
                             and sp.p_chg_kw < eps
                             and sp.p_dis_kw < eps)
```

with:

```python
        hold_suppressed = (passive_import_at_min_soc
                           and soc <= at_min_ceiling_kwh)
        force_hold_import = (sp.p_buy_kw > eps
                             and sp.p_chg_kw < eps
                             and sp.p_dis_kw < eps
                             and not hold_suppressed)
```

No other change is needed: a suppressed slot is not `active`, so it gets `setpoint_w = 0` and the existing passive-deficit projection drains it to `soc_min`.

- [ ] **Step 7: Run the new tests**

```bash
.venv/bin/python -m pytest -q tests/test_planner.py -k "min_soc or passive_import" 2>&1 | grep -E "passed|failed"
```

Expected: `5 passed` (plus a deselected count).

- [ ] **Step 8: Run the full suite and compare with the baseline**

```bash
.venv/bin/python -m pytest -q 2>&1 | grep '^FAILED' | sed 's/ - .*//' | sort | diff - /tmp/pvlp_baseline_failures.txt && echo SAME_AS_BASELINE
```

Expected: `SAME_AS_BASELINE` and no diff output.

- [ ] **Step 9: Commit**

```bash
git add custom_components/pv_optimizer/planner.py tests/test_planner.py
git commit -m "feat(planner): add opt-in passive import at minimum SoC

Co-Authored-By: Claude Fable 5.2 <noreply@anthropic.com>"
```

---

### Task 2: Configuration wiring

**Files:**
- Modify: `custom_components/pv_optimizer/const.py`
- Modify: `custom_components/pv_optimizer/config_flow.py`
- Modify: `custom_components/pv_optimizer/__init__.py`

These modules import `homeassistant` and have no unit tests in this repository (see the `config_flow.py` module docstring). Verification is a compile check plus the full suite.

- [ ] **Step 1: Add the constants**

In `const.py`, directly after `CONF_MIN_SELL_PRICE = "min_sell_price_per_kwh"`:

```python
# Opt-in: leave a load-covering import slot passive (set-point 0) when the
# battery is at minimum SoC, instead of forcing the forecast import. See
# PRD §8.6.
CONF_PASSIVE_IMPORT_AT_MIN_SOC = "passive_import_at_min_soc"
```

Directly after the `DEFAULT_MIN_SELL_PRICE = 0.0 ...` line:

```python
DEFAULT_PASSIVE_IMPORT_AT_MIN_SOC = False
```

- [ ] **Step 2: Add the config-flow field**

In `config_flow.py`, inside `_SOLVER_SCHEMA`, directly after the `vol.Required(C.CONF_MIN_SELL_PRICE, ...)` line and before the closing `})`:

```python
    # Opt-in exception to force-hold-import: at minimum SoC, write
    # set-point 0 instead of the forecast import. Only safe when the
    # inverter itself stops discharging at the configured SoC min.
    vol.Required(C.CONF_PASSIVE_IMPORT_AT_MIN_SOC,
                 default=C.DEFAULT_PASSIVE_IMPORT_AT_MIN_SOC): BooleanSelector(),
```

`BooleanSelector` is already imported. `_OPTIONS_SCHEMA` extends `_SOLVER_SCHEMA`, so the options flow picks the field up without further change.

- [ ] **Step 3: Pass the option into `PlannerConfig`**

In `__init__.py`, replace:

```python
        min_sell_price_per_kwh=float(data.get(C.CONF_MIN_SELL_PRICE,
                                              C.DEFAULT_MIN_SELL_PRICE)),
        ev=ev_cfg,
```

with:

```python
        min_sell_price_per_kwh=float(data.get(C.CONF_MIN_SELL_PRICE,
                                              C.DEFAULT_MIN_SELL_PRICE)),
        passive_import_at_min_soc=bool(data.get(
            C.CONF_PASSIVE_IMPORT_AT_MIN_SOC,
            C.DEFAULT_PASSIVE_IMPORT_AT_MIN_SOC)),
        ev=ev_cfg,
```

`data.get` with the default keeps existing config entries (which lack the key) on today's behaviour.

- [ ] **Step 4: Verify**

```bash
.venv/bin/python -m py_compile custom_components/pv_optimizer/const.py custom_components/pv_optimizer/config_flow.py custom_components/pv_optimizer/__init__.py && echo COMPILED
.venv/bin/python -m pytest -q 2>&1 | grep '^FAILED' | sed 's/ - .*//' | sort | diff - /tmp/pvlp_baseline_failures.txt && echo SAME_AS_BASELINE
```

Expected: `COMPILED` then `SAME_AS_BASELINE`.

- [ ] **Step 5: Commit**

```bash
git add custom_components/pv_optimizer/const.py custom_components/pv_optimizer/config_flow.py custom_components/pv_optimizer/__init__.py
git commit -m "feat(config): expose passive import at minimum SoC in the solver step

Co-Authored-By: Claude Fable 5.2 <noreply@anthropic.com>"
```

---

### Task 3: Documentation

**Files:**
- Modify: `PRD.md` (§8.1 table, §8.6, test list near the end)
- Modify: `README.md` (configuration table, set-point table, *Force-hold-import* section)

- [ ] **Step 1: PRD §8.1 table**

Replace the row:

```
| force-hold-import *(§8.6)* | `p_buy > ε ∧ p_chg < ε ∧ p_dis < ε` | `(p_buy − p_sell) · 1000` (positive) |
```

with:

```
| force-hold-import *(§8.6)* | `p_buy > ε ∧ p_chg < ε ∧ p_dis < ε`, unless suppressed at minimum SoC (opt-in, §8.6) | `(p_buy − p_sell) · 1000` (positive) |
```

- [ ] **Step 2: PRD §8.6**

Replace:

```
The set-point pins the grid draw to the LP's planned import (positive,
typically tracking load), which forces the inverter to cover the load
from the grid and leaves the battery idle. Always-on, no toggle: when
the predicate doesn't fire (e.g. battery already at hard floor with no
arbitrage to defend) the forced positive set-point produces the same
physical behaviour as set-point `0`. The §8.3 projection mirrors the
predicate so the displayed physical SoC stays flat.
```

with:

```
The set-point pins the grid draw to the LP's planned import (positive,
typically tracking load), which forces the inverter to cover the load
from the grid and leaves the battery idle. The §8.3 projection mirrors
the predicate so the displayed physical SoC stays flat.

**Passive import at minimum SoC (opt-in).** The planned import is the
*forecast* net load. With the battery at the hard floor the forced
set-point has no benefit (the battery cannot discharge anyway) and one
cost: when the real load is below the forecast, the inverter still
imports the planned power and charges the battery with the excess, in a
slot the LP chose not to charge in. The `passive_import_at_min_soc`
option (default off) removes this:

```
at_min            := soc[t] ≤ soc_min + 0.01 · capacity
force_hold_import := p_buy > ε ∧ p_chg < ε ∧ p_dis < ε
                     ∧ ¬(passive_import_at_min_soc ∧ at_min)
```

`soc[t]` is the §8.3 physical SoC at slot start (the measured SoC for
slot 0). A suppressed slot is passive: set-point `0`, and the projection
drains any energy inside the margin to `soc_min`, as the inverter does.
The 1-percentage-point margin stops a SoC one sensor step above the
floor from re-arming the forced import. A hold above the margin (health
floor, energy kept for a pricier slot) and force-charge are unaffected.

The option is opt-in because of case 2 above: it must only be enabled
when the inverter itself stops discharging at the configured `soc_min`.
Otherwise set-point `0` lets the inverter drain below it.
```

- [ ] **Step 3: PRD test list**

Replace:

```
  health floor (§8.5) — default penalty zero is a regression no-op,
  cheap charge slot pulls SoC up to the floor, strong sell opportunity
  still allowed to dip below it.
```

with:

```
  health floor (§8.5) — default penalty zero is a regression no-op,
  cheap charge slot pulls SoC up to the floor, strong sell opportunity
  still allowed to dip below it; passive import at minimum SoC (§8.6) —
  option off keeps the forced import, option on writes `0` at the floor
  and inside the margin, a hold above the margin and force-charge at
  the floor stay forced.
```

- [ ] **Step 4: README configuration table**

In the `| Solver |` row, replace the ending:

```
**minimum sell price (currency/kWh; default 0)** — see *Minimum sell price* below. |
```

with:

```
**minimum sell price (currency/kWh; default 0)** — see *Minimum sell price* below, **passive import at minimum SoC (default off)** — see *Force-hold-import* below. |
```

- [ ] **Step 5: README set-point table**

Replace the row:

```
| Force-hold-import (`p_buy > 0` with battery idle) | `(p_buy − p_sell) · 1000` (positive) | `off` |
```

with:

```
| Force-hold-import (`p_buy > 0` with battery idle; not at minimum SoC when *passive import at minimum SoC* is on) | `(p_buy − p_sell) · 1000` (positive) | `off` |
```

- [ ] **Step 6: README *Force-hold-import* section**

Replace:

```
set-point to that planned import (positive, typically tracking load).
Always-on, no toggle — when the predicate doesn't fire (e.g. battery
already at the hard floor with no arbitrage to defend) the forced
positive set-point produces the same physical behaviour as `0`.
```

with:

```
set-point to that planned import (positive, typically tracking load).

**Passive import at minimum SoC.** The planned import is the *forecast*
load. With the battery at `SoC min` the forced set-point protects
nothing, and when the real load is lower than the forecast the inverter
charges the battery with the excess import — often at a high price. Turn
on **passive import at minimum SoC** (Solver step, default off) to write
set-point `0` in that situation: the inverter then imports exactly what
the load needs. It applies when the SoC is within 1 percentage point of
`SoC min`; above that, and whenever the LP deliberately charges from the
grid, the forced set-point stays.

Enable it only if the inverter itself stops discharging at the
configured `SoC min` (e.g. the Victron ESS minimum SoC is set to the
same value). If the inverter's own floor is lower, set-point `0` lets it
drain the battery below `SoC min`.
```

- [ ] **Step 7: Check that every replacement landed**

```bash
grep -c "passive_import_at_min_soc" PRD.md
grep -c -i "passive import at minimum SoC" README.md
grep -n "same physical behaviour as" PRD.md README.md
```

Expected: first count ≥ 2, second count ≥ 3, and the third command prints nothing.

- [ ] **Step 8: Commit**

```bash
git add PRD.md README.md
git commit -m "docs(planner): document passive import at minimum SoC

Co-Authored-By: Claude Fable 5.2 <noreply@anthropic.com>"
```
