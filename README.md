# 🌾 AgriSakha — AI Crop Disease Detection for Farmers

> Snap a photo of a crop leaf and get an AI diagnosis, a confidence score, a visual explanation of what the model looked at, and practical next steps, in **English, Hindi or Marathi**.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.1-000000?logo=flask&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.21-FF6F00?logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-3.15-D00000?logo=keras&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)

<!-- TODO: add a screenshot or GIF of the app here, e.g. ![AgriSakha demo](docs/demo.gif) -->
<!-- TODO: add a live demo link once deployed -->

---

## Overview

Smallholder farmers often notice crop disease late, and expert advice is not always within reach. **AgriSakha** is a mobile-friendly web app that gives a quick first-level check: the farmer photographs a leaf, and a deep-learning model identifies the crop and the likely condition. The app then explains the symptoms, how to prevent the problem, and what to do next, in the farmer's own language.

The project is built end to end: a trained **MobileNetV2** image classifier, a **Flask** inference API, a multilingual knowledge base, and a dependency-free responsive frontend with voice output.

| | |
|---|---|
| **Crops covered** | Rice, Maize, Soyabean, Wheat, Groundnut, Potato, Tomato, Cotton |
| **Classes** | 24 (8 healthy, 16 conditions covering diseases, pest damage and nutrient deficiency) |
| **Languages** | English, Hindi (हिन्दी), Marathi (मराठी) |
| **Input** | JPG, PNG or WEBP leaf photo (camera, gallery, drag-and-drop or paste) |

---

## Key Features

- **Leaf-to-diagnosis in one step:** upload or capture a photo and get the crop, condition and top-3 matches.
- **Honest about uncertainty:** if the top prediction is below a configurable confidence threshold (default 60%), the app does not guess. It shows the closest matches and asks for a better photo.
- **Explainable AI:** an *occlusion-sensitivity heatmap* highlights the parts of the leaf that influenced the result. It is model-agnostic and works with any Keras classifier.
- **Actionable guidance:** every known condition has symptoms, prevention tips, next steps and a typical-risk level (none / low / moderate / high), plus a pointer to the Kisan Call Centre helpline.
- **Truly multilingual:** the full UI and all disease content are available in 3 languages, with a language chooser on first visit and a switcher in the navbar.
- **Voice output:** results can be read aloud using the browser's Web Speech API (`en-IN`, `hi-IN`, `mr-IN`). Marathi falls back to a Hindi voice when no Marathi voice is installed.
- **Built for slow networks and low-end phones:** photos are resized and compressed in the browser before upload, and the frontend has no framework or library dependencies.
- **Privacy-minded:** images are decoded and analysed in memory and never written to disk. Recent scans are stored only in the user's own browser (`localStorage`).
- **Polished UX:** dark and light themes, scroll-reveal and scan animations (all respecting `prefers-reduced-motion`), and semantic, screen-reader-aware markup.

---

## Architecture

```mermaid
flowchart LR
    subgraph Client["Browser (vanilla JS, no framework)"]
        A["Camera / gallery / drag-drop / paste"] --> B["Resize to max 1280 px and compress to JPEG"]
        R["Result UI: confidence gauge, advice, heatmap, voice output"]
        H[("localStorage: theme and last 4 scans")]
        R --> H
    end

    subgraph Server["Flask backend (gunicorn in production)"]
        C["POST /predict"] --> D["Validate and decode in memory (Pillow)"]
        D --> E["Preprocess to 224x224"]
        E --> F["MobileNetV2 classifier (Keras)"]
        F --> G{"Top-1 confidence at or above threshold?"}
        G -- No --> U["Return uncertain status and closest matches"]
        G -- Yes --> I["Disease knowledge base (EN / HI / MR)"]
        G -- Yes --> X["Occlusion-sensitivity heatmap"]
        I --> J["JSON response"]
        X --> J
        U --> J
    end

    B -->|multipart image| C
    J --> R
```

### Request workflow

```mermaid
sequenceDiagram
    actor Farmer
    participant UI as Browser UI
    participant API as Flask /predict
    participant ML as MobileNetV2 model
    participant KB as Disease knowledge base

    Farmer->>UI: Take or choose a leaf photo
    UI->>UI: Resize and compress (max 1280 px)
    UI->>API: POST image (multipart)
    API->>API: Verify real image format, decode in memory
    API->>ML: Preprocessed 224x224 batch
    ML-->>API: Class probabilities (top 3 kept)
    alt confidence below threshold
        API-->>UI: status uncertain with closest matches
    else confident
        API->>KB: Look up class in the selected language
        KB-->>API: Symptoms, prevention, next steps, risk level
        API->>ML: Occluded copies of the image (7x7 grid)
        ML-->>API: Confidence drop per region
        API-->>UI: Prediction, advice and heatmap
    end
    UI-->>Farmer: Gauge, advice, heatmap and optional voice
```

### The model

| | |
|---|---|
| **Backbone** | MobileNetV2 (1.00, 224) |
| **Head** | Global average pooling → Dropout (0.3) → Dense softmax classifier (24 outputs) |
| **Input** | 224 × 224 RGB |
| **Format** | Keras `.keras` file (about 10 MB), bundled in `backend/models/` |
| **Preprocessing** | Defined in `preprocessing_spec.json` and applied identically at inference time |

<!-- TODO: add training details here: dataset source, train/val/test split, epochs, accuracy / F1, confusion matrix. Recruiters look for this. -->

---

## Tech Stack

| Layer | Technology |
|---|---|
| **ML / Inference** | TensorFlow 2.21, Keras 3, NumPy |
| **Backend** | Python, Flask 3.1, Gunicorn |
| **Image handling** | Pillow (format validation, EXIF rotation fix, decompression-bomb guard) |
| **Frontend** | HTML5, CSS3 (custom properties, dark/light themes), vanilla JavaScript (no frameworks or libraries) |
| **Templating / i18n** | Jinja2, JSON translation files (`en`, `hi`, `mr`) |
| **Browser APIs** | Web Speech API, `localStorage`, Canvas, IntersectionObserver, drag-and-drop and clipboard |
| **Config** | Environment variables via `python-dotenv` (12-factor style) |

---

## Project Structure

```
AgriSakha/
├── .gitignore
└── backend/
    ├── app.py                      # Flask app: routes, config, security headers, error handling
    ├── requirements.txt            # Pinned dependencies
    ├── .env.example                # Documented configuration template
    ├── test_prediction.py          # CLI script to exercise /predict with an image
    ├── models/
    │   ├── AgriSakha_MobileNetV2.keras   # Trained classifier
    │   ├── class_names.json              # 24 class labels
    │   └── preprocessing_spec.json       # Input size and scaling used in training
    ├── services/
    │   ├── prediction_service.py   # Image validation, preprocessing, top-k, heatmap
    │   └── disease_service.py      # Multilingual disease info and risk levels
    ├── translations/               # UI strings: en.json, hi.json, mr.json
    ├── templates/                  # language.html (chooser), index.html (main app)
    └── static/                     # style.css, app.js
```

---

## Getting Started

### Prerequisites
- A recent Python 3 version supported by TensorFlow 2.21
- `pip` and `venv`

### Run locally

```bash
git clone https://github.com/omkrve/AgriSakha.git
cd AgriSakha/backend

python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate

pip install -r requirements.txt

cp .env.example .env              # then set SECRET_KEY (see below)
python app.py
```

Open **http://127.0.0.1:5000**, pick a language and upload a leaf photo.

Generate a secret key for `.env`:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

### Try the API directly

```bash
python test_prediction.py path/to/leaf.jpg
# or against another host:
python test_prediction.py path/to/leaf.jpg --url http://127.0.0.1:5000/predict
```

### Run in production

```bash
gunicorn -w 2 -b 0.0.0.0:8000 app:app
```

Set `SECRET_KEY` (required so language choice works across workers) and, when serving over HTTPS, `SESSION_COOKIE_SECURE=1`. The `/health` endpoint is designed for load-balancer and uptime checks.

---

## API Reference

| Method | Route | Purpose |
|---|---|---|
| `GET` | `/` | Language chooser on first visit, then the main app |
| `POST` | `/set-language` | Stores the chosen language (`en`, `hi`, `mr`) in the session |
| `POST` | `/predict` | Accepts a multipart `image` field and returns the diagnosis |
| `GET` | `/health` | Returns `{"status": "ok", "classes": 24}` |

**`POST /predict` — confident result**

```json
{
  "success": true,
  "status": "ok",
  "prediction": { "crop": "Potato", "disease": "Late Blight", "confidence": 94.3, "risk": "high" },
  "candidates": [ { "key": "Potato_Late_Blight", "crop": "Potato", "disease": "Late Blight", "confidence": 94.3 } ],
  "information": { "symptoms": "...", "prevention": "...", "next_steps": "..." },
  "heatmap": "data:image/jpeg;base64,..."
}
```

The `candidates` list holds the top 3 matches. When confidence is below the threshold the response has `"status": "uncertain"` and contains only `candidates`. Errors return `{"success": false, "error": "<message in the user's language>"}` with an appropriate 4xx/5xx status.

*(Values above are illustrative.)*

---

## Configuration

All settings are optional environment variables (see `backend/.env.example`).

| Variable | Default | Description |
|---|---|---|
| `SECRET_KEY` | random per start | Signs the session cookie. **Set this in production.** |
| `CONFIDENCE_THRESHOLD` | `0.60` | Below this, the app asks for a better photo instead of guessing |
| `AGRISAKHA_EXPLAIN` | `1` | Set to `0` to skip the heatmap and respond faster on small servers |
| `MAX_UPLOAD_MB` | `8` | Largest accepted upload |
| `AGRISAKHA_PREPROCESS` | from spec | Override pixel scaling: `unit`, `symmetric` or `raw` |
| `AGRISAKHA_MODEL_DIR` | `backend/models` | Load the model from another directory |
| `SESSION_COOKIE_SECURE` | `0` | Set to `1` when serving over HTTPS |
| `FLASK_DEBUG` | `0` | Development only |
| `HOST` / `PORT` | `127.0.0.1` / `5000` | Bind address for `python app.py` |
| `LOG_LEVEL` | `INFO` | Python logging level |

---

## Engineering Highlights

- **Secure by default:** real image-format validation (not the file extension), a decompression-bomb guard (`MAX_IMAGE_PIXELS`), request size limits, `HttpOnly` / `SameSite` cookies, and security headers (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`). `Cache-Control: no-store` is applied to `/predict`.
- **No filesystem writes for uploads:** images are processed from the request stream, so there is no path-traversal surface and nothing to clean up.
- **Failure isolation:** the heatmap is a bonus feature, and any error in it is logged and swallowed so it can never break a prediction. Real exceptions go to the server log, never to the user.
- **Robust model output handling:** the service accepts either softmax probabilities or raw logits.
- **Performance-conscious:** the model, class names and translations load once at startup. The heatmap evaluates all occluded variants in a single batched forward pass.
- **Graceful degradation:** voice output hides itself where speech synthesis is unsupported, `localStorage` failures are tolerated, and a missing translation file falls back to English.
- **Accessible UI:** ARIA live regions for status messages, `prefers-reduced-motion` support and semantic HTML.

---

## Skills Demonstrated

| Area | Evidence in this project |
|---|---|
| **Machine learning engineering** | Packaging a trained CNN for inference, input preprocessing contracts, confidence thresholding, model-agnostic explainability |
| **Backend / API design** | Flask service with clear routes, JSON contracts, structured error handling, health checks, environment-based configuration |
| **Security awareness** | Upload validation, resource limits, cookie hardening, response headers, secrets via environment |
| **Frontend engineering** | Dependency-free SPA-style interactions, client-side image compression, responsive and accessible UI, Web APIs |
| **Product thinking** | Designed for low-connectivity, multilingual, non-technical users; transparent about uncertainty and limits |
| **Cloud / DevOps readiness** | Twelve-factor configuration, Gunicorn deployment path, load-balancer-friendly `/health` endpoint |

---

## Roadmap

- [ ] Containerize with Docker for reproducible deployment
- [ ] Deploy on AWS (for example EC2 or ECS behind an Application Load Balancer) with CloudWatch logging
- [ ] Infrastructure as Code with Terraform
- [ ] CI/CD with GitHub Actions (lint, tests, build, deploy)
- [ ] Automated tests with `pytest` for the prediction and disease services
- [ ] Publish model evaluation results (accuracy, per-class metrics)
- [ ] More crops and regional languages

---

## Disclaimer

AgriSakha provides an **AI-based first-level assessment** and does not replace professional agricultural advice. Accuracy depends on photo quality. For treatment decisions, consult a local agricultural expert or call the Kisan Call Centre.

---

## Author

**Omkr** · [@omkrve](https://github.com/omkrve)

<!-- TODO: add LinkedIn / portfolio links -->
<!-- TODO: add a LICENSE file and a License section if you want others to reuse the code -->
