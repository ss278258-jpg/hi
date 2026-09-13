# 2D-to-3D CAD Converter: AI Drawing Interpretation & Parametric Reconstruction

[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/downloads/)
[![Streamlit App](https://img.shields.io/badge/Streamlit-App-FF4B4B.svg)](https://streamlit.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

An end-to-end software platform that converts 2D engineering drawings (PDFs, DXF, PNG, JPEG) into fully editable, dimensionally accurate 3D CAD models (STEP & STL) using **Vision-Language Models (VLMs)** and a **deterministic CAD geometry engine** (CadQuery / OpenCASCADE).

---

## 📌 Overview

Traditional generative AI models produce unstructured 3D meshes (e.g., STLs or point clouds) that lack dimensional control, feature history, or parametric editability. Modern engineering workflows demand exact Boundary Representation (B-Rep) geometry governed by driving dimensions, tolerances, and CAD features.

This platform bridges the gap between legacy 2D drawing archives and 3D digital-twin workflows by decoupling **perception** from **geometry execution**:
1. **Perception Layer (AI):** A Vision-Language Model analyzes high-resolution rasterized drawing images, interpreting both the **geometry layer** (visible edges) and the **annotation layer** (dimensions, callouts, and design intent).
2. **Execution Layer (Deterministic CAD Engine):** The AI outputs a structured Python shape program (`cadquery`), which is executed deterministically by a Boundary Representation (B-Rep) CAD kernel (OpenCASCADE) to generate exact STEP/STL solid models.

---

## 🏗️ System Architecture

```text
┌─────────────────────────────────────────────────────────┐
│ 1. 2D Input Ingestion & High-DPI Rasterization         │
│    • Ingest PDF, DXF, DWG, PNG, or JPEG drawings        │
│    • Render raster image at 300 DPI (PyMuPDF)          │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│ 2. VLM Perception & Semantic Parsing                   │
│    • Dual-layer parsing (Geometry + Annotation)        │
│    • Multi-view orthographic & section view alignment   │
│    • Generates parametric Python shape code (CadQuery) │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│ 3. Human-in-the-Loop Review Checkpoint                 │
│    • Code & dimension verification in UI editor         │
│    • Resolves ambiguous constraints before generation   │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│ 4. Deterministic B-Rep CAD Kernel Execution             │
│    • CadQuery / OpenCASCADE exact solid modeling        │
│    • Feature sequence: Base Extrusion, Cuts, Fillets    │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│ 5. Interoperable CAD Export                            │
│    • STEP (ISO 10303 - B-Rep) & STL mesh formats        │
└─────────────────────────────────────────────────────────┘
```

---

## Key Features

* **Dual-Layer Drawing Understanding:** Simultaneously reads part geometry and dimension annotations to ensure 1:1 scale accuracy.
* **Human-in-the-Loop Editor:** Inspect, adjust, and verify inferred dimensions and Python shape code before generating 3D solid geometry—preventing cascading errors and "phantom geometry".
* **Exact B-Rep Output:** Produces industrial-standard neutral CAD files (`.step`) readable in SolidWorks, Fusion 360, AutoCAD, CATIA, and FreeCAD.
* **Streamlit Web UI:** Intuitive drag-and-drop interface for uploading drawings, reviewing generated scripts, and downloading 3D CAD assets.

---

## 🚀 Quick Start

### Prerequisites

* Python 3.10 or higher
* OpenAI API Key (or a local VLM endpoint)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/YOUR-USERNAME/2d-to-3d-cad-converter.git
   cd 2d-to-3d-cad-converter
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

### Running the Web Application

Launch the Streamlit web interface:

```bash
streamlit run cad_converter_app.py
```

Open your browser at `http://localhost:8501`, enter your OpenAI API key in the sidebar, and upload a 2D PDF drawing to generate your 3D CAD model.

---

## 📁 Repository Structure

```text
2d-to-3d-cad-converter/
│
├── cad_converter_app.py     # Main Streamlit web app script
├── requirements.txt         # Required Python packages
├── README.md                # Project documentation
├── .gitignore               # Ignored files (API keys, output files)
└── sample_drawings/         # Example PDF drawings for testing
```

---

## 🛠️ Tech Stack

* **Frontend / Web UI:** [Streamlit](https://streamlit.io/)
* **Document Processing:** [PyMuPDF (fitz)](https://pymupdf.readthedocs.io/)
* **AI Perception Engine:** [OpenAI GPT-4o](https://platform.openai.com/) / Vision-Language Models
* **CAD Kernel & Geometry:** [CadQuery](https://cadquery.readthedocs.io/) / OpenCASCADE

---

## 🧪 Research & Technical Background

This implementation draws upon recent advancements in computer vision, vision-language models, and hybrid AI/CAD architectures:
* **CAD2Program:** Demonstrates that raster image encoding via Vision Transformers effectively captures both geometry and annotation layers, outputting Python shape programs for flexible primitive assembly.
* **Hybrid AI + Deterministic Geometry:** Solves the cascading failure mode in legacy vector-matching pipelines by placing human feedback at the semantic interpretation stage prior to B-Rep construction.

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
