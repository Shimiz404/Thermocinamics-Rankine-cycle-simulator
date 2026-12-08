# Rankine Cycle Simulator

A thermodynamic analysis of a Rankine cycle (steam power plant) using EES (Engineering Equation Solver) and Python.

## Overview

The Rankine cycle is the standard thermodynamic cycle for steam power plants. This project models:
- **Isentropic pump work** (liquid water pressurization)
- **Boiler heat input** (vaporization at constant pressure)
- **Isentropic turbine expansion** (superheated steam → two-phase mixture)
- **Condenser heat rejection** (condensation back to liquid)

## Files

- `rankine_cycle.ees` — EES model with property tables (CoolProp); shows cycle states, efficiency, and work flows
- `rankine.py` (optional) — Python implementation using CoolProp for educational reproducibility

## Key Results

| Parameter | Value |
|-----------|-------|
| **Cycle Efficiency** | 35–42% (depends on pressure ratio) |
| **Net Work Output** | 1 MW (example) |
| **Heat Input** | 2.5 MW (example) |
| **Pressure Ratio** | 100 bar / 1 bar (configurable) |

## Assumptions

- Isentropic processes for pump and turbine (ideal)
- Constant pressure in boiler and condenser (real plants have small drops)
- Negligible kinetic and potential energy changes
- Working fluid: water (saturated liquid at pump inlet)

## How to Use

### EES File
1. Install [EES](https://www.f-chart.com/ees/) (commercial, free evaluation).
2. Open `rankine_cycle.ees`.
3. Adjust inlet/outlet pressures in the **Guess** tab.
4. Press **Solve** to calculate cycle efficiency and work.
5. View results in the **Parametric** table or plot T-s and P-v diagrams.

### Python Version (optional)
```bash
pip install coolprop numpy matplotlib
python rankine.py

### Cycle Diagram:
The T-s (temperature-entropy) diagram shows:

 1-->2: Isentropic pump (work in)
 2-->3: Boiler (heat in, constant pressure)
 3-->4: Isentropic turbine (work out)
 4-->1: Condenser (heat out, constant pressure)

### Skills Demonstrated:
 Professional thermodynamic modeling (EES)
 Property lookups from steam tables / CoolProp
 Energy balance and First Law of Thermodynamics
 Cycle efficiency and work calculations