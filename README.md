# OpenUSD-Thailand: Seed-Based EV Digital Twin & Battery Degradation Simulator

> **Repository Scope:** This public repository publishes **technical documentation, fresh NVIDIA Omniverse Kit RTX path-traced visual outputs, synchronized 30-second HD demo videos (`1600x900`, `20 FPS`), three-page telemetry panels, and curated simulation datasets** only. Underlying simulation engines, OpenUSD scene files, and Omniverse runtime scripts are proprietary and are not distributed here (see [LICENSE](LICENSE)).

---

## Abstract

**OpenUSD-Thailand** is a deterministic, **seed-based electric vehicle digital twin** built on **OpenUSD (`pxr`)** and **NVIDIA Omniverse Kit 110.4.1**. From a single integer seed, the framework deterministically instantiates Thailand traffic regimes, climatic conditions (ambient temperature, monsoon rainfall, road water film, wind, solar irradiance), driving style (`eco` / `normal` / `aggressive`), a `10 Hz` longitudinal EV and `96S x 60P` (`20.3 kWh`) sodium-ion traction battery model, a `2 Hz` electrochemical degradation logger (anode Na-plating margin, SEI growth rate, SOH fade), and live non-destructive OpenUSD session-layer updates driving real-time RTX path tracing (`32.0–33.2 FPS` mean, `2.50–2.67 GB` VRAM on a single RTX 4060 Laptop GPU).

Running the same integer seed twice yields **100% byte-identical `1 Hz` telemetry CSV outputs** (`seed = 1004` verified SHA-256 `af9391ba9b339d1d...` across `1,800` fixed physics steps), enabling reproducible sensitivity studies across tropical Southeast Asian driving and charging conditions.

---

## Key Contributions & Technical Advantages

1. **Bit-Exact Single-Seed Determinism Across Headless and Live RTX Execution:** Collapsing traffic (`IDM/MOBIL`), climatic state, and driver profile into one integer seed with `FixedStep` (`10 Hz`) decoupling and double-buffered pose interpolation eliminates GPU frame-rate drift. Identical seeds produce byte-identical `1 Hz` CSVs whether executed headless (`~6×` real time) or interactively inside Omniverse Kit.
2. **Closed-Loop Physical–Visual–Electrochemical Coupling:** Climatic variables (`ambient T`, `rain mm/h`, `water film`, `solar W/m^2`, `wind`) simultaneously govern road-tire friction ($\mu$), wet rolling resistance, cabin HVAC/chiller load, `2 Hz` sodium-ion battery aging (SEI growth and Na-plating margin), and live OpenUSD RTX materials/rain (`WeatherLive`), preventing divergence between 3D visuals and thermal-electrochemical telemetry.
3. **Tropical Southeast Asian Operating Envelope for Sodium-Ion EV Packs:** Quantifies `96S x 60P` (`NVP/C || HC`) pack degradation under sustained `37–42 °C` urban congestion and `48 mm/h` monsoon rain—where cabin cooling absorbs up to `40–54%` of pack power and elevates SEI fade `3.0×` over wet-cool conditions—while explicitly flagging the open chitosan-GPE electrochemical stability window (`ESW`) conflict (`2.55–2.61 V` vs. `4.0 V` cathode ceiling).
4. **Non-Destructive OpenUSD Session-Layer Runtime on Consumer Hardware:** Moving `/World/Vehicle` while keeping `~1,200` static environment prims stationary, pooling instanceable NPC references (`NpcPool`), and batching updates via `Sdf.ChangeBlock()` lifts live RTX path tracing from `~3–4 FPS` to `32.0–33.2 FPS` at `2.50–2.67 GB` VRAM on a single RTX 4060 Laptop GPU without altering base USD files on disk.
5. **Auditable Provenance Without Distributing Proprietary Code:** Separates `[SIM]`, `[LIT]`, and `[DES]` parameters transparently, documents `L1–L6` verification status (including the absence of physical `L5` road-test data), and publishes `8` verification CSVs alongside `3` synchronized `30 s` HD videos.

| Capability | Standalone 1D Battery / Drive-Cycle Models | Conventional 3D / Game-Engine EV Simulators | **OpenUSD-Thailand (This Work)** |
|---|---|---|---|
| **Scenario & Traffic Coupling** | Fixed prerecorded speed traces (`WLTP`, `UDDS`) | Interactive 3D traffic, often non-reproducible across frame rates | Single-seed deterministic `IDM/MOBIL` traffic on a `20.66 km` Thailand road network |
| **Visual ↔ Physics Weather Sync** | No 3D visual layer | Visual rain/sky often decoupled from tire $\mu$, rolling load, and HVAC | Single physical weather state drives RTX wetness/rain, road friction, HVAC/chiller, and pack thermal response |
| **Electrochemical Granularity** | Offline post-processing of current profiles | Usually limited to simplified SOC / kWh drain | Live `2 Hz` `96S x 60P` Na-ion SEI rate, Na-plating margin, and SOH fade attribution |
| **Scene Architecture & Footprint** | N/A | Heavy scene rebuilds or destructive asset edits | Non-destructive OpenUSD session layer (`Sdf.ChangeBlock`); `32–33 FPS` RTX in `2.5–2.7 GB` VRAM |
| **Reproducibility Proof** | Deterministic 1D only | Rarely bit-exact between headless and live 3D | Verified byte-identical `1 Hz` CSV (`SHA-256`) across independent runs |

---

## Live HD Simulation Videos (`1600x900`, `20 FPS`, `30 s`, H.264 MP4)

Three `30 s` (`600`-frame) live-recorded videos pair a native `1600x900` **NVIDIA Omniverse Kit RTX** viewport with the translucent English telemetry HUD cycling through all three views (**1 Driving** `0–10 s` → **2 Chemistry** `10–20 s` → **3 Health** `20–30 s`):

| Scenario & Seed | Climatic & Traffic Regime | Duration & Size | Video Clip |
|---|---|---:|---|
| **`highway_open`** (`seed 1003`, `normal`) | `34.6 °C`, dry expressway, `74–78 km/h` overtaking traffic | `30.0 s` (`7.90 MB`) | [media/video/live_highway_open_seed1003.mp4](media/video/live_highway_open_seed1003.mp4) |
| **`downpour`** (`seed 1004`, `normal`) | `24.6 °C`, `48.4 mm/h` monsoon rain, wet asphalt reflections, 3D rain | `30.0 s` (`7.91 MB`) | [media/video/live_downpour_seed1004.mp4](media/video/live_downpour_seed1004.mp4) |
| **`jam_heat`** (`seed 1007`, `eco`) | `37.1 °C`, congested urban traffic (`18–26 km/h`), HVAC `39–42%` pack load, SEI `2.3–2.4×` | `30.0 s` (`7.54 MB`) | [media/video/live_jam_heat_seed1007.mp4](media/video/live_jam_heat_seed1007.mp4) |

---

## Fresh NVIDIA Omniverse Kit RTX Captures (`QUALITY = "full"`)

All scenes below were captured directly from NVIDIA Omniverse Kit 110.4.1 with RTX path tracing enabled, brand-free Thailand NPC fleets, fictional Thai license plates, and concealed ego vehicle emblems:

| Seed `1003` — `highway_open` (`34.6 °C`, `75.0 km/h`, `32.2 FPS`) | Seed `1004` — `downpour` (`24.6 °C`, `48.4 mm/h` Rain, `33.2 FPS`) |
|---|---|
| ![Live RTX highway open seed 1003](media/rtx/live_highway_open_seed1003_chase.png) | ![Live RTX downpour seed 1004](media/rtx/live_downpour_seed1004_chase.png) |

| Seed `1002` — `truck_convoy` (`28.1 °C`, `67.2 km/h`, `32.0 FPS`) | Seed `1005` — `urban_commute` (`29.2 °C`, Signalized Junction, `32.4 FPS`) |
|---|---|
| ![Live RTX truck convoy seed 1002](media/rtx/live_truck_convoy_seed1002_chase.png) | ![Live RTX urban commute seed 1005](media/rtx/live_urban_commute_seed1005_chase.png) |

| Baked `evening_downpour` (Wet Reflections & Umbrella Pedestrians) | Baked `fastcharge_station` (`50 kW` DC Fast-Charge Bay) |
|---|---|
| ![Baked RTX evening downpour](media/rtx/baked_downpour_v32_chase.png) | ![Baked RTX fast charge station](media/rtx/baked_fastcharge_station_hero.png) |

---

## Live 3-Page Telemetry Panels (Seed `1007` — `jam_heat`, `37.1 °C`)

Each live run drives synchronized **Driving**, **Chemistry**, and **Health** panels from the same `10 Hz` physics and `2 Hz` electrochemistry buffers:

| 1. Driving & Power Breakdown | 2. Pack Chemistry & SEI / Plating | 3. State of Health & 8-Year Trajectory |
|---|---|---|
| ![Driving dashboard seed 1007](media/dashboard/dash_jam_heat_seed1007_p1_driving.png) | ![Chemistry dashboard seed 1007](media/dashboard/dash_jam_heat_seed1007_p2_chemistry.png) | ![Health dashboard seed 1007](media/dashboard/dash_jam_heat_seed1007_p3_health.png) |

---

## Headline Quantitative Findings (`[SIM]`)

| Study / Benchmark | Key Verified Result | Dataset for Verification |
|---|---|---|
| **Deterministic Seed Proof** | Independent repeat of `seed = 1004` (`1,800` fixed `10 Hz` steps) produces byte-identical `1 Hz` CSV (`SHA-256: af9391ba9b339d1d...`) | [seed_1004_downpour_normal.csv](data/seed_1004_downpour_normal.csv) |
| **Live RTX Performance** | `32.0–33.2 FPS` mean (`18.0–20.4` 1% low), `2.50–2.67 GB` VRAM across all `6` live scenario families (`17–32` active NPCs, `QUALITY = "full"`) | [docs/02](docs/02-thailand-scenarios-and-rtx-outputs.md), [docs/04](docs/04-reproducibility-performance-and-limitations.md) |
| **54-Run Weather × Style Matrix** | `0` collisions across all `54` runs; `jam_heat` (`37.8 °C`) causes `3.0×` higher SOH fade (`5.46` vs. `1.80 ppm / 300 s`) and `2.5×` higher Wh/km (`341.1` vs. `137.7`) than `downpour`; `aggressive` driving increases SOH fade `+29.1%` over `eco` | [ev_weather_style_54runs.csv](data/ev_weather_style_54runs.csv) |
| **Full-Route (`20.66 km`) Weather** | `42 °C` tropical heat raises energy consumption `+33.7%` (`153.8` vs. `115.0 Wh/km`) as cabin HVAC + pack chiller absorb `40.4%` of total battery energy | [docs/03](docs/03-electrochemical-degradation-and-fastcharge.md) |
| **DC Fast-Charge (`12 -> 90% SOC`)** | Tropical heat shortens charge time slightly (`35.8` vs. `37.1 min`) under the SOC/T envelope but nearly doubles peak SEI rate (`11.9×` vs. `6.3×`) and drops grid efficiency (`89.2%` vs. `93.4%`) | [docs/03](docs/03-electrochemical-degradation-and-fastcharge.md) |
| **8-Year SOH Sensitivity** | Time to `80%` EOL ranges from `3.1 yr` (`eco`, `40 km/day`, `7 kW -> 80%`) down to `2.2 yr` (`aggressive`, `100%`) and `0.9 yr` (`ridehail`, `220 km/day`, `50 kW`) under assumed aging kinetics | [ev_soh_projection_8yr.csv](data/ev_soh_projection_8yr.csv) |

---

## Documentation Index

| Document | Contents |
|---|---|
| [docs/01-seed-based-architecture.md](docs/01-seed-based-architecture.md) | Single-seed deterministic mapping, `FixedStep` `10 Hz` decoupling, OpenUSD session-layer design (`VehicleMover`, `NpcPool`, `WeatherLive`), and the `20.66 km` Thailand road network |
| [docs/02-thailand-scenarios-and-rtx-outputs.md](docs/02-thailand-scenarios-and-rtx-outputs.md) | Complete gallery of all `6` live seed scenarios (`chase` & `dash` RTX captures), synchronized 3-page telemetry dashboards (`seed 1007` & `seed 1004`), and baked reference scenes |
| [docs/03-electrochemical-degradation-and-fastcharge.md](docs/03-electrochemical-degradation-and-fastcharge.md) | `96S x 60P` sodium-ion pack model, full-route weather partitioning, 54-run factorial degradation analysis, DC fast-charge comparison, 8-year SOH projections, and open GPE ESW conflict |
| [docs/04-reproducibility-performance-and-limitations.md](docs/04-reproducibility-performance-and-limitations.md) | SHA-256 determinism verification, CPU & RTX GPU benchmarks, L1–L6 verification status, scientific limitations, and peer-reviewed references |
| [data/README.md](data/README.md) | Dictionary and schema for all `8` published CSV datasets (`6` live `1 Hz` seed logs + `54`-run matrix + `8`-year SOH curves) |
| [ATTRIBUTION.md](ATTRIBUTION.md) | Third-party 3D visual asset credits (`Tesla Model 3` CC-BY-4.0, `Renderpeople` EULA) and software references |

---

## Citation

- **Author:** Bhumi
- **Citation Metadata:** [CITATION.cff](CITATION.cff)

All numerical values carry `[SIM]` provenance anchored to `[LIT]` and `[DES]` parameters; no physical road-test measurements (`[EXP]`) are claimed. Please review [docs/04-reproducibility-performance-and-limitations.md](docs/04-reproducibility-performance-and-limitations.md) before citing results.
