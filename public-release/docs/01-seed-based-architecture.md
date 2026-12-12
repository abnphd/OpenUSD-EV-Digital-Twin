# 01. Deterministic Seed-Based Architecture

## 1. Design Motivation

Reproducibility is a recurring weak point in real-time 3D electric vehicle simulators: frame-rate jitter alters physics step sizes, visual weather drifts from thermal boundary conditions, and scripted keyframes mask how driver behavior interacts with battery electrochemistry.

This architecture collapses scenario configuration into a **single deterministic integer seed** (`seed`). Given the same integer seed (and identical Python/BLAS runtime), headless batch simulations and live NVIDIA Omniverse Kit RTX runs step the exact same fixed-rate physics, experience identical traffic and climatic events, and emit **byte-identical 1 Hz telemetry CSVs**.

```mermaid
flowchart LR
    Seed["Single Integer Seed<br/>(e.g., 1004)"] --> Fam["Scenario Family & Traffic<br/>6 Thailand Regimes (IDM/MOBIL)"]
    Seed --> Wx["Weather Generator<br/>Ambient T, Rain mm/h, Wind, Solar"]
    Seed --> Style["Driver Profile<br/>eco | normal | aggressive"]

    Fam --> Step["FixedStep 10 Hz Engine<br/>5 Physics Ticks + Longitudinal EV"]
    Wx --> Step
    Style --> Step

    Step --> Bat["96S x 60P Na-Ion Pack Model<br/>Thermal + Cabin HVAC + Chiller"]
    Bat --> Chem["2 Hz Electrochemistry Logger<br/>Na-Plating Margin, SEI Rate, SOH Fade"]

    Step --> Snap["Double-Buffered Snapshot<br/>Alpha Interpolation"]
    Snap --> USD["OpenUSD Session Layer<br/>VehicleMover + NpcPool + WeatherLive"]
    USD --> RTX["NVIDIA Omniverse Kit RTX<br/>Live 3D Path-Traced Viewport"]

    Chem --> Dash["3-Page Telemetry Panel<br/>Driving | Chemistry | Health"]
    Chem --> CSV["Deterministic 1 Hz CSV<br/>(No Wall-Clock Columns)"]
```

## 2. Deterministic Seed Mapping

A single integer seed deterministically initializes three coupled generators without manual scene authoring:

1. **Scenario family and route entry (`START = "auto"`):** Maps the seed to one of six Thailand traffic/environment families (`jam_heat`, `downpour`, `highway_open`, `urban_commute`, `truck_convoy`, `mixed`). Urban and congested families begin at route station `s = 3 m` (city core), while expressway-oriented families (`highway_open`, `truck_convoy`) start cleanly on the multi-lane expressway section (`s = 8.8–9.2 km`) with a rolling start at `90%` of the `110 km/h` posted limit.
2. **Coupled weather state:** Generates ambient air temperature (`°C`), rainfall intensity (`mm/h`), water film thickness (`mm`), solar irradiance (`W/m^2`), and wind vector (`m/s`). The same weather state simultaneously drives:
   - **Vehicle & pack physics:** aerodynamic headwind drag, wet-pavement rolling resistance multiplier, reduced tire-road friction ($\mu$), driver speed envelope scaling, cabin solar heat load, HVAC compressor load, and battery chiller derating.
   - **Live OpenUSD RTX scene appearance (`WeatherLive`):** asphalt roughness (`0.93 -> 0.35`) and clearcoat reflectivity (`0.0 -> 0.55`) scaled to water film, sun and sky intensity scaled to solar irradiance, and a 900-drop 3D rain `PointInstancer` reseeded at `1 Hz` in the vehicle frame with active drop count proportional to rainfall rate.
3. **Driver profile:** Selects `eco`, `normal`, or `aggressive` longitudinal acceleration, following gap, and speed-envelope aggression (overridable explicitly when running controlled factorial sweeps).

## 3. Fixed-Step Decoupling from Viewport Frame Rate

To guarantee identical numerical trajectories whether executed headless (`~6x` faster than real time) or inside an interactive `32 FPS` RTX viewport:

- **Fixed 10 Hz simulation step (`DT = 0.1 s`, `5` internal physics sub-ticks per step):** Wall-clock frame intervals accumulate in a `FixedStep` accumulator (`max_steps = 8` catch-up guard).
- **Double-buffered pose interpolation:** Each `10 Hz` step emits an immutable `Snapshot` containing ego vehicle 6-DOF pose (`X, Z, heading, elevation, pitch, roll`) and active NPC states. Between steps, the Kit viewport interpolates smoothly using the residual accumulator fraction $\alpha \in [0, 1)$, preventing stutter while keeping physics independent of GPU frame timing.
- **Zero wall-clock leakage in logs:** Telemetry rows are flushed at exact simulation integer seconds (`t = 1.0, 2.0, ..., 180.0 s`) with no wall-clock latency columns, ensuring bit-exact CSV reproducibility.

## 4. Non-Destructive OpenUSD Session-Layer Architecture

All live updates in NVIDIA Omniverse Kit target the **OpenUSD session layer** (`stage.GetSessionLayer()`) inside batched `Sdf.ChangeBlock()` transactions, leaving base USD assets completely untouched on disk:

| Runtime Component | USD Scope (Session Layer) | Engineering Design Choice |
|---|---|---|
| `VehicleMover` | `/World/Vehicle` + `/World/Cameras/{chase,lowchase,dash}` | Moves the vehicle and cameras while `/World/Environment` (`~1,200` static prims) stays stationary. Eliminating per-frame world translation prevented Hydra/RTX scene re-ingestion stalls and lifted live viewport rates from `~3–4 FPS` to `32–33 FPS`. Chase camera yaw passes through a `0.45 s` low-pass filter for smooth cornering. |
| `NpcPool` | `/World/Environment/LiveTraffic/n_###` | Lazily pooled, instanceable references to brand-free Thailand NPC assets (`Mazda2/3`, `Golf7`, `Cruze`, `Ceed`, `Clio`, `Octavia`, `Amarok`, `Atlas`, `Sprinter`, `Transit`, `Scania`, `TIR`) with fictional Thai plates. Vehicles outside a `350 m` radius around the ego EV are toggled invisible and returned to the pool. |
| `WeatherLive` | `/World/Looks3/asphalt*/PBR`, `/World/Lighting/{Sun,Sky}`, `/World/Weather/Rain` | Updates road wetness and sky lighting at `2 Hz` and 3D rain streaks at `1 Hz` using absolute physical thresholds (`FILM_REF = 0.5 mm`, `SOLAR_REF = 850 W/m^2`, `RAIN_REF = 25 mm/h`). |
| `ev_logo_cover` | Session sublayer override | Conceals manufacturer emblems on the ego vehicle shell without modifying the underlying CC-BY-4.0 mesh. |

## 5. Thailand Composite Road Network

All six scenario families traverse the same continuous **`20.66 km`** Thailand-context road network (`49` road edges, `119` lanes, `177` junction connectors):

- **Urban & school zones:** signalized 4-way intersections, T-junctions, roundabouts, zebra crosswalks, roadside scooters and street stalls.
- **Arterial & expressway (`4.5 km`):** multi-lane highway merge/diverge ramps with `110 km/h` posted speed limits and mixed heavy-truck convoys.
- **Hill climb and descent (`2.0 km`):** tight curves (`R = 67–148 m`) and continuous `±6.6%` road grades exercising regenerative braking and pack thermal response.
- **Rural and village connectors:** two-lane roads transitioning back to urban traffic.
