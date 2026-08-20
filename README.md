# Smart AI Attendance Management System with Face Recognition
> **NVIDIA CUDA GPU Accelerated | FastAPI | React (TypeScript) | PostgreSQL | Docker**

![License](https://img.shields.io/badge/License-MIT-emerald.svg)
![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![React](https://img.shields.io/badge/React-18-sky.svg)
![NVIDIA](https://img.shields.io/badge/NVIDIA-CUDA_Accelerated-76b900.svg)

An enterprise-grade, production-ready **Smart AI Attendance Management System** that automatically recognizes registered students or employees in real time using webcam or CCTV camera feeds. Built with GPU acceleration (`onnxruntime-gpu` / PyTorch CUDA) for sub-50ms face recognition and anti-spoofing liveness detection.

---

## 🌟 Key Features

### ⚡ NVIDIA GPU Acceleration & AI Engine
- **Hardware Autodetect**: Automatically detects NVIDIA CUDA GPUs (`CUDAExecutionProvider`). If no GPU is available, it gracefully switches to CPU mode (`CPUExecutionProvider`) without crashing.
- **512-D ArcFace Embeddings**: Extracts high-precision 512-dimensional facial vector representations for fast cosine similarity vector matching (>98% accuracy).
- **Anti-Spoofing Liveness Detection**: Prevents proxy/fake attendance using Eye Aspect Ratio (EAR) blink detection, SolvePnP head pose estimation (Pitch, Yaw, Roll), and texture frequency checks.
- **Auxiliary Intelligence**: Real-time emotion classification (Happy, Neutral, Surprised, Sad, Angry) and protective mask detection.

### 🛡️ Enterprise Security & Role-Based Control
- **JWT + Bcrypt Authentication**: Role-Based Access Control (RBAC) separating **Admin** and **Student/Employee** dashboards.
- **Audit Logging & Security Controls**: Tracks manual attendance overrides, administrative edits, and recognition log history.

### 🎥 Multi-Angle Face Registration & Live Monitoring
- **Multi-Angle Wizard**: Interactive webcam registration guide capturing 5 facial angles (Front, Turn Left, Turn Right, Look Up, Smile).
- **Live CCTV / Webcam Overlay**: Video canvas overlay displaying face bounding boxes, recognized names, confidence %, liveness tags, real-time FPS, and audio voice confirmation ("Attendance marked for...").

### 📊 Analytics & Reporting Suite
- **Interactive Dashboards**: Recharts visualizations for daily, weekly, monthly, and department-wise attendance metrics.
- **Multi-Format Export**: Export official reports in **PDF**, **Excel (.xlsx)**, and **CSV** formats.
- **System Telemetry**: Real-time monitoring of NVIDIA GPU utilization, VRAM usage, inference latency (ms), CPU load, and RAM memory.

---

## 🏗️ System Architecture

```mermaid
graph TD
    A[Webcam / CCTV RTSP Feed] --> B[FastAPI Live Video Stream / WebSocket]
    B --> C[AI Engine]
    subgraph AI Engine (NVIDIA CUDA / CPU Fallback)
        C1[Face Detection: YuNet / SCRFD] --> C2[Liveness Engine: EAR Blink + Head Pose]
        C2 --> C3[Face Aligner & ArcFace 512-D ONNX Embedder]
    end
    C --> C1
    C3 --> D[Vector Cosine Matcher]
    D --> E[(PostgreSQL / SQLite Database)]
    E --> F[Automated Attendance Rules Engine]
    F --> G[React + TypeScript SaaS Frontend]
```

---

## 🛠️ Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React.js (TypeScript), Vite, Tailwind CSS, Lucide Icons, Recharts |
| **Backend** | Python FastAPI, Uvicorn, SQLAlchemy, Alembic, Pydantic v2 |
| **Database** | PostgreSQL (Production) / SQLite (Zero-config local mode) |
| **Authentication** | JWT (JSON Web Tokens), Passlib (Bcrypt hashing) |
| **AI Engine** | OpenCV, ONNX Runtime GPU, PyTorch, NumPy, ReportLab, OpenPyXL |
| **Hardware** | NVIDIA CUDA, cuDNN, TensorRT execution providers |
| **DevOps** | Docker, Docker Compose, NVIDIA Container Toolkit, Nginx |

---

## 🚦 Quick Start Guide

### Option 1: Local Development (Windows / Linux / macOS)

1. **Clone & Navigate**:
   ```bash
   git clone https://github.com/your-org/smart-ai-attendance.git
   cd smart-ai-attendance
   ```

2. **Backend Setup**:
   ```bash
   cd backend
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On Linux/Mac:
   source venv/bin/activate

   pip install -r requirements.txt
   ```

3. **Frontend Setup**:
   ```bash
   cd ../frontend
   npm install
   ```

4. **Launch Application**:
   - On Windows: Run `scripts\run_dev.bat`
   - Or start manually:
     ```bash
     # Terminal 1: Backend
     cd backend && uvicorn app.main:app --reload --port 8000
     
     # Terminal 2: Frontend
     cd frontend && npm run dev
     ```

5. **Access Application**:
   - **Frontend UI**: `http://localhost:3000`
   - **Swagger OpenAPI Docs**: `http://localhost:8000/docs`

---

### Option 2: Docker Deployment with NVIDIA GPU Acceleration

#### Prerequisites:
- Docker & Docker Compose
- NVIDIA Drivers + [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)

#### GPU Accelerated Containers:
```bash
docker-compose -f docker-compose.gpu.yml up --build
```

#### CPU-Only Deployment:
```bash
docker-compose up --build
```

---

## 🔑 Default Credentials

| Role | Username / Email | Password | Access Rights |
| :--- | :--- | :--- | :--- |
| **Admin** | `admin@smartai.com` | `admin123` | Full administrative control, face registration, manual overrides, system health |
| **Student** | `alice@smartai.com` | `student123` | View personal attendance history, percentage gauge, export reports |

---

## 🧪 Testing & Verification

Run automated test suites to verify auth, database models, and vector engine logic:

```bash
cd backend
pytest tests/
```

To test AI hardware detection and cosine vector similarity standalone:
```bash
python -c "from ai_engine.utils import get_device_info; print(get_device_info())"
```

---

## 📄 License
Distributed under the MIT License. Built for NVIDIA AI Competitions and Enterprise Production Deployments.
