# ResumeIQ — Privacy-First AI Resume Analyzer & Builder

ResumeIQ is a privacy-first ATS resume analyzer and AI-powered resume builder. It lets you upload and parse existing resumes, receive real-time ATS scoring and actionable feedback, extract top GitHub projects with full user control, and generate optimized, exportable resumes — powered by React 19, Node.js, Firebase, MongoDB, and the Google Gemini API.

## Key Features

- **PDF & DOCX Resume Parsing** — Drag-and-drop uploads (`react-dropzone`) with client-side text extraction powered by `pdfjs-dist` and `mammoth` (`src/components/ResumeUploader.jsx`, `src/utils/extractText.js`).
- **ATS Scoring & Analysis** — Analyzes resume text against a target role via `POST /api/analyze-resume` and renders detailed scores and breakdowns (`src/components/ScoreDashboard.jsx`, `src/components/AnalysisPanels.jsx`, `src/components/ResumeFixIt.jsx`, `src/utils/analyzeResume.js`).
- **AI-Powered Resume Generation** — Generates tailored resume content using the Google Gemini API (`gemini-1.5-flash`) via `POST /api/generate-resume` (`src/components/ResumeBuilder.jsx`, `src/components/ResumeOutput.jsx`, `src/utils/generateResume.js`, `src/utils/correctInput.js`).
- **PDF Export** — Export the generated resume directly from the browser (`src/utils/exportPDF.js`).
- **GitHub Project Extraction** — Pulls and lets users select repositories to showcase directly inside their generated resume (`src/components/GitHubIntegration.jsx`).
- **Firebase Authentication** — Email/password login and signup flow with a privacy-first design (`src/components/Login.jsx`, `src/components/Signup.jsx`, `src/services/firebase.js`).
- **Built-in API Rate Limiting & CORS** — Express backend includes in-memory rate limiting (15 requests/minute), `2mb` JSON body limit, and configurable CORS origins (`backend/server.js`).

## Tech Stack

**Frontend**
- React 19 (`react`, `react-dom`)
- Vite 8
- Firebase Authentication (`firebase`)
- `pdfjs-dist` (PDF parsing)
- `mammoth` (DOCX parsing)
- `react-dropzone` (drag-and-drop uploads)
- `@google/generative-ai`
- `canvas-confetti`

**Backend**
- Node.js (`>=18.0.0`)
- Express 4 (`express`)
- Mongoose 9 (`mongoose`) / MongoDB Atlas
- Google Generative AI (`@google/generative-ai`, `gemini-1.5-flash`)
- `cors` & `dotenv`

## Project Structure

```text
ResumeIQ/
├── backend/
│   ├── .env.example          # Sample backend environment variables
│   ├── .gitignore
│   ├── package.json          # Backend dependencies and scripts
│   └── server.js             # Express API server, Gemini AI & MongoDB setup
├── public/
├── src/
│   ├── components/
│   │   ├── AnalysisLoader.jsx
│   │   ├── AnalysisPanels.jsx
│   │   ├── Confetti.jsx
│   │   ├── DashboardHome.jsx
│   │   ├── GitHubIntegration.jsx
│   │   ├── LandingPage.jsx
│   │   ├── Login.jsx
│   │   ├── ResumeBuilder.jsx
│   │   ├── ResumeFixIt.jsx
│   │   ├── ResumeOutput.jsx
│   │   ├── ResumeUploader.jsx
│   │   ├── ScoreDashboard.jsx
│   │   ├── Sidebar.jsx
│   │   ├── Signup.jsx
│   │   └── Topbar.jsx
│   ├── services/
│   │   ├── api.js            # API client for backend endpoints
│   │   └── firebase.js       # Firebase Authentication setup
│   ├── utils/
│   │   ├── analyzeResume.js
│   │   ├── correctInput.js
│   │   ├── exportPDF.js
│   │   ├── extractText.js
│   │   └── generateResume.js
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── eslint.config.js
├── index.html
├── package.json              # Frontend dependencies and scripts
└── vite.config.js
```

## Backend API Endpoints

Defined in `backend/server.js`:

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Root status endpoint |
| `GET` | `/api/health` | Server health check |
| `POST` | `/api/analyze-resume` | Analyzes `{ resumeText, targetRole }` with Gemini (`gemini-1.5-flash`) |
| `POST` | `/api/generate-resume` | Generates an optimized resume from user data and selected GitHub projects |

## Environment Variables

### Backend (`backend/.env` — see `backend/.env.example`)

| Variable | Description | Default |
| --- | --- | --- |
| `GEMINI_API_KEY` | Google Gemini API key ([Google AI Studio](https://aistudio.google.com/apikey)) | — *(required)* |
| `PORT` | Port for the Express server | `3001` |
| `FRONTEND_URL` | Allowed frontend origin for CORS | `http://localhost:5173` |
| `MONGODB_URI` | MongoDB Atlas connection string | — |

### Frontend (root `.env`)

| Variable | Description | Default |
| --- | --- | --- |
| `VITE_API_URL` | Base URL for the backend API (`src/services/api.js`) | `http://localhost:3001` |

> Firebase configuration is initialized directly in `src/services/firebase.js` (no `VITE_FIREBASE_*` environment variables are referenced in the current codebase).

## Getting Started / Local Setup

### Prerequisites
- Node.js `>=18.0.0` and npm
- A Google Gemini API key
- A MongoDB Atlas connection string (for `MONGODB_URI`)

### 1. Clone the repository

```bash
git clone https://github.com/Sujay-kulal/ResumeIQ
cd ResumeIQ
```

### 2. Set up & run the backend

```bash
cd backend
npm install
cp .env.example .env
# Edit .env and add your GEMINI_API_KEY, MONGODB_URI, PORT, and FRONTEND_URL
npm run dev
```

Available backend scripts (`backend/package.json`):
- `npm run dev` — runs `node --watch server.js`
- `npm start` — runs `node server.js`

### 3. Set up & run the frontend

Open a new terminal in the repository root:

```bash
npm install
npm run dev
```

Available frontend scripts (root `package.json`):
- `npm run dev` — starts the Vite dev server (`vite`)
- `npm run build` — builds for production (`vite build`)
- `npm run preview` — previews the production build (`vite preview`)
- `npm run lint` — runs ESLint (`eslint .`)
- `npm run deploy` — runs `npm run build && firebase deploy`

## Author

**Sujay M** — [LinkedIn](https://www.linkedin.com/in/sujay-m-cs/)
