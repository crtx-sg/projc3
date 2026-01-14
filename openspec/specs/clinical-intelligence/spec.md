# Clinical Intelligence Specification

## Overview

The IntelligenceAgent provides clinical scoring, deterioration detection, ML-based predictions, patient prioritization, and automated clinical summaries. It serves as the analytical brain of Project C3.

---

## Requirements

### Requirement: NEWS2 Score Calculation

The IntelligenceAgent SHALL calculate the National Early Warning Score 2 (NEWS2) using standardized vital sign parameters.

#### Scenario: Complete vital signs available
- **WHEN** all six NEWS2 parameters are available (Respiration rate, SpO2, Systolic BP, Pulse rate, Consciousness level, Temperature)
- **THEN** the IntelligenceAgent calculates individual parameter scores
- **AND** sums them to produce the total NEWS2 score (0-20 range)

#### Scenario: SpO2 scale selection
- **WHEN** calculating SpO2 score for a patient
- **AND** patient has known hypercapnic respiratory failure (e.g., COPD)
- **THEN** the IntelligenceAgent uses Scale 2 (88-92% target)
- **OTHERWISE** it uses Scale 1 (standard 96%+ target)

#### Scenario: Partial vital signs
- **WHEN** one or more vital sign parameters are missing
- **THEN** the IntelligenceAgent calculates a partial score
- **AND** flags the score as incomplete with missing parameters listed

---

### Requirement: Clinical Deterioration Index (CDI)

The IntelligenceAgent SHALL compute a Clinical Deterioration Index combining NEWS2 with trend analysis.

#### Scenario: CDI calculation
- **WHEN** calculating CDI for a patient
- **THEN** the IntelligenceAgent combines the current NEWS2 score with vital sign trajectory
- **AND** produces a CDI value indicating deterioration risk

#### Scenario: Trending deterioration
- **WHEN** NEWS2 score has increased by 2+ points over the last 4 hours
- **THEN** CDI reflects elevated deterioration risk
- **AND** flags the patient for priority attention

---

### Requirement: Automated Vital Sign Monitoring

The IntelligenceAgent SHALL recalculate NEWS2 scores at configurable intervals when new observations are posted.

#### Scenario: Periodic recalculation
- **WHEN** new vital sign observations are received
- **THEN** the IntelligenceAgent recalculates NEWS2 within 15 minutes
- **AND** updates the patient's deterioration status

#### Scenario: Critical threshold trigger
- **WHEN** NEWS2 score reaches 5 or higher (or single parameter score of 3)
- **THEN** the IntelligenceAgent triggers an immediate alert
- **AND** the alert is pushed via WebSocket to connected clients

---

### Requirement: Patient Prioritization Engine

The IntelligenceAgent SHALL rank patients by clinical severity for round planning and resource allocation.

#### Scenario: Ward-level prioritization
- **WHEN** requested to prioritize patients in a ward or unit
- **THEN** the IntelligenceAgent retrieves NEWS2 scores for all patients
- **AND** returns a ranked list with highest-risk patients first

#### Scenario: Multi-factor prioritization
- **WHEN** prioritizing patients for rounds
- **THEN** the IntelligenceAgent considers NEWS2 score, pending critical labs, and time since last physician review
- **AND** weights these factors to produce a priority ranking

---

### Requirement: Deterioration Alerting

The IntelligenceAgent SHALL generate and distribute deterioration alerts based on NEWS2 thresholds.

#### Scenario: Low risk (NEWS2 0-4)
- **WHEN** patient NEWS2 score is 0-4
- **THEN** no alert is generated
- **AND** routine monitoring continues

#### Scenario: Medium risk (NEWS2 5-6)
- **WHEN** patient NEWS2 score is 5-6 or any single parameter scores 3
- **THEN** an urgent assessment alert is generated
- **AND** recommended response time is within 1 hour

#### Scenario: High risk (NEWS2 7+)
- **WHEN** patient NEWS2 score is 7 or higher
- **THEN** an emergency alert is generated
- **AND** recommended response is immediate clinical review
- **AND** alert includes all vital sign values contributing to score

---

### Requirement: qSOFA Score Calculation

The IntelligenceAgent SHALL calculate the quick Sequential Organ Failure Assessment (qSOFA) score for sepsis screening.

#### Scenario: qSOFA calculation
- **WHEN** calculating qSOFA for a patient
- **THEN** the IntelligenceAgent evaluates three criteria:
  - Respiratory rate >= 22/min (1 point)
  - Altered mentation / GCS < 15 (1 point)
  - Systolic blood pressure <= 100 mmHg (1 point)
- **AND** returns a score of 0-3

#### Scenario: Sepsis alert trigger
- **WHEN** qSOFA score is >= 2
- **THEN** the IntelligenceAgent generates a sepsis screening alert
- **AND** recommends lactate measurement and blood cultures

#### Scenario: Combined NEWS2 and qSOFA
- **WHEN** both scores are calculated
- **THEN** the system presents them together
- **AND** highlights when qSOFA indicates sepsis risk even if NEWS2 is moderate

---

### Requirement: SOFA Score Calculation

The IntelligenceAgent SHALL calculate the full Sequential Organ Failure Assessment (SOFA) score when ICU-level data is available.

#### Scenario: SOFA calculation
- **WHEN** calculating SOFA for a patient with complete data
- **THEN** the IntelligenceAgent scores six organ systems:
  - Respiration (PaO2/FiO2 ratio)
  - Coagulation (Platelet count)
  - Liver (Bilirubin)
  - Cardiovascular (MAP and vasopressors)
  - CNS (Glasgow Coma Scale)
  - Renal (Creatinine and urine output)
- **AND** returns a score of 0-24

#### Scenario: Partial SOFA
- **WHEN** some SOFA components are unavailable
- **THEN** the system calculates available components
- **AND** flags missing data with recommended tests

---

### Requirement: Morse Fall Scale Calculation

The IntelligenceAgent SHALL calculate fall risk using the Morse Fall Scale.

#### Scenario: Fall risk assessment
- **WHEN** calculating Morse Fall Scale
- **THEN** the IntelligenceAgent evaluates:
  - History of falling (0 or 25 points)
  - Secondary diagnosis (0 or 15 points)
  - Ambulatory aid (0, 15, or 30 points)
  - IV/heparin lock (0 or 20 points)
  - Gait (0, 10, or 20 points)
  - Mental status (0 or 15 points)
- **AND** returns a score categorized as Low (<25), Moderate (25-45), or High (>45) risk

#### Scenario: Fall precaution recommendation
- **WHEN** Morse score indicates moderate or high risk
- **THEN** the system recommends appropriate fall precautions
- **AND** flags the patient in prioritization views

---

### Requirement: VTE Risk Scoring (Padua/Caprini)

The IntelligenceAgent SHALL calculate venous thromboembolism risk scores.

#### Scenario: Padua score for medical patients
- **WHEN** calculating VTE risk for a medical (non-surgical) patient
- **THEN** the IntelligenceAgent applies the Padua Prediction Score
- **AND** categorizes as low risk (<4) or high risk (>=4) for prophylaxis decisions

#### Scenario: Caprini score for surgical patients
- **WHEN** calculating VTE risk for a surgical patient
- **THEN** the IntelligenceAgent applies the Caprini Risk Assessment
- **AND** recommends prophylaxis intensity based on score tier

#### Scenario: Prophylaxis gap alert
- **WHEN** a patient has high VTE risk
- **AND** no active prophylaxis order exists
- **THEN** the system generates a care gap alert
- **AND** includes in the patient's safety summary

---

### Requirement: Drug Interaction Severity Classification

The IntelligenceAgent SHALL classify drug interaction alerts by clinical severity.

#### Scenario: Severity classification
- **WHEN** PharmAgent identifies a drug interaction
- **THEN** the IntelligenceAgent classifies severity as:
  - Minor: Monitor therapy
  - Moderate: Consider alternative
  - Major: Avoid combination if possible
  - Contraindicated: Do not use together
- **AND** provides clinical rationale and alternatives

#### Scenario: Alert fatigue management
- **WHEN** multiple interactions are identified
- **THEN** the system prioritizes Major and Contraindicated alerts
- **AND** groups Minor interactions for batch review

---

### Requirement: ML-Based Deterioration Prediction

The IntelligenceAgent SHALL use machine learning models to predict patient deterioration earlier than rule-based scoring.

#### Scenario: Deterioration prediction
- **WHEN** sufficient patient data is available (vitals, labs, history)
- **THEN** the ML model predicts ICU transfer or Code Blue probability
- **AND** provides a 4-8 hour prediction window

#### Scenario: Prediction confidence
- **WHEN** the model generates a prediction
- **THEN** it includes a confidence score (0-100%)
- **AND** flags predictions with low confidence for clinical judgment

#### Scenario: Feature importance
- **WHEN** a high-risk prediction is made
- **THEN** the system identifies top contributing factors
- **AND** provides explainable reasoning for the prediction

#### Scenario: Model fallback
- **WHEN** insufficient data exists for ML prediction
- **THEN** the system falls back to NEWS2 scoring
- **AND** indicates that ML prediction was not available

---

### Requirement: Anomaly Detection

The IntelligenceAgent SHALL detect unusual vital sign patterns that may not trigger threshold-based alerts.

#### Scenario: Pattern anomaly detection
- **WHEN** vital signs are within normal ranges
- **BUT** the pattern deviates from the patient's baseline
- **THEN** an anomaly alert is generated
- **AND** includes visualization of the deviation

#### Scenario: Trend anomaly
- **WHEN** a vital sign shows unusual trending (rapid change)
- **THEN** the system flags the trend
- **AND** alerts before threshold breach

#### Scenario: Multi-parameter correlation
- **WHEN** multiple parameters shift together
- **THEN** the system detects correlated changes
- **AND** identifies potential underlying causes

---

### Requirement: Readmission Risk Prediction

The IntelligenceAgent SHALL predict 30-day readmission risk for discharge planning.

#### Scenario: Discharge readiness scoring
- **WHEN** a patient is being considered for discharge
- **THEN** the system calculates readmission risk
- **AND** identifies factors contributing to elevated risk

#### Scenario: Risk mitigation suggestions
- **WHEN** readmission risk is elevated
- **THEN** the system suggests interventions (follow-up timing, home health, etc.)
- **AND** flags modifiable risk factors

---

### Requirement: Automated Shift Handoff Summaries

The IntelligenceAgent SHALL generate natural language summaries for shift handoffs.

#### Scenario: Summary generation
- **WHEN** a shift handoff is requested
- **THEN** the system generates a summary of the past 8-12 hours
- **AND** includes significant events, vital trends, new results, and pending items

#### Scenario: Summary customization
- **WHEN** generating summaries
- **THEN** content is tailored to recipient role (nurse vs. physician)
- **AND** highlights role-relevant information

#### Scenario: SBAR format
- **WHEN** the handoff summary is generated
- **THEN** it follows SBAR format (Situation, Background, Assessment, Recommendation)
- **AND** is structured for quick review

---

### Requirement: Care Gap Detection

The IntelligenceAgent SHALL identify gaps in preventive care and required monitoring.

#### Scenario: Overdue screening detection
- **WHEN** analyzing patient history
- **THEN** the system identifies overdue screenings (colonoscopy, mammogram, etc.)
- **AND** flags them as care gaps

#### Scenario: Vaccination gaps
- **WHEN** reviewing immunization records
- **THEN** the system identifies missing vaccinations
- **AND** recommends appropriate vaccines

#### Scenario: Monitoring gaps
- **WHEN** a patient has a condition requiring monitoring
- **AND** required monitoring is overdue
- **THEN** the system generates a care gap alert

---

### Requirement: NEWS2 Audit and Accuracy Tracking

The IntelligenceAgent SHALL log all NEWS2 calculations for accuracy correlation analysis.

#### Scenario: Score logging
- **WHEN** a NEWS2 score is calculated
- **THEN** the score, component values, timestamp, and patient ID are logged
- **AND** the log is stored for outcome correlation analysis

#### Scenario: Accuracy metrics
- **WHEN** analyzing NEWS2 effectiveness
- **THEN** the system can correlate NEWS2 scores with actual ICU transfers and code events
- **AND** generate accuracy reports for clinical governance
