<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,40:1D4ED8,75:06B6D4,100:22C55E&height=240&section=header&text=People%20Tracking%20%26%20Occupancy%20Analytics&fontSize=40&fontColor=ffffff&fontAlignY=36&desc=Real-time%20detection%20%E2%80%A2%20Multi-object%20tracking%20%E2%80%A2%20Zone-based%20insights&descSize=18&descAlignY=56&animation=fadeIn" width="100%" alt="banner"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=2800&pause=800&color=06B6D4&center=true&vCenter=true&width=680&lines=%F0%9F%91%81%EF%B8%8F+Detect+every+person+with+YOLOv8;%F0%9F%86%94+Track+them+with+persistent+IDs+(DeepSORT);%F0%9F%97%BA%EF%B8%8F+Count+occupancy+zone+by+zone;%F0%9F%93%88+Find+peak+times+%26+unique+visitors;%F0%9F%93%84+Export+everything+to+CSV" alt="typing animation"/>

<br/>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![YOLOv8](https://img.shields.io/badge/YOLOv8-Ultralytics-00FFFF?style=for-the-badge&logo=yolo&logoColor=black)
![DeepSORT](https://img.shields.io/badge/DeepSORT-Tracking-22C55E?style=for-the-badge)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)

![Computer Vision](https://img.shields.io/badge/Domain-Computer%20Vision-1D4ED8?style=flat-square)
![Retail Analytics](https://img.shields.io/badge/Use%20case-Retail%20Analytics-F59E0B?style=flat-square)
![Status](https://img.shields.io/badge/Status-Working-22C55E?style=flat-square)

</div>

---

## 🎯 What does it do?

> **Point it at surveillance footage and it tells you _who_ is _where_, _how many_ people are in each zone, and _when_ each zone was busiest — frame by frame.**

This project combines **YOLOv8** person detection with **DeepSORT** multi-object tracking to follow every person through a scene with a stable ID. The frame is split into four store zones — **Entrance, Checkout, Aisle Left, Aisle Right** — and the system continuously measures live occupancy, unique visitors and peak crowding, then saves an annotated video and a CSV log you can analyse later.

<div align="center">

| 👁️ Detect | 🆔 Track | 🗺️ Zone | 📊 Analyse | 💾 Export |
|:---:|:---:|:---:|:---:|:---:|
| YOLOv8 finds every person in each frame | DeepSORT keeps the same ID per person | Foot position decides which zone they're in | Live counts, unique visitors, peak times | Annotated video + occupancy CSV |

</div>

---

## 📸 See it in action

<div align="center">

<img src="output/output%20ss/output%20ss1.png" width="90%" alt="Annotated output: people boxed with IDs inside four colour-coded zones"/>

<sub>🟩 bounding box + tracking ID &nbsp;•&nbsp; 🔴 foot point used for zone assignment &nbsp;•&nbsp; 🟦 zone borders &nbsp;•&nbsp; 🟨 live occupancy per zone</sub>

🎥 **[Watch the full annotated output video](output/output_video.mp4)**

</div>

---

## 🔄 How the pipeline works

```mermaid
flowchart LR
    A[🎥 Input video]:::blue --> B[🖼️ Read & resize<br/>frame to 640×480]:::slate
    B --> C[👁️ YOLOv8n<br/>person detection]:::cyan
    C --> D[🆔 DeepSORT<br/>tracking]:::green
    D --> E[🔴 Foot point<br/>bottom-centre of box]:::red
    E --> F[🗺️ Zone check]:::amber
    F --> G[📊 Counts · unique visitors<br/>· peak occupancy]:::purple
    G --> H[🎞️ Annotated video]:::blue
    G --> I[📄 occupancy_log.csv]:::green
    G --> J[🖨️ Final analytics report]:::amber

    classDef blue fill:#DBEAFE,stroke:#1D4ED8,stroke-width:2px,color:#1E3A8A
    classDef slate fill:#F1F5F9,stroke:#475569,stroke-width:2px,color:#0F172A
    classDef cyan fill:#CFFAFE,stroke:#06B6D4,stroke-width:2px,color:#164E63
    classDef green fill:#DCFCE7,stroke:#22C55E,stroke-width:2px,color:#14532D
    classDef red fill:#FEE2E2,stroke:#EF4444,stroke-width:2px,color:#7F1D1D
    classDef amber fill:#FEF3C7,stroke:#F59E0B,stroke-width:2px,color:#78350F
    classDef purple fill:#EDE9FE,stroke:#8B5CF6,stroke-width:2px,color:#4C1D95
```

---

## 🗺️ Zone layout

The 640 × 480 frame is divided into four logical zones based on the observed store layout and movement patterns:

<div align="center">

<table>
<tr>
<td align="center" width="260" height="110" bgcolor="#DBEAFE">🚪 <b>Entrance</b><br/><sub>(0, 0) → (320, 240)</sub></td>
<td align="center" width="260" height="110" bgcolor="#FEF3C7">🛒 <b>Checkout</b><br/><sub>(320, 0) → (640, 240)</sub></td>
</tr>
<tr>
<td align="center" width="260" height="110" bgcolor="#DCFCE7">⬅️ <b>Aisle Left</b><br/><sub>(0, 240) → (320, 480)</sub></td>
<td align="center" width="260" height="110" bgcolor="#EDE9FE">➡️ <b>Aisle Right</b><br/><sub>(320, 240) → (640, 480)</sub></td>
</tr>
</table>

</div>

> [!TIP]
> Zones live in a simple dictionary in `src/main.py` — change the coordinates to fit any camera view or store layout.

---

## 📊 Sample results

From the included sample run (`output/occupancy_log.csv`):

```mermaid
xychart-beta
    title "Peak occupancy per zone (people)"
    x-axis ["Entrance", "Checkout", "Aisle Left", "Aisle Right"]
    y-axis "People" 0 --> 20
    bar [15, 18, 6, 5]
```

<div align="center">

| Zone | 🔝 Peak occupancy | 📉 Average occupancy | 🔥 Busyness |
|:---|:---:|:---:|:---|
| 🛒 **Checkout** | **18** | 12.9 | 🟥🟥🟥🟥🟥 |
| 🚪 **Entrance** | **15** | 12.7 | 🟥🟥🟥🟥🟧 |
| ⬅️ **Aisle Left** | **6** | 4.1 | 🟨🟨 |
| ➡️ **Aisle Right** | **5** | 4.1 | 🟨🟨 |

</div>

💡 **Insight:** the top half of the scene (Entrance & Checkout) carries roughly **3× the crowd** of the aisles — exactly the kind of signal a store could use for staffing or layout decisions.

---

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 🧠 Detection & tracking
- ⚡ Real-time person detection with **YOLOv8n**
- 🆔 Multi-object tracking with **DeepSORT**
- 🔁 Persistent IDs that survive short occlusions
- ✅ Only **confirmed** tracks are counted

</td>
<td width="50%" valign="top">

### 📈 Analytics
- 👥 Live occupancy count per zone
- 🧍 Unique visitors per zone
- 🔝 Peak occupancy **and** the time it happened
- 📄 Frame-level occupancy log (CSV)
- 🎞️ Annotated output video

</td>
</tr>
</table>

---

## 🧗 Challenges & how I solved them

| 😓 Challenge | 💡 Solution |
|:---|:---|
| 🔀 **ID switches** when people overlap or get occluded | ⏳ Increased DeepSORT `max_age` to 30 frames so tracks survive brief disappearances |
| 📐 **Zone boundary overlap** — a tall box can span two zones | 🦶 Use the **bottom-centre (foot) point** of each box to decide the zone |
| 🎯 **Unstable tracking** from noisy, flickering detections | ✅ Count only **confirmed** tracks, ignoring tentative ones |

---

## 🚀 Getting started

**1️⃣ Clone the repo**

```bash
git clone https://github.com/github042project/Real-Time-People-Tracking-Zone-Based-Occupancy-Analytics.git
cd Real-Time-People-Tracking-Zone-Based-Occupancy-Analytics
```

**2️⃣ Install dependencies**

```bash
pip install ultralytics deep-sort-realtime opencv-python pandas
```

**3️⃣ Run it** (from inside `src/`, since paths are relative)

```bash
cd src
python main.py
```

> [!NOTE]
> The YOLOv8n weights (`yolov8n.pt`) are downloaded automatically by Ultralytics on the first run. Press **`q`** in the preview window to stop early.

---

## 📂 Project structure

```text
📦 Real-Time-People-Tracking-Zone-Based-Occupancy-Analytics
├── 🎥 input/
│   └── video.mp4               sample surveillance footage
├── 📊 output/
│   ├── output_video.mp4        annotated result
│   ├── occupancy_log.csv       frame · time · zone · occupancy
│   └── output ss/              screenshots
├── 🐍 src/
│   └── main.py                 detection → tracking → zone analytics
└── 📘 README.md
```

### 📄 What the CSV looks like

| frame | time_sec | zone | occupancy |
|:---:|:---:|:---|:---:|
| 1 | 0.04 | Entrance | 0 |
| 1 | 0.04 | Checkout | 0 |
| … | … | … | … |

---

## 🛣️ Ideas for the future

- [ ] 🔥 Heatmaps of where people spend the most time
- [ ] ⏱️ Dwell time per person per zone
- [ ] ↔️ Entry / exit line counting
- [ ] 🖱️ Draw custom polygon zones with the mouse
- [ ] 📺 Live dashboard (Streamlit) fed from an RTSP camera

---

<div align="center">

## 💙 Author

<img src="https://img.shields.io/badge/Built%20by-Garvita-1D4ED8?style=for-the-badge&logo=github&logoColor=white" alt="Built by Garvita"/>

**Garvita** · [@github042project](https://github.com/github042project)

*If you found this project useful, drop a ⭐ — it means a lot!*

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:22C55E,25:06B6D4,60:1D4ED8,100:0F172A&height=120&section=footer" width="100%" alt="footer"/>
