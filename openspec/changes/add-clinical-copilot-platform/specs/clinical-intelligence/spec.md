# Clinical Intelligence Capability

## ADDED Requirements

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

### Requirement: Automated Vital Sign Monitoring
The IntelligenceAgent SHALL recalculate NEWS2 scores at configurable intervals when new observations are posted.

#### Scenario: Periodic recalculation
- **WHEN** new vital sign observations are received
- **THEN** the IntelligenceAgent recalculates NEWS2 within 15 minutes
- **AND** updates the patient's deterioration status

#### Scenario: Critical threshold trigger
- **WHEN** NEWS2 score reaches 5 or higher (single parameter score of 3)
- **THEN** the IntelligenceAgent triggers an immediate alert
- **AND** the alert is pushed via WebSocket to connected clients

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
