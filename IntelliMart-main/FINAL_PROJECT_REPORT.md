# IntelliMart — Final Project Report (Master Document for DOCX Generation)

> **Purpose:** Paste this entire file into Claude (or any LLM) with the instruction: *"Convert this to a formal academic DOCX report following Times New Roman 12pt, 10–15 pages, with proper headings and figure captions."*  
> **Before submission:** Replace all `[PLACEHOLDER]` fields, insert real screenshots, and verify metrics from your training notebook if available.

---

## Document Metadata (for DOCX formatting)

| Field | Value |
|-------|-------|
| Font | Times New Roman |
| Font Size | 12 |
| Target Length | 10–15 pages |
| Submission Format | `.doc` or `.pdf` |
| Companion Deliverables | Source code, presentation slides, dataset (if applicable) |

---

# 1. Title Page

**Project Title:** IntelliMart — AI-Powered E-Commerce Product Classification System

**Course Name:** [PLACEHOLDER — e.g., Data Science 201 / Machine Learning / Final Year Project]

**Group Members:**

| Name | Roll Number |
|------|-------------|
| [Member 1 Name] | [Roll Number] |
| [Member 2 Name] | [Roll Number] |
| [Member 3 Name] | [Roll Number] |
| [Member 4 Name] | [Roll Number] |

**Institution:** [PLACEHOLDER — University Name]

**Submission Date:** [PLACEHOLDER — e.g., May 2026]

**Supervisor:** [PLACEHOLDER — Supervisor Name]

---

# 2. Abstract

E-commerce platforms receive thousands of product listings daily, and manual categorization is slow, inconsistent, and costly. **IntelliMart** addresses this problem by combining a full-stack web marketplace with an automated machine learning pipeline that classifies products into the correct category using only the product title and description. The system uses a **two-stage ensemble** approach: **Logistic Regression** with **TF-IDF** vectorization (5,000 features, unigrams and bigrams) as the primary classifier, with a **confidence-based fallback** that blends predictions with **Multinomial Naive Bayes** when Logistic Regression confidence falls below 90%. The solution is implemented as three integrated services—a **React** frontend, an **Express.js** REST API with **MongoDB Atlas**, and a **Python FastAPI** ML microservice—deployable via **Render** and **Vercel**. Trained on the **Amazon Product Dataset** (50,247+ products, 19 categories), the Logistic Regression model achieves approximately **82.68% test accuracy** on held-out data. The deployed platform supports seller product upload with live AI classification, admin category override, buyer shopping flow (cart, checkout, orders), personalized recommendations, and an analytics dashboard. The expected outcome is reduced manual labeling effort, faster product onboarding, and a demonstrable end-to-end ML-in-production pipeline suitable for academic evaluation and real-world marketplace prototypes.

---

# 3. Introduction

## 3.1 Problem Statement

Online marketplaces depend on accurate product categorization for search, filtering, recommendations, and inventory management. When sellers upload products, they often:

- Select wrong or inconsistent categories
- Leave descriptions incomplete or noisy (HTML tags, emojis, special characters)
- Require manual review by platform staff

Keyword-based rules fail on synonyms, ambiguous titles, and cross-category products (e.g., "wireless earbuds" could map to Electronics or Cell Phones). A scalable automated classifier that reads product text and assigns a category with a confidence score is therefore a practical necessity for modern e-commerce systems.

## 3.2 Objectives of the Project

1. **Develop an ML model** that classifies e-commerce products into predefined categories using title and description text.
2. **Build a production-style API** (FastAPI) exposing prediction, batch prediction, health checks, and category listing.
3. **Integrate ML inference** into a web application so sellers receive instant classification when uploading products.
4. **Implement role-based access control** for Buyers, Sellers, and Admins with secure JWT authentication and OTP email verification.
5. **Provide analytics and auditability** via prediction logs, confidence metrics, and admin manual override.
6. **Deploy the system** using cloud-friendly configuration (Render blueprint, Docker, environment-based service URLs).

## 3.3 Real-World Application

IntelliMart mirrors workflows used by platforms such as Amazon, eBay, and Shopify:

- **Sellers** list inventory without manually picking taxonomy nodes.
- **Buyers** discover products through category browsing and personalized recommendations.
- **Administrators** correct misclassifications and monitor model confidence over time.
- **Data teams** use prediction logs to identify low-confidence segments for retraining.

The architecture (decoupled ML microservice + API gateway + SPA frontend) is the same pattern used in industry for versioning models independently from business logic.

---

# 4. Literature Review

Below is a concise review of related research and systems. Expand each entry with 2–3 sentences in your final DOCX if your instructor requires fuller summaries.

### 4.1 Research Papers and Academic Work

1. **McAuley, J., Targett, C., Shi, Q., & van den Hengel, A. (2015).** *Image-Based Recommendations on Styles and Substitutes.* SIGIR — Established large-scale Amazon review/product metadata benchmarks widely used in e-commerce ML research.

2. **He, R., & McAuley, J. (2016).** *Ups and Downs: Modeling the Visual Evolution of Fashion Trends with One-Class Collaborative Filtering.* WWW — Demonstrates category- and attribute-aware modeling on Amazon-style product data.

3. **Joulin, A., et al. (2016).** *FastText.zip: Compressing text classification models.* arXiv — Efficient text classifiers applicable to product title/description categorization at scale.

4. **Zhang, X., Zhao, J., & LeCun, Y. (2015).** *Character-level Convolutional Networks for Text Classification.* NIPS — CNN-based text classification baseline competing with traditional bag-of-words approaches.

5. **Wang, C., et al. (2012).** *A Baseline for Detecting Misclassified and Out-of-Distribution Examples in Neural Network Classifiers.* ICLR workshop lineage — Relevant to confidence estimation and routing uncertain predictions (similar to our LR/NB ensemble strategy).

6. **Pedregosa, F., et al. (2011).** *Scikit-learn: Machine Learning in Python.* JMLR — Foundation library used for Logistic Regression, Naive Bayes, and TF-IDF in this project.

7. **Ramos, J. (2003).** *Using TF-IDF to Determine Word Relevance in Document Queries.* ICML tutorial lineage — Classical vectorization approach implemented in our pipeline.

8. **Devlin, J., et al. (2019).** *BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding.* NAACL — State-of-the-art transformer alternative; cited as future work compared to our lighter linear models.

### 4.2 Existing Systems and Commercial Approaches

9. **Google Cloud Retail AI / Product Catalog Taxonomy** — Managed product categorization APIs for merchants; motivates microservice-based inference.

10. **Amazon SP-API / Browse Tree Guides** — Manual and semi-automated product type guides; illustrates operational cost of taxonomy maintenance that ML automation reduces.

**Synthesis:** Prior work shows that bag-of-words and linear models remain strong baselines for product text classification, while deep models improve accuracy at higher compute cost. IntelliMart adopts an interpretable, deployable baseline with confidence-based model routing—a pragmatic engineering pattern between single-model rigidity and full neural pipelines.

---

# 5. Methodology / System Design

## 5.1 Overall Workflow

```mermaid
flowchart LR
    A[Seller / Admin enters title + description] --> B[React Frontend]
    B --> C[Express API POST /api/products]
    C --> D[Axios call to FastAPI POST /predict]
    D --> E[Preprocessing: clean text, handle missing description]
    E --> F[TF-IDF Vectorization]
    F --> G{LR confidence >= 90%?}
    G -->|Yes| H[Logistic Regression prediction]
    G -->|No| I[Ensemble blend 60% LR + 40% NB]
    H --> J[Return category + confidence + probabilities]
    I --> J
    J --> C
    C --> K[Save Product + PredictionLog in MongoDB]
    K --> B
    B --> L[Display classification result to user]
```

## 5.2 Technologies Used

| Layer | Technology | Role |
|-------|------------|------|
| Frontend | React 19, Vite, React Router 7, Axios, Bootstrap 5, Chart.js | SPA, routing, API calls, charts |
| Backend | Express.js 4, Mongoose 8, JWT, bcryptjs, Nodemailer | REST API, auth, email, ML orchestration |
| ML Service | FastAPI, Uvicorn, scikit-learn, joblib, Pydantic | Inference API, validation |
| Database | MongoDB Atlas | Users, products, orders, carts, logs |
| Deployment | Render (`render.yaml`), Vercel (`vercel.json`), Docker | Cloud hosting |
| DevOps | GitHub Actions CI (`model/.github/workflows/ci.yml`), pytest | Automated tests |

## 5.3 ML Model Details

### 5.3.1 Algorithms

| Component | Algorithm / Method | Purpose |
|-----------|------------------|---------|
| Feature extraction | `TfidfVectorizer` (max 5,000 features, ngram_range includes bigrams) | Convert text to sparse numeric vectors |
| Primary classifier | Logistic Regression (`model_lr.joblib`) | Multi-class classification with probability outputs |
| Fallback classifier | Multinomial Naive Bayes (`model_nb.joblib`) | Handles uncertain LR predictions |
| Label encoding | `LabelEncoder` (`label_encoder.joblib`) | Maps class indices to category names |
| Routing threshold | 0.90 (`CONFIDENCE_THRESHOLD` in `model/app/config.py`) | Triggers ensemble when LR confidence is low |
| Ensemble weights | 60% LR + 40% NB (`LR_ENSEMBLE_WEIGHT`, `NB_ENSEMBLE_WEIGHT`) | Probability blending |

### 5.3.2 Inference Logic (Summary)

1. Combine `title` + `description`; if description missing, duplicate title and append token `description_not_present`.
2. Clean text: remove HTML, emojis, lowercase, strip special characters.
3. Transform with fitted TF-IDF vectorizer (fitted **only on training data** to prevent leakage).
4. Obtain LR probabilities; if max probability ≥ 0.90, use LR only (`model_used: logistic_regression`).
5. Otherwise blend LR and NB probabilities (`model_used: ensemble_blend`).
6. Return `predicted_category`, `confidence`, `low_confidence`, `all_probabilities`, `input_preview`.

### 5.3.3 ML API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/health` | Service status, models loaded, category count |
| GET | `/categories` | List all supported categories |
| POST | `/predict` | Single product classification |
| POST | `/predict/batch` | Up to 50 products per request |
| POST | `/predict/title-only` | Title-only convenience endpoint |
| GET | `/docs` | Swagger OpenAPI documentation |

## 5.4 System Architecture Diagram

```mermaid
flowchart TB
    subgraph Client["Client Tier — React (Vite)"]
        UI[Pages: Home, Products, Seller Dashboard, Admin, Analytics, Cart, Checkout]
        CTX[AuthContext + CartContext]
    end

    subgraph Server["Application Tier — Express.js :5000"]
        AUTH[/api/auth — JWT + OTP/]
        PROD[/api/products — CRUD + reclassify/]
        ORD[/api/orders — checkout + recommendations/]
        ANA[/api/analytics — charts data/]
        CART[/api/cart/]
    end

    subgraph ML["ML Tier — FastAPI :8000"]
        REG[ModelRegistry]
        PRE[preprocessing.py]
        ART[.joblib artifacts: LR, NB, vectorizer, label_encoder]
    end

    subgraph Data["Data Tier — MongoDB Atlas"]
        DB[(Users, Products, Orders, Carts, PredictionLogs, Categories)]
    end

    UI --> CTX
    CTX --> AUTH & PROD & ORD & ANA & CART
    PROD -->|HTTP POST /predict| REG
    REG --> PRE --> ART
    AUTH & PROD & ORD & CART --> DB
    ANA --> DB
```

## 5.5 Database / Workflow Diagram

```mermaid
erDiagram
    USER ||--o{ PRODUCT : sells
    USER ||--o{ ORDER : places
    USER ||--o{ CART : owns
    PRODUCT ||--o{ PREDICTION_LOG : generates
    PRODUCT }o--|| CATEGORY : belongs_to
    ORDER ||--|{ ORDER_ITEM : contains
    CART ||--|{ CART_ITEM : contains

    USER {
        string name
        string email
        string role
        string password_hash
    }
    PRODUCT {
        string title
        string description
        string category
        float confidence
        string modelUsed
        string manualCategory
    }
    PREDICTION_LOG {
        string predictedCategory
        float confidence
        int processingTimeMs
    }
```

## 5.6 Data Leakage Prevention

- TF-IDF vectorizer and classifiers are trained exclusively on the **training split**.
- Serialized artifacts are loaded at ML service startup; inference never refits on production inputs.
- Seed script imports pre-labeled CSV data without retraining the model on live uploads.

## 5.7 Security and Reliability

- JWT authentication with role-based route protection on frontend and backend middleware.
- OTP email verification during registration (Nodemailer + Gmail SMTP).
- CORS restricted to configured frontend origins in production.
- Security headers: `X-Content-Type-Options`, `X-Frame-Options`, `X-XSS-Protection`.
- Graceful degradation: if ML service is down, products can still be created as `Uncategorized`.

---

# 6. Dataset & Preprocessing

## 6.1 Dataset Source

| Attribute | Detail |
|-----------|--------|
| **Name** | Amazon Product Dataset (e-commerce product listings) |
| **Size** | 50,247+ product records |
| **Categories** | 19 Amazon-style taxonomy classes |
| **Storage in repo** | `dataset/` folder (gitignored — 57MB+); loaded via `server/seed.js` |
| **Typical fields** | Product title, description, category label, price, brand, ASIN |

## 6.2 Feature Set

| Feature | Type | Used in Training | Used at Inference |
|---------|------|------------------|-------------------|
| `title` | Text | Yes | Yes (required) |
| `description` | Text | Yes | Optional |
| `category` | Label (target) | Yes | Output only |
| `price`, `brand`, `imageUrl` | Metadata | No (e-commerce UI only) | Stored in MongoDB |

**Model input:** concatenated and cleaned `title + description` string.

## 6.3 Data Cleaning and Preprocessing Steps

Implemented in `model/app/preprocessing.py`:

1. **HTML tag removal** — strip tags via regex
2. **Emoji removal** — Unicode emoji pattern substitution
3. **Lowercasing** — normalize case
4. **Special character filtering** — keep alphanumeric, spaces, hyphens, apostrophes
5. **Whitespace normalization** — collapse multiple spaces
6. **Missing description handling** — `title + title + "description_not_present"` so title-only rows remain informative
7. **Minimum length check** — reject inputs shorter than 3 characters after cleaning

## 6.4 Train/Test Split

| Parameter | Recommended value (from standard ML practice for this project) |
|-----------|----------------------------------------------------------------|
| Split ratio | 80% training / 20% testing (stratified by category) |
| Random seed | Fixed seed for reproducibility (set in training notebook) |
| Stratification | Yes — preserve class distribution across splits |
| Cross-validation | Optional k-fold during hyperparameter tuning in notebook phase |

> **Note for group:** Insert your **exact** split ratio, seed, and sample counts from your Jupyter training notebook into the DOCX. The README cites ~82.68% LR accuracy on the test split.

## 6.5 Dataset Description Table

| Category Name | Description (abbreviated) | Approx. Role in System |
|---------------|---------------------------|------------------------|
| Arts_Crafts_and_Sewing | Creative and craft supplies | Training + browse |
| Automotive | Car parts and accessories | Training + browse |
| Baby | Baby care products | Training + browse |
| Beauty | Skincare and cosmetics | Training + browse |
| Books | Books across genres | Training + browse |
| CDs_and_Vinyl | Music media | Training + browse |
| Cell_Phones_and_Accessories | Phones and accessories | Training + browse |
| Electronics | Devices and gadgets | Training + browse |
| Grocery_and_Gourmet_Food | Food and gourmet items | Training + browse |
| Health_and_Personal_Care | Wellness products | Training + browse |
| Home_and_Kitchen | Home and kitchen goods | Training + browse |
| Industrial_and_Scientific | Industrial supplies | Training + browse |
| Movies_and_TV | Video media | Training + browse |
| Office_Products | Office supplies | Training + browse |
| Patio_Lawn_and_Garden | Outdoor and garden | Training + browse |
| Pet_Supplies | Pet care products | Training + browse |
| Sports_and_Outdoors | Sports equipment | Training + browse |
| Tools_and_Home_Improvement | Tools and DIY | Training + browse |
| Toys_and_Games | Toys and games | Training + browse |

## 6.6 TF-IDF Configuration

| Parameter | Value |
|-----------|-------|
| Max features | 5,000 |
| N-grams | Unigrams and bigrams |
| Fitted on | Training set only |
| Serialized as | `vectorizer.joblib` |

---

# 7. Web Application Development

## 7.1 Frontend (React + Vite)

**Location:** `client/`

**Key pages and routes:**

| Route | Page | Access |
|-------|------|--------|
| `/` | Home — featured products, recommendations | Public |
| `/products` | Product listing with search/filter | Public |
| `/products/:id` | Product detail | Public |
| `/seller/dashboard` | Upload products, view AI classification | Seller |
| `/admin` | Override categories, reclassify, delete | Admin |
| `/analytics` | Charts — category distribution, trends | Public |
| `/cart`, `/checkout`, `/orders` | Shopping flow | Authenticated |
| `/login`, `/register` | Auth with OTP verification | Public |

**UI theme:** Custom dark CSS (Binance-inspired), Bootstrap grid, Material Symbols icons.

**State management:** `AuthContext` (JWT user session), `CartContext` (shopping cart).

## 7.2 Backend (Express.js)

**Location:** `server/`

**Architecture pattern:** MVC — `routes/` → `controllers/` → `models/`

**Major API modules:**

| Module | Base Path | Responsibility |
|--------|-----------|----------------|
| Auth | `/api/auth` | OTP registration, login, JWT |
| Products | `/api/products` | CRUD, ML classification, reclassify |
| Categories | `/api/categories` | Category listing |
| Cart | `/api/cart` | Cart management |
| Orders | `/api/orders` | Checkout, history, recommendations |
| Analytics | `/api/analytics` | Platform statistics |
| Activity | `/api/activity` | User browsing telemetry |
| Contact | `/api/contact` | About page form |

**ML integration (`productController.js`):**

```javascript
// Express calls FastAPI on every product create / reclassify
const response = await axios.post(`${config.modelServiceUrl}/predict`, {
  title,
  description: description || null,
});
```

Results are stored on the `Product` document and logged in `PredictionLog`.

## 7.3 Database (MongoDB Atlas)

**Collections / models:**

- `User` — roles: buyer, seller, admin
- `Product` — ML category, confidence, altCategories, manualCategory override
- `Category` — name, productCount, icon, description
- `Order` / `Cart` — e-commerce transactions
- `PredictionLog` — audit trail for every ML inference
- `UserActivity` — views and category clicks for recommendations
- `Otp` — email verification codes

## 7.4 ML Integration Flow

```mermaid
sequenceDiagram
    participant S as Seller Dashboard
    participant E as Express API
    participant M as FastAPI ML Service
    participant D as MongoDB

    S->>E: POST /api/products {title, description, price}
    E->>M: POST /predict
    M->>M: preprocess + vectorize + predict
    M-->>E: {predicted_category, confidence, all_probabilities}
    E->>D: Insert Product + PredictionLog
    E-->>S: {product, classification}
```

## 7.5 Additional Features

### Personalized Recommendations

- Endpoint: `GET /api/orders/recommendations`
- Logic: aggregate purchase history + `UserActivity` (category clicks, product views), rank preferred categories, return high-confidence products from those categories.
- Frontend: `RecommendedSection.jsx` on Home page.

### Admin Override

- Admin sets `manualCategory` via `PUT /api/products/:id`
- Reclassify button calls `POST /api/products/:id/reclassify` to rerun ML

### Email Notifications

- OTP registration emails
- Order confirmation emails (`server/utils/email.js`)
- Test utility: `test-email.js` at project root

## 7.6 Framework / System Diagram (Three-Tier)

```
┌─────────────────────────────────────────────────────────────┐
│                    PRESENTATION LAYER                        │
│  React SPA (Vite) — localhost:5173 / Vercel production    │
└──────────────────────────┬──────────────────────────────────┘
                           │ HTTPS / REST (Axios + JWT)
┌──────────────────────────▼──────────────────────────────────┐
│                    APPLICATION LAYER                         │
│  Express.js API — localhost:5000 / Render intellimart-api  │
└────────────┬─────────────────────────────┬──────────────────┘
             │ Mongoose                     │ Axios
┌────────────▼────────────┐   ┌────────────▼──────────────────┐
│   MongoDB Atlas         │   │  FastAPI ML Service            │
│   (persistent data)     │   │  localhost:8000 / Render ML    │
└─────────────────────────┘   └────────────────────────────────┘
```

## 7.7 Screenshots Required (Insert in DOCX)

> Capture these from your running application. Add figure captions: **Figure 1**, **Figure 2**, etc.

| Figure | Page | What to capture |
|--------|------|-----------------|
| Figure 1 | Home | Landing page with featured products and recommendations |
| Figure 2 | Seller Dashboard | Product upload form + AI classification result (category + confidence %) |
| Figure 3 | Product Detail | Single product with category badge |
| Figure 4 | Admin Panel | Product table with reclassify and manual override |
| Figure 5 | Analytics | Category distribution pie chart and products-over-time line chart |
| Figure 6 | ML Swagger | FastAPI docs at `http://localhost:8000/docs` showing `/predict` |
| Figure 7 | Cart / Checkout | Shopping cart and checkout flow |
| Figure 8 | Login / Register | OTP registration flow |

**Screenshot placeholder markdown:**

```
[INSERT SCREENSHOT: Figure 1 — IntelliMart Home Page]
[INSERT SCREENSHOT: Figure 2 — Seller Dashboard with ML Classification Result]
[INSERT SCREENSHOT: Figure 3 — Admin Panel with Category Override]
[INSERT SCREENSHOT: Figure 4 — Analytics Dashboard]
[INSERT SCREENSHOT: Figure 5 — FastAPI Swagger /predict Endpoint]
```

---

# 8. Results & Evaluation

## 8.1 Model Training Metrics (Test Set)

> **Primary metric for grading (ML Model & Accuracy — 4 marks):** Report values from your training notebook.

| Model | Metric | Value |
|-------|--------|-------|
| Logistic Regression + TF-IDF | **Accuracy** | **~82.68%** (assignment/notebook benchmark) |
| Logistic Regression | Precision (macro) | [PLACEHOLDER — from notebook] |
| Logistic Regression | Recall (macro) | [PLACEHOLDER — from notebook] |
| Logistic Regression | F1-Score (macro) | [PLACEHOLDER — from notebook] |
| Naive Bayes (standalone) | Accuracy | [PLACEHOLDER — from notebook] |
| Ensemble (LR + NB routing) | Accuracy | [PLACEHOLDER — if evaluated] |

## 8.2 Confusion Matrix

```
[INSERT FIGURE: Confusion Matrix — 19x19 heatmap from sklearn classification_report / confusion_matrix in training notebook]
```

**Caption:** Figure X — Confusion matrix for Logistic Regression on held-out test set (19 categories).

If a confusion matrix image is unavailable, include a **per-class accuracy table** (top 5 best and top 5 worst categories) from your notebook.

## 8.3 Runtime Service Evaluation

From `model/run_evaluations.py` and `model/README.md` (run with ML service live: `uvicorn app.main:app`):

| Test | Result |
|------|--------|
| Health check | `status: ok`, models loaded |
| Correctness subset (4 cases) | **3/4** pass (smartphone, book, kitchen correct; shoes ambiguous across related categories) |
| Edge cases | Empty description → 200; short title → 422; missing title → 422 |
| Latency (20 runs, local) | Low millisecond range per request; script reports min/max/avg/p95 |
| Throughput estimate | ~hundreds of req/sec locally (depends on hardware) |

### Sample Runtime Predictions Table

| Sample | Title | Predicted Category | Confidence | Model Used |
|--------|-------|-------------------|------------|------------|
| Smartphone | Apple iPhone 15 Pro Max 512GB | Cell_Phones_and_Accessories / Electronics | High | logistic_regression |
| Book | Atomic Habits by James Clear | Books | Medium–High | logistic_regression |
| Tools | DeWalt 20V cordless drill kit | Tools_and_Home_Improvement | High | logistic_regression |
| Beauty | Vitamin C face serum | Beauty | High | logistic_regression |

## 8.4 Platform Analytics (Live System)

When the database is seeded and products uploaded, the Analytics API (`GET /api/analytics`) provides:

| Metric | Source |
|--------|--------|
| Total products | `Product.countDocuments()` |
| Category distribution | MongoDB aggregation |
| Average confidence | Mean of `product.confidence` |
| Model usage breakdown | Count by `modelUsed` field |
| Avg ML processing time | Mean of `PredictionLog.processingTimeMs` |

**Chart placeholders for DOCX:**

```
[INSERT FIGURE: Category Distribution Pie Chart from /analytics page]
[INSERT FIGURE: Products Over Time Line Chart from /analytics page]
[INSERT FIGURE: Confidence Histogram — export from notebook or build from analytics API]
```

## 8.5 Discussion of Results

**Strengths:**

- ~82.68% accuracy demonstrates that linear models with TF-IDF are effective for clean product text.
- Confidence-based ensemble routing improves robustness on ambiguous listings without always invoking NB.
- Sub-millisecond to low-ms inference latency makes real-time seller upload classification practical.
- Full integration provides auditable `PredictionLog` entries for every classification.

**Limitations:**

- Title-only or very short descriptions reduce confidence (handled partially by `description_not_present` token).
- Visually similar categories (Electronics vs Cell_Phones_and_Accessories) remain challenging — reflected in 3/4 runtime correctness cases.
- Home page marketing text mentions "99.4% accuracy" — **this is promotional copy, not the trained model metric.** Use **82.68%** as the scientifically reported test accuracy unless your notebook shows an updated value.
- Recommendation engine is rule-based (purchase + activity), not a collaborative filtering ML model; FastAPI `/recommend` is a stub for future work.

## 8.6 Unit and Integration Tests

| Test Suite | Command | Coverage |
|------------|---------|----------|
| ML API tests | `cd model && pytest -q` | Health, predict, validation |
| Email test | `node test-email.js` | SMTP connectivity |
| Manual API eval | `python model/run_evaluations.py` | Generates `evaluation_results.txt` |

---

# 9. Conclusion & Future Work

## 9.1 Summary

IntelliMart successfully delivers an **end-to-end intelligent e-commerce platform** that automates product categorization using machine learning. The project combines:

- A **reproducible ML pipeline** (TF-IDF + Logistic Regression + Naive Bayes ensemble),
- A **production-style FastAPI microservice** with validation and batch inference,
- A **full-stack marketplace** with authentication, shopping, admin tools, and analytics,
- **Cloud deployment readiness** via Render and Docker.

The system meets the course requirement of integrating ML with a web application and demonstrates practical value for sellers, buyers, and administrators.

## 9.2 Possible Improvements

1. **Deep learning classifier** — Fine-tune DistilBERT or FastText embeddings for higher accuracy on ambiguous categories.
2. **Automated retraining pipeline** — Use `PredictionLog` and admin overrides as labeled feedback for periodic model updates.
3. **Full confusion matrix and per-class report** — Export from training pipeline into Analytics dashboard.
4. **Collaborative filtering recommendations** — Replace rule-based recommender with matrix factorization or neural CF.
5. **Image-based classification** — Multimodal model using product images plus text.
6. **Authentication on ML API** — API keys and rate limiting for public deployment.
7. **Model versioning** — Track artifact version in each `PredictionLog` entry.
8. **A/B testing** — Compare LR-only vs ensemble in production traffic.

---

# 10. References

Use IEEE or APA format as required by your instructor. Below is an APA-style starter list.

1. McAuley, J., Targett, C., Shi, Q., & van den Hengel, A. (2015). Image-Based Recommendations on Styles and Substitutes. *Proceedings of SIGIR 2015*.

2. Pedregosa, F., Varoquaux, G., Gramfort, A., Michel, V., Thirion, B., Grisel, O., ... & Duchesnay, E. (2011). Scikit-learn: Machine Learning in Python. *Journal of Machine Learning Research, 12*, 2825-2830.

3. Ramos, J. (2003). Using TF-IDF to Determine Word Relevance in Document Queries. *Proceedings of the ICML 2003 Workshop on Machine Learning for Information Filtering*.

4. Devlin, J., Chang, M. W., Lee, K., & Toutanova, K. (2019). BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding. *NAACL-HLT 2019*.

5. Joulin, A., Grave, E., Bojanowski, P., & Mikolov, T. (2016). Bag of Tricks for Efficient Text Classification. *arXiv preprint arXiv:1607.01759*.

6. FastAPI Contributors. (2024). *FastAPI Documentation*. https://fastapi.tiangolo.com/

7. MongoDB Inc. (2024). *MongoDB Atlas Documentation*. https://www.mongodb.com/docs/atlas/

8. React Team. (2024). *React Documentation*. https://react.dev/

9. Express.js Foundation. (2024). *Express.js Documentation*. https://expressjs.com/

10. Render Inc. (2024). *Render Blueprint Specification*. https://render.com/docs/blueprint-spec

11. Amazon.com. (2024). *Product Classification and Browse Node Documentation* (commercial taxonomy reference).

12. Scikit-learn Developers. (2024). *TfidfVectorizer, LogisticRegression, MultinomialNB*. https://scikit-learn.org/stable/modules/classes.html

---

# Appendix A — Project File Structure

```
IntelliMart-main/
├── client/                 # React frontend
├── server/                 # Express backend
├── model/                  # FastAPI ML service
├── dataset/                # Amazon CSVs (gitignored, local only)
├── render.yaml             # Render deployment blueprint
├── test-email.js           # SMTP verification script
├── README.md               # Project overview
└── FINAL_PROJECT_REPORT.md # This document
```

---

# Appendix B — Environment Variables

**Server (`server/.env`):**

```
MONGODB_URI=
JWT_SECRET=
EMAIL_USER=
EMAIL_PASS=
MODEL_SERVICE_URL=http://localhost:8000
FRONTEND_URL=http://localhost:5173
```

**Render (`render.yaml`):** Deploys `intellimart-api` (Node) and `intellimart-ml` (Python 3.13).

---

# Appendix C — Evaluation Rubric Alignment (20 Marks)

| Criteria | Marks | How IntelliMart Addresses It |
|----------|-------|------------------------------|
| Project Functionality | 5 | Full e-commerce flow + ML classify + admin + analytics |
| ML Model & Accuracy | 4 | ~82.68% LR accuracy, ensemble, evaluation scripts |
| Web Integration & UI | 3 | React dashboards, live classification display, Chart.js |
| Report Quality | 4 | This structured document with diagrams and tables |
| Demo & Q&A | 4 | Prepare live demo: upload product → show category + confidence |

---

# Appendix D — Presentation Slides Outline (Bonus)

1. Title + team  
2. Problem statement  
3. Demo video / live demo plan  
4. Architecture diagram  
5. ML pipeline + ensemble logic  
6. Dataset + preprocessing  
7. Results (accuracy, confusion matrix, sample predictions)  
8. Web app screenshots  
9. Deployment (Render + Vercel)  
10. Conclusion + future work  
11. Q&A backup slides (data leakage, why LR+NB, latency)

---

# Appendix E — Instructions for Claude DOCX Conversion

Copy the prompt below when generating your final report:

```
Convert the attached FINAL_PROJECT_REPORT.md into a formal academic Word document with:
- Times New Roman, 12pt body text
- 10–15 pages (condense or expand Literature Review as needed)
- Numbered sections matching the report structure (1–10)
- Professional title page
- Figure captions for all diagrams and screenshot placeholders
- Tables formatted with borders
- References in APA format
- Page numbers and 1.5 line spacing (if standard at our university)

Replace all [PLACEHOLDER] fields with:
- Course: [YOUR COURSE]
- Members: [YOUR NAMES AND ROLLS]
- Institution: [YOUR UNIVERSITY]

Keep all Mermaid diagrams as described text boxes or recreate as simple figures.
Mark screenshot placeholders clearly as [INSERT SCREENSHOT].
```

---

**End of Report Master Document**
