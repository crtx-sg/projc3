# Orchestrator Capability

## ADDED Requirements

### Requirement: Natural Language Intent Parsing
The Orchestrator SHALL parse natural language clinical queries and identify the required data domains (vitals, labs, imaging, history, supplies).

#### Scenario: Single-domain query
- **WHEN** user asks "What is the patient's current blood pressure?"
- **THEN** the Orchestrator identifies this as a vitals-only query
- **AND** routes the request to VitalAgent

#### Scenario: Multi-domain query
- **WHEN** user asks "Is the patient in 302 stable enough for discharge?"
- **THEN** the Orchestrator identifies requirements for vitals, labs, and conditions
- **AND** routes requests to VitalAgent, LabAgent, and ChartMaster in parallel

#### Scenario: Patient identification
- **WHEN** user references a patient by name, ID, or bed number
- **THEN** the Orchestrator resolves the patient identifier to a FHIR Patient resource ID
- **AND** passes this ID to all relevant agents

### Requirement: Parallel Agent Execution
The Orchestrator SHALL execute independent agent requests in parallel to minimize response latency.

#### Scenario: Parallel data retrieval
- **WHEN** a query requires data from multiple agents with no dependencies
- **THEN** the Orchestrator dispatches all agent requests simultaneously
- **AND** waits for all responses before synthesis

#### Scenario: Sequential dependency handling
- **WHEN** an agent request depends on another agent's response
- **THEN** the Orchestrator executes dependent requests sequentially
- **AND** passes required data between agents

### Requirement: Response Synthesis
The Orchestrator SHALL synthesize data from multiple agents into a coherent clinical summary using RAG (Retrieval Augmented Generation).

#### Scenario: Multi-source synthesis
- **WHEN** multiple agents return data for a query
- **THEN** the Orchestrator combines the data into a unified response
- **AND** the response is grounded in the retrieved FHIR resources
- **AND** includes source attribution for each data point

#### Scenario: Partial data availability
- **WHEN** one or more agents fail to retrieve data
- **THEN** the Orchestrator synthesizes available data
- **AND** indicates which data sources were unavailable

### Requirement: Contextual Query Types
The Orchestrator SHALL support specific clinical query intents including status retrieval, comparative analysis, and visual retrieval.

#### Scenario: Status retrieval
- **WHEN** user asks "What is the current status of Patient [Name/ID]?"
- **THEN** the Orchestrator retrieves current vitals, active conditions, and recent labs
- **AND** synthesizes a patient status summary

#### Scenario: Comparative analysis
- **WHEN** user asks "Compare today's CBC results with yesterday's for John Doe"
- **THEN** the Orchestrator retrieves historical lab observations
- **AND** calculates and presents delta values

#### Scenario: Visual retrieval
- **WHEN** user asks "Show me the last 12-lead ECG for the patient in Bed 4"
- **THEN** the Orchestrator retrieves the ECG waveform data
- **AND** presents it in a viewable format

### Requirement: Doctor Round Plan Generation
The Orchestrator SHALL generate prioritized patient lists for clinical rounds based on severity, location, and outstanding results.

#### Scenario: Ward-based prioritization
- **WHEN** user asks "Show me all patients in Ward 5B, ordered by deteriorating status"
- **THEN** the Orchestrator retrieves all patients in the specified ward
- **AND** calculates NEWS2 scores for each patient
- **AND** returns a list sorted by clinical severity (highest first)

#### Scenario: Outstanding results filtering
- **WHEN** user requests patients with pending critical labs
- **THEN** the Orchestrator identifies patients with unreported or abnormal lab results
- **AND** includes these in the round plan with priority flags

### Requirement: Conversation Context Management
The Orchestrator SHALL maintain conversation context to support follow-up queries without requiring full patient re-identification.

#### Scenario: Follow-up query
- **WHEN** user has previously queried about a specific patient
- **AND** user asks a follow-up question like "What about their allergies?"
- **THEN** the Orchestrator uses the previously established patient context
- **AND** retrieves allergy information for that patient

#### Scenario: Context switch
- **WHEN** user explicitly mentions a different patient
- **THEN** the Orchestrator updates the conversation context to the new patient
