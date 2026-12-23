# 🛰️ Satellite Imagery Change Detection System

An AI-powered geospatial application designed to identify and visualize man-made changes in satellite imagery using deep learning and image-processing techniques.

The system combines satellite image analysis, a Python-based processing pipeline, and an interactive web dashboard to help users understand geographical changes over time.

---

## 📌 Project Overview

Satellite imagery provides valuable information about how geographical areas evolve over time. Detecting changes manually across large satellite images can be time-consuming and difficult.

This project aims to automate the change detection process by comparing satellite images captured at different time periods and visualizing potential changes through an interactive web application.

The system is designed to support urban development monitoring, infrastructure observation, and land-use change analysis.

## ✨ Key Features

- **Multi-Source Satellite Imagery:** Designed to work with Planet Labs (3m) and Sentinel-2 (10m) satellite imagery.
- **Deep Learning Architecture:** Siamese Encoder-Decoder architecture for comparing satellite images.
- **Image Processing Pipeline:** Image preprocessing and comparison for identifying geographical changes.
- **Interactive Web Dashboard:** Upload satellite images and visualize analysis results.
- **Geospatial Visualization:** Display detected changes using an interactive map powered by Leaflet.
- **Vector Data Export:** Generate GeoJSON representations of detected change regions.
- **Full-Stack Integration:** Connects a React frontend with a Python FastAPI backend.


## 🏗️ System Architecture

The application follows a full-stack architecture consisting of three main components:

### 1. Frontend
- React.js
- Vite
- Tailwind CSS
- Leaflet

Responsible for image uploads, user interaction, displaying analysis results, and map visualization.

### 2. Backend
- Python
- FastAPI
- PyTorch

Handles API requests, image processing, model inference, and communication between the frontend and processing pipeline.

### 3. AI/ML Processing Pipeline
- Satellite image preprocessing
- Siamese Encoder-Decoder architecture
- Image comparison and change detection
- GeoJSON generation

### Architecture Flow

```text
Satellite Images
       |
       v
 Image Upload
       |
       v
 FastAPI Backend
       |
       v
 Image Preprocessing
       |
       v
 Change Detection Model
       |
       v
 Change Mask Generation
       |
       v
 GeoJSON Generation
       |
       v
 Interactive Web Dashboard
       |
       v
 Geospatial Visualization
```

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React, Vite, Tailwind CSS |
| Mapping | Leaflet |
| Backend | Python, FastAPI |
| Deep Learning | PyTorch |
| Image Processing | OpenCV, NumPy |
| Geospatial Data | GeoJSON |
| Version Control | Git, GitHub |

## ⚙️ Installation & Setup

### Prerequisites

Make sure you have installed:

- Python 3.10 or higher
- Node.js and npm
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/ADII56-23/Satellite-Imagery-Change-Detection.git

cd Satellite-Imagery-Change-Detection
```

### Step 2: Backend Setup

Create and activate a virtual environment:

```bash
python -m venv venv
```

Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### Step 3: Frontend Setup

Navigate to the frontend directory:

```bash
cd web-app
```

Install dependencies:

```bash
npm install
```

Return to the project root:

```bash
cd ..
```

## 🚀 Running the Application

### Option 1: Using the Startup Script

On Windows PowerShell:

```powershell
.\start_app.ps1
```

### Option 2: Manual Execution

**Start the Backend:**

```bash
python src/api.py
```

Backend API:

`http://localhost:8000`

**Start the Frontend:**

Open another terminal:

```bash
cd web-app
npm run dev
```

Frontend application:

`http://localhost:5173`

## 🧠 Running the Inference Pipeline

The project also provides a command-line workflow for processing satellite image pairs.

Example:

```bash
python src/inference.py \
  --before_dir inputs/t1 \
  --after_dir inputs/t2 \
  --output_dir results
```

**Note:** Ensure the inference script, input directory structure, and required model weights are configured before running this command.

## 📂 Project Structure

```text
Satellite-Imagery-Change-Detection/
│
├── src/
│   ├── api.py
│   └── [processing and model files]
│
├── web-app/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── uploads/
├── results/
│
├── requirements.txt
├── .env.example
├── start_app.ps1
├── README.md
└── .gitignore
```

## 🎯 Potential Applications

- Urban expansion monitoring
- Infrastructure development observation
- Land-use and land-cover change analysis
- Environmental monitoring
- Geographical change visualization

## 🔮 Future Improvements

- Train and validate the change detection model using labelled satellite imagery datasets.
- Improve model performance through systematic evaluation.
- Support additional satellite imagery sources.
- Implement automated satellite imagery monitoring.
- Add downloadable analytical reports.
- Deploy the application for public access.

## ⚠️ Limitations

- Detection quality depends on image resolution, preprocessing, and image alignment.
- Cloud cover and atmospheric conditions can affect satellite image analysis.
- Model performance must be evaluated using labelled ground-truth data.
- Some advanced monitoring capabilities may require additional implementation and integration.

## 👨‍💻 Author

**Aditya Kumar Nayak**

B.Tech Student | AI/ML Enthusiast | Full-Stack Developer

GitHub: [ADII56-23](https://github.com/ADII56-23)

---

## 📄 License

This project is currently available for educational and research purposes. A formal open-source license can be added to define reuse and distribution permissions.

---

**If you find this project interesting, consider giving the repository a ⭐ on GitHub.**
