# School Management & AI Gate Attendance System

> **Repository Type:** Architecture & Technical Showcase *(Full source code is kept private)*

A full-stack campus automation platform unifying **Django 5.2 + DRF + PostgreSQL**, **React 19 + Leaflet + Recharts**, **ESP32 RFID gate staging**, and a **3-thread bifurcated OpenCV/dlib AI face-recognition scanner**.

---

## AI Gate Scanner Architecture (`scanner.py`)

```mermaid
flowchart LR
    CAM["MJPEG / DroidCam Feed"] --> TA["Thread A: VideoStream\n(grab() drain + latest retrieve())"]
    TA --> UI["Main Display Loop\n(Zero AI Wait — Full FPS)"]
    TA -->|"Non-blocking submit when idle"| TB["Thread B: FaceProcessor\n(300×300 ROI → dlib 128-D)"]
    TB -->|"Tolerance ≤ 0.50\n10s Grace Period"| API["Django REST API\n/api/gate/log-face-scan/"]
    RFID["ESP32 + RC522 (SPI)"] -->|"/api/stage_rfid_scan/"| API
    GPS["Bus Driver GPS"] -->|"/api/driver/update/"| API
    API --> PG["PostgreSQL + React 19 Portals"]
```

---

## Key Engineering Highlights

- **Lag-Free Bifurcated AI Pipeline:**
  - **Thread A (`VideoStream`):** Tight `grab()` / `retrieve()` loop with `CAP_PROP_BUFFERSIZE = 1` discards stale frames so live gate video never queues or lags.
  - **Thread B (`FaceProcessor`):** Triggered via `threading.Event` only when idle; crops the central `300×300` ROI, downscales `0.15×`, computes **128-D dlib face encodings** (`tolerance = 0.50`), and deduplicates logs over a `10s` grace period.
- **Hardware & IoT Integration:**
  - ESP32 + RC522 RFID card scan staging (`/api/log_rfid_scan`, `/api/stage_rfid_scan`)
  - Live school bus GPS tracking rendered on **Leaflet** maps
- **Multi-Role Platform:** Role-based portals for Admin, Teacher, Student, and Parent covering attendance, marks, timetables, quizzes, fees, salaries, chat, CSV bulk import/export, and `jsPDF` certificate generation.

---

## Tech Stack

- **AI / Vision:** Python, OpenCV (`CAP_FFMPEG`), `dlib`, `face_recognition`, `ThreadPoolExecutor`
- **Backend:** Django 5.2, Django REST Framework, PostgreSQL (`psycopg2`)
- **Frontend:** React 19, Tailwind CSS, Leaflet, Recharts, `react-webcam`, `jsPDF`
- **Hardware:** ESP32, MFRC522 RFID, GPS Module

---

*© Shlok Shah — Closed-source engineering showcase.*
