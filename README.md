# TechShoor Agri — Applied Research in Satellite Imagery & Agricultural AI

**TechShoor Agri** is an applied research group studying the intersection of multi-spectral satellite remote sensing, deep learning, and precision agriculture for Pakistan and beyond.

---

## 🛰️ Flagship Research: GeoAgri-Act

*Master's research at FAST-NUCES Karachi, supervised by Dr. Muhammad Farrukh Shahid · In active development*

Pakistan's farms are small, and no farmer can walk every row every day. Satellites pass overhead every few days and see light our eyes can't — light that shows trouble before it shows in the field. **GeoAgri-Act** studies how to turn that light into a plain-language answer a farmer can read:

1. **Crop vigour** — which parts of a field are thriving and which are falling behind.
2. **Water stress, floods and rivers** — thirsty crops spotted early; rising water seen across a season.
3. **Answers in plain language** — ask a question about a field, get a clear answer back.

Field actions (irrigation alerts, pump control, boundary sensing) are **designed, not yet built**.

---

## 🗺️ Open Benchmark: PakAgri-GeoTIFF-VQA

An open set of satellite images of farms, each paired with questions and plain answers, so anyone can test how well a system reads a field. Regions:
* **Punjab**
* **Sindh**
* **Khyber Pakhtunkhwa (KP)**

---

## 🎬 Films

Three short films play in one shared on-page player (`#films`, plus the hero's "Watch the film" button):

| Film | Length | Audio | Files (under `media/v1/`) |
|---|---|---|---|
| From orbit to field (GeoAgri-Act) | 1:15 | Narrated, English captions | `films/act-{1080,720}.mp4`, `posters/act.webp`, `captions/act.en.vtt` |
| Karachi at 3 metres (PlanetScope) | 1:45 | Narrated, English captions | `films/planet-{1080,720}.mp4`, `posters/planet.webp`, `captions/planet.en.vtt` |
| What becomes possible | 1:00 | Music only | `films/capabilities-{1080,720}.mp4`, `posters/capabilities.webp` |

The hero is a muted loop (`hero/act-loop-1280.webm` AV1, `hero/act-loop-1280.mp4`, `hero/act-loop-854.mp4` for phones, poster `posters/act-loop.webp`). It shows the poster only for reduced motion, Save-Data, or screens under 480 px, and pauses when off-screen or when the tab is hidden.

Credits: Contains modified Copernicus Sentinel data 2022–2026, processed via Microsoft Planetary Computer · PlanetScope imagery © Planet Labs PBC.

---

## 🌱 Interactive Research Prototypes

### Leaf-Level Crop Disease Classifiers (`portal.techshoor.com`)
* **Strawberry** — Leaf Scorch, Leaf Blight
* **Mango** — Anthracnose, Powdery Mildew
* **Potato** — Early Blight, Late Blight
* **Apple** — Apple Scab, Cedar Rust
* **Cherry** — Powdery Mildew, Leaf Spot
* **Corn** — Common Rust, Northern Leaf Blight
* **Grape** — Black Rot, Esca, Leaf Blight
* **Tomato** — Late Blight, Yellow Leaf Curl

### Field-Scale Remote Sensing Prototypes
1. **Plant Health Analysis** (`/PlantHealth`) — Canopy vigor & NDVI/NDRE monitoring.
2. **Water-Stress Detection** (`/PlantStressReport`) — Early hydration stress zone mapping.
3. **Water-Use Mapping** (`/WaterReport`) — Irrigation efficiency & evapotranspiration insights.
4. **Fertilizer & Nutrient Mapping** (`/FertilizerReport`) — Spatial nutrient gap detection.

---

## 🚀 Deployment & Structure

A zero-dependency single-page document (`techshoor-agri.html`) with inline CSS/JS and Schema.org JSON-LD (`ResearchOrganization`, `ResearchProject`, `Dataset`). Video and posters are served from a CDN.

* `techshoor-agri.html` — markup, styles and scripts.
* `image.png` — social share image (Open Graph / Twitter) only. `image.webp` is no longer used by the page.
* `vercel.json` — Vercel rewrite (`/` → `/techshoor-agri.html`) and immutable caching headers.

### Media CDN

Every media URL uses the placeholder host `MEDIA_CDN_PLACEHOLDER` (the `MEDIA` constant in the script, plus the hero `<video>`, film posters, the poster preload and the preconnect). Swap in the CloudFront domain with one command:

```bash
sed -i 's/MEDIA_CDN_PLACEHOLDER/dxxxxxxxxxxxx.cloudfront.net/g' techshoor-agri.html
```

The CDN must send `Access-Control-Allow-Origin` for the site's origin: the videos load with `crossorigin="anonymous"` so captions work.

### Local Preview
```bash
python3 -m http.server 8000
# Open http://localhost:8000/techshoor-agri.html
```

---

## 📬 Contact

* **Lead Researcher:** Muhammad Azhar
* **Email:** [azharthegeek@gmail.com](mailto:azharthegeek@gmail.com)
* **Location:** Karachi, Pakistan
