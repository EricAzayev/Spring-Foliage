# 🌸 Spring Foliage Map

<div align="center">

**Watch spring sweep across the United States — from February buds to full June canopy.**

An interactive web map driven by 30 years of climate data, custom GPU rendering,
and a full data pipeline — from NOAA station observations to the browser.

[![Live Demo](https://img.shields.io/badge/🌐_Live_Demo-springfoliagemap.vercel.app-2ea44f)](https://springfoliagemap.vercel.app/)
[![React 19](https://img.shields.io/badge/React-19-61dafb)](https://react.dev/)
[![MapLibre GL](https://img.shields.io/badge/MapLibre-GL_JS-5c6bc0)](https://maplibre.org/)

![Spring foliage progression across the US](docs/demo/spring-sweep.gif)

*The 30-year bloom climatology, played back as a season — one timeline slider.*

</div>

---

## Why it exists

Fall foliage maps are everywhere. **Spring has none.** This is the counterpart:
the same "when do I go" utility, for the season that announces itself through
buds, blossoms, and the northward march of color — built end to end, from raw
NOAA station text files to a WebGL-powered map.

It's for **trail planners and wildflower chasers**, **photographers** timing
peak bloom, **educators** teaching phenology, and anyone who has ever googled
"when does spring start here."

---

## The features

### ⚡ Interactive in under a second

![Cold start — tiles in under a second](docs/demo/cold-start.gif)

The default render mode streams pre-baked CDN tiles, so the full map paints
immediately — before any heavy data downloads. The GeoTIFF engine only loads
if you explicitly ask for a dynamic render mode.

### 🍃 Seven stages, one slider

The slider drives a 30-year phenology model. Every pixel knows its historical
first-bloom day, and the current date classifies it through seven lifecycle
stages:

| Stage | Timeline | Color |
|---|---|---|
| None | > 15 days before bloom | 🟫 Dark brown |
| Budding | 10–15 days before | 🟤 Tan |
| First Leaf | 5–10 days before | 🟨 Yellow-green |
| **Bloom** | **Day of first bloom** | **🌸 Pink** |
| Peak Bloom | +3 days | 🟪 Magenta |
| Canopy | +10 days | 🟩 Bright green |
| Post-Bloom | +20 days | 🌲 Forest green |

### 🏔️ Draped over real terrain

![3D terrain reveal](docs/demo/terrain-3d.gif)

One toggle pitches the camera into a hillshaded 3D view — bloom data draped
over USGS SRTM elevation, on demand. Terrain loads lazily, so the 2D cold
start never pays for it.
<img width="1049" height="462" alt="SpringAndSnow" src="https://github.com/user-attachments/assets/e2c0ec4e-477d-435c-a6cc-a4e32382afc1" />


### ⚡ GPU mode — every day, computed live

![GPU mode scrubbing spring and snow with zero network latency](docs/demo/gpu-timelines.gif)

In GPU Mode, days aren't fetched — they're **computed in the browser**: WebGL
shaders sample the 30-year GeoTIFF directly, so timeline scrubbing has zero
network latency. Here, spring bloom (GPU) and snow depth (CDN tiles) advance
together across one season — in real time, on hardware.

### ❄️ Snow, synchronized

![Snow overlay over terrain](docs/demo/snow-melt.gif)

An independent snow-depth timeline (interpolated from daily NOAA snow
observations) layers over the same map — so you can watch the last snowpack
of the Rockies and Cascades melt as the bloom line pushes north. Flip to
**Spring and Snow** view to run both timelines side by side.

### 🎛️ Three render pipelines

| Mode | How it works | Best for |
|---|---|---|
| **Raster** *(default)* | Pre-rendered PNG tiles on CDN | Everyone — instant, mobile-friendly |
| **GPU** | WebGL shaders sample the GeoTIFF live | Desktop browsers, unlimited dates |
| **CPU** | Client-side GeoJSON grid generation | Debugging and non-WebGL fallbacks |
| **Spring + Snow** | Two rasters, two synchronized timelines | Watching melt chase bloom |

---

## How it works

```mermaid
flowchart LR
    A[NOAA NPN station<br/>observations] -->|parse + validate| B[Elevation regression<br/>+ Ordinary Kriging]
    B -->|30-year surfaces| D[GeoTIFFs<br/>SpringBloom_30yr.tif]
    D -->|2-mile grid cells | E[PNG tile pyramids<br/>Supabase CDN]
    D -->|lazy load| F[WebGL shader<br/>in-browser render]
    E --> G[MapLibre raster<br/>layer]
    H[NOHRSC snow depth<br/>daily reports] -->|kriging + melt mask| E
    G --> I[Map with 3D<br/>terrain + hillshade]
    F --> I
```

**The data pipeline** (all in this repo):

1. **Spring climatology** — NOAA National Phenology Network observations are
   parsed, elevation-regressed, and kriged into a 30-year average first-bloom
   surface (`client/public/SpringBloom_30yr.tif`).
2. **Tile generation** — a CUDA-accelerated generator (`.env` optional, CPU
   fallback included) bakes the surface into Web Mercator tile pyramids and
   publishes them to Supabase storage, including transparent placeholders for
   empty ocean tiles so the client never 404s mid-render.
3. **Snow surfaces** — daily NOHRSC snow-depth reports are kriged into
   per-day rasters, tiled, and published with a manifest the client uses to
   fail closed on missing dates.
4. **Rendering** — MapLibre composites tiles, hillshade and 3D terrain;
   browsers with NVIDIA hardware can switch to GPU mode and render any day
   live, straight from the GeoTIFF.

---

## Performance notes

- **Cold start** paints from CDN tiles only — GeoTIFF, terrain, and shaders
  load on demand (`<1s` to interactive)
- **Double-buffered tile slots** with epoch guards: day changes swap via
  `setTiles` (cache preserved), and stale async updates can never race each
  other
- **Retry-based overlays**: view/mode synchronizations retry on transient
  failures instead of dropping silently
- **Tile manifests fail closed** — unavailable dates are reported to the user
  instead of spamming broken-image errors
- Generated asset trees (`client/public/tiles`, `snow_tiles`) are gitignored;
  data regeneration scripts are self-contained

---

## 🚀 Quick start

```bash
git clone https://github.com/EricAzayev/Spring-Foliage.git
cd Spring-Foliage

# Frontend
cd client && npm install && npm run dev

# Data pipelines (optional — tiles already live on the CDN)
pip install -r spring_data_generator/requirements.txt
pip install -r snow_data_generator/requirements.txt
```

Optional Supabase env (analytics only — the map works without it):
see `client/.env.example`.

---

## Project structure

```
Spring-Foliage/
├── client/                        # React 19 + MapLibre frontend
│   ├── src/components/Map.jsx     # Map, render modes, tile pipeline
│   ├── src/utils/                 # WebGL processor, tile/manifest helpers
│   └── public/
│       ├── SpringBloom_30yr.tif   # 30-year bloom climatology (GeoTIFF)
│       ├── tiles/                 # Pre-rendered spring tiles (generated)
│       └── snow_tiles/            # Pre-rendered snow tiles (generated)
├── spring_data_generator/         # Bloom climatology → tiles (GPU + CPU)
├── snow_data_generator/           # NOAA snow depth → per-day tiles
├── docs/demo/                     # Demo clips used in this README
└── data.md                        # Detailed data lineage
```

---

## 🤝 Contributing

Ideas on the board (see `THINGS_TO_DO.md`): soil temperature and precipitation
data sources, mobile UX improvements, export-as-image, multi-year comparison.

## 📝 License

MIT — use it, remix it, credit where due.

## 🙏 Acknowledgments

- Climate data: NOAA National Phenology Network
- Snow depth: NOAA NOHRSC
- Terrain: AWS Terrarium (USGS SRTM)
- Boundaries: Natural Earth Data
