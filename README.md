# SmartSweep AI – Intelligent Storage Manager

A complete hackathon MVP for analyzing uploaded photos, videos, and PDFs in a safe demo workspace—detecting exact duplicates, visually similar images (with resolution and sharpness comparison), identical PDF documents, AI-powered cleanup recommendations via Cerebras API (with automatic local fallback), user-confirmed deletion, and recovered storage reporting.

## Tech Stack

- **Frontend:** React 18, Vite, Tailwind CSS, Lucide Icons
- **Backend:** Python 3.12, FastAPI, Uvicorn
- **Image Processing:** Pillow, OpenCV (`opencv-python-headless`), NumPy
- **Document Processing:** PyMuPDF (`fitz`)
- **AI Advisor:** Cerebras API (`/v1/chat/completions`) with local fallback

## Project Structure

```
storage.ai/
├── backend/
│   ├── app/
│   │   ├── main.py         # FastAPI endpoints & static preview mounts
│   │   ├── scanner.py      # SHA-256, OpenCV visual similarity & sharpness, PyMuPDF PDF inspection
│   │   ├── ai_advisor.py   # Cerebras API integration & local heuristic fallback
│   │   ├── storage.py      # Demo workspace persistence, sample pack, confirmed deletion
│   │   └── models.py       # Pydantic API models
│   ├── .env.example
│   └── requirements.txt
└── frontend/
    ├── src/
    │   ├── App.jsx
    │   ├── api/client.js
    │   └── components/
    └── package.json
```

## Configuration

Copy `backend/.env.example` to `backend/.env` and optionally add your Cerebras API key:

```env
CEREBRAS_API_KEY=your_cerebras_api_key_here
CEREBRAS_MODEL=llama-3.3-70b
```

If `CEREBRAS_API_KEY` is omitted or unreachable, SmartSweep AI automatically runs its local smart recommendation fallback.

## Running Locally

### 1. Start the Backend (Port 8000)

```powershell
cd backend
.\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

### 2. Start the Frontend (Port 5173)

```powershell
cd frontend
npm.cmd run dev
```

Open `http://127.0.0.1:5173` in your browser.

## Safety Guarantees

- **Demo Workspace Only:** Analyzes only files explicitly uploaded into `backend/workspace_uploads/`. Never scans your device drives.
- **Confirmation Required:** Files are never deleted without reviewing the selected list and clicking **Confirm Delete** in the confirmation modal (enforced by both UI and `POST /api/files/delete`).
