# Clinical Agents - Extended Integrations

## ADDED Requirements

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

#### Scenario: Insurance status
- **WHEN** queried about coverage
- **THEN** SocialAgent retrieves `Coverage` resources
- **AND** identifies authorization requirements or gaps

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

#### Scenario: Tube feeding
- **WHEN** enteral nutrition is ordered
- **THEN** NutritionAgent returns feeding schedule and formula
- **AND** tracks intake volumes from nursing documentation

### Requirement: ScheduleAgent - Procedure and Appointment Tracking
The ScheduleAgent SHALL retrieve upcoming procedures and appointments.

#### Scenario: Scheduled procedures
- **WHEN** ScheduleAgent is queried
- **THEN** it retrieves `Appointment` resources with category "procedure"
- **AND** returns procedure type, time, location, and prep requirements

#### Scenario: Upcoming appointments
- **WHEN** queried for patient schedule
- **THEN** all scheduled appointments are returned chronologically
- **AND** include provider and department information

#### Scenario: Discharge planning timeline
- **WHEN** discharge is being planned
- **THEN** ScheduleAgent provides follow-up appointment availability
- **AND** flags required pre-discharge activities

### Requirement: TransportAgent - Patient Location Tracking
The TransportAgent SHALL track patient location during hospital transport.

#### Scenario: Current location
- **WHEN** TransportAgent is queried
- **THEN** it returns the patient's current location
- **AND** indicates if patient is in transit

#### Scenario: Transport status
- **WHEN** a transport is in progress
- **THEN** TransportAgent provides origin, destination, and ETA
- **AND** tracks transport history

#### Scenario: Location alerts
- **WHEN** a patient arrives at a critical location (OR, ICU)
- **THEN** an event is generated
- **AND** relevant clinicians are notified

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

#### Scenario: Transfer requests
- **WHEN** a transfer is needed
- **THEN** BedAgent can initiate bed request workflow
- **AND** tracks request status
