# Orchestrator Capability Specification

## Overview

The Orchestrator is the central intelligence layer of Project C3. It parses natural language clinical queries, routes requests to specialized agents, coordinates parallel execution, and synthesizes responses using RAG (Retrieval Augmented Generation).

---

## Requirements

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

---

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

---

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

---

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

---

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

---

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

---

### Requirement: Quick Action Templates

The Orchestrator SHALL support pre-defined query templates for common clinical workflows.

#### Scenario: Template execution
- **WHEN** a user selects a quick action template
- **THEN** the Orchestrator expands the template with current context (user's ward, current time)
- **AND** executes the query without additional input

#### Scenario: Built-in templates
- **WHEN** the system initializes
- **THEN** the following default templates are available:
  - "Morning labs for my patients"
  - "Critical results in my ward"
  - "Patients due for discharge today"
  - "Highest acuity patients"
  - "Pending consults"
- **AND** templates are customizable per user role

#### Scenario: Custom template creation
- **WHEN** a user saves a query as a template
- **THEN** the query is stored with a user-defined name
- **AND** appears in their quick actions list

---

### Requirement: Streaming Response Generation

The Orchestrator SHALL stream responses token-by-token for improved perceived latency.

#### Scenario: Streaming delivery
- **WHEN** the Orchestrator generates a response
- **THEN** tokens are sent to the client as they are produced
- **AND** the client displays partial responses progressively

#### Scenario: Data interleaving
- **WHEN** multiple agents return data during generation
- **THEN** the stream incorporates new data as it arrives
- **AND** indicates when data is still loading

#### Scenario: Stream cancellation
- **WHEN** a user cancels a query mid-stream
- **THEN** generation stops immediately
- **AND** partial results remain visible with "cancelled" indication

---

### Requirement: Voice-First Query Input

The Orchestrator SHALL support voice as the primary input method.

#### Scenario: Continuous dictation
- **WHEN** voice input is active
- **THEN** the system continuously transcribes speech
- **AND** submits queries on natural pauses or explicit command

#### Scenario: Wake word activation
- **WHEN** the user says "Hey Copilot" (or configured wake word)
- **THEN** the system activates voice input
- **AND** listens for the query

#### Scenario: Voice command recognition
- **WHEN** the user speaks a command like "next patient" or "go back"
- **THEN** the system recognizes navigation commands
- **AND** executes the appropriate action

---

### Requirement: Contextual Query Suggestions

The Orchestrator SHALL suggest relevant queries based on current patient context.

#### Scenario: Patient-specific suggestions
- **WHEN** viewing a patient with elevated NEWS2
- **THEN** the system suggests "Show vital trends" and "Recent labs"
- **AND** suggestions appear as one-tap actions

#### Scenario: Time-based suggestions
- **WHEN** it is morning shift start time
- **THEN** the system suggests handoff-relevant queries
- **AND** prioritizes overnight events summary

#### Scenario: Role-based suggestions
- **WHEN** a nurse accesses the system
- **THEN** suggestions prioritize nursing-relevant queries (vitals, medications due)
- **AND** physician suggestions focus on diagnosis and orders
