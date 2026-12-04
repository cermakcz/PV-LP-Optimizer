# Passive import at minimum SoC

Status: approved 2026-12-04.

## 1. Problem

Force-hold-import (PRD §8.6) fires whenever the LP plans to buy with the
battery idle:

```python
# planner.py (_attach_physical_soc)
force_hold_import = (sp.p_buy_kw > eps
                     and sp.p_chg_kw < eps
                     and sp.p_dis_kw < eps)
...
setpoint_w = (sp.p_buy_kw - sp.p_sell_kw) * 1000.0 if active else 0.0
```

The written set-point is the *forecast* import, `load_kw[t] − pv_kw[t]`.
The Multiplus defends that number at the grid meter, so the battery
absorbs every forecast error. PRD §8.6 says that at the hard floor "the
forced positive set-point produces the same physical behaviour as
set-point `0`". That is true only when the forecast is exact:

- Real load **below** forecast: the inverter still imports the planned
  power and pushes the excess into the battery. The battery charges from
  the grid in a slot the LP chose *not* to charge in, usually an
  expensive one.
- Real load **above** forecast: the battery cannot help (it is at the
  floor), so the grid covers the difference anyway.

At the floor the forced set-point therefore has a cost and no benefit.
Set-point `0` gives the wanted behaviour: the inverter imports exactly
what the load needs at each moment.

## 2. Why force-hold-import stays

The rule protects two cases in which set-point `0` lets the inverter
drain the battery against the plan (PRD §8.6):

1. The LP holds the battery **above** `soc_min` on purpose (soft health
   floor §8.5, or energy kept for a pricier slot).
2. The configured `soc_min` is above the inverter's own floor.

The change must not weaken case 1. Case 2 cannot be detected by the
planner, so the new behaviour is opt-in.

## 3. Rule

New planner option `passive_import_at_min_soc: bool = False`.

The plan is **not** changed. `_attach_physical_soc` keeps its predicates,
so every slot of the plan series (slot 0 included) still shows the
planned import in `setpoint_w`, and the §8.3 projection is unchanged.
Only the set-point *written* for slot 0 is corrected, in `Planner.step`,
the same way as the EV export correction (PRD §8.7):

```
hold_import := p_buy[0] > ε ∧ p_chg[0] < ε ∧ p_dis[0] < ε
at_min      := initial_soc_kwh ≤ soc_min_kwh + MIN_SOC_MARGIN_FRAC · capacity_kwh
written     := 0   if passive_import_at_min_soc ∧ hold_import ∧ at_min
               else the §8.1 set-point (after the §8.7 EV correction)
```

`initial_soc_kwh` is the measured SoC the cycle was solved with.
`MIN_SOC_MARGIN_FRAC = 0.01` (one percentage point of capacity) is a
module constant in `planner.py`, not a setting. The rule lives in a pure
function, `passive_import_setpoint_w`, next to `ev_corrected_setpoint_w`.

Consequences:

- The plan chart shows what the LP intends to import; the applied
  set-point (`PlanCycle.applied_setpoint_w`) shows what was written.
- The rule is re-evaluated every planner cycle on the measured SoC.
- Force-charge, force-discharge and force-export are unchanged.
- A hold-import above the margin is unchanged.
- With the option off, behaviour is identical to today.

### 3.1 The margin

Without a margin, an SoC one sensor step above `soc_min` (after a small
over-import or a little PV) turns the forced import back on, and the
over-import can repeat. With the margin the written set-point stays `0`
and the inverter spends that energy on the load. The cost is bounded: at
most 1 % of capacity that the LP planned to hold is discharged.

### 3.2 Interaction with other features

- **Feed-in switch.** Unchanged; it follows `p_sell[0] > ε`, which is
  false in a hold-import slot.
- **EV correction (§8.7).** Acts on negative set-points only; this rule
  acts on a positive one. The two never apply to the same slot.
- **LP-planned EV charging from the grid at the floor.** The LP plans
  `p_buy = load + p_ev` with the battery idle. With the option on the
  written set-point is `0` and the inverter imports what the house and
  the car actually draw.
- **Health floor (§8.5).** A hold at the health floor is above the
  margin (unless the user sets the health floor within 1 pp of
  `soc_min`), so it is still forced.
- **Set-point dead-band.** Applies to the corrected value, as for §8.7.

## 4. Configuration

One boolean, `CONF_PASSIVE_IMPORT_AT_MIN_SOC = "passive_import_at_min_soc"`,
default `False`, in the same config/options-flow step as
`min_sell_price_per_kwh`. Wiring follows that parameter:
`const.py` → `config_flow.py` → `__init__.py` → `PlannerConfig` →
`Planner.step`.

The field description states the precondition: enable it only if the
inverter itself stops discharging at the configured minimum SoC.

Out of scope: a runtime switch entity, a configurable margin, a new
sensor attribute.

## 5. Tests

`tests/test_planner.py`:

1. Option off, SoC at `soc_min`: the planned import is written.
2. Option on, SoC at `soc_min`, pure load coverage: the written
   set-point is `0`; every slot of the plan series still shows the
   planned import.
3. Option on, SoC exactly on the margin: the written set-point is `0`.
4. Option on, SoC above the margin: the planned import is written.
5. Option on, force-charge slot with SoC at `soc_min`: the positive
   set-point is still written.

## 6. Documentation

- PRD §8.6: describe the option; correct the "same physical behaviour as
  set-point `0`" sentence.
- PRD §8 intro to the slot-0 write and the test list: mention the rule.
- README: *Force-hold-import* section (same correction, plus the option)
  and the Solver row of the configuration table.

## 7. Revision

2026-12-04: the first version changed the predicate in
`_attach_physical_soc`, which also zeroed the plan series. Changed on
request so the plan keeps showing the planned imports and only the
written slot-0 set-point is corrected.
