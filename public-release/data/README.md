# Curated Simulation Datasets

This directory contains `8` sanitized CSV datasets supporting every table and figure in `docs/`. All data are classified as `[SIM]` (deterministic numerical solver output) anchored to literature/design parameters (`[LIT]` / `[DES]`). No physical vehicle road-test measurements (`[EXP]`) are claimed.

## 1. Live Seed-Based 1 Hz Telemetry Logs (`180 s` Runs)

Generated from the deterministic fixed-step (`10 Hz` physics, `2 Hz` electrochemistry, `1 Hz` CSV log) engine using a single integer seed per scenario family. Wall-clock timing columns are intentionally excluded from the CSV schema so identical seeds yield **byte-identical files** across repeated runs.

| File | Seed | Scenario Family | Driving Style | Ambient (°C) | Rain (mm/h) | Rows | SHA-256 (prefix) |
|---|---:|---|---|---:|---:|---:|---|
| [seed_1001_mixed_aggressive.csv](seed_1001_mixed_aggressive.csv) | `1001` | `mixed` | `aggressive` | `37.4` | `0.0` | `180` | `0fbda5efeae8f8fb` |
| [seed_1002_truck_convoy_eco.csv](seed_1002_truck_convoy_eco.csv) | `1002` | `truck_convoy` | `eco` | `28.1` | `0.0` | `180` | `baf11a421ce57433` |
| [seed_1003_highway_open_normal.csv](seed_1003_highway_open_normal.csv) | `1003` | `highway_open` | `normal` | `34.6` | `0.0` | `180` | `c141886f9c900d1b` |
| [seed_1004_downpour_normal.csv](seed_1004_downpour_normal.csv) | `1004` | `downpour` | `normal` | `24.6` | `48.4` | `180` | `af9391ba9b339d1d` |
| [seed_1005_urban_commute_normal.csv](seed_1005_urban_commute_normal.csv) | `1005` | `urban_commute` | `normal` | `29.2` | `0.0` | `180` | `bc6c8da25a32794c` |
| [seed_1007_jam_heat_eco.csv](seed_1007_jam_heat_eco.csv) | `1007` | `jam_heat` | `eco` | `37.1` | `0.0` | `180` | `1c94535b9f112d07` |

**Determinism verification:** An independent repeat execution of `seed = 1004` (`1,800` fixed physics steps) produced SHA-256 `af9391ba9b339d1d...`, matching `seed_1004_downpour_normal.csv` byte-for-byte.

### Telemetry Columns (`seed_*.csv`)

- `t_s`: elapsed simulation time (s)
- `s_m`: longitudinal route station along the `20.66 km` network (m)
- `v_kmh`: ego vehicle speed (km/h)
- `soc`: pack state of charge (fraction, `0.0`–`1.0`, initialized at `0.85`)
- `t_pack_c`: maximum cell temperature inside the `96S x 60P` pack (°C)
- `i_a`: pack current (A; positive = discharge, negative = regenerative charging)
- `plating_margin_v`: minimum anode sodium-plating potential margin (V vs. $\text{Na}/\text{Na}^+$)
- `sei_rel`: instantaneous relative SEI growth rate multiplier (normalized to `25 °C` baseline = `1.0`)
- `soh_loss_ppm`: cumulative capacity fade over the run (parts per million of nominal pack capacity)
- `event`: pipe-delimited traffic/driver events occurring during the 1 s interval (e.g., `npc_overtake`, `ego_overtaken`)

## 2. Factorial Degradation & Long-Term Sensitivity Datasets

| File | Rows | Description | Provenance |
|---|---:|---|---|
| [ev_weather_style_54runs.csv](ev_weather_style_54runs.csv) | `54` | Full-factorial matrix: `6` scenario families × `3` driving styles (`eco`, `normal`, `aggressive`) × `3` seeds (`300 s` runs; `0` collisions across all `54` runs) | `[SIM]` |
| [ev_soh_projection_8yr.csv](ev_soh_projection_8yr.csv) | `98` | 8-year state-of-health (SOH) trajectories across `5` operational duty profiles (`eco`, `normal`, `aggressive`, `fastcharge`, `ridehail`) | `[SIM]` (assumed aging coefficients) |

### Columns (`ev_weather_style_54runs.csv`)
- `family`, `style`, `seed`: scenario identifier, driver profile, deterministic seed
- `temp_c`, `rain_mm_h`, `wind_ms`: ambient temperature (°C), rainfall rate (mm/h), wind speed (m/s)
- `t_end_s`, `km`: simulated duration (s) and distance covered (km)
- `soh_loss_ppm`: capacity fade over the `300 s` window (ppm)
- `t_pack_max_c`: peak pack temperature (°C)
- `plating_margin_min_v`: minimum anode sodium-plating potential margin (V vs. $\text{Na}/\text{Na}^+$)
- `sei_max_rel`: peak relative SEI growth rate multiplier
- `wh_km`: net specific energy consumption (Wh/km)
- `collisions`: vehicle–vehicle collision count (`0` in all rows)

### Columns (`ev_soh_projection_8yr.csv`)
- `t_years`: elapsed operational time (years, `0.00` to `8.00`)
- `soh_eco`, `soh_normal`, `soh_aggressive`, `soh_fastcharge`, `soh_ridehail`: remaining fractional capacity (`1.00` = fresh pack, `0.80` = end-of-life threshold)
