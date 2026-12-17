# 🚗 AI-Powered Vehicle Insurance Platform

An end-to-end AI-powered vehicle insurance platform that streamlines policy applications and assists with vehicle insurance claim processing using Generative AI, Computer Vision, OCR and Machine Learning.

## 📌 Project Overview

This project integrates multiple AI technologies into a unified vehicle insurance workflow. Customers can interact with an AI insurance assistant, explore insurance policies, submit claims and track claim status.

The platform also uses AI-assisted document extraction, vehicle damage detection and fraud-risk screening to support claim assessment.

## 🏗️ System Architecture

```text
Customer
   |
Streamlit Frontend
   |
FastAPI Backend
   |
Gemini + LangGraph
   |
   |---- OCR (EasyOCR)
   |---- Vehicle Damage Detection (YOLO)
   |---- Fraud-Risk Screening (Random Forest)
   |
Claim Priority Engine
   |
PostgreSQL Database
```

## ✨ Key Features

### 1. AI Insurance Assistant
- Conversational insurance assistant powered by Google Gemini.
- LangGraph-based workflow and tool orchestration.
- Policy application and policy selection.
- Claim submission and claim-status tracking.
- Integration with backend APIs for insurance operations.

### 2. OCR-Based Document Processing
- Uses EasyOCR to extract text from insurance documents.
- Uses regular expressions to identify important fields.
- Extracts:
  - Policy number
  - Vehicle registration number
  - Expiry date
- Includes policy-number validation during claim processing.

### 3. Vehicle Damage Detection Using YOLO
- Implemented using the Ultralytics YOLO framework.
- Trained using the CarDD vehicle damage dataset.
- Detects six damage categories:
  - Dent
  - Scratch
  - Crack
  - Glass shatter
  - Lamp broken
  - Tire flat
- Returns damage classifications and confidence scores.

**Training configuration:**
- Training images: 2,816
- Validation images: 810
- Testing images: 374
- Total images: 4,000
- Training epochs: 10

A demonstration prediction detected tire-flat damage with 91.9% confidence. This is a single detection confidence, not the overall model accuracy.

### 4. Fraud-Risk Screening Using Random Forest
- Built using the Fraud_oracle dataset.
- Uses structured insurance and claim-related features.
- Estimates the probability of potential fraudulent activity.
- Designed to support claim review, not automatically determine fraud.

**Dataset:**
- Total records: 15,420
- Fraud cases: 923
- Non-fraud cases: 14,497

**Model evaluation:**

| Metric | Result |
|---|---:|
| Accuracy | 79% |
| ROC-AUC | 0.822 |
| Fraud Precision | 17% |
| Fraud Recall | 65% |
| Fraud F1-score | 27% |

The model prioritizes identifying potential fraud cases, although its relatively low precision means flagged claims require further human review.

### 5. Claim Priority Assessment
A rule-based priority engine combines damage information and fraud probability.

- **High:** Fraud probability ≥ 70%, severe damage detected, or at least three damages.
- **Medium:** Fraud probability ≥ 40% or at least two damages.
- **Low:** Otherwise.

Severe damage categories include glass shatter, broken lamp and tire flat.

### 6. Database Management
PostgreSQL and SQLAlchemy are used for persistent storage of:
- Customer information
- Vehicle details
- Insurance applications
- Available policies
- Claim records
- AI-generated claim assessment results

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Frontend | Streamlit |
| Backend | FastAPI |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Generative AI | Google Gemini |
| Agent Workflow | LangChain, LangGraph |
| OCR | EasyOCR |
| Computer Vision | YOLO, Ultralytics |
| Machine Learning | Scikit-learn, Random Forest |
| Dataset | CarDD, Fraud_oracle |

## 📂 Project Structure

```text
vehicle-insurance-ai/
│
├── ai/
│   ├── chatbot/
│   │   ├── chatbot.py
│   │   ├── graph.py
│   │   ├── state.py
│   │   └── tools.py
│   │
│   ├── ocr/
│   │   └── ocr_service.py
│   │
│   ├── damage_detection/
│   │   └── damage_service.py
│   │
│   ├── fraud_detection/
│   │   ├── train_fraud_model.py
│   │   └── fraud_model.pkl
│   │
│   └── claim_priority/
│       └── priority_service.py
│
├── backend/
│   ├── models/
│   ├── routes/
│   ├── schemas/
│   ├── services/
│   ├── database.py
│   ├── create_tables.py
│   └── seed_policies.py
│
├── frontend/
│   └── app.py
│
├── data/
│   ├── documents/
│   ├── images/
│   ├── datasets/
│   └── uploads/
│
├── runs/
│   └── detect/
│       └── train-2/
│           └── weights/
│               └── best.pt
│
├── main.py
├── requirements.txt
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites
- Python 3.11
- PostgreSQL
- Google Gemini API key
- Git

### 1. Clone the repository

```bash
git clone https://github.com/noopurr8/Vehicle-Insurance-Ai.git
cd Vehicle-Insurance-Ai
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root:

```env
DATABASE_URL=postgresql://username:password@localhost:5432/vehicle_insurance_db
GEMINI_API_KEY=your_gemini_api_key
```

Replace the placeholders with your own database credentials and API key.

### 5. Initialize the database

Create a PostgreSQL database named `vehicle_insurance_db`, then run:

```bash
python -m backend.create_tables
python -m backend.seed_policies
```

### 6. Start the FastAPI backend

```bash
uvicorn main:app --reload
```

API documentation:

```text
http://127.0.0.1:8000/docs
```

### 7. Start the Streamlit frontend

Open another terminal:

```bash
streamlit run frontend/app.py
```

## 🧪 Demonstration Results

An end-to-end demonstration successfully processed an insurance document and vehicle image.

| Component | Demonstration result |
|---|---|
| OCR | Policy and vehicle details extracted |
| YOLO | Tire-flat detection |
| Detection confidence | 91.9% |
| Fraud probability | 24.3% |
| Fraud prediction | Not flagged |
| Claim priority | High |
| Claim status | Pending |
| Database update | Successful |

The platform also successfully rejected a claim-processing request when the uploaded document's policy number did not match the policy associated with the claim.

## ⚠️ Current Limitations

- Fraud detection currently uses demonstration feature values in the claim-processing integration rather than dynamically deriving every feature from the customer's claim history.
- The YOLO model's overall test-set performance requires further evaluation.
- Policy validation checks the extracted policy number against the claim's policy number.
- Vehicle-image identity verification against the extracted registration number is a future enhancement.
- The current implementation is an academic prototype and is not a production-ready insurance adjudication system.

## 🚀 Future Enhancements

- Dynamic fraud-feature extraction from customer and policy history.
- Improved YOLO training and comprehensive model evaluation.
- Vehicle registration and image identity verification.
- Automated repair-cost estimation.
- User authentication and role-based access control.
- Secure cloud deployment and document storage.
- Human-in-the-loop claim review and monitoring.

## 👩‍💻 Author

**Noopur Saindane**

M.Sc. Data Science

GitHub: https://github.com/noopurr8

---

*Developed as an end-to-end AI and Machine Learning project exploring the integration of Generative AI, Computer Vision, OCR, predictive modelling and backend engineering in the vehicle insurance domain.*
