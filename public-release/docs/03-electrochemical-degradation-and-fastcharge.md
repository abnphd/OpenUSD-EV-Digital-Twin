# 03. Traction Pack Modeling, Weather Degradation Matrix, and Fast Charging

## 1. Vehicle and Sodium-Ion Pack Specification

The coupled traction model represents a compact Southeast Asian urban electric vehicle powered by a `96S x 60P` sodium-ion battery pack (`[DES]` sizing anchored to literature cell ratings; `[SIM]` outputs):

| Parameter | Value | Provenance & Physical Role |
|---|---|---|
| Pack topology | `96S x 60P` (`5,760` 18650 NVP/C \|\| biomass-HC cells) | `[DES]` sizing: `~308 V` nominal, `20.3 kWh` nominal (`1.1 Ah`, `3.21 V` cell) |
| Pack mass overhead | `1.35×` cell mass | Accounts for housing, BMS, busbars, and cooling plates |
| Vehicle glider & aero | `800 kg` glider + `75 kg` driver, $C_d = 0.30$, $A_f = 2.2\ \text{m}^2$, $C_{rr,\text{dry}} = 0.010$ | Generic `1,000–1,200 kg` urban EV (`4%` rotational inertia factor) |
| Traction motor & regen | `60 kW` rated (`eta_gear = 0.97`), `30 kW` max regen (fading `15 -> 5 km/h`) | Additionally bounded by dynamic BMS charge envelope |
| Cabin HVAC | `24 °C` setpoint, `4.0 kW` max electrical compressor, `COP = 3.0` at `27 °C` (`-0.04/K`, min `1.6`) | Captures tropical heat-soak and solar gain (`500–900 W`) |
| Pack chiller | Activates `>= 35 °C`, deactivates `<= 31 °C`, `3.0 kW` thermal ref (`COP = 2.0`) | Lumped pack thermal boundary with derating above `45 °C` |

## 2. Full-Route (`20.66 km`) Weather Sensitivity

Running the complete `20.66 km` Thailand network under four controlled weather regimes isolates how road wetness, ambient heat, and headwind shift energy partitioning (`[SIM]`):

| Weather Regime | Duration (min) | Net Energy (Wh/km) | Delta vs. Clear | Aero (Wh/km) | Rolling (Wh/km) | Aux + HVAC + Chiller Share | Peak Pack Temp (°C) | Final SOC |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Clear (`30 °C`) | `22.96` | `115.0` | `0.0%` | `49.4` | `31.5` | `17.4%` | `31.3` | `73.9%` |
| Rain (`26 °C`, wet road) | `25.86` | `115.6` | `+0.5%` | `39.1` | `37.5` | `23.9%` | `27.0` | `73.8%` |
| Tropical Heat (`42 °C`) | `22.96` | `153.8` | `+33.7%` | `48.1` | `30.0` | `40.4%` | `44.0` | `70.2%` |
| Headwind (`5.5 m/s`) | `22.96` | `164.5` | `+43.0%` | `100.5` | `31.8` | `10.7%` | `30.0` | `69.0%` |

Under heavy rain, wet-pavement rolling load increases `+19%` (calibrated within Ejsmont et al. 2015 and Olzon & Sarnacki 2025 ranges) alongside wiper/defogger power, but reduced driver speed (`25.86` vs. `22.96 min`) lowers aerodynamic loss, leaving net Wh/km nearly unchanged. Under `42 °C` tropical heat, combined cabin A/C and pack chiller loads absorb **`40.4%`** of total battery energy, pushing specific consumption up `+33.7%` and driving pack temperature to `44.0 °C`.

## 3. 54-Run Weather × Driving-Style Degradation Matrix

To verify that climatic and behavioral stress rankings hold across stochastic traffic seeds, a **54-run full-factorial sweep** (`6` scenario families × `3` driving styles × `3` seeds, `300 s` per run) was executed with **0 collisions** across all `54` runs. The complete dataset is published in [data/ev_weather_style_54runs.csv](../data/ev_weather_style_54runs.csv).

### Mean Outcomes by Scenario Family (`n = 9` Runs Each)

| Scenario Family | Mean Ambient (°C) | Mean Rain (mm/h) | Peak Pack Temp (°C) | Mean SOH Loss (ppm / 300 s) | Peak SEI Rate (× 25 °C ref) | Min Plating Margin (V) | Mean Energy (Wh/km) |
|---|---:|---:|---:|---:|---:|---:|---:|
| `jam_heat` | `37.8` | `0.0` | `39.6` | `5.460` | `3.39×` | `0.053` | `341.1` |
| `mixed` | `32.7` | `0.0` | `34.4` | `4.842` | `3.45×` | `0.048` | `146.7` |
| `highway_open` | `32.5` | `0.0` | `34.2` | `4.817` | `3.39×` | `0.048` | `155.6` |
| `truck_convoy` | `32.1` | `0.0` | `33.9` | `4.482` | `3.38×` | `0.047` | `152.1` |
| `urban_commute` | `32.0` | `0.0` | `33.7` | `4.177` | `3.12×` | `0.048` | `146.3` |
| `downpour` | `24.6` | `42.5` | `24.6` | `1.799` | `1.59×` | `0.047` | `137.7` |

### Mean Outcomes by Driving Style (`n = 18` Runs Each)

| Driving Style | Mean SOH Loss (ppm / 300 s) | Delta vs. Eco | Peak SEI Rate (× 25 °C ref) | Min Plating Margin (V) | Mean Energy (Wh/km) |
|---|---:|---:|---:|---:|---:|
| `eco` | `3.784` | baseline | `2.65×` | `0.051` | `175.2` |
| `normal` | `4.120` | `+8.9%` | `2.98×` | `0.049` | `180.1` |
| `aggressive` | `4.884` | `+29.1%` | `3.53×` | `0.045` | `184.4` |

Key physical findings:
1. **Hot congestion dominates thermal aging:** `jam_heat` produces `3.0×` higher capacity fade (`5.46` vs. `1.80 ppm`) and `2.5×` higher specific energy (`341.1` vs. `137.7 Wh/km`) than `downpour`, because continuous HVAC/chiller load compounds stop-and-go losses at low average speed.
2. **Monotonic driver-style penalty:** In every single scenario family and seed, `aggressive` driving accelerates capacity fade (`+29.1%` mean over `eco`) and narrows the anode sodium-plating potential margin (`0.045 V` vs. `0.051 V` mean; reaching `0.0416 V` under aggressive wet-weather regen).

## 4. DC Fast-Charge Analysis (`Clear` vs. `Tropical Heat`)

DC fast-charging (`12% -> 90% SOC`, `50 kW` nominal charger at `95%` assumed efficiency) was evaluated under clear and tropical-heat ambient conditions (`[SIM]`):

| Fast-Charge Metric (`12 -> 90% SOC`) | Clear Ambient | Tropical Heat |
|---|---:|---:|
| Session duration | `37.1 min` | `35.8 min` |
| Peak / mean battery power | `42.8 / 27.0 kW` | `42.6 / 27.8 kW` |
| Peak pack temperature | `35.0 °C` | `44.0 °C` |
| Battery / grid energy (session efficiency) | `16.7 / 17.9 kWh` (`93.4%`) | `16.6 / 18.6 kWh` (`89.2%`) |
| Minimum Na-plating margin | `0.042 V` | `0.043 V` |
| Peak relative SEI growth rate | `6.3×` | `11.9×` |
| Single-session capacity fade | `0.034%` | `0.055%` |
| Active BMS stage sequence | `CC (479 s) -> SOC/T Taper (1749 s)` | `CC (533 s) -> SOC/T Taper (1617 s)` |

Charging current is governed `100%` by the SOC/temperature derating envelope (`CC -> taper`); a constant-voltage (`CV`) ceiling is not reached before `90% SOC`. Hot ambient operation finishes `1.3 min` faster because warmer cells accept higher envelope current, but nearly doubles peak SEI growth (`11.9×` vs. `6.3×`), increases single-session fade by `+62%`, and lowers grid-to-battery efficiency by `4.2` percentage points due to chiller load.

## 5. Multi-Year SOH Sensitivity Projections

Extrapolating five daily operating profiles across 8 years ([data/ev_soh_projection_8yr.csv](../data/ev_soh_projection_8yr.csv); `[SIM]`, assumed aging coefficients for directional comparison only):

| Duty Profile | Daily Distance | Charger Policy | 1 yr | 2 yr | 4 yr | 8 yr | Years to 80% EOL | Primary Fade Drivers (8 yr) |
|---|---:|---|---:|---:|---:|---:|---:|---|
| `eco` | `40 km/day` | `7 kW -> 80%` | `89.2%` | `84.3%` | `77.1%` | `66.5%` | `3.1 yr` | Cycle throughput (`9.9%`), parked heat (`9.8%`) |
| `normal` | `40 km/day` | `7 kW -> 90%` | `88.5%` | `83.2%` | `75.6%` | `64.4%` | `2.7 yr` | Parked heat (`10.3%`), cycle throughput (`9.7%`) |
| `aggressive` | `40 km/day` | `7 kW -> 100%` | `87.3%` | `81.5%` | `73.0%` | `60.5%` | `2.2 yr` | Cycle throughput (`10.5%`), parked heat (`10.4%`) |
| `fastcharge` | `40 km/day` | `50 kW -> 100%` | `87.6%` | `82.0%` | `73.8%` | `61.9%` | `2.3 yr` | Parked heat (`10.6%`), cycle throughput (`9.5%`) |
| `ridehail` | `220 km/day` | `50 kW -> 85%` | `79.0%` | `68.7%` | `53.4%` | `30.6%` | `0.9 yr` | Cycle throughput (`25.3%`), heat under load (`22.0%`) |

## 6. Documented Electrolyte Stability Window Conflict

A key scientific finding preserved across the chemistry model is an open material-compatibility conflict between chitosan-based gel polymer electrolytes (GPE) reported in literature (`ESW = 2.55–2.61 V`) and the `4.0 V` upper charging voltage required by polyanionic $\text{Na}_3\text{V}_2(\text{PO}_4)_3/\text{C}$ cathodes. Rather than concealing this gap, the chemistry monitor tracks electrolyte stress against an explicitly flagged `4.1 V` assumed stabilized window while keeping the underlying ESW conflict open until verified by experimental linear sweep voltammetry.
