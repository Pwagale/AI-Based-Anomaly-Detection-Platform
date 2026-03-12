# AI-Based Anomaly Detection Platform - Implementation Plan

## Project Overview
Build a complete real-time anomaly detection platform for patient vital signs with Flask backend, dark-themed dashboard, Kafka streaming, ML-based anomaly detection, and email alerts.

---

## Phase 1: Backend Core Structure
- [x] 1.1 Create main Flask application (app.py)
- [x] 1.2 Set up database models (models.py)
- [x] 1.3 Create database initialization script
- [x] 1.4 Set up logging configuration

## Phase 2: ML Module
- [x] 2.1 Implement data preprocessing and normalization
- [x] 2.2 Create feature engineering module
- [x] 2.3 Build Isolation Forest anomaly detector
- [x] 2.4 Build Local Outlier Factor anomaly detector
- [x] 2.5 Implement sliding window mechanism
- [x] 2.6 Implement severity classification (LOW/MEDIUM/HIGH)
- [x] 2.7 Implement explainability module

## Phase 3: Kafka Integration
- [x] 3.1 Create Kafka producer for simulating patient vitals
- [x] 3.2 Create Kafka consumer for real-time inference
- [x] 3.3 Implement patient-specific tracking with sliding windows

## Phase 4: REST API Endpoints
- [x] 4.1 API: Get anomaly logs (with filters)
- [x] 4.2 API: Get dashboard statistics
- [x] 4.3 API: Get patient history
- [x] 4.4 API: Get real-time vitals stream
- [x] 4.5 API: Get baseline vitals per patient

## Phase 5: Email Alert System
- [x] 5.1 Implement email alert service
- [x] 5.2 Add cooldown logic to prevent spam
- [x] 5.3 Include patient ID, vitals, severity, explainability in alerts

## Phase 6: Frontend Dashboard
- [x] 6.1 Create Flask templates folder structure
- [x] 6.2 Build dark-themed dashboard HTML/CSS/JS
- [x] 6.3 Implement KPI cards (total patients, anomalies, severity breakdown)
- [x] 6.4 Create heart rate trend chart
- [x] 6.5 Create SpO2 trend chart
- [x] 6.6 Implement auto-refresh mechanism
- [x] 6.7 Add severity color coding

## Phase 7: EDA Module
- [x] 7.1 Create EDA notebook/script
- [x] 7.2 Analyze vital sign distributions
- [x] 7.3 Generate statistical summaries

## Phase 8: Requirements & Setup
- [x] 8.1 Create requirements.txt
- [x] 8.2 Create .env.example file
- [x] 8.3 Create README.md

## Phase 9: Data Population & Testing
- [x] 9.1 Update sample data to match dashboard requirements (4 patients, 19 anomalies, 11 high severity)
- [x] 9.2 Create SQL script for data insertion
- [x] 9.3 Test database connection
- [x] 9.4 Run sample data insertion

## Phase 10: Run & Verify
- [x] 10.1 Install Python dependencies
- [x] 10.2 Run Flask application
- [x] 10.3 Verify dashboard loads correctly
- [x] 10.4 Verify API endpoints work
- [ ] 10.5 Verify statistics match expected values (requires database reset):
  - Total Patients: 4
  - Total Anomalies: 19
  - Last 24 Hours: 19
  - High Severity: 11

---

## Key Files to Create:

### Backend:
- `anomaly_detection_platform/app.py` - Main Flask application
- `anomaly_detection_platform/models.py` - Database models
- `anomaly_detection_platform/database.py` - Database connection
- `anomaly_detection_platform/ml/anomaly_detector.py` - ML models
- `anomaly_detection_platform/ml/feature_engineering.py` - Feature engineering
- `anomaly_detection_platform/ml/explainability.py` - Explainability module
- `anomaly_detection_platform/kafka/producer.py` - Kafka producer
- `anomaly_detection_platform/kafka/consumer.py` - Kafka consumer
- `anomaly_detection_platform/services/email_service.py` - Email alerts
- `anomaly_detection_platform/api/routes.py` - API routes

### Frontend:
- `anomaly_detection_platform/templates/dashboard.html` - Main dashboard
- `anomaly_detection_platform/static/css/styles.css` - Dark theme styles
- `anomaly_detection_platform/static/js/charts.js` - Chart.js configurations

### Data:
- `anomaly_detection_platform/data/eda_analysis.py` - EDA script

---

## Dependencies:
- Flask
- PostgreSQL (psycopg2-binary)
- Kafka (kafka-python)
- pandas
- numpy
- scikit-learn
- sqlalchemy
- python-dotenv
- smtplib (built-in)
