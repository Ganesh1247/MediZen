<div align="center">

# Medizen Ai

**Interactive 3D Clinical Health Navigator, Handwritten Prescription Scanner & SQL Health Vault**

[![Live Deployment](https://img.shields.io/badge/Live%20Website-medi--guide--self.vercel.app-0d9488?style=for-the-badge)](https://medi-guide-self.vercel.app/)
[![React](https://img.shields.io/badge/React-19.0-20232a?style=for-the-badge&logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178c6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Three.js](https://img.shields.io/badge/Three.js-0.184-000000?style=for-the-badge&logo=three.js)](https://threejs.org/)
[![Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-000000?style=for-the-badge&logo=vercel)](https://medi-guide-self.vercel.app/)

**[Visit Live Application → https://medi-guide-self.vercel.app/](https://medi-guide-self.vercel.app/)**

</div>

---

## Overview

**Medizen Ai** is a full-stack multilingual clinical triage and personal health management web application supporting **English, Hindi, and Telugu**. It unifies interactive 3D Male and Female human anatomy exploration, browser-based deep-learning prescription scanning, voice-to-symptom mapping, real-time nearby hospital discovery, scientific health fact checking, emergency guidance, a connected Clinical AI Assistant, and an editable SQLite/cloud-synced Personal Health Dashboard.

---

## Core Modules

| Module | Description | Key Files |
| :--- | :--- | :--- |
| **Authentication & Health Onboarding** | Secure account registration (`scrypt` salted password hashing + HMAC-SHA256 tokens) collecting User ID, password, age, gender, blood group, illnesses, allergies, and emergency contact. | `src/components/pages/AuthPortal.tsx`, `src/context/AuthContext.tsx`, `src/server/authDashboardRouter.ts` |
| **Editable SQL Health Dashboard** | Centralized patient dashboard storing checkups, medicine OCR transcripts, voice notes, fact checks, and AI chat logs with search filtering and inline Edit/Delete CRUD controls. | `src/components/pages/Dashboard.tsx`, `src/services/dashboardService.ts`, `src/server/database.ts` |
| **Interactive 3D Human Anatomy** | Separate Male (`public/human_body.glb`) and Female (`public/female_body.glb`) 3D meshes with 14 clickable regions, **Click Reveal**, **Exterior**, and **X-Ray** views rendered via Three.js. | `src/components/3d/HumanBodyCanvas.tsx`, `scripts/generate_female_mesh.py`, `public/female_body.glb` |
| **Symptom Triage Engine** | Region-synced symptom selection, 5-level intensity calibration, duration tracking, emergency red-flag alerts, and specialist recommendations. | `src/components/pages/SymptomChecker.tsx`, `src/services/symptomCheckerService.ts`, `src/server/symptomRouter.ts` |
| **Handwritten Rx Scanner & OCR** | Hybrid client/server pipeline combining custom 78-class CNN inference (`HandwrittenRxCNN-v1`), Tesseract.js OCR, OpenFDA lookup, Gemini Vision, and a 78-brand pharmacopeia fallback. | `src/components/pages/MedicineScanner.tsx`, `src/services/handwrittenRxCnn.ts`, `src/server/medicineRouter.ts` |
| **Multilingual Voice Symptom Checker** | Browser Web Speech API transcription (`en-IN`, `hi-IN`, `te-IN`) with clinical rule mapping directly onto the 14 3D body regions. | `src/components/pages/VoiceInput.tsx`, `src/services/voiceCheckerService.ts`, `src/server/voiceRouter.ts` |
| **Nearby Hospitals Locator** | Leaflet map with OpenStreetMap / Esri fallback tiles, high-accuracy GPS + multi-provider client/server IP detection, reverse geocoding, and Overpass/Nominatim hospital search. | `src/components/pages/NearbyHospitalsMap.tsx`, `src/services/mapsService.ts`, `src/server/mapsRouter.ts` |
| **Clinical AI Assistant & Fact Auditor** | Floating Clinical AI Assistant (Gemini 2.5 Flash → Groq Llama 3.3 70B → local clinical engine cascade) and Google-Search-grounded health claim verifier. | `src/components/AIAssistant.tsx`, `src/components/pages/FactChecker.tsx`, `src/server/assistantRouter.ts`, `src/server/aiClients.ts` |

---

## AI / ML Models & Measured Benchmarks

- **Handwritten Prescription Classifier (`HandwrittenRxCNN-v1`)**
  - Trained via [`scripts/train_medicine_model.py`](scripts/train_medicine_model.py) on the *Doctor's Handwritten Prescription BD* dataset (**3,120** train / **780** validation / **780** test images across **78 medicine brands**).
  - Preprocesses cropped ink into `96 × 32` grayscale tensors through a 3-layer Conv2d + BatchNorm CNN with fused Conv+BN weights exported to [`public/models/rx_cnn_model.json`](public/models/rx_cnn_model.json) for zero-latency browser inference (`src/services/handwrittenRxCnn.ts`).
  - **Measured Metrics**: **88.46%** Validation Top-1 · **82.18%** Test Top-1 · **89.62%** Test Top-3 · **92.56%** Test Top-5.
- **3D Female Mesh Generation (`scripts/generate_female_mesh.py`)**
  - Generated [`public/female_body.glb`](public/female_body.glb) from the base 14-part mesh using continuous C2-smooth anatomical proportions and `scipy.spatial.cKDTree` welded-vertex normal computation for clean studio shading across Male/Female switches.
- **Clinical LLMs & Fallbacks**
  - Primary: Google `@google/genai` (`gemini-2.5-flash`) with Search Grounding.
  - Secondary: Groq Cloud (`llama-3.3-70b-versatile`).
  - Offline/No-Key Resilience: Deterministic local clinical rules across triage, assistant chat, fact check, voice mapping, and drug registries.

---

## Tech Stack

- **Frontend**: React 19, TypeScript, Vite 6, Tailwind CSS 4, Framer Motion, Lucide React
- **3D & Geospatial**: Three.js (`GLTFLoader`, `OrbitControls`, Raycasting), Blender `.glb`, Leaflet, Overpass API, Nominatim
- **Computer Vision & Voice**: Pure-TypeScript CNN Inference, PyTorch (training), Tesseract.js OCR, Web Speech API
- **Backend & Storage**: Express 4, `tsx`, `esbuild`, `sql.js` (WebAssembly SQLite), `@vercel/blob` (cross-device user & history persistence)
- **Hosting**: Vercel Serverless Functions (`api/index.ts` + `vercel.json`)

---

## Project Structure

```text
├── api/
│   └── index.ts                      # Vercel serverless Express entrypoint
├── public/
│   ├── models/rx_cnn_model.json      # Fused 78-class CNN inference weights
│   ├── human_body.glb                # 14-part 3D Male anatomical model
│   └── female_body.glb               # 14-part 3D Female anatomical model
├── scripts/
│   ├── train_medicine_model.py       # PyTorch training & JSON weight exporter
│   └── generate_female_mesh.py       # Trimesh/SciPy smooth female mesh generator
├── src/
│   ├── components/
│   │   ├── 3d/HumanBodyCanvas.tsx    # Interactive Three.js body viewport
│   │   ├── pages/                    # AuthPortal, Dashboard, SymptomChecker, MedicineScanner, VoiceInput, Maps, FactChecker, Emergency
│   │   └── AIAssistant.tsx           # Floating Clinical AI Copilot
│   ├── context/                      # AuthContext, LanguageContext, ThemeContext
│   ├── server/                       # Modular Express routers, aiClients, SQLite + Blob database
│   ├── services/                     # Frontend API & browser ML/OCR services
│   ├── App.tsx                       # Root shell, auth gate & responsive navigation
│   └── main.tsx                      # React entry & context providers
├── server.ts                         # Express backend & Vite middleware server
└── vercel.json                       # Vercel API rewrite & WASM asset bundling
```

---

## Getting Started (Local Development)

### Prerequisites
- **Node.js 18+** and **npm**

### Installation & Run
```bash
git clone https://github.com/Ganesh1247/MediGuide.git
cd MediGuide
npm install
```

Create a `.env.local` file with optional keys for AI & cloud storage features:
```env
GEMINI_API_KEY=your_gemini_api_key
GROQ_API_KEY=your_groq_api_key
AUTH_SECRET=your_session_signing_secret
BLOB_READ_WRITE_TOKEN=your_vercel_blob_token
```

Start the unified development server (`http://localhost:8080`):
```bash
npm run dev
```

### Build & Production Start
```bash
npm run lint      # Runs tsc --noEmit
npm run build     # Builds React SPA (dist/) and Express bundle (dist/server.cjs)
npm run start     # Serves production build
```

---

## Live Deployment

- **Production Web App**: **[https://medi-guide-self.vercel.app/](https://medi-guide-self.vercel.app/)**

> **Disclaimer**: Medizen Ai is an educational clinical navigation and wellness tool and does not replace licensed medical advice, diagnosis, or emergency treatment. In a medical emergency, contact **108 / 112** or local emergency services immediately.
