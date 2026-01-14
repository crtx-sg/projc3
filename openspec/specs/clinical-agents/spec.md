# Clinical Data Agents Specification

## Overview

Clinical Data Agents are specialized microservices that interface with hospital systems to retrieve patient data. Each agent is responsible for a specific domain and implements standardized interfaces for communication with the Orchestrator.

---

## Requirements

### Requirement: VitalAgent - Patient Monitoring Integration

The VitalAgent SHALL retrieve real-time vital signs and ECG waveforms from Patient Monitoring Systems via FHIR.

#### Scenario: Current vitals retrieval
- **WHEN** VitalAgent receives a request for patient vitals
- **THEN** it queries `GET /Observation?patient={id}&category=vital-signs&_lastn=5`
- **AND** returns the most recent vital sign observations (HR, BP, SpO2, Temp, RR)

#### Scenario: ECG waveform retrieval
- **WHEN** VitalAgent receives a request for ECG data
- **THEN** it queries for ECG observations and retrieves waveform data via `GET /Binary/{id}`
- **AND** returns the 10-lead or 12-lead ECG waveform in a displayable format

#### Scenario: Historical vitals trend
- **WHEN** VitalAgent receives a request for vital trends over time
- **THEN** it queries observations with date range parameters
- **AND** returns time-series data suitable for trending visualization

---

### Requirement: LabAgent - Laboratory Information Integration

The LabAgent SHALL retrieve diagnostic reports and perform longitudinal trend analysis from the Laboratory Information System via FHIR.

#### Scenario: Lab report retrieval
- **WHEN** LabAgent receives a request for lab results
- **THEN** it queries `GET /DiagnosticReport?patient={id}&category=LAB`
- **AND** returns a list of diagnostic reports with their observations

#### Scenario: Specific test history
- **WHEN** LabAgent receives a request for a specific test (e.g., Hemoglobin)
- **THEN** it queries `GET /Observation?patient={id}&code={LOINC_CODE}&_sort=-date`
- **AND** returns historical values for the specified test

#### Scenario: Delta calculation
- **WHEN** LabAgent compares lab results
- **THEN** it fetches the last two observations for the specified test
- **AND** calculates the percentage change between current and previous values
- **AND** returns a summary indicating the delta (e.g., "+15.2% increase")

#### Scenario: Critical value flagging
- **WHEN** a lab result falls outside normal reference ranges
- **THEN** LabAgent flags the result as critical
- **AND** includes the reference range in the response

---

### Requirement: VisionLink Agent - PACS/Radiology Integration

The VisionLink Agent SHALL retrieve imaging study metadata and generate deep-links to DICOM web viewers via DICOMweb.

#### Scenario: Imaging study list
- **WHEN** VisionLink receives a request for patient imaging studies
- **THEN** it queries `GET /ImagingStudy?patient={id}`
- **AND** returns a list of available studies (X-Ray, CT, MRI, Ultrasound)

#### Scenario: Viewer link generation
- **WHEN** VisionLink retrieves an imaging study
- **THEN** it extracts the WADO-RS URI from `ImagingStudy.endpoint`
- **AND** generates a one-click viewing link for the clinician

#### Scenario: Study metadata retrieval
- **WHEN** a clinician requests details about a specific study
- **THEN** VisionLink returns study date, modality, body site, and number of series/instances

---

### Requirement: ChartMaster Agent - EMR/Clinical History Integration

The ChartMaster Agent SHALL retrieve patient demographics, clinical history, allergies, and conditions from the EMR via FHIR.

#### Scenario: Patient demographics
- **WHEN** ChartMaster receives a request for patient information
- **THEN** it queries `GET /Patient/{id}`
- **AND** returns name, DOB, gender, and identifiers

#### Scenario: Allergy retrieval
- **WHEN** ChartMaster receives a request for patient allergies
- **THEN** it queries `GET /AllergyIntolerance?patient={id}`
- **AND** returns all recorded allergies with severity and reaction details

#### Scenario: Active conditions
- **WHEN** ChartMaster receives a request for current diagnoses
- **THEN** it queries `GET /Condition?patient={id}&clinical-status=active`
- **AND** returns all active conditions with onset dates

#### Scenario: Surgical history
- **WHEN** ChartMaster receives a request for procedures
- **THEN** it queries `GET /Procedure?patient={id}`
- **AND** returns past surgeries and procedures with dates

#### Scenario: Encounter history
- **WHEN** ChartMaster receives a request for admission history
- **THEN** it queries `GET /Encounter?patient={id}`
- **AND** returns current and past encounters with dates and locations

---

### Requirement: SupplyOps Agent - Inventory and Blood Bank Integration

The SupplyOps Agent SHALL check inventory levels and initiate supply orders via FHIR.

#### Scenario: Blood product availability
- **WHEN** SupplyOps receives a request to check blood availability
- **THEN** it queries `GET /Medication?code={Blood_Group_Code}`
- **AND** returns current stock levels for the specified blood type

#### Scenario: Supply order creation
- **WHEN** a clinician requests to order supplies (e.g., "Order 2 units of O-negative")
- **THEN** SupplyOps creates a `POST /SupplyRequest` with the specified items
- **AND** returns confirmation with order ID and estimated fulfillment time

#### Scenario: Stock level alerts
- **WHEN** inventory falls below configured thresholds
- **THEN** SupplyOps flags the item as low stock in responses

---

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

---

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

---

### Requirement: ConsultAgent - Consultation Tracking

The ConsultAgent SHALL retrieve and track specialist consultations.

#### Scenario: Pending consults
- **WHEN** ConsultAgent is queried for pending consultations
- **THEN** it retrieves `ServiceRequest` resources with status "active"
- **AND** returns specialty, requesting physician, and request time

#### Scenario: Consult responses
- **WHEN** a consultation has been completed
- **THEN** ConsultAgent retrieves the linked `DiagnosticReport` or clinical notes
- **AND** summarizes recommendations from the specialist

#### Scenario: Consult urgency
- **WHEN** retrieving consultations
- **THEN** urgency level (routine, urgent, stat) is included
- **AND** overdue consults are flagged

---

### Requirement: SocialAgent - Social and Discharge Barriers

The SocialAgent SHALL retrieve social work assessments and discharge barriers.

#### Scenario: Social work notes
- **WHEN** SocialAgent is queried
- **THEN** it retrieves social work encounter notes
- **AND** summarizes key concerns (housing, transportation, support system)

#### Scenario: Discharge barriers
- **WHEN** discharge planning is in progress
- **THEN** SocialAgent identifies documented barriers
- **AND** lists required resolutions before safe discharge

---

### Requirement: NutritionAgent - Dietary Orders

The NutritionAgent SHALL retrieve nutritional status and dietary orders.

#### Scenario: Current diet orders
- **WHEN** NutritionAgent is queried
- **THEN** it retrieves active `NutritionOrder` resources
- **AND** returns diet type, restrictions, and supplements

#### Scenario: NPO status
- **WHEN** a patient is NPO (nothing by mouth)
- **THEN** NutritionAgent flags this prominently
- **AND** includes NPO start time and reason

---

### Requirement: ScheduleAgent - Procedure and Appointment Tracking

The ScheduleAgent SHALL retrieve upcoming procedures and appointments.

#### Scenario: Scheduled procedures
- **WHEN** ScheduleAgent is queried
- **THEN** it retrieves `Appointment` resources with category "procedure"
- **AND** returns procedure type, time, location, and prep requirements

#### Scenario: Upcoming appointments
- **WHEN** queried for patient schedule
- **THEN** all scheduled appointments are returned chronologically

---

### Requirement: TransportAgent - Patient Location Tracking

The TransportAgent SHALL track patient location during hospital transport.

#### Scenario: Current location
- **WHEN** TransportAgent is queried
- **THEN** it returns the patient's current location
- **AND** indicates if patient is in transit

#### Scenario: Transport status
- **WHEN** a transport is in progress
- **THEN** TransportAgent provides origin, destination, and ETA

---

### Requirement: BedAgent - Bed Management Integration

The BedAgent SHALL integrate with bed management systems for capacity planning.

#### Scenario: Bed availability
- **WHEN** queried for available beds
- **THEN** BedAgent returns real-time availability by unit
- **AND** includes bed attributes (telemetry, isolation, bariatric)

#### Scenario: Pending discharges
- **WHEN** capacity planning is needed
- **THEN** BedAgent identifies patients with pending discharge orders
- **AND** estimates bed availability timeline

---

### Requirement: Agent Error Handling

All clinical agents SHALL implement graceful error handling for FHIR endpoint failures.

#### Scenario: FHIR server unavailable
- **WHEN** a FHIR endpoint is unreachable
- **THEN** the agent returns a structured error response
- **AND** indicates which data source is unavailable
- **AND** does not block other agents from completing their requests

#### Scenario: Rate limiting
- **WHEN** a FHIR endpoint returns a rate limit error (HTTP 429)
- **THEN** the agent implements exponential backoff
- **AND** retries the request up to a configured maximum

#### Scenario: Invalid patient ID
- **WHEN** the requested patient ID does not exist
- **THEN** the agent returns a "patient not found" error
- **AND** the Orchestrator can prompt for patient re-identification

---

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
