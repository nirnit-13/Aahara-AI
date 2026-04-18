# Aahara AI — Ingredient-Based Intelligent Recipe Identification System

Aahara AI is a full-stack intelligent cooking assistant that identifies raw ingredients from photos, extracts ingredient text from product packets and recipe documents, and recommends personalized recipes. The system combines computer vision, OCR, and machine learning with a FastAPI backend and a ReactJS frontend.

## Highlights

- **End-to-end ingredient recognition** — From image upload to recipe suggestions
- **CNN-based classification** — Transfer learning with MobileNetV2 for 20+ ingredient classes
- **Advanced OCR** — Automatic preprocessing with Tesseract and intelligent PSM selection
- **Hybrid routing** — Smart ML vs. OCR decision engine based on image characteristics
- **RESTful API backend** — FastAPI with authentication and database support
- **Interactive frontend** — ReactJS + Vite with real-time results and a chat assistant
- **Dataset utilities** — Scripts for downloading, augmenting, and validating ingredients
- **Visualization dashboard** — Per-input result cards and summary analytics

---

## Repository Structure

```
phase1_installation_testing/     # Environment setup & dependency testing
  ├── test_ocr.py                # Tesseract OCR validation
  └── test_opencv.py             # OpenCV functionality tests

phase2_image_handling/           # Image loading, resizing, and visualization
  ├── image_handling.py
  ├── input_images/
  └── output_images/

phase3_preprocessing/            # Advanced image preprocessing pipeline
  ├── preprocess.py              # CLAHE, edge detection, thresholding
  ├── input_images/
  └── preprocess_images/

phase4_cnn_model/                # CNN training & model management
  ├── train_model.py             # MobileNetV2 transfer learning trainer
  ├── augment_dataset.py
  ├── prepare_recipe_dataset.py
  ├── fetch_wikipedia_images.py
  ├── ingredient_model.keras
  ├── class_names.json
  ├── dataset/
  ├── dataset_augmented/
  └── saved_model/

phase5_OCR/                      # Standalone OCR processing
  ├── ocr_with_filters.py
  ├── input/
  └── output/

phase6_ML+OCR/                   # Hybrid ML + OCR router
  ├── main.py
  ├── ml_module.py
  ├── ocr_module.py
  ├── ingredient.weights.h5
  └── input/

phase7_backend/                  # FastAPI backend server
  ├── main.py
  ├── ml_module.py
  ├── ocr_module.py
  ├── recipes_data.py
  ├── requirements.txt
  ├── app/                       # FastAPI route handlers
  ├── data/                      # Database files & schemas
  └── uploads/                   # User-uploaded image storage

frontend/                        # ReactJS + Vite frontend
  ├── src/
  │   ├── App.jsx
  │   ├── pages/                 # Dashboard, Upload, Manual Entry, etc.
  │   ├── components/            # Reusable UI components
  │   ├── context/
  │   └── utils/
  ├── public/
  │   ├── vegetables/
  │   └── project-images/
  ├── package.json
  └── vite.config.js

dataset/                         # Primary ingredient dataset (~20 classes)
dataset_recipe/                  # Recipe-augmented dataset
test/                            # Extended test dataset (40+ ingredient classes)
images/                          # Example placeholder & test images

Utility Scripts:
  ├── check_counts.py
  ├── check_dataset.py
  └── download_images.py
```

---

## Quick Install

### 1. Prerequisites

**Windows:**
```powershell
# Tesseract OCR — download from:
# https://github.com/UB-Mannheim/tesseract/wiki
# Default install path: C:\Program Files\Tesseract-OCR\tesseract.exe

# Node.js — download from: https://nodejs.org/
```

**macOS:**
```bash
brew install tesseract node
```

**Linux:**
```bash
sudo apt-get install tesseract-ocr nodejs npm
```

### 2. Python Virtual Environment

**PowerShell (Windows):**
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**Bash (macOS / Linux):**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Backend Dependencies

```bash
pip install -r phase7_backend/requirements.txt
```

### 4. Install Frontend Dependencies

```bash
cd frontend
npm install
cd ..
```

### 5. Configure Tesseract Path

Update the Tesseract path in `phase5_OCR/ocr_with_filters.py` and `phase6_ML+OCR/ocr_module.py`:

```python
import pytesseract

# Windows
pytesseract.pytesseract.tesseract_cmd = r'C:\Program Files\Tesseract-OCR\tesseract.exe'

# macOS
# pytesseract.pytesseract.tesseract_cmd = '/usr/local/bin/tesseract'
```

### 6. Database & Data Preparation

```bash
# Seed database with sample recipes (optional)
python phase7_backend/seed_real_data.py

# Verify database integrity
python phase7_backend/check_db.py
```

### 7. Frontend Environment

Copy `frontend/.env.example` to `frontend/.env` and set your API URL:

```
VITE_API_BASE_URL=http://127.0.0.1:8000
```

---

## Usage

### Phase 1 — Installation Testing

```bash
python phase1_installation_testing/test_opencv.py
python phase1_installation_testing/test_ocr.py
```

### Phase 2 — Image Handling

```bash
python phase2_image_handling/image_handling.py
```

### Phase 3 — Preprocessing

```bash
python phase3_preprocessing/preprocess.py
```

Output is saved to `phase3_preprocessing/preprocess_images/`.

### Phase 4 — Model Training

```bash
# Train a new ingredient classifier
python phase4_cnn_model/train_model.py

# Augment the training dataset
python phase4_cnn_model/augment_dataset.py

# Fetch ingredient images from Wikipedia
python phase4_cnn_model/fetch_wikipedia_images.py
```

See `TRAINING_GUIDE.md` for full training instructions.

### Phase 5 — OCR Pipeline

```bash
python phase5_OCR/ocr_with_filters.py
```

The script tries multiple Tesseract preprocessing and PSM combinations for best results.

### Phase 6 — ML + OCR Hybrid Router

```bash
python phase6_ML+OCR/main.py
```

The router analyzes image characteristics (text density, edge patterns) and picks the optimal pipeline.

### Phase 7 — Backend API

```bash
python phase7_backend/main.py
```

Runs at **http://localhost:8000** by default.

Key endpoints:

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/upload` | Classify ingredient from image |
| `GET` | `/recommend` | Fetch recipes by ingredient list |
| `POST` | `/generate-instructions` | AI-generated step-by-step recipe |
| `POST` | `/gemini-chat` | In-app cooking assistant chat |
| `POST` | `/auth/login` | User authentication |
| `GET` | `/docs` | Swagger UI (interactive API docs) |

### Frontend — React App

```bash
cd frontend
npm run dev
```

Runs at **http://localhost:5173** by default.

**Production build:**
```bash
npm run build
```

---

## Model Summary

### Architecture

- **Base model:** MobileNetV2 (ImageNet pre-trained weights)
- **Custom head:** Global Average Pooling → BatchNormalization → Dense(128) → Dropout(0.4) → Dense(64) → Dropout(0.3) → Dense(N, softmax)

### Input Specifications

- **Input shape:** 224 × 224 × 3 (RGB)
- **Preprocessing:** MobileNetV2 `preprocess_input()` — scales to [-1, 1]
- ⚠️ **Never use simple `/255.0` scaling** — it will break predictions

### Training Configuration

| Setting | Value |
|---------|-------|
| Optimizer | Adam (lr=0.001) |
| Loss | Categorical Crossentropy |
| Batch size | 32 |
| Epochs | 50 (with early stopping) |
| Augmentation | Rotation, zoom, shift, flip |

---

## Detection & Routing Logic

The hybrid router (Phase 6) selects between ML and OCR based on image analysis:

1. **Image analysis** — Compute text-pixel ratio and edge density
2. **Decision threshold** — If text ratio > 15%, route to OCR; otherwise use ML
3. **ML path** — Image classification → ingredient + confidence score
4. **OCR path** — Multi-preset Tesseract → text extraction → recipe lookup
5. **Output** — Structured JSON with results, confidence, and recipe recommendations

### Confidence Thresholds

- ML predictions below **0.50** confidence are discarded
- If both ML and OCR produce results, they are merged (Vision API detections take priority)
- Recipes require a **≥ 60% ingredient match score** to be recommended

---

## System Workflow

```
User Input (Image / Manual / Selection)
    ↓
[Phase 7 Backend] FastAPI Server
    ↓
[Phase 6 Router] ML vs. OCR Decision
    ├─→ [Phase 4 ML] Ingredient Classification
    └─→ [Phase 5 OCR] Text Extraction
    ↓
[Database] Recipe Lookup & Scoring
    ↓
[AI Service] Step-by-Step Instruction Generation + Chat
    ↓
[Frontend] Results Display — Recipes, Instructions, Wishlist, History
    ↓
User
```

---

## Frontend Features

The Aahara AI frontend (React + Vite + Tailwind) includes:

- **Dashboard** — Three entry modes: Upload Image, Select Vegetables, Manual Entry
- **Upload Image Page** — Drag-and-drop or camera capture with real-time ingredient detection
- **Select Vegetables Page** — Visual grid selector with instant recipe matching
- **Manual Entry Page** — Type ingredients directly and get instant recommendations
- **Recipe Detail Page** — Ingredient overview, AI-generated instructions, preference controls (spice level, cooking time), and an in-app chat assistant
- **Wishlist** — Save and revisit favourite recipes
- **History** — Browse past recipe views
- **Profile** — Manage name, phone, avatar, and password
- **Settings** — Notification preferences and account management

---

## Ingredient Dataset

Aahara AI recognises 20+ ingredient classes out of the box:

`cabbage`, `capsicum`, `carrot`, `cauliflower`, `chicken`, `cucumber`, `egg`, `eggplant`, `fish`, `garlic`, `ginger`, `lemon`, `okra`, `onion`, `paneer`, `peas`, `potato`, `rice`, `spinach`, `tomato`, and more.

The extended test set covers 40+ classes including fruits, additional vegetables, and non-veg proteins.

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `TesseractNotFoundError` | Verify `tesseract_cmd` path; reinstall Tesseract; check PATH |
| Keras version mismatch | Re-save models with matching local Keras: `model.save('model.keras')` |
| Wrong pixel scaling | Always use `preprocess_input()` for MobileNetV2 — never `/255.0` |
| OCR returns empty | Use higher resolution input (800 × 800+ px); ensure clean background |
| Slow model predictions | Enable GPU (CUDA/cuDNN) or reduce input resolution to 224 × 224 |
| Database connection error | Check `.env`; run `seed_real_data.py` to initialise DB |
| Frontend cannot reach backend | Ensure FastAPI is on port 8000; check CORS settings in `main.py` |
| Module import errors | Reactivate venv: `.\venv\Scripts\Activate.ps1` or `source venv/bin/activate` |

---

## Installation Checklist

- [ ] Python 3.8+ installed
- [ ] Tesseract OCR installed and path configured
- [ ] Node.js and npm installed
- [ ] Virtual environment created and activated
- [ ] Backend dependencies installed (`pip install -r phase7_backend/requirements.txt`)
- [ ] Frontend dependencies installed (`npm install` in `frontend/`)
- [ ] Database initialised (`python phase7_backend/seed_real_data.py`)
- [ ] Tesseract path set in OCR modules
- [ ] Tests passing (`test_opencv.py` and `test_ocr.py`)
- [ ] `frontend/.env` configured with backend URL

---

## Contributing

Contributions are welcome! Suggested improvements:

- Expand ingredient classes (currently 20; target 50+)
- Improve OCR preprocessing heuristics (morphological operations, edge enhancement)
- Add multi-language OCR support
- Build a mobile app using React Native
- Add real-time ingredient detection via webcam stream
- Improve recipe recommendation engine with user preferences and dietary filters
- Deploy backend to cloud (AWS Lambda, GCP Cloud Run, or Azure Functions)

Please open issues or pull requests with proposed changes and include test cases for new features.

---

## License & Author

**Project:** Aahara AI  
**Author:** NIRNIT ROY  
**Organisation:** Springboard Internship 2025 (Feb Batch 13)  

---

*Last updated: April 2026*

For questions or issues, please open a GitHub issue or contact the development team.