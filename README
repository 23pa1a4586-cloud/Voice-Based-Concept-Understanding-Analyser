# Voice-Based Concept Understanding Analyser (VBCUA)

Voice-Based Concept Understanding Analyser (VBCUA) is an AI-powered web application designed to evaluate how effectively users understand and explain technical concepts through spoken communication.

The platform combines speech-to-text transcription, semantic similarity analysis, Digital Signal Processing (DSP) feature extraction, and intelligent scoring mechanisms to assess conceptual clarity and speech fluency.

---

## 🏗️ Architecture Overview

The project follows a decoupled architecture with a FastAPI backend and Streamlit frontend.

```text
vbcua/
├── backend/
│   ├── database.py
│   ├── analyzer.py
│   ├── report_generator.py
│   └── main.py
├── frontend/
│   └── app.py
├── uploads/
├── reports/
├── vbcua.db
└── README.md
```

### Backend
- `database.py` – SQLAlchemy models, SQLite configuration, and seed concepts.
- `analyzer.py` – Audio feature extraction using Librosa and AI evaluation using Gemini.
- `report_generator.py` – PDF report generation using ReportLab.
- `main.py` – FastAPI endpoints for concepts, evaluation, history, and PDF reports.

### Frontend
- `app.py` – Streamlit dashboard with interactive visualizations and evaluation results.

---

## ⚡ Setup & Installation

### 1. Prerequisites

- Python 3.10 or higher
- Required system libraries for Librosa and SoundFile

### 2. Clone the Repository

```bash
git clone https://github.com/23pa1a4586-cloud/Voice-Based-Concept-Understanding-Analyser.git

cd Voice-Based-Concept-Understanding-Analyser
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows:**
```bash
venv\Scripts\activate
```

**macOS / Linux:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install fastapi uvicorn sqlalchemy librosa soundfile reportlab matplotlib plotly google-generativeai python-multipart pydantic jinja2 streamlit
```

---

## 🚀 How to Run the Application

The application requires two separate terminal sessions.

### 1. Launch the FastAPI Backend

```bash
uvicorn backend.main:app --host 0.0.0.0 --port 8000
```

The interactive API documentation will be available at:

http://localhost:8000/docs

### 2. Launch the Streamlit Frontend

Open a new terminal, activate the virtual environment, and run:

```bash
streamlit run frontend/app.py --server.port 8501
```

Open the application in your browser:

http://localhost:8501

---

## 🎙️ How to Use VBCUA

1. **Select a Concept:** Choose a technical concept such as Machine Learning, Cloud Computing, or Database Indexing. Review the expected keywords and definitions.
2. **Submit Explanation:** Record your explanation directly through the browser microphone or upload a pre-recorded WAV/MP3 audio file.
3. **Analyze:** Click the **Analyze Explanation** button.
4. **View Evaluation:** Inspect composite scores, transcripts, AI-generated feedback, strengths, and knowledge gaps.
5. **Analyze Signal Fluency:** Explore speech rate (WPM), filler word count, silence pause ratio, waveform, and Mel-spectrogram visualizations.
6. **Download Reports & Track Progress:** Download PDF evaluation reports and monitor conceptual mastery trends over time.

---

## 🔑 Gemini API Configuration

The application supports an offline mock fallback mode.

To enable real AI-powered evaluation using Google Gemini, configure your Gemini API key as an environment variable.

**macOS / Linux:**
```bash
export GEMINI_API_KEY="your_api_key_here"
uvicorn backend.main:app --host 0.0.0.0 --port 8000
```

**Windows PowerShell:**
```powershell
$env:GEMINI_API_KEY="your_api_key_here"
uvicorn backend.main:app --host 0.0.0.0 --port 8000
```

---

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Backend:** FastAPI
- **Frontend:** Streamlit
- **Database:** SQLite, SQLAlchemy
- **Speech Recognition:** Whisper
- **Semantic Analysis:** Sentence-BERT
- **Audio Processing:** Librosa, SoundFile
- **AI Integration:** Google Gemini API
- **Data Visualization:** Matplotlib, Plotly
- **PDF Generation:** ReportLab

---

## 🎯 Project Objective

To provide an intelligent platform that evaluates not only what users know but also how effectively they communicate their understanding through spoken explanations.
