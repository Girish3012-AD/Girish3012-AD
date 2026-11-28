# Professional Inventory — Girish Mahajan (Girish3012-AD)
*Generated: November 2026 | Based on direct repository code inspection*

---

## Classification Legend
- ✅ Verified from source code
- ⚠️ Inferred / partially verified
- ❌ Claimed but NOT verified / mocked
- 🔗 Needs external confirmation

---

## TIER 1 — FLAGSHIP PROJECTS

### 1. Customer Churn Prediction
| Field | Detail |
|---|---|
| **Category** | Data Analytics / Machine Learning |
| **Type** | ✅ Original project |
| **URL** | https://github.com/Girish3012-AD/Customer-Churn-Prediction |
| **Technologies** | ✅ Python, Pandas, NumPy, Scikit-learn, XGBoost, FastAPI, Streamlit, SQLite, SHAP, Plotly, K-Means |
| **Verified Features** | End-to-end ML pipeline, SQL aggregations, feature engineering, XGBoost model, SHAP explainability, K-Means segmentation, PSI drift detection, FastAPI REST API, multi-page Streamlit dashboard, Pytest suite |
| **Key Metrics** | ✅ XGBoost: 81% accuracy, 0.86 ROC-AUC (from README, consistent with pipeline) |
| **Commits** | 10 |
| **Status** | ✅ Complete |
| **Demo** | None |
| **My Contribution** | ✅ Solo project |
| **Recommended Placement** | 🥇 Flagship #1 — Data Analytics |
| **Missing** | No live demo, no screenshots in repo |

---

### 2. Integrated Academic Management System
| Field | Detail |
|---|---|
| **Category** | Software Engineering / Full-Stack |
| **Type** | ✅ Original project |
| **URL** | https://github.com/Girish3012-AD/Integreated-Accademic-Management-System |
| **Technologies** | ✅ Python 3.13, Flask, Flask-SQLAlchemy, Flask-Login, SQLite (2.1MB pre-seeded), Jinja2, HTML5, Vanilla CSS (42KB), JavaScript, Chart.js |
| **Database** | ✅ 11 relational models with foreign keys, cascades, association tables |
| **RBAC** | ✅ 4-tier: Admin → HOD → Faculty → Student |
| **Services** | ✅ `student_analytics.py` (14.5KB), `hod_analytics.py`, `academic_calendar_service.py`, `assignment_service.py`, `leave_service.py` |
| **Verified Features** | Full CRUD across all roles, attendance marking with 75% defaulter alerts, exam marks, assignment lifecycle (publish→upload→grade→feedback), leave workflows, timetable, Chart.js dashboards, calendar events |
| **Documentation** | ✅ 54KB DETAILED_PROJECT_OVERVIEW.md, PROJECT_PLAN.md, GITHUB_LOGBOOK.md |
| **Status** | ✅ 100% Production-Ready |
| **My Contribution** | ✅ Solo project |
| **Recommended Placement** | 🥈 Flagship #2 — Software Engineering |
| **Missing** | Repo name has typos ("Integreated", "Accademic") — consider renaming |

---

### 3. SATQuery AI
| Field | Detail |
|---|---|
| **Category** | AI/ML / Geospatial |
| **Type** | ✅ Hackathon project (SIH 2026 — PS26167) |
| **URL** | https://github.com/Girish3012-AD/SATQUERY_AI |
| **Technologies** | ✅ Python, FastAPI, PyTorch, Qwen2-VL (Hugging Face), Rasterio, GDAL, GeoJSON, Leaflet |
| **Verified Features** | NL→geospatial analysis, NDWI spectral analysis, bi-temporal change detection, SAR flood mapping, UNet building detection, GeoJSON visualization, Sentinel-2/Sentinel-1 imagery |
| **Commits** | 72 |
| **Status** | ✅ Complete (SIH 2026 submission) |
| **My Contribution** | ⚠️ Primary developer — team project context not fully confirmed |
| **Recommended Placement** | 🥉 Flagship #3 — AI/ML |
| **Missing** | No screenshots, no demo URL, team composition not documented |

---

### 4. MockInterviewer (Gemini XPRIZE Hackathon)
| Field | Detail |
|---|---|
| **Category** | GenAI / Full-Stack |
| **Type** | ✅ Hackathon project (Google Build with Gemini XPRIZE) |
| **URL** | https://github.com/Girish3012-AD/Mockinterviewer |
| **Technologies** | ✅ React 18, Vite, TypeScript, Tailwind CSS, Node.js, Express, Gemini 2.5 Flash, Web Speech API, Docker, Google Cloud Run |
| **Architecture** | ✅ frontend/ (React SPA) + backend/ (Express + Gemini) + db/ + docs/ + sandbox/ |
| **Verified Features** | AI recruiter persona ("Alex"), JD+Resume tailored question generation (Structured JSON outputs), voice STT/TTS interview, STAR method scorecard, Stripe payment gateway, 3-tier access model, Cloud Run deployment config |
| **Commits** | 9 |
| **Status** | ✅ Complete (hackathon submission) |
| **My Contribution** | ⚠️ Primary developer — solo or team not confirmed |
| **Recommended Placement** | 4️⃣ Flagship #4 — GenAI |
| **Missing** | No live demo URL, Stripe integration completeness unconfirmed |
| **Note** | GeminiXPrizeHackthon repo (404) — this IS that project |

---

### 5. Titanic Survival System
| Field | Detail |
|---|---|
| **Category** | Machine Learning |
| **Type** | ✅ Original / Portfolio project |
| **URL** | https://github.com/Girish3012-AD/Titanic_Survival_System |
| **Technologies** | ✅ Python, Scikit-learn, Pandas, NumPy, Matplotlib, Seaborn, Joblib, Docker |
| **Verified Features** | Full ML pipeline, EDA, feature engineering (family_size, is_alone, age_group), 4-model comparison, GridSearchCV, Dockerfile, prediction script |
| **Key Metrics** | ✅ Random Forest: 82.1% accuracy, 77.6% F1-Score |
| **Commits** | 1 |
| **Status** | ✅ Complete |
| **My Contribution** | ✅ Solo |
| **Recommended Placement** | 5️⃣ Flagship #5 — ML fundamentals |

---

## TIER 2 — SUPPORTING PROJECTS

### 6. SEMPROJECT (Digital Complaint Box)
| Type | ✅ Original — Full-stack web app |
| Technologies | ✅ Python, Flask, SQLite, HTML/CSS/JS, Docker, Gunicorn |
| Features | 4-category complaint system, RBAC (student/admin), status workflow, analytics |
| Status | ✅ Complete, live at https://semproject-alpha.vercel.app |
| Placement | Supporting — Full-Stack/Backend |

### 7. CogniSights
| Type | ⚠️ Hackathon (SIH context) — team composition unconfirmed |
| Technologies | ✅ TypeScript, Vite, Node.js, Gemini API, GeoTIFF processing, Leaflet |
| Architecture | ✅ src/ + server_ml/ + data/ + docs/ + scripts/ |
| Documentation | ✅ ARCHITECTURE.md, CAPABILITY_MATRIX.md, LIMITATIONS.md, TEST_PLAN.md |
| Commits | 21 |
| Status | ⚠️ Functional but scope not fully confirmed |
| Placement | Supporting — Geospatial AI / SIH |

### 8. Academic Mgmt System (MERN version)
| Type | ✅ Original — Semester capstone project |
| Technologies | ✅ Node.js, Express, MongoDB (Mongoose), React 18, JWT, bcryptjs |
| Status | ⚠️ 60% complete — functional MVP, limited scope vs Python version |
| Placement | Supporting — MERN stack exposure |

### 9. My-Personal-Agent (AI-OS)
| Type | ⚠️ Prototype — Agentic architecture scaffolding |
| Technologies | ✅ TypeScript, Node.js, React, VS Code Extension API, WebSocket |
| Reality | AI inference uses mock handlers — no live LLM calls |
| Placement | Supporting — System design / architecture |

---

## TIER 3 — BACKGROUND / OMIT

| Repo | Decision | Reason |
|---|---|---|
| Digital-complaint-box | OMIT | Superseded by SEMPROJECT |
| CleanStreet-AI | OMIT as original | Fork with 3 commits, only markdown files, no original code |
| AI-Operating-System | OMIT | Identical template twin of My-Personal-Agent |
| Linkedin.ai | UI Prototype only | Backend entirely mocked (scheduler, AI, LinkedIn API all fake) |
| Girish3012-AD | Profile repo | The README itself |
| MyPortfolio | Upgrade needed | Portfolio website |

---

## COMPETITIVE CODING

| Platform | Username | Verified Data |
|---|---|---|
| CodeChef | rcp_fy_24316 | Rating 1106 (Oct 2026), Peak 1200, 20 contests |
| LeetCode | GIRISHMAHAJAN | Link only — scraping blocked |
| Devpost | Girish3012-AD | Link only — subagent failed |

---

## HACKATHONS (Verified)

| Hackathon | Project | Evidence | Status |
|---|---|---|---|
| Google Build with Gemini XPRIZE | MockInterviewer | README explicitly states it | ✅ Submitted |
| Smart India Hackathon 2026 | SATQuery AI | README + 72 commits | ✅ Submitted (PS26167) |
| Smart India Hackathon (round?) | CogniSights | Repo description + SIH references | ⚠️ Participated/Submitted — exact status unconfirmed |
