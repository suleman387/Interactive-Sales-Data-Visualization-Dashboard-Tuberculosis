# 📊 Interactive Tuberculosis Data Visualization Dashboard

[![D3.js](https://img.shields.io/badge/Visualization-D3.js-F9A03F?logo=d3.js&logoColor=white)](https://d3js.org/)
[![Python](https://img.shields.io/badge/Preprocessing-Python%203-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

An advanced, interactive, client-side data visualization dashboard built using **D3.js** to explore global Tuberculosis (TB) epidemiological data, treatment outcomes, and socio-economic impacts. The dashboard includes multiple interconnected, dynamic charts, data-filtering controls, state persistence, and SVG export functionality.

---

## 🎯 Project Overview

This project provides a robust solution for analyzing global TB statistics. The dashboard parses preprocessed multi-dimensional datasets to present intuitive, interactive, and modern data-driven visual components. It empowers epidemiologists, researchers, and policy-makers to easily trace outbreaks, analyze recovery rates, explore hierarchical regional distributions, and investigate treatment outcomes over time.

---

## ✨ Key Visualizations & Features

The dashboard features five high-fidelity interactive visualizations built entirely from scratch with **D3.js (v7)**:

### 1. 🌍 Enhanced choropleth Map Chart (`#map-chart`)
* **Features:** A global map projecting Tuberculosis case severity and geographical distribution.
* **Interactivity:**
  * Fluid SVG panning and zooming capabilities using `d3.zoom()`.
  * Context-aware tooltips showing country-specific metrics (Total Cases, Cases per 100k, Recovery Rate, Economic Impact, Case Severity).
  * A continuous linear gradient legend with a dynamic numeric axis.

### 2. 🌀 Interactive Sunburst Chart (`#sunburst`)
* **Features:** Visualizes regional and country-level hierarchical groupings weighted by total cases.
* **Interactivity:**
  * Animated drill-down transition when clicking nodes to isolate specific subcategories.
  * Precise hover tooltips showing deep-dive hierarchical context and population metrics.

### 3. 🕸️ Force-Directed Network Graph (`#force-graph`)
* **Features:** Models relationships between WHO regions and countries, emphasizing structural nodes.
* **Interactivity:**
  * Physics-based simulation mapping (`d3.forceSimulation`).
  * Interactive drag-and-drop mechanics to inspect networks.
  * Highlighted links and nodes on hover with tooltip metadata.

### 4. 📈 Dual-Metric Timeline Line Chart (`#timeline`)
* **Features:** Plots epidemiological trajectories over time.
* **Interactivity:**
  * Traces **Total Cases** (represented by a solid steel-blue line) and **Average Recovery Rate** (represented by a dashed green line) across multiple years.
  * Dot-markers at each year with interactive hover tooltips highlighting specific annual statistics.

### 5. 🧱 Hierarchical TreeMap (`#tree-map`)
* **Features:** Visualizes nesting values (Region ➔ Country) using screen-space proportional rectangles.
* **Interactivity:**
  * Dynamic cell labeling and custom color palettes mapped by parent regions.
  * Highlight opacity changes and rich tooltip overlays.

### ⚙️ Core Dashboard Functions
* **Global Filters:** Dynamically update all visualizations concurrently by filtering dataset metrics on **Region** and **Year** dropdown elements.
* **State Persistence:** Preserves selected filters and custom visual states in the client's browser using `localStorage`.
* **Export Vector Graphs:** Save high-resolution, scale-independent snapshots of dashboard visuals as standalone `.svg` vector files using the integrated export feature.

---

## 🐍 Data Preprocessing Pipeline (`preprocessing.ipynb`)

Before visualization, raw multi-source data is cleaned, structured, and calculated inside `preprocessing.ipynb`.

### 📂 Input Datasets Used:
1. `TBreport_SDG381382.csv`: Sustainable Development Goal (SDG) health coverage indicators & World Bank economic classifications.
2. `tb_2022-09-30.csv`: Raw Tuberculosis case logs, population indices, and gender/age-group demographics.
3. `tbhiv_2022-09-27.csv`: TB-HIV co-infection incident tracking.
4. `tx_2022-08-29.csv`: Treatment progress metrics (success rate, failures, deaths, and treatment defaults).

### ⚙️ Preprocessing Operations:
* **Cleaning & Mapping:** Standardizes columns across all datasets to consistent naming schemas (e.g., `country`, `year`, `region`, `total_population`).
* **Sparsity Mitigation:** Discards variables where null values exceed **50%** threshold.
* **Outer Join Consolidation:** Merges all 4 tables progressively on composite keys `[country, year]`.
* **Feature Engineering & Derived Metrics:**
  * 🩺 **Prevalence Rate:** `(total_cases / total_population) * 100,000`
  * 📉 **Case Severity:** `total_deaths / total_cases`
  * 💰 **Economic Impact Coefficient:** `total_cases * 0.5` (proxy index)
  * 🎗️ **HIV-specific Prevalence:** Separates HIV-associated and HIV-negative TB prevalence.

---

## 📁 Repository Structure

```bash
Interactive-Sales-Data-Visualization-Dashboard-main/
│
├── preprocessing.ipynb    # Python/Pandas data pipeline (Cleaning, Merging & Engineering)
├── script.js              # Full D3.js dashboard application source code
├── Project_report.docx    # Detailed documentation, analysis findings & project report
├── README.md              # Project documentation (this file)
└── .gitignore             # Git system ignore configurations
```

> [!NOTE]
> Ensure your web client serves `TB_Data.csv` (the output of the preprocessing notebook) at the host path configured in `script.js` (`http://localhost/tb-dashboard/TB_Data.csv`) or edit `script.js` line 11 to load your CSV locally.

---

## 🚀 Getting Started Locally

### Step 1: Preprocess the Data
1. Install Python dependencies:
   ```bash
   pip install pandas numpy
   ```
2. Open and run the Jupyter notebook `preprocessing.ipynb` to clean the source files and generate the consolidated dashboard CSV dataset.

### Step 2: Set Up HTML & Import D3
To run the dashboard, set up a simple `index.html` file in this directory that imports **D3.js** (v7) and **TopoJSON** libraries, with container placeholders for the charts. Here is a starter:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>TB Data Dashboard</title>
    <script src="https://d3js.org/d3.v7.min.js"></script>
    <script src="https://d3js.org/topojson.v3.min.js"></script>
    <style>
        .tooltip { font-family: sans-serif; pointer-events: none; transition: opacity 0.2s; }
        /* Add dashboard layouts here */
    </style>
</head>
<body>
    <select id="regionFilter"><option value="">All Regions</option></select>
    <select id="yearFilter"><option value="">All Years</option></select>
    <button id="export-view">Export SVGs</button>
    
    <div id="map-chart"></div>
    <div id="sunburst"></div>
    <div id="force-graph"></div>
    <div id="timeline"></div>
    <div id="tree-map"></div>
    <div id="tooltip"></div>

    <script src="script.js"></script>
</body>
</html>
```

### Step 3: Run a Local Server
Because D3.js loads files using asynchronous requests (`d3.csv`), opening `index.html` directly via double-click will trigger browser **CORS (Cross-Origin Resource Sharing)** blocks. Run a simple local server:

**Using Python 3:**
```bash
python -m http.server 8000
```
Open **[http://localhost:8000](http://localhost:8000)** in your web browser.

**Using Node.js (with live-server):**
```bash
npm install -g live-server
live-server
```

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.