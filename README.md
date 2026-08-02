# Drone / UAS SIEM Use Cases

40 SIEM detection use cases across the full drone technology stack, structured layer-by-layer to match the operational data flow:

```
Drone (UAV)
     ├── RF Control Link
     ├── GPS/GNSS
     ├── Camera
     ├── Telemetry
     ▼
5G / LTE / Private 5G / Satellite
     ▼
Edge Gateway
     ▼
Mission Control
     ├── AI Analytics
     ├── Video Platform
     ├── SOC / SIEM
     └── Cloud
```

- `index.html` — the published, filterable use case library with two original SVG graphics: a data-flow stack diagram and an airframe schematic (GitHub Pages)
- `usecases.json` — the 40 detection use cases with log sources
- `categories.json` — all 10 stack-layer categories

Live site: https://laklubin.github.io/Drone-Specific-SIEM-Use-Cases/

**No official framework exists for this domain** — confirmed via research: only academic proposals exist for adapting MITRE ATT&CK to UAVs (e.g. RAND RR2972, university theses), none canonical or standardized the way SPARTA is for space or FiGHT is for telecom. This taxonomy is built directly from the architecture stack, grounded in real, well-documented UAS attack classes: GPS/GNSS spoofing and jamming, RF control-link hijacking and deauthentication, and unencrypted video/telemetry feed interception (a real, historically documented issue). Manufacturer supply-chain references reflect the real U.S. DHS Blue UAS program and NDAA Section 848.

All individual SIEM use cases, log-source mappings, and hero graphics are original work for this reference.

Maintained by LK for drone/UAS detection engineering reference.
