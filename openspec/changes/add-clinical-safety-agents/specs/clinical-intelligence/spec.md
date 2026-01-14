# Clinical Intelligence - Safety Scoring Extensions

## ADDED Requirements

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
