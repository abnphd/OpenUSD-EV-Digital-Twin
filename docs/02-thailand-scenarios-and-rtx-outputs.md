# 02. Thailand Scenarios, Live RTX Outputs, and 3-Page Telemetry

All visual outputs below were captured directly from **NVIDIA Omniverse Kit 110.4.1** (RTX path tracing, `QUALITY = "full"`, NVIDIA GeForce RTX 4060 Laptop GPU, 8 GB VRAM) with viewport debug gizmos and grids disabled. No offline post-processing or external compositing was applied to the RTX frames.

## 1. Six Live Seed-Based Scenarios (v3.4.1 Runtime)

Each scenario was initialized solely by passing its integer seed to the live simulation engine on the core Thailand road stage (`ev_drive3_core`). Live RTX frame rates and VRAM were recorded over active driving frames immediately prior to capture:

| Seed | Scenario Family | Style | Weather (`T` / Rain / Wind) | Capture State (`t`, `s`, `v`) | Active NPCs | Live RTX FPS (Mean / 1% Low) | Peak VRAM | 1 Hz Telemetry CSV |
|---:|---|---|---|---|---:|---:|---:|---|
| `1007` | `jam_heat` | `eco` | `37.1 °C` / `0.0 mm/h` / `2.0 m/s` | `58.8 s`, `113 m`, `18.3 km/h` | `32` | `32.2 / 18.0` | `2.50 GB` | [seed_1007_jam_heat_eco.csv](../data/seed_1007_jam_heat_eco.csv) |
| `1004` | `downpour` | `normal` | `24.6 °C` / `48.4 mm/h` / `4.5 m/s` | `72.6 s`, `225 m`, `33.6 km/h` | `20` | `33.2 / 20.3` | `2.52 GB` | [seed_1004_downpour_normal.csv](../data/seed_1004_downpour_normal.csv) |
| `1003` | `highway_open` | `normal` | `34.6 °C` / `0.0 mm/h` / `2.1 m/s` | `43.1 s`, `9.72 km`, `75.0 km/h` | `22` | `32.2 / 19.9` | `2.67 GB` | [seed_1003_highway_open_normal.csv](../data/seed_1003_highway_open_normal.csv) |
| `1005` | `urban_commute` | `normal` | `29.2 °C` / `0.0 mm/h` / `2.8 m/s` | `52.7 s`, `195 m`, `25.0 km/h` | `17` | `32.4 / 20.4` | `2.59 GB` | [seed_1005_urban_commute_normal.csv](../data/seed_1005_urban_commute_normal.csv) |
| `1002` | `truck_convoy` | `eco` | `28.1 °C` / `0.0 mm/h` / `3.6 m/s` | `42.7 s`, `9.57 km`, `67.2 km/h` | `28` | `32.0 / 18.9` | `2.52 GB` | [seed_1002_truck_convoy_eco.csv](../data/seed_1002_truck_convoy_eco.csv) |
| `1001` | `mixed` | `aggressive` | `37.4 °C` / `0.0 mm/h` / `1.2 m/s` | `62.1 s`, `218 m`, `35.2 km/h` | `22` | `32.3 / 19.1` | `2.57 GB` | [seed_1001_mixed_aggressive.csv](../data/seed_1001_mixed_aggressive.csv) |

### Expressway and Heavy-Traffic Regimes (`chase` Camera)

| Seed `1003` — `highway_open` (`34.6 °C`, `75.0 km/h`) | Seed `1002` — `truck_convoy` (`28.1 °C`, `67.2 km/h`) |
|---|---|
| ![Live RTX highway_open seed 1003](../media/rtx/live_highway_open_seed1003_chase.png) | ![Live RTX truck_convoy seed 1002](../media/rtx/live_truck_convoy_seed1002_chase.png) |

*Multi-lane Thailand expressway runs showing brand-free NPC fleets with fictional Thai license plates (`7ดจ 3944`), cargo trucks, overtaking lanes, and concealed ego emblems.*

### Urban, Congested Heat, and Monsoon Regimes (`chase` Camera)

| Seed `1005` — `urban_commute` (`29.2 °C`, Signalized Junction) | Seed `1007` — `jam_heat` (`37.1 °C`, Congested Stop-and-Go) |
|---|---|
| ![Live RTX urban_commute seed 1005](../media/rtx/live_urban_commute_seed1005_chase.png) | ![Live RTX jam_heat seed 1007](../media/rtx/live_jam_heat_seed1007_chase.png) |

| Seed `1004` — `downpour` (`24.6 °C`, `48.4 mm/h` Live Rain) | Seed `1001` — `mixed` (`37.4 °C`, Aggressive Transition) |
|---|---|
| ![Live RTX downpour seed 1004](../media/rtx/live_downpour_seed1004_chase.png) | ![Live RTX mixed seed 1001](../media/rtx/live_mixed_seed1001_chase.png) |

### Forward Driver Perspective (`dash` Camera)

| Seed `1003` — `highway_open` Forward Dash View | Seed `1004` — `downpour` Wet-Road Forward Dash View |
|---|---|
| ![Live RTX dash highway_open seed 1003](../media/rtx/live_highway_open_seed1003_dash.png) | ![Live RTX dash downpour seed 1004](../media/rtx/live_downpour_seed1004_dash.png) |

*Note how `WeatherLive` modifies road clearcoat/roughness and sky illumination directly from the physics weather state—producing dry sunlit asphalt on seed `1003` (`0 mm/h`) and specular wet reflections plus falling rain streaks on seed `1004` (`48.4 mm/h`).*

## 2. Synchronized Live HD Video Recordings (`1600x900`, `20 FPS`, `30 s`)

To demonstrate closed-loop synchronization between vehicle motion, live weather rendering, and electrochemical degradation without aspect-ratio distortion, three `30.0 s` (`600`-frame) H.264 MP4 clips were rendered natively at `1600x900` inside Omniverse Kit via `omni.videoencoding`. Each clip composites the 1:1 translucent English telemetry HUD across all three pages (**1 Driving** `0–10 s` → **2 Chemistry** `10–20 s` → **3 Health** `20–30 s`) over the live RTX viewport:

| Clip | Seed & Family | Simulated Window | Duration & Size | Direct Link |
|---|---|---|---:|---|
| Expressway Overtaking | `1003` — `highway_open` (`normal`, `34.6 °C`) | `t = 36.0 -> 66.0 s` (`74–78 km/h`) | `30.0 s` (`7.90 MB`) | [live_highway_open_seed1003.mp4](../media/video/live_highway_open_seed1003.mp4) |
| Tropical Monsoon Rain | `1004` — `downpour` (`normal`, `24.6 °C`, `48.4 mm/h`) | `t = 70.0 -> 100.0 s` (`30–39 km/h`) | `30.0 s` (`7.91 MB`) | [live_downpour_seed1004.mp4](../media/video/live_downpour_seed1004.mp4) |
| Congested Tropical Heat | `1007` — `jam_heat` (`eco`, `37.1 °C`) | `t = 94.0 -> 124.0 s` (`18–26 km/h`) | `30.0 s` (`7.54 MB`) | [live_jam_heat_seed1007.mp4](../media/video/live_jam_heat_seed1007.mp4) |

## 3. Synchronized 3-Page Telemetry Panels

The live telemetry system exposes three synchronized views driven by the same `10 Hz` vehicle and `2 Hz` electrochemistry buffers (`Driving`, `Chemistry`, `Health`). Below are the exact panels rendered from two contrasting live seeds—tropical congestion heat (`seed 1007`) and heavy monsoon rain (`seed 1004`):

### Seed `1007` — `jam_heat` (`eco`, `37.1 °C` Ambient, `38.4 °C` Pack)

| Page 1 — Driving & Power Decomposition | Page 2 — Pack Electrochemistry | Page 3 — State of Health & Attribution |
|---|---|---|
| ![Dashboard driving seed 1007](../media/dashboard/dash_jam_heat_seed1007_p1_driving.png) | ![Dashboard chemistry seed 1007](../media/dashboard/dash_jam_heat_seed1007_p2_chemistry.png) | ![Dashboard health seed 1007](../media/dashboard/dash_jam_heat_seed1007_p3_health.png) |

*Under `37.1 °C` congestion, cabin HVAC alone draws `2.0 kW` (`54%` of total battery power) while pack temperature reaches `38.4 °C`, elevating the SEI growth rate to `2.52×` the `25 °C` reference baseline even under an `eco` driving profile.*

### Seed `1004` — `downpour` (`normal`, `24.6 °C` Ambient, `48.4 mm/h` Rain)

| Page 1 — Driving & Wet-Grip Envelope | Page 2 — Pack Electrochemistry | Page 3 — State of Health & Attribution |
|---|---|---|
| ![Dashboard driving seed 1004](../media/dashboard/dash_downpour_seed1004_p1_driving.png) | ![Dashboard chemistry seed 1004](../media/dashboard/dash_downpour_seed1004_p2_chemistry.png) | ![Dashboard health seed 1004](../media/dashboard/dash_downpour_seed1004_p3_health.png) |

*Under `48.4 mm/h` monsoon rain, wet-pavement friction drops to $\mu = 0.67$ (capping the driver speed envelope to `42 km/h`) while the cool `24.6 °C` pack keeps SEI growth near baseline (`0.97–1.0×`).*

## 4. Baked Reference Scenes (Animated Pedestrians & DC Fast-Charge Bay)

Because live mode currently spawns vehicles and dynamic weather without animated sidewalk pedestrians, two baked v3.2 reference stages complement the live seed captures:

| Baked `evening_downpour` (`2.70 GB` VRAM, Umbrella Pedestrians) | Baked `fastcharge_station` (`2.66 GB` VRAM, `50 kW` Bay) |
|---|---|
| ![Baked RTX evening downpour with umbrella pedestrians](../media/rtx/baked_downpour_v32_chase.png) | ![Baked RTX DC fast charge station bay](../media/rtx/baked_fastcharge_station_hero.png) |

*Left: Baked wet-evening Thailand street scene featuring glossy path-traced reflections and umbrella-carrying pedestrians (`Renderpeople` visual assets, non-redistributed). Right: Dedicated DC fast-charging bay (`12% -> 90% SOC` simulation at `×60` time compression; see [docs/03-electrochemical-degradation-and-fastcharge.md](03-electrochemical-degradation-and-fastcharge.md)).*
