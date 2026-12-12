# Third-Party Asset Attribution

This repository publishes technical documentation, rendered visual frames, and CSV simulation datasets only. No third-party 3D geometry, textures, USD files, or binary assets are redistributed here.

Where rendered NVIDIA Omniverse RTX frames depict third-party 3D models inside the virtual road environment, upstream authorship and license conditions are recorded below.

## Visual Assets Appearing in Rendered Frames

| Asset | Rendered Frames | Upstream Author / Source | License / Terms | Notes |
|---|---|---|---|---|
| Tesla 2018 Model 3 (ego EV body shell) | All `media/rtx/*_chase.png`, `media/rtx/baked_fastcharge_station_hero.png`, and `media/video/*.mp4` | Ameer Studio — [Sketchfab model](https://sketchfab.com/3d-models/tesla-2018-model-3-5ef9b845aaf44203b6d04e2c677e444f) | **CC-BY-4.0** | Base mesh/textures unmodified; manufacturer emblems are concealed non-destructively via a USD override layer (`ev_logo_cover`) while retaining full CC-BY-4.0 authorship credit. |
| Pedestrian characters | `media/rtx/baked_downpour_v32_chase.png` and urban street renders | Renderpeople (free models) | Renderpeople EULA | Visual rendering permitted; redistribution of raw, derived, or modified 3D geometry/rig data is prohibited and strictly excluded from this repository. |
| Background NPC vehicles and road environment props | Street, intersection, expressway, and charging-bay renders | Third-party Sketchfab packs | See note below | Used strictly as non-redistributed background scenery in rendered frames. Manufacturer badges on NPC body atlases are removed and license plates are replaced with fictional Thai-format private plates. |

## Software & Open Standards Referenced

- **OpenUSD** (Universal Scene Description, Pixar Animation Studios) — non-destructive session-layer composition (`pxr` / `Sdf.ChangeBlock`).
- **NVIDIA Omniverse Kit 110.4.1** — real-time RTX path-traced viewport rendering and `omni.ui` telemetry integration.

## Scientific Literature Sources

Peer-reviewed references anchoring vehicle rolling resistance, sodium-ion cell sizing, and electrochemical limits are listed in [docs/04-reproducibility-performance-and-limitations.md](docs/04-reproducibility-performance-and-limitations.md).
