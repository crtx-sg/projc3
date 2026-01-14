# Infrastructure Capability

## ADDED Requirements

### Requirement: Docker Containerization
The system SHALL be deployed as containerized microservices using Docker Compose.

#### Scenario: Service isolation
- **WHEN** the system is deployed
- **THEN** each component runs in its own container (frontend, gateway, orchestrator, agents, databases)
- **AND** containers are isolated with defined resource limits

#### Scenario: Container startup
- **WHEN** `docker compose up` is executed
- **THEN** all services start in dependency order
- **AND** health checks confirm service readiness

#### Scenario: Independent scaling
- **WHEN** VitalAgent experiences high load
- **THEN** additional VitalAgent container replicas can be scaled independently
- **AND** other services remain unaffected

### Requirement: Network Isolation
The system SHALL implement network segmentation for security.

#### Scenario: Internal network
- **WHEN** agents communicate with databases and orchestrator
- **THEN** traffic flows over the private `aegis-internal` bridge network
- **AND** no external access is permitted to internal services

#### Scenario: External exposure
- **WHEN** the system is deployed
- **THEN** only the frontend (ports 80/443) and gateway-api containers are externally accessible
- **AND** all other services are isolated on internal networks

### Requirement: Frontend Web Application
The system SHALL provide a responsive React 18 web interface with chat capabilities.

#### Scenario: Chat interface
- **WHEN** a clinician accesses the application
- **THEN** they see a conversational chat interface
- **AND** can type natural language queries

#### Scenario: Voice input
- **WHEN** Voice-to-Text (STT) is enabled
- **THEN** clinicians can speak queries
- **AND** speech is converted to text for processing

#### Scenario: Voice output
- **WHEN** Text-to-Speech (TTS) is enabled
- **THEN** system responses can be read aloud
- **AND** clinicians can receive information hands-free

#### Scenario: Real-time alerts
- **WHEN** a deterioration alert is generated
- **THEN** the frontend receives the alert via WebSocket
- **AND** displays a notification to the clinician immediately

### Requirement: Gateway API
The Gateway API SHALL serve as the single entry point for all client requests.

#### Scenario: Request routing
- **WHEN** a client request arrives
- **THEN** the Gateway validates authentication
- **AND** routes the request to the Orchestrator service

#### Scenario: Rate limiting
- **WHEN** request volume exceeds configured thresholds
- **THEN** the Gateway applies rate limiting
- **AND** returns HTTP 429 for excess requests

#### Scenario: CORS handling
- **WHEN** browser requests arrive from the frontend
- **THEN** appropriate CORS headers are set
- **AND** cross-origin requests from approved origins are permitted

### Requirement: Database Persistence
The system SHALL use PostgreSQL with JSONB for structured and FHIR-native data storage.

#### Scenario: Audit log storage
- **WHEN** audit events are generated
- **THEN** they are stored in PostgreSQL
- **AND** data integrity is maintained via ACID transactions

#### Scenario: FHIR resource caching
- **WHEN** FHIR resources are cached for performance
- **THEN** JSONB columns store the native FHIR JSON structure
- **AND** JSON queries can filter cached resources efficiently

#### Scenario: User preferences
- **WHEN** clinicians configure preferences (e.g., default ward)
- **THEN** preferences are persisted in PostgreSQL
- **AND** restored on subsequent sessions

### Requirement: Redis Caching and Queuing
The system SHALL use Redis for real-time data buffering and agent task coordination.

#### Scenario: Vital sign buffering
- **WHEN** high-frequency vital observations arrive
- **THEN** they are buffered in Redis
- **AND** processed in batches to prevent system overload

#### Scenario: Agent task queuing
- **WHEN** the Orchestrator dispatches requests to agents
- **THEN** tasks are queued in Redis
- **AND** agents consume tasks asynchronously

#### Scenario: Cache TTL management
- **WHEN** cached data ages
- **THEN** vitals cache expires after 5 minutes
- **AND** lab results cache expires after 1 hour

### Requirement: WebSocket Real-Time Communication
The system SHALL use WebSockets for bidirectional real-time communication.

#### Scenario: Deterioration alert push
- **WHEN** a NEWS2 alert is generated
- **THEN** the alert is pushed to connected clients via WebSocket
- **AND** delivery latency is under 1 second

#### Scenario: Chat streaming
- **WHEN** the Orchestrator generates a response
- **THEN** response tokens can be streamed to the frontend
- **AND** users see incremental response rendering

#### Scenario: Connection management
- **WHEN** a WebSocket connection drops
- **THEN** the client automatically reconnects
- **AND** missed alerts are retrieved on reconnection

### Requirement: Health Monitoring
The system SHALL provide health check endpoints for operational monitoring.

#### Scenario: Service health check
- **WHEN** a health probe queries `/health`
- **THEN** each service returns its current status
- **AND** includes connectivity to dependencies (database, Redis, FHIR endpoints)

#### Scenario: Startup health verification
- **WHEN** the Orchestrator starts
- **THEN** it pings VitalAgent and LabAgent to verify connectivity
- **AND** reports readiness only when dependencies are available

#### Scenario: Liveness and readiness probes
- **WHEN** Kubernetes or orchestration systems probe services
- **THEN** `/health/live` confirms the process is running
- **AND** `/health/ready` confirms the service can handle requests

### Requirement: Deployment Configuration
The system SHALL support environment-based configuration for different deployment contexts.

#### Scenario: Environment variables
- **WHEN** the system is deployed
- **THEN** FHIR server URLs, credentials, and LLM API keys are injected via environment variables
- **AND** no secrets are hardcoded in container images

#### Scenario: Hybrid cloud deployment
- **WHEN** deployed in hybrid cloud mode
- **THEN** agents can connect to on-premise FHIR servers
- **AND** the Orchestrator can run in cloud infrastructure

#### Scenario: On-premise deployment
- **WHEN** deployed fully on-premise for data residency
- **THEN** all components run within the hospital network
- **AND** no data leaves the premises
