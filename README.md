<p align="center">
  <img src="assets/readme/banner.png" alt="Sanitation and public health correlation mapping banner" width="100%">
</p>

<p align="center">
  <a href="https://ieeexplore.ieee.org/document/11508588"><img src="https://img.shields.io/badge/IEEE%20Xplore-Published-00629B?logo=ieee&logoColor=white" alt="IEEE Xplore"></a>
  <img src="https://img.shields.io/badge/ICACA-2026-red" alt="ICACA 2026">
  <img src="https://img.shields.io/badge/Python-Data%20Analysis-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/GIS-Spatial%20Analysis-2ea44f" alt="GIS">
  <img src="https://img.shields.io/badge/Research-Public%20Health-blue" alt="Public health">
  <img src="https://img.shields.io/badge/Status-Completed-success" alt="Completed">
</p>

<h3 align="center">🚰 A data-driven, district-level study of how sanitation access shapes public health across Tamil Nadu.</h3>

---

## 📌 Table of contents

- [📖 Overview](#-overview)
- [🏆 Publication](#-publication)
- [🎯 Research objectives](#-research-objectives)
- [❓ Problem statement](#-problem-statement)
- [🏗️ Research architecture](#️-research-architecture)
- [🔬 Methodology](#-methodology)
- [📊 Key findings](#-key-findings)
- [🗺️ Visualizations](#️-visualizations)
- [📌 Policy recommendations](#-policy-recommendations)
- [🛠️ Tech stack](#️-tech-stack)
- [📂 Project structure](#-project-structure)
- [⚙️ Getting started](#️-getting-started)
- [🔮 Future work](#-future-work)
- [👥 Authors](#-authors)

---

## 📖 Overview

Access to proper sanitation is a critical driver of public health, environmental sustainability and social well-being. Under initiatives such as the **Swachh Bharat Mission (SBM)**, India has transformed its sanitation infrastructure – and this study measures how that progress connects to real health outcomes across the districts of Tamil Nadu.

The research combines four complementary lenses:

| | Approach | What it delivers |
|:---:|---|---|
| 📊 | **Statistical analysis** | District-level comparisons and trends |
| 🔗 | **Correlation analysis** | Strength of links between sanitation and health indicators |
| 📉 | **Regression modelling** | Combined effect of sanitation, literacy and income |
| 🗺️ | **GIS mapping** | Spatial hotspots and regional patterns |

The result is an evidence base that helps policymakers target sanitation and healthcare interventions where they matter most.

---

## 🏆 Publication

> 🎉 **Presented at the IEEE International Conference on Advances in Computer Applications (ICACA 2026), March 2026, and published in the IEEE Xplore Digital Library after peer review.**

| Item | Details |
|---|---|
| 🏛️ Conference | IEEE International Conference on Advances in Computer Applications (ICACA 2026) |
| 🎤 Presented | March 2026 |
| 📚 Published in | IEEE Xplore Digital Library |
| 🖨️ Publisher | IEEE |
| 🧭 Research area | Public Health Analytics · GIS · Data Science · Spatial Analysis |
| 🔗 Paper | [ieeexplore.ieee.org/document/11508588](https://ieeexplore.ieee.org/document/11508588) |

---

## 🎯 Research objectives

1. 🚽 **Analyse** sanitation accessibility across Tamil Nadu districts.
2. 🔗 **Evaluate** the relationship between sanitation access and public health outcomes.
3. 🗺️ **Identify** regional patterns through GIS-based mapping.
4. 📉 **Quantify** effects with correlation and multiple regression analysis.
5. 📑 **Generate** evidence-based insights for policy formulation.

---

## ❓ Problem statement

Tamil Nadu has made major progress in sanitation infrastructure, yet health outcomes still vary between districts. This study examines the factors behind that variation:

- 🚻 Unequal sanitation access between regions
- 🌾 Persistence of open defecation practices
- 💧 Prevalence of waterborne disease
- 👶 Infant mortality patterns
- 💰 Socio-economic factors that shape sanitation adoption

Understanding these links is the foundation for targeted, sustainable public health action.

---

## 🏗️ Research architecture

```mermaid
flowchart LR
    subgraph SRC["📥 Data sources"]
        A1["NFHS<br/>health survey"]
        A2["Swachh Bharat<br/>Mission"]
        A3["Census<br/>data"]
        A4["District health<br/>reports"]
        A5["TN Open Data<br/>Portal"]
    end

    subgraph PREP["🧹 Preprocessing"]
        B["Cleaning · missing values<br/>standardisation · integration<br/>feature validation"]
    end

    subgraph ANALYSIS["🔬 Analysis"]
        C1["🔗 Pearson<br/>correlation"]
        C2["📉 Multiple linear<br/>regression"]
        C3["🗺️ GIS spatial<br/>mapping"]
        C4["📈 Trend &<br/>district comparison"]
    end

    subgraph OUT["📑 Outputs"]
        D1["Correlation heatmaps<br/>& charts"]
        D2["District hotspot<br/>maps"]
        D3["Policy<br/>recommendations"]
    end

    A1 & A2 & A3 & A4 & A5 --> B
    B --> C1 & C2 & C3 & C4
    C1 & C4 --> D1
    C3 --> D2
    C1 & C2 & C3 --> D3

    style SRC fill:#eef6ff,stroke:#257de0
    style PREP fill:#fff8e6,stroke:#f2a600
    style ANALYSIS fill:#fff4ec,stroke:#f47230
    style OUT fill:#ecfbf5,stroke:#00b894
```

---

## 🔬 Methodology

```mermaid
flowchart TB
    S1["1️⃣ Data collection<br/>5 official government & health sources"] --> S2["2️⃣ Data preprocessing<br/>clean · impute · standardise · merge"]
    S2 --> S3["3️⃣ Statistical analysis<br/>Pearson correlation + multiple regression"]
    S3 --> S4["4️⃣ GIS analysis<br/>district maps · vulnerability · hotspots"]
    S4 --> S5["5️⃣ Insights<br/>findings + policy recommendations"]
    S5 --> S6["🏆 IEEE ICACA 2026<br/>presentation & publication"]

    classDef step fill:#eef6ff,stroke:#257de0,color:#191919
    classDef done fill:#ecfbf5,stroke:#00b894,color:#191919
    class S1,S2,S3,S4,S5 step
    class S6 done
```

### 1️⃣ Data collection
Data was gathered from official government and public health sources:

| Source | Contribution |
|---|---|
| 🏥 National Family Health Survey (NFHS) | Health and sanitation indicators |
| 🚽 Swachh Bharat Mission (SBM) | Toilet coverage and usage |
| 👪 Census of India | Population, literacy and household data |
| 📋 District Health Reports | Infant mortality and disease incidence |
| 🌐 Tamil Nadu Government Open Data Portal | District-level supporting data |

### 2️⃣ Data preprocessing
🧹 Data cleaning → 🩹 missing-value handling → 📏 standardisation → 🔗 dataset integration → ✅ feature validation

### 3️⃣ Statistical analysis

**🔗 Pearson correlation** between:

```mermaid
flowchart LR
    SC["🚽 Sanitation coverage"] --- OD["🌾 Open defecation rate"]
    SC --- IMR["👶 Infant mortality rate"]
    SC --- WD["💧 Waterborne disease incidence"]
    OD --- IMR
    OD --- WD
```

**📉 Multiple linear regression** modelling the combined influence of:

```mermaid
flowchart LR
    X1["🚽 Sanitation coverage"] --> Y["🏥 Public health<br/>outcomes"]
    X2["📚 Literacy rate"] --> Y
    X3["💰 Income level"] --> Y
```

### 4️⃣ GIS analysis
- 🗺️ Mapping district-level sanitation coverage
- ⚠️ Identifying vulnerable regions
- 🎨 Visualising health disparities
- 🎯 Supporting targeted intervention planning

---

## 📊 Key findings

| | Finding |
|:---:|---|
| ✅ | **Sanitation drives health.** Improved sanitation coverage is associated with better public health outcomes. |
| 👶 | **Lower infant mortality.** Districts with higher sanitation access generally report lower infant mortality rates. |
| 🧠 | **Usage matters as much as infrastructure.** Behaviour change is the next lever beyond toilet construction. |
| 📚 | **Socio-economic influence.** Literacy and income significantly shape sanitation adoption and usage. |
| 🗺️ | **Clear spatial clusters.** GIS mapping pinpointed the district clusters where focused intervention will have the most impact. |

---

## 🗺️ Visualizations

<table>
  <tr>
    <td align="center" width="50%">
      <img src="visualizations/Correlation_Matrix.png" alt="Correlation matrix" width="100%"><br>
      <b>🔗 Correlation matrix</b><br>
      <sub>Relationships between sanitation indicators and health outcomes</sub>
    </td>
    <td align="center" width="50%">
      <img src="visualizations/GIS_Correlation_Mapping.png" alt="GIS correlation mapping" width="100%"><br>
      <b>🗺️ GIS correlation mapping</b><br>
      <sub>District-level sanitation and health patterns</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="visualizations/District_Wise_Toilet_Coverage.png" alt="District-wise toilet coverage" width="100%"><br>
      <b>🚽 District-wise toilet coverage</b><br>
      <sub>Sanitation access across Tamil Nadu districts</sub>
    </td>
    <td align="center" width="50%">
      <img src="visualizations/Toilet_Coverage_vs_IMR.png" alt="Toilet coverage versus infant mortality rate" width="100%"><br>
      <b>👶 Toilet coverage vs infant mortality</b><br>
      <sub>Sanitation infrastructure and health outcomes</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="visualizations/TamilNadu_Toilet_Coverage_Trend.png" alt="Tamil Nadu toilet coverage trend" width="100%"><br>
      <b>📈 Toilet coverage trend</b><br>
      <sub>State-wide progress over time</sub>
    </td>
    <td align="center" width="50%">
      <img src="visualizations/Data_Analysis.png" alt="Data analysis overview" width="100%"><br>
      <b>📊 Data analysis overview</b><br>
      <sub>Summary of the analytical results</sub>
    </td>
  </tr>
</table>

---

## 📌 Policy recommendations

| | Recommendation |
|:---:|---|
| 🚻 | **Focus beyond infrastructure** – prioritise sanitation *usage* and behaviour change alongside construction targets. |
| 📚 | **Strengthen awareness programmes** – expand hygiene education and sanitation campaigns. |
| 🏥 | **Integrate health & sanitation planning** – align healthcare initiatives with sanitation improvement programmes. |
| 🛰️ | **Use GIS-based monitoring** – continuous spatial monitoring for resource allocation and intervention planning. |
| 👩 | **Gender-sensitive sanitation** – design programmes around women's safety and accessibility. |

```mermaid
flowchart LR
    A["🗺️ GIS identifies<br/>priority districts"] --> B["🚻 Targeted infrastructure<br/>+ behaviour change"]
    B --> C["📚 Awareness &<br/>hygiene education"]
    C --> D["🏥 Integrated health<br/>monitoring"]
    D --> A
```

---

## 🛠️ Tech stack

| Layer | Tools |
|---|---|
| 🐍 Language | Python |
| 📊 Data handling | pandas, NumPy, OpenPyXL, Microsoft Excel |
| 📈 Statistics & modelling | SciPy, scikit-learn |
| 🗺️ GIS & mapping | GeoPandas, Folium |
| 🎨 Visualisation | Matplotlib, Seaborn, Plotly |
| 📓 Environment | Jupyter Notebook |

---

## 📂 Project structure

```text
Correlation-Mapping-Sanitation-TN/
├── 📘 README.md
├── 📗 DATASET.md                      Dataset documentation
├── 📋 requirements.txt
├── 📦 datasets/
│   ├── TamilNadu_38District_Dataset.xlsx
│   ├── Expanded_Sanitation_Dataset.xlsx
│   ├── TamilNadu_GIS_Ready.csv
│   └── TamilNadu_ML_1000Records.csv
├── 📄 paper/
│   ├── MPCON_FINAL_IEEE.pdf
│   └── IEEE_Correlation_Mapping_of_Sanitation_Access.pdf
├── 🎤 presentation/
│   ├── Research_Paper_Presentation.pptx
│   └── MPCON_FINAL_SCRIPT.pdf
├── 💻 code/
│   └── codes.docx
├── 🎨 visualizations/                 Charts and GIS maps
├── 📊 results/
│   ├── Correlation_Analysis.md
│   ├── GIS_Insights.md
│   └── Findings.md
└── 📝 docs/
    ├── Methodology.md
    ├── Future_Work.md
    └── References.md
```

---

## ⚙️ Getting started

**1️⃣ Clone the repository**

```bash
git clone https://github.com/<your-username>/Correlation-Mapping-Sanitation-TN.git
cd Correlation-Mapping-Sanitation-TN
```

**2️⃣ Create a virtual environment**

```bash
# 🪟 Windows
python -m venv venv
venv\Scripts\activate

# 🐧 Linux / 🍎 macOS
python -m venv venv
source venv/bin/activate
```

**3️⃣ Install dependencies**

```bash
pip install -r requirements.txt
```

**4️⃣ Launch Jupyter** 🚀

```bash
jupyter notebook
```

<details>
<summary>📋 <b>requirements.txt</b></summary>

```text
pandas>=2.0.0
numpy>=1.24.0
matplotlib>=3.8.0
seaborn>=0.13.0
scikit-learn>=1.4.0
scipy>=1.11.0
geopandas>=0.14.0
folium>=0.16.0
plotly>=5.20.0
openpyxl>=3.1.0
jupyter>=1.0.0
notebook>=7.0.0
```
</details>

<details>
<summary>🖥️ <b>System requirements</b></summary>

| Requirement | Specification |
|---|---|
| 🐍 Python | 3.10 or higher |
| 🧠 RAM | 4 GB minimum |
| 💾 Storage | 500 MB free |
| 💻 OS | Windows, Linux or macOS |

> 💡 GeoPandas may need extra system packages on some operating systems.
</details>

---

## 🔮 Future work

| | Next step |
|:---:|---|
| 🏘️ | **Village-level GIS studies** – move from district aggregates to finer-grained local analysis |
| 📆 | **Longitudinal analysis** – track sanitation and health trends over multiple years to strengthen causal insight |
| 🇮🇳 | **Expand to other Indian states** – compare patterns nationally |
| 🌦️ | **Climate & environmental indicators** – add rainfall, groundwater and flood data |
| 📱 | **Field-validated data** – complement survey responses with on-ground usage measurements |
| 🛰️ | **Higher-precision spatial data** – refine district boundaries and geocoding |
| 🔮 | **Predictive sanitation models** – forecast high-risk districts for proactive planning |

---

## 👥 Authors

| | |
|---|---|
| 👩‍🏫 **Dr. Deepalakshmi Rajendran** | 👩‍🏫 **Mrs. M. Surya** |
| 👩‍💻 **Annie Darling Kanmani A** | 👨‍💻 **Dharun R** |
| 👨‍💻 **Isac Reegan G** | 👨‍💻 **Danish Sugarstan S** |

---

## 📜 Citation

If this work supports your research, please cite the published paper via [IEEE Xplore](https://ieeexplore.ieee.org/document/11508588) and acknowledge the authors.

---

<p align="center">
  <b>🚰 Better Sanitation → ❤️ Better Health → 🌍 Better Communities</b><br><br>
  ⭐ If you found this research useful, consider giving the repository a star!
</p>
