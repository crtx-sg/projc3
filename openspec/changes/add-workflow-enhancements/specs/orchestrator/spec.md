# Orchestrator - Workflow Enhancements

## ADDED Requirements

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

#### Scenario: Template sharing
- **WHEN** a user shares a template
- **THEN** it becomes available to users with the same role
- **AND** original authorship is tracked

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
