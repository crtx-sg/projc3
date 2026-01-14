# Clinical Agents - Safety Extensions

## ADDED Requirements

### Requirement: PharmAgent - Pharmacy System Integration
The PharmAgent SHALL retrieve medication data and perform drug safety checks via FHIR and RxNorm.

#### Scenario: Active medication list
- **WHEN** PharmAgent receives a request for patient medications
- **THEN** it queries `GET /MedicationRequest?patient={id}&status=active`
- **AND** returns all active medications with dosage and frequency

#### Scenario: Drug-drug interaction check
- **WHEN** PharmAgent is asked to verify medication safety
- **THEN** it cross-references all active medications against interaction databases
- **AND** returns any identified interactions with severity levels (minor/moderate/major/contraindicated)

#### Scenario: Allergy cross-reference
- **WHEN** a new medication order is being considered
- **THEN** PharmAgent checks the medication against documented `AllergyIntolerance` resources
- **AND** flags any allergy conflicts with the specific allergen match

#### Scenario: Administration schedule
- **WHEN** PharmAgent retrieves medication data
- **THEN** it includes next scheduled administration times from `MedicationAdministration` resources
- **AND** flags any overdue administrations

### Requirement: MicroAgent - Microbiology Integration
The MicroAgent SHALL retrieve microbiology results and culture status from the LIS.

#### Scenario: Culture results retrieval
- **WHEN** MicroAgent receives a request for culture results
- **THEN** it queries `GET /DiagnosticReport?patient={id}&category=microbiology`
- **AND** returns culture results with organism identification and sensitivities

#### Scenario: Pending culture status
- **WHEN** MicroAgent checks for pending cultures
- **THEN** it identifies specimens with status "in-progress"
- **AND** returns estimated completion times when available

#### Scenario: Antibiogram data
- **WHEN** MicroAgent retrieves sensitivity results
- **THEN** it includes antibiotic susceptibility data (S/I/R)
- **AND** highlights resistance patterns relevant to treatment decisions

#### Scenario: Infection timeline
- **WHEN** queried about infection history
- **THEN** MicroAgent returns chronological culture results
- **AND** indicates treatment responses based on repeat cultures

### Requirement: Contraindication Detection
Clinical agents SHALL detect and alert on potential contraindications before orders are placed.

#### Scenario: Contrast and renal function
- **WHEN** an imaging study with contrast is being considered
- **THEN** the system checks the patient's latest eGFR from LabAgent
- **AND** alerts if eGFR < 30 mL/min/1.73m² (high risk) or < 45 (moderate risk)

#### Scenario: Medication contraindications
- **WHEN** a medication order is initiated via SupplyOps
- **THEN** PharmAgent checks for condition-based contraindications
- **AND** alerts on conflicts (e.g., metformin with severe renal impairment)

#### Scenario: Pre-procedure safety check
- **WHEN** a procedure is scheduled
- **THEN** the Orchestrator triggers a multi-agent safety check
- **AND** consolidates allergies, medications, labs, and conditions into a safety summary
