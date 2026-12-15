# 04. Reproducibility Proof, Performance Benchmarks, and Limitations

## 1. Deterministic Seed Reproducibility Proof

To verify exact determinism of the seed-based engine, all six scenario families were simulated for `180.0 s` (`1,800` fixed `10 Hz` physics steps, `180` logged `1 Hz` rows), and `seed = 1004` (`downpour`) was executed a second time independently in a separate output directory:

| Verification Run | Seed | Scenario | Steps (`10 Hz`) | Mean CPU Step Time | CSV SHA-256 Digest | Match |
|---|---:|---|---:|---:|---|---|
| Primary run | `1004` | `downpour` (`normal`) | `1,800` | `17.06 ms` | `af9391ba9b339d1d...` | — |
| Independent repeat | `1004` | `downpour` (`normal`) | `1,800` | `18.79 ms` | `af9391ba9b339d1d...` | **100% Byte-Identical** |

Across all six distinct seeds (`1001`, `1002`, `1003`, `1004`, `1005`, `1007`), every seed produces a distinct trajectory, climatic regime, and degradation footprint:

| Seed | Family | Style | Final Station (`t = 180 s`) | Final Speed | Final SOC | Final Pack Temp | Min Plating Margin | Final SEI Rate | Cumulative SOH Fade | Mean Step Time |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `1001` | `mixed` | `aggressive` | `939.7 m` | `52.9 km/h` | `83.73%` | `36.8 °C` | `0.0616 V` | `2.26×` | `5.604 ppm` | `14.14 ms` |
| `1002` | `truck_convoy` | `eco` | `12,429.8 m` | `62.9 km/h` | `83.09%` | `29.4 °C` | `0.0631 V` | `1.37×` | `3.661 ppm` | `16.51 ms` |
| `1003` | `highway_open` | `normal` | `13,056.9 m` | `92.6 km/h` | `81.84%` | `33.9 °C` | `0.0678 V` | `1.86×` | `8.015 ppm` | `16.96 ms` |
| `1004` | `downpour` | `normal` | `1,003.9 m` | `39.1 km/h` | `84.25%` | `24.6 °C` | `0.0593 V` | `0.97×` | `1.038 ppm` | `17.06 ms` |
| `1005` | `urban_commute` | `normal` | `1,248.1 m` | `4.9 km/h` | `84.37%` | `30.5 °C` | `0.0560 V` | `1.50×` | `1.863 ppm` | `15.26 ms` |
| `1007` | `jam_heat` | `eco` | `553.6 m` | `11.6 km/h` | `84.11%` | `36.3 °C` | `0.0597 V` | `2.19×` | `2.973 ppm` | `19.16 ms` |

## 2. Runtime Performance Profile (CPU & RTX GPU)

Measured on a single consumer workstation laptop (**NVIDIA GeForce RTX 4060 Laptop GPU, 8 GB VRAM**, Windows 11 x64, NVIDIA Omniverse Kit 110.4.1):

- **Fixed-step physics + traffic + battery (`10 Hz`, budget `100 ms`):** `14.1–19.2 ms` mean headless (`15.4–23.6 ms` under simultaneous Kit RTX load). The underlying multi-agent traffic stepper was optimized from `7.4 ms` down to `3.3–3.5 ms` mean (`~38` active NPCs) via spatial leader prefiltering (`50 m`) and scalar path interpolation with bit-exact regression verification.
- **Live Kit RTX viewport (`QUALITY = "full"`, `VehicleMover`, live `NpcPool` + `WeatherLive`):** `32.0–33.2 FPS` mean (`18.0–20.4 FPS` 1% low), `2.50–2.67 GB` peak VRAM across all six live seeds.
- **Baked Kit RTX stages (`QUALITY = "full"`):** `35.7–51.6 FPS` mean on commute scenes (`2.69–3.08 GB` VRAM) and `44.2–59.6 FPS` mean on the fast-charge bay (`2.68–2.73 GB` VRAM).
- **Live in-Kit `omni.ui` dashboard overhead:** When the `2 Hz` threaded `omni.ui` window is active simultaneously inside Kit, interactive frame rate profiles at `20.4–27.8 FPS` (`~10–14 ms/frame` amortized panel cost).

## 3. Six-Level Verification Status

| Verification Level | Scope | Current Status | Evidence |
|---|---|---|---|
| **L1–L2** | USD load, units (`cm`, Y-up), schema tags | **Pass** | Verified in `pxr` and Omniverse Kit 110.4.1 |
| **L3–L4** | Collision-free routing, energy balance, determinism | **Pass** | `0` collisions across `54/54` matrix runs and `8/8` catalog routes; byte-identical SHA-256 repeat check |
| **L5** | Empirical road-test / physical pack validation | **Not verified** | All outputs are `[SIM]` anchored to `[LIT]` / `[DES]`; no physical vehicle or lab pack test claimed |
| **L6** | Interactive NVIDIA Omniverse Kit RTX | **Verified (live + baked)** | `10` fresh RTX renders (`32.0–33.2 FPS` live, `2.50–2.70 GB` VRAM); `1%` low FPS (`18.0–20.4`) remains slightly below the `24 FPS` target at `full` preset |

## 4. Known Scientific and Engineering Limitations

1. **No physical experimental validation (`L5`).** Electrochemical aging rates, thermal dissipation coefficients, and single-trip SOH losses are `[SIM]` results with assumed kinetic parameters. Multi-year SOH trajectories express directional sensitivity across driving and charging regimes, not calibrated warranty lifetimes.
2. **Lumped pack thermal cooling.** Because coolant boundary exchange is modeled at lumped pack level, cell-to-cell thermal spread across the `96S x 60P` array is small (`1–17 mK`), making intra-pack thermal gradients negligible compared to pack-mean temperature rise.
3. **Fast-charge taper model.** Charging current tapering follows an explicit SOC/temperature derating envelope (`CC -> taper`) rather than resolving a cell-level constant-voltage (`CV`) polarization limit before `90% SOC`.
4. **Live vs. baked feature parity.** Live seed-based mode (`ev_drive3_core`) dynamically spawns Thailand NPC fleets and 3D rain/wetness, whereas animated sidewalk pedestrians (including umbrella-carrying walkers) currently appear in baked v3.2 stages only.
5. **Traffic edge cases.** Two-way opposing-lane overtaking is disabled in catalog runs to prevent head-on stand-offs; cross-platform floating-point differences (different BLAS or Python builds without `math.fma`) can introduce minor chaotic trajectory divergence even with identical seeds.
6. **1% low FPS under `full` RTX preset.** While mean live RTX frame rate exceeds `32 FPS` across all six seeds, 1% low frame rates (`18.0–20.4 FPS`) dip below `24 FPS` during simultaneous `10 Hz` traffic/chemistry steps; `balanced` and `fps` session-layer presets reduce NPC/rain density when higher frame-time stability is prioritized over visual fidelity.

## 5. Peer-Reviewed Literature References

1. **Full-cell HC \|\| NVP/C electrochemistry benchmark:** Hard-carbon \|\| $\text{Na}_3\text{V}_2(\text{PO}_4)_3/\text{C}$ full-cell reference (`arXiv:2401.15420`).
2. **Commercial 18650 Na-ion cell reference:** *Experimental identification of the equivalent parameters of a sodium ion cell* (SEEKWATT 18650CYA datasheet, Table 3), *Przeglad Elektrotechniczny* (2025).
3. **18650 ECM structure:** *Batteries* 2024, 10(7), 248 (Rs + 2RC equivalent-circuit topology and time-constant scale).
4. **Chitosan polymer electrolyte ESW references:** PVA/chitosan-$\text{NaClO}_4$ SPE, *RSC Materials Advances* 2025 (`d5ma00107b`); Chitosan/dextran-NaTf + glycerol, *Polymers* 2021, 13:383.
5. **Wet-pavement rolling resistance & EV road load:** Ejsmont et al., *Influence of Road Wetness on Tire-Pavement Rolling Resistance*, *J. Civil Eng. Architecture* 9 (2015) 1302–1310; Olzon & Sarnacki, *Measuring the Influence of Wet Pavement to Energy Consumption*, Chalmers University of Technology MSc Thesis (2025).
6. **Ambient temperature EV range sanity check:** AAA EV weather and temperature range sensitivity benchmark (`35 °C` A/C penalty vs. `24 °C` baseline).
