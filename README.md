# 🌾 AgriSakha — Cloud-Based Smart Crop Sensing

> Snap a photo of a crop leaf and get an AI diagnosis, a confidence score, a visual explanation of what the model looked at, and practical next steps, in **English, Hindi or Marathi**. Containerized with Docker, deployed on Kubernetes on AWS, and shipped through a Jenkins CI/CD pipeline.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.1-000000?logo=flask&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.21-FF6F00?logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-3.15-D00000?logo=keras&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-k3s-326CE5?logo=kubernetes&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-D24939?logo=jenkins&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-EC2%20%7C%20ALB%20%7C%20CloudWatch-FF9900?logo=amazonaws&logoColor=white)

<p align="center">
  <img src="docs/screenshots/02-home.jpg" alt="AgriSakha home page" width="100%">
</p>

> **About the live demo:** AgriSakha was deployed on AWS EC2 (Kubernetes, behind a load balancer with HTTPS). To avoid ongoing cloud charges the instance is not kept running, so this README documents the working system with screenshots of the app, the deployment and the CI/CD pipeline (see [Screenshots](#screenshots) and [Deployment Evidence](#deployment-evidence)). Everything can also be run locally in a few commands (see [Getting Started](#getting-started)).

---

## Table of Contents

- [Overview](#overview)
- [Screenshots](#screenshots)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [The Model](#the-model)
- [Deployment and DevOps](#deployment-and-devops)
  - [Deployment Evidence](#deployment-evidence)
- [Tech Stack](#tech-stack)
- [Design Documentation](#design-documentation)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [API Reference](#api-reference)
- [Configuration](#configuration)
- [Testing](#testing)
- [Engineering Highlights](#engineering-highlights)
- [Skills Demonstrated](#skills-demonstrated)
- [Limitations](#limitations)
- [Roadmap](#roadmap)
- [References](#references)

---

## Overview

Crop diseases are usually identified by eye, which depends on the observer's experience and on how quickly an agricultural expert can be reached. In remote areas that delay lets a disease keep spreading. **AgriSakha** gives farmers a quick first-level check: photograph a leaf, and a deep-learning model identifies the crop and the likely condition. The app then explains the symptoms, how to prevent the problem, and what to do next, in the farmer's own language.

The project is built end to end: a trained **MobileNetV2** image classifier, a **Flask** inference API, a multilingual knowledge base, a dependency-free responsive frontend with voice output, and a cloud deployment pipeline.

| | |
|---|---|
| **Crops covered** | Rice, Maize, Soyabean, Wheat, Groundnut, Potato, Tomato, Cotton |
| **Classes** | 24 (8 healthy, 16 conditions covering diseases, pest damage and nutrient deficiency) |
| **Model accuracy** | **86.47%** test accuracy, **85.69%** macro F1 (MobileNetV2), against a 78.54% custom-CNN baseline |
| **Languages** | English, Hindi (हिन्दी), Marathi (मराठी) |
| **Input** | JPG, PNG or WEBP leaf photo (camera, gallery, drag-and-drop or paste), up to 8 MB |
| **Hosting** | Docker image on Docker Hub, run on Kubernetes (k3s) on AWS EC2 behind an Application Load Balancer, built by Jenkins (demo instance is stopped to save cloud credits; see screenshots) |

---

## Screenshots

> The app is not kept running (to save cloud credits), so these screenshots show the deployed application. Domain names and account details have been removed.

### Landing page

<p align="center">
  <img src="docs/screenshots/02-home.jpg" alt="AgriSakha home page" width="100%">
</p>

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/08-features.jpg" alt="Feature overview"><br><sub><b>Features:</b> what the app offers at a glance</sub></td>
    <td width="50%"><img src="docs/screenshots/09-how-it-works.jpg" alt="How it works"><br><sub><b>How it works:</b> upload, analyse, act</sub></td>
  </tr>
</table>

### Diagnosis results

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/03-result-wheat-brown-rust.jpg" alt="Result for a wheat leaf with brown rust"><br><sub><b>Diagnosis:</b> crop, condition, confidence gauge, risk level, top-3 matches, symptoms, prevention and next steps</sub></td>
    <td width="50%"><img src="docs/screenshots/04-result-potato-healthy.jpg" alt="Result for a healthy potato leaf"><br><sub><b>Healthy leaf:</b> the app reports healthy crops too, with a "None" risk level</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/05-marathi-result.jpg" alt="Result in Marathi"><br><sub><b>Marathi:</b> the whole interface and all advice are translated</sub></td>
    <td width="50%"><img src="docs/screenshots/06-hindi-result.jpg" alt="Result in Hindi"><br><sub><b>Hindi:</b> same experience, same quality</sub></td>
  </tr>
</table>

### Mobile-first

The layout is built for the phones farmers actually use.

<p align="center">
  <img src="docs/screenshots/12-mobile-flow.jpg" alt="Mobile flow: upload, scanning, language selection" width="85%">
</p>
<p align="center">
  <img src="docs/screenshots/07-mobile.jpg" alt="AgriSakha results on a phone" width="85%">
</p>

### Expert help and disclaimer

<p align="center">
  <img src="docs/screenshots/11-expert-help-and-disclaimer.jpg" alt="Expert help card and disclaimer" width="55%">
</p>

<details>
<summary>Language chooser and FAQ</summary>
<br>
<img src="docs/screenshots/01-language-select.jpg" alt="Language chooser screen" width="100%">
<br><br>
<img src="docs/screenshots/10-faq.jpg" alt="FAQ section" width="100%">
</details>

---

## Key Features

- **Leaf-to-diagnosis in one step:** upload or capture a photo and get the crop, condition and top-3 matches.
- **Honest about uncertainty:** if the top prediction is below a configurable confidence threshold (default 60%), the app does not guess. It shows the closest matches and asks for a better photo.
- **Explainable AI:** an *occlusion-sensitivity heatmap* highlights the parts of the leaf that influenced the result. It is model-agnostic and works with any Keras classifier.
- **Actionable guidance:** every known condition has symptoms, prevention tips, next steps and a typical-risk level (none / low / moderate / high), plus a pointer to the Kisan Call Centre helpline.
- **Truly multilingual:** the full UI and all disease content are available in 3 languages, with a language chooser on first visit and a switcher in the navbar. Missing strings fall back to English.
- **Voice output:** results can be read aloud using the browser's Web Speech API (`en-IN`, `hi-IN`, `mr-IN`). Marathi falls back to a Hindi voice when no Marathi voice is installed.
- **Built for slow networks and low-end phones:** photos are resized and compressed in the browser before upload, and the frontend has no framework or library dependencies.
- **Privacy-minded:** images are decoded and analysed in memory and never written to disk. Recent scans are stored only in the user's own browser (`localStorage`).
- **Polished UX:** dark and light themes, scroll-reveal and scan animations (all respecting `prefers-reduced-motion`), and semantic, screen-reader-aware markup.

---

## Architecture

### Cloud architecture

<p align="center">
  <img src="docs/architecture-aws.jpg" alt="AgriSakha cloud architecture: CI/CD pipeline, AWS EC2 with Kubernetes, load balancer and DNS" width="100%">
</p>

S3, DynamoDB and CloudWatch appear in the diagram as optional AWS services. The application itself has no database: scan history lives in the user's browser, and prediction reports are generated on the fly.

### Application architecture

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

---

## The Model

| | |
|---|---|
| **Backbone** | MobileNetV2 (1.00, 224), pretrained feature extractor |
| **Head** | Global average pooling → Dropout (0.3) → Dense softmax classifier (24 outputs) |
| **Training approach** | Transfer learning: the base is frozen and only the classification head is trained (30,744 trainable of 2,288,728 total parameters) |
| **Input** | 224 × 224 RGB |
| **Format** | Keras `.keras` file (about 10 MB), bundled in `backend/models/` |
| **Preprocessing** | Defined in `preprocessing_spec.json` and applied at inference time |
| **Data source** | *15 Crop and 45 Disease and Healthy dataset* (Mendeley Data), as cited in the project report |

### Evaluation

A custom CNN baseline was trained first and compared with MobileNetV2 on the held-out test set.

| Metric | CNN baseline | **MobileNetV2** |
|---|---|---|
| Test accuracy | 78.54% | **86.47%** |
| Test loss | 0.6611 | **0.3616** |
| Macro precision | 77.43% | **86.51%** |
| Macro recall | 75.26% | **85.99%** |
| Macro F1-score | 74.49% | **85.69%** |

These numbers describe performance on the test split of the dataset and do not guarantee the same accuracy on field photos (see [Limitations](#limitations)).

### Supported crops and conditions

| Crop | Classes |
|---|---|
| Rice | Healthy, Brown Spot, Leaf Blast |
| Maize | Healthy, Leaf Spot, Streak Virus |
| Soyabean | Healthy, Caterpillar damage, *Diabrotica speciosa* damage |
| Wheat | Healthy, Brown Rust, Yellow Rust |
| Groundnut | Healthy leaf, Leaf Spot, Nutrition deficiency |
| Potato | Healthy, Early Blight, Late Blight |
| Tomato | Healthy, Leaf Blight, Septoria Leaf Spot |
| Cotton | Healthy leaf, Bacterial Blight, Curl Virus |

---

## Deployment and DevOps

AgriSakha is containerized and deployed on AWS with an automated build pipeline.

<p align="center">
  <img src="docs/deployment-pipeline.jpg" alt="Deployment pipeline from developer to Kubernetes pod on AWS EC2" width="55%">
</p>

| Stage | What happens |
|---|---|
| **Source** | Code is pushed to GitHub |
| **CI** | A Jenkins pipeline builds and tests the application |
| **Package** | The app (Flask + Gunicorn, with the model and JSON resources) is built into a Docker image and pushed to Docker Hub |
| **Run** | The image is pulled onto a self-managed Kubernetes (k3s) cluster on an AWS EC2 Ubuntu instance, where a Deployment runs the AgriSakha pod behind a Kubernetes Service |
| **Traffic** | A GoDaddy DNS subdomain points to an AWS Application Load Balancer with an HTTPS listener, which forwards to the cluster |
| **Monitoring** | AWS CloudWatch monitors the cloud resources, and the `/health` endpoint supports health checks |

### Deployment Evidence

Because the EC2 instance is stopped to save credits, these screenshots from the running deployment serve as the demonstration. Account IDs, IP addresses, resource IDs, usernames and domain names are redacted.

**1. AWS EC2 instance** (Asia Pacific / Mumbai, `c7i-flex.large`, state *Running*, with an IAM instance profile for CloudWatch monitoring)

<img src="docs/deployment/ec2-instance.png" alt="EC2 instance details in the AWS console" width="100%">

**2. Jenkins pipeline.** Build #1 failed and build #2 succeeded after the fix, the normal CI feedback loop.

<img src="docs/deployment/jenkins-pipeline.png" alt="Jenkins AgriSakha-Pipeline with one failed and one successful build" width="100%">

**3. Docker Hub.** The built image is published to a registry with versioned tags.

<img src="docs/deployment/docker-hub.png" alt="Docker Hub repository with two image tags" width="100%">

**4. Kubernetes.** The AgriSakha pod is `Running` (1/1) in its own `agrisakha` namespace.

<img src="docs/deployment/kubernetes-pod.png" alt="kubectl get pods output showing the AgriSakha pod running" width="100%">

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
| **Containers & orchestration** | Docker, Docker Hub, Kubernetes (k3s) |
| **CI/CD** | GitHub, Jenkins |
| **Cloud** | AWS EC2 (Ubuntu), Application Load Balancer, CloudWatch |
| **Networking** | GoDaddy DNS (subdomain), HTTPS |
| **Config** | Environment variables via `python-dotenv` (12-factor style) |

---

## Design Documentation

<details>
<summary>UML and model diagrams from the project report (click to expand)</summary>
<br>

**Use-case diagram**

<img src="docs/design/use-case-diagram.jpg" alt="Use-case diagram" width="100%">

**Class diagram**

<img src="docs/design/class-diagram.jpg" alt="Class diagram" width="100%">

**Sequence diagram**

<img src="docs/design/sequence-diagram.jpg" alt="Sequence diagram" width="100%">

**Activity diagram**

<img src="docs/design/activity-diagram.jpg" alt="Activity diagram" width="100%">

**Model summary (MobileNetV2 with custom head)**

<img src="docs/design/model-summary.png" alt="Keras model summary" width="100%">

</details>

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

## Testing

The project report documents a test plan with **8 unit tests** (image validation, preprocessing, model inference, class mapping, disease lookup, language fallback, heatmap generation, health check), **8 integration tests** (frontend to backend, preprocessing to model, model to class mapping, heatmap, language switching and speech output) and **12 system tests** covering the full user journey, including invalid uploads. All 12 system tests are recorded as passed.

`backend/test_prediction.py` is included for quick manual testing of the `/predict` endpoint.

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
| **Machine learning engineering** | Baseline-vs-transfer-learning comparison, evaluation with macro metrics, packaging a trained CNN for inference, confidence thresholding, model-agnostic explainability |
| **Backend / API design** | Flask service with clear routes, JSON contracts, structured error handling, health checks, environment-based configuration |
| **Cloud and DevOps** | Docker image, Jenkins CI pipeline, self-managed Kubernetes (k3s) on AWS EC2, Application Load Balancer with HTTPS, DNS setup, CloudWatch monitoring |
| **Security awareness** | Upload validation, resource limits, cookie hardening, response headers, secrets via environment |
| **Frontend engineering** | Dependency-free interactions, client-side image compression, responsive and accessible UI, Web APIs |
| **Product thinking** | Designed for low-connectivity, multilingual, non-technical users; transparent about uncertainty and limits |

---

## Limitations

AgriSakha is a first-level assessment tool, not a replacement for an agronomist.

- It recognises only the **24 classes** it was trained on and cannot reliably identify anything outside them.
- Blurry photos, poor lighting, cluttered backgrounds and partly visible leaves reduce accuracy.
- Test-set accuracy does not guarantee the same accuracy on real field photos, which differ in lighting, camera quality, leaf orientation and disease severity.
- A high confidence score does not guarantee a correct diagnosis, and visually similar diseases can be confused.
- The app needs an internet connection, and some translated text may fall back to English.
- Scan history is stored in the browser only, so there are no accounts or centralized reports.

---

## Roadmap

- [ ] Add the Dockerfile, Jenkinsfile and Kubernetes manifests to this repository
- [ ] Infrastructure as Code with Terraform
- [ ] Automated `pytest` suite run inside the Jenkins pipeline
- [ ] Data augmentation, hyperparameter tuning and fine-tuning of the MobileNetV2 base
- [ ] Collect real-field images to improve generalization
- [ ] More crops, diseases and regional languages
- [ ] Lightweight offline model for low-connectivity areas
- [ ] Weather-based disease-risk advisory
- [ ] User accounts, downloadable reports and centralized scan history

---

## References

1. *15 Crop and 45 Disease and Healthy dataset.* Mendeley Data, Version 1. https://doi.org/10.17632/8fr7grr73p.1
2. *MobileNetV2: Inverted Residuals and Linear Bottlenecks.* CVPR 2018, 4510–4520. https://doi.org/10.1109/CVPR.2018.00474
3. *TensorFlow: A System for Large-Scale Machine Learning.* OSDI 2016.

---

## Disclaimer

AgriSakha provides an **AI-based first-level assessment** and does not replace professional agricultural advice. Accuracy depends on photo quality. For treatment decisions, consult a local agricultural expert or call the Kisan Call Centre.
