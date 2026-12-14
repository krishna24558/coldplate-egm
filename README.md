# Second-Law Analysis and Constrained Optimization of a Liquid-Cooled Cold Plate for a 1 kW Electronic Heat Source

AI processors now dissipate close to 1 kW, and their cold plates are usually sized by minimizing thermal resistance, a criterion that always asks for more coolant flow. This project asks how much flow, and what channel geometry, is actually worth it once friction is counted as well. We built a steady, reduced-order Python model of a water-cooled copper microchannel cold plate (1 kW on 30 × 30 mm, water properties from CoolProp), validated it without tuning against the experiments of Qu and Mudawar (2002), and used entropy generation and lost work (exergy destruction) to choose the channel width, fin thickness and flow rate under device-temperature, pressure-drop and laminar-flow limits. The full write-up is [docs/final_report.md](docs/final_report.md) (Word version: [docs/final_report.docx](docs/final_report.docx)).

MEEN 615 (Advanced Engineering Thermodynamics), Texas A&M University, Fall 2026.

## Headline result

Minimum lost-work design against the minimum thermal resistance design, same constraints (T_dev ≤ 90 °C, ΔP ≤ 50 kPa, Re ≤ 2000, widths ≥ 0.1 mm), 1 kW, 30 °C water inlet ([analysis/results/study2_designs.csv](analysis/results/study2_designs.csv), report Table 18):

| Design | w_c (mm) | w_f (mm) | N | V̇ (L/min) | ΔP (kPa) | Ẇ_hyd (W) | X_lost (W) | T_dev (°C) |
|---|---|---|---|---|---|---|---|---|
| Reference | 0.200 | 0.200 | 75 | 2.00 | 5.3 | 0.18 | 48.66 | 69.02 |
| **Minimum lost work** | 0.100 | 0.100 | 150 | 3.17 | 32.9 | 1.74 | 33.34 | 61.57 |
| Minimum thermal resistance | 0.110 | 0.100 | 142 | 5.66 | 50.0 (at the limit) | 4.72 | 37.38 | 60.17 |

**The lost-work design uses 63.2 % less pumping power and has 10.8 % less lost work, for a device 1.40 K hotter.** The savings are those of report Tables 8 and 23 ([analysis/results/phase1_pump_cv.csv](analysis/results/phase1_pump_cv.csv), the same optimization rerun in the Phase 1 checks with the widths snapped to 1 nm); the rounded Study 2 rows above give 63.1 %, 10.8 % and +1.40 K. They assume the pump inside the control volume with an assumed pump efficiency of 0.5; with the pump outside, the pumping-power saving is 40.6 %.

![Design comparison](figures/fig_J2_designs.png)

*Study 2: lost work by term, hydraulic power and device temperature for the four designs (report Figure 14).*

## Results in detail

### The design case and its heat path

A 30 × 30 mm copper plate carries 75 fins and 75 channels (both 0.2 mm wide, 3 mm tall) on a 1 mm base; the optimized design has 150 channels of 0.1 mm. At the reference design (2 L/min, 30 °C inlet), the heat path at the hottest point (the outlet) is:

| Step | Temperature rise | Temperature |
|---|---|---|
| Water warms along the channel (Q/ṁc_p) | +7.2 K | 37.2 °C |
| Convection from fins and channel floor | +9.0 K | 46.2 °C |
| Conduction through the 1 mm copper base | +2.85 K | 49.0 °C |
| Thermal interface material (Q·R_TIM) | +20 K | **69.0 °C at the chip** (limit 90 °C) |

The heat transfer coefficient changes along the channel (developing flow, three heated walls), so the copper and water temperatures are solved together at 41 points along the channel with CoolProp water properties.

![Cold plate geometry](figures/geometry_3d_design.png)

### Why an optimum flow exists

The lost work of the cooling loop (control volume CV-L: cold plate, pump and a cooler that returns the water to its inlet temperature) has three parts:

- **Coolant warming:** the water warms by ΔT = Q/(ρ c_p V̇), so this loss falls as 1/V̇.
- **Pumping:** in laminar flow ΔP grows linearly with V̇, so pump power grows as V̇².
- **Wall-to-water gap:** heat crossing the temperature difference between copper and water; it changes only a little with flow.

Setting dX/dV̇ = 0 gives V̇* = (B/2C)^(1/3), and at that optimum the warming loss is twice the pumping loss (the "2:1 rule"; the full model gives 1.6:1 because the gap loss also falls slightly with flow). At the reference design B = 23.4 W·(L/min) and C = 0.108 W/(L/min)², so V̇* = 4.77 L/min; the full model gives 5.13 L/min, 7.6 % higher. A better pump or wider channels (smaller C) move the optimum to more flow, and so does more heat (larger B). The formula lets the optimizer's answer be checked by hand.

The control volume matters: the cold plate alone (CV-C) treats the warm outlet water as useful, so its entropy generation is flat within 0.5 % from 0.5 to 4.5 L/min and has no useful optimum. The optimum appears only for the full loop (CV-L).

![Control volumes](figures/fig_C_control_volumes.png)

### Results at a glance: lost work from 48.7 W to 33.3 W

| Step | Change | Lost work saved |
|---|---|---|
| 1. Flow only | 2 → 5.13 L/min at the reference geometry | 5.6 W (11.5 %) |
| 2. Geometry too | 0.1 mm channels and fins at 3.17 L/min | another 9.7 W (31.5 % below the reference in total) |

The usual minimum-thermal-resistance design ends at 37.38 W, so the lost-work design has 10.8 % less lost work. Changing the geometry saves almost twice as much as changing the flow alone.

### Study 1: optimum flow at the reference geometry

With the geometry fixed (0.2 mm channels and fins) and the flow swept from 0.5 to 12 L/min (above about 11 L/min, Re > 2000 and the flow is no longer laminar), the warming loss falls and the pumping loss rises with flow. The total is lowest, **43.05 W at 5.13 L/min**, close to the 4.77 L/min of the hand formula.

The minimum is flat: 3 to 7.5 L/min stays within 5 %. Going from 5 to 10 L/min needs 5 times the pumping power for a chip only 1.65 K cooler. The gap loss stays near 35 W at every flow, so only the geometry can reduce it.

![Flow sweep](figures/fig_J1_flow_sweep.png)

### Study 2: minimum lost work against minimum thermal resistance

Both optimizations choose the thinnest fins (0.1 mm) and almost the narrowest channels, so they differ mainly in flow. Minimum R_th keeps adding flow until it reaches the 50 kPa limit; minimum lost work stops at 3.17 L/min, well inside it.

| | Min lost work | Min R_th |
|---|---|---|
| w_c / w_f (mm) | 0.100 / 0.100 | 0.110 / 0.100 |
| Channels | 150 | 142 |
| Flow (L/min) | 3.17 | 5.66 |
| Pressure drop (kPa) | 32.9 | 50.0 |
| Pumping power, V̇ΔP (W) | 1.74 | 4.72 |
| Chip temperature (°C) | 61.57 | 60.17 |
| Warming loss (W) | 7.40 | 4.16 |
| Gap loss (W) | 22.52 | 23.94 |
| Pumping loss (W) | 3.42 | 9.27 |
| **Total lost work (W)** | **33.34** | **37.38** |

Minimum R_th saves 3.2 W of warming loss but pays 5.9 W more pumping loss. Result: **63 % less pumping power and 10.8 % less lost work, for a chip 1.4 K hotter** (still 28 K below the 90 °C limit).

### Is the saving robust?

The comparison was repeated while changing the assumptions that are least certain:

| Assumption changed | Pumping power | Lost work | Chip |
|---|---|---|---|
| None (base case, plenum K = 1.5) | −63.2 % | −10.8 % | +1.40 K |
| Plenum losses K = 0 | −66.1 % | −12.3 % | +1.50 K |
| Plenum losses K = 3 | −61.0 % | −9.6 % | +1.37 K |
| Pump outside the control volume | −40.6 % | −4.7 % | +0.53 K |
| Simpler (fully developed) model | −63.8 % | −11.2 % | +1.56 K |

In every case the optimized geometry stays at 0.1 mm channels and fins, and the lost-work design always uses less pump power and has less lost work. Other checks at the reference geometry:

| Check | Result |
|---|---|
| TIM resistance ±50 % | chip ±10 K; optimum flow unchanged |
| Pump efficiency 0.3–0.7 | optimum flow 4.27–5.80 L/min |
| Widths allowed below 0.1 mm | at most 6.2 % less lost work |

Where the pump is counted matters most: the pumping-power saving is 63 % if the pump's electricity is inside the control volume and 41 % if only the hydraulic power is. The 3.17 L/min optimum is above the usual 1–2 L/min per kW because the warming of the coolant is counted as a loss; capping the flow at 2 L/min costs only 6.1 % more lost work (35.37 W).

![Sensitivity](figures/fig_J4_sensitivity.png)

### Study 3: effect of inlet water temperature (warm-water cooling)

Repeating the flow optimization for inlet water from 20 to 60 °C:

- The optimum flow barely changes (4.93 → 5.50 L/min), because all three losses change in a similar way with temperature.
- Lost work falls from 46.7 to 35.8 W: the same temperature differences at a higher temperature destroy less exergy.
- The chip stays about 35 K above the inlet water, so at 55 °C it reaches 89.5 °C, and at 60 °C no flow keeps it below 90 °C.

Warmer water lowers the lost work until about 55 °C, where the 90 °C chip limit takes over.

![Inlet temperature](figures/fig_J3_inlet_temperature.png)

### Conclusions

- **One unit for all losses:** lost work puts coolant warming, the wall-to-water gap and pumping in watts; the gap is the largest.
- **Optimum flow:** at the reference geometry about 5 L/min per kW is worth it (flat from 3 to 7.5 L/min), close to the hand formula.
- **Geometry beats flow:** 0.1 mm channels and fins at 3.17 L/min give 33.34 W of lost work.
- **Against minimum R_th:** 63 % less pumping power and 10.8 % less lost work, for only 1.4 K at the chip.
- **Control volume matters:** the cold plate alone has no useful optimum; the full loop does.

**Next steps:** a CFD check of the optimized design, validation against tall channels, and including heat reuse of the warm water.

## Validation

Model run at the Qu and Mudawar (2002) geometry and test conditions, with no coefficient tuned (report Table 14):

| Quantity | Points | Selected model | Proposal's fully developed model |
|---|---|---|---|
| Thermocouple temperature rise above the inlet | 157 | **4.6 %** MAPE | 49.1 % |
| Water temperature rise | 38 | 2.8 % | 2.9 % |
| Pressure drop (plenum to plenum, no plenum losses) | 39 | **9.7 %** | 21.4 % |

Selected model: Muzychka–Yovanovich simultaneously developing flow with three heated walls (`MY_3`), axial conduction in the base, bulk-to-wall viscosity correction, and `MY` apparent friction. The proposal's fully developed model failed because the benchmark channels are short compared with the thermal entry length. After an independent recheck of the data, one marker moved to "partly hidden" and the thermocouple MAPE is 4.61 % on 156 points.

![Validation parity plots](figures/validation_parity.png)

*Parity plots for the selected model: pressure drop (left) and thermocouple rise above the inlet (right) (report Figure 11).*

## Install

Python 3.10 or newer. From the repository folder:

Windows (PowerShell):

```powershell
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
pip install -e .
$env:OPENBLAS_NUM_THREADS=1
```

Linux / macOS:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install -e .
```

`OPENBLAS_NUM_THREADS=1` stops NumPy from threading the many small solves of the thermal network; on Windows it halved the test time (47 → 24 min). If PowerShell blocks `activate`, call the interpreter directly, e.g. `.\.venv\Scripts\python.exe -m pytest -q`.

## Run

These are the commands of report section 11.2 and Appendix C. All scripts overwrite their output files.

```bash
# tests (the digitizer test needs Node.js and is skipped without it)
python -m pytest -q

# validation
python validation/run_validation.py                                   # model matrix (report Tables 6, 7)
python validation/run_validation.py --skip-matrix --plots MY_3 1 MY 0 1   # parity plot, Figure 11 (about 5 min)
python validation/run_validation.py --skip-matrix --vs-re             # data and model against Re, Figure 10
python -c "from coldplate.benchmark import compare; r = compare(include_minor=False); print(r['MAPE_TC'], r['MAPE_thermal'], r['MAPE_dP'])"

# design studies
python analysis/run_studies.py                 # Studies 1-5 (--only N runs one study, --quick uses coarser grids)
python analysis/run_phase1_checks.py           # robustness checks; or name parts: d7 d5 fd num digit cap

# figures
python analysis/make_report_figures.py         # Figures 3-9 and 12-17 (or one: B C D E F G H I J1 J2 J3 J4 J5)
python analysis/make_geometry_figures.py       # Figures 1-2

# report: Markdown to Word
pip install pypandoc_binary python-docx
python tools/export_docx.py                    # writes docs/final_report.docx; --word-pdf adds Word's page count (Windows + Word)
```

Cautions (report Appendix C): `run_validation.py` without options reruns the full matrix on the 156 points left after the recheck, so the numbers can differ slightly from Tables 6 and 7 (157 points). Do not regenerate `validation/data/*.csv` without need: the digitizer needs Node.js, Poppler (`pdftoppm`) and the paper's PDF, and `fill_csv.py` rewrites the benchmark CSVs.

One case from Python:

```python
from coldplate.config import Case, lpm
from coldplate.model import evaluate
from coldplate.optimize import with_design, optimum_flow

r = evaluate(Case())                                       # 1 kW reference design (0.2 / 0.2 mm, 2 L/min, 30 °C)
print(r.summary())                                         # T_dev, dP, lost work, ... in report units
r2 = evaluate(with_design(Case(), w_c=0.15e-3, V_dot=lpm(3.0)))
print(optimum_flow(Case()).V_dot * 60000)                  # lost-work optimum flow, L/min
```

## How the code fits together

```
config → geometry → correlations → hydraulic + thermal → second_law → model.evaluate → optimize / benchmark
```

`model.evaluate()` derives the geometry once, then iterates properties → pressure drop → thermal network until the outlet temperature and ΔP stop changing, and finally computes the second-law terms and the constraint margins. `optimize.py` (studies) and `benchmark.py` (Qu and Mudawar, inputs read only from `validation/data/`, never from `config.py`) reach the physics only through `evaluate()`; no study or validation script repeats any physics. SI units everywhere inside the package; °C, L/min and mm only in CSV columns, plots and `Result.summary()`.

![Solver flowchart](figures/fig_E_solver_flowchart.png)

*How `model.evaluate()` solves one case: the coupling of properties, hydraulics and the thermal network (report Figure 6).*

## Repository map

| Path | Contents |
|---|---|
| `coldplate/config.py` | the 1 kW design case as dataclasses, the selected models, `lpm()` / `to_lpm()` |
| `coldplate/properties.py` | CoolProp wrapper for water |
| `coldplate/geometry.py` | channel count, hydraulic diameter, aspect ratio, areas |
| `coldplate/correlations.py` | Nusselt models (`fd_H1`, `fd_H1_3`, `LG`, `LG_3`, `MY`, `MY_3`) and friction models (`fd`, `MY`, `hagenbach`), each with its source |
| `coldplate/hydraulic.py` | pressure drop, Re, hydraulic power, pump electricity |
| `coldplate/thermal.py` | station-by-station thermal network with axial conduction and the wall-viscosity correction |
| `coldplate/second_law.py` | entropy generation for the three control volumes, lost work, flow exergy |
| `coldplate/model.py` | `evaluate(case)`: coupled solution → `Result` |
| `coldplate/optimize.py` | flow sweep, optimum flow, grid + SLSQP design optimization, inlet-temperature sweep |
| `coldplate/benchmark.py` | Qu and Mudawar case from `validation/data/`; `predict()`, `compare()` |
| `tests/` | pytest suite (8 files) |
| `validation/README.md` | benchmark inputs, data status, comparison rules |
| `validation/data/` | benchmark geometry, conditions, sensors and digitized points (CSV, with a status for every value) |
| `validation/data/raw/` | digitizer output (raw points, overlay images, calibration) and `recheck_log.md` |
| `validation/digitize/` | digitizing pipeline (headless WebPlotDigitizer core) |
| `validation/results/` | MAPE of every thermal (24) and friction (12) model combination |
| `validation/run_validation.py` | model matrix, parity and against-Re plots |
| `analysis/run_studies.py` | Studies 1–5 |
| `analysis/run_phase1_checks.py` | robustness checks: pump placement, plenum K, fully developed model, numerics, digitizing uncertainty, flow cap |
| `analysis/make_report_figures.py`, `analysis/make_geometry_figures.py` | report figures from the CSVs |
| `analysis/results/` | study and check results (CSV) |
| `figures/` | all figures (PNG) |
| `docs/final_report.md`, `docs/final_report.docx` | final report and its Word export |
| `docs/equation_sheet.md` | equations, sources, validity ranges, assumptions |
| `docs/proposal_submitted.md` | the submitted proposal (scope and objectives) |
| `docs/project_status.md` | what is done, what is open |
| `docs/presentation_outline.md` | slide-by-slide outline of the final talk |
| `docs/design_case_justification.md` | design values against published cold plates |
| `docs/project_scope.md`, `docs/future_extensions.md` | scope of the course project, ideas beyond it |
| `tools/export_docx.py` | report Markdown → Word (pandoc + python-docx) |

## Limitations

- **Aspect-ratio extrapolation.** The model is validated at H/w_c = 3.1; the design case has H/w_c = 15 (reference) to 30 (the 0.1 mm optimum). The fully developed model gives the same optimum geometry, but the design numbers are an extrapolation of the validation.
- **Plenum loss coefficients have no source.** K_c = 0.5 and K_e = 1.0 are assumed. On the benchmark the pressure drop agrees best with no plenum losses (9.7 %) and over-predicts by 27 % with K = 1. The lost-work design hardly changes for K_c + K_e = 0–3; the size of the pumping saving does (61–66 %).
- **Uniform heat flux.** No hot spots and one-dimensional base conduction, so a real chip's hottest point would be hotter than T_dev.
- **Equal flow in every channel.** No manifold or maldistribution model.
- **CV-L idealizes the coolant distribution unit** as a reservoir at the inlet temperature, with the heat not reused. This is why the optimum (about 3.2 L/min per kW) is above the 1–2 L/min per kW of current practice; capping the flow at 2 L/min costs 6.1 % more lost work with the same geometry.

Open items (independent hand calculation of the reference design, viscosity exponents and Shah and London fits checked against the original sources, reference [12]) are listed in [docs/project_status.md](docs/project_status.md).

## Course

MEEN 615, Advanced Engineering Thermodynamics, Texas A&M University, Fall 2026. Instructor: Prof. Dion Antao.

## How to cite / data sources

To cite this work: "Second-Law Analysis and Constrained Optimization of a Liquid-Cooled Cold Plate for a 1 kW Electronic Heat Source," MEEN 615 final project, Texas A&M University, Fall 2026. Model code and analysis: Sai Krishna Kommineni. Code: https://github.com/krishna24558/coldplate-egm.

- **Validation data.** The measurements of W. Qu and I. Mudawar, "Experimental and numerical study of pressure drop and heat transfer in a single-phase micro-channel heat sink," Int. J. Heat Mass Transfer 45 (2002) 2549–2565, are **digitized from the paper's Figs. 4(a), 5, 6(a) and 6(b)**; the paper reports them only as figures. The PDF is not included in this repository (publisher copyright; `validation/data/raw/*.pdf` is ignored by Git). The data have been checked by the pipeline's own cross-checks and by an independent recheck ([validation/data/raw/recheck_log.md](validation/data/raw/recheck_log.md)), and by an independent hand check of 24 points read by hand in WebPlotDigitizer (all within 1 % of the axis span). Status, units and paper location of every value: [validation/README.md](validation/README.md).
- **Water properties:** CoolProp (I. H. Bell et al., Ind. Eng. Chem. Res. 53 (2014) 2498–2508).
- **Correlations:** sources, equation numbers and validity ranges in [docs/equation_sheet.md](docs/equation_sheet.md) and report section 14.
- **Licences:** the code is MIT ([LICENSE](LICENSE)); the WebPlotDigitizer core in `validation/digitize/wpd_core/` is AGPL-3.0 (its own licence file).
