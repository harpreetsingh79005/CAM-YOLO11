# CAM-YOLO11

CAM-YOLO11 is a research prototype for camouflage-object surveillance. It combines a React dashboard, an Express API, a Python image-inference pipeline, Grad-CAM visualization, detection history, and a hash-linked blockchain demonstration.

## Features

- Image analysis with YOLO detections, confidence filtering, and Grad-CAM heatmaps.
- Video-analysis and false-positive test-suite API workflows.
- Dashboard, history, analytics, research, and blockchain views.
- JSON-backed detection records and SHA-256-linked ledger verification.
- Configurable model path, confidence threshold, upload limit, and server port.

## Requirements

- Node.js and npm.
- Python 3 with the Python packages used by `yolo_pipeline.py` (OpenCV and NumPy; PyTorch and Ultralytics for model inference).
- A compatible YOLO model weights file for live model inference. No model weights are included in this repository.

## Run locally

```powershell
npm install
Copy-Item .env.example .env
npm run dev
```

The Vite development server listens on port `3000` by default. Configuration is read from `.env`; see [`.env.example`](.env.example). The development server also provides the API routes.

For a production build:

```powershell
npm run build
$env:NODE_ENV = "production"
npm start
```

The production server serves the generated `dist/` build. Set `MODEL_PATH` in `.env` to the location of your model weights before running inference. Keep local credentials and environment files out of version control.

## Useful commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Vite development server and API middleware. |
| `npm run build` | Build the frontend into `dist/`. |
| `npm run lint` | Run the TypeScript compiler without emitting files. |
| `npm run preview` | Preview the production frontend build. |

## Project layout

| Path | Contents |
| --- | --- |
| `src/` | React dashboard, styling, and detection types. |
| `server.ts`, `server/api.ts` | Express endpoints, detection orchestration, persistence, and blockchain logic. |
| `yolo_pipeline.py` | Python inference, OpenCV processing, and Grad-CAM heatmap generation. |
| `database/surveillance_db.json` | Checked-in empty JSON database seed; runtime logs are not tracked. |
| `docs/API.md` | Backend endpoint and response documentation. |
