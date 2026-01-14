# Infrastructure Specification

## Overview

This specification defines the deployment, containerization, data storage, real-time communication, and operational requirements for Project C3 infrastructure.

---

## Requirements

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

---

### Requirement: Network Isolation

The system SHALL implement network segmentation for security.

#### Scenario: Internal network
- **WHEN** agents communicate with databases and orchestrator
- **THEN** traffic flows over the private `c3-internal` bridge network
- **AND** no external access is permitted to internal services

#### Scenario: External exposure
- **WHEN** the system is deployed
- **THEN** only the frontend (ports 80/443) and gateway-api containers are externally accessible
- **AND** all other services are isolated on internal networks

---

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

---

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

---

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

---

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

---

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

---

### Requirement: Alert Distribution Service

The system SHALL provide multi-channel alert distribution beyond the web interface.

#### Scenario: Pager integration
- **WHEN** a critical alert is generated
- **THEN** the alert distribution service sends to configured pager systems
- **AND** uses hospital paging protocols (TAP, SNPP, or vendor API)

#### Scenario: SMS delivery
- **WHEN** pager delivery fails or SMS is preferred
- **THEN** alerts are sent via SMS to registered phone numbers
- **AND** message includes patient ID, location, and alert type

#### Scenario: Phone call escalation
- **WHEN** a critical alert is unacknowledged after configured timeout
- **THEN** the system initiates automated phone call
- **AND** plays alert details via text-to-speech

#### Scenario: Escalation chain
- **WHEN** primary recipient doesn't acknowledge within SLA
- **THEN** alert escalates to backup recipients
- **AND** escalation is logged for quality review

---

### Requirement: Service Worker Infrastructure

The system SHALL provide Service Worker support for offline functionality.

#### Scenario: Service Worker registration
- **WHEN** the application loads
- **THEN** a Service Worker is registered
- **AND** begins caching static assets and API responses

#### Scenario: Cache strategy
- **WHEN** the Service Worker intercepts requests
- **THEN** it applies appropriate caching strategies:
  - Static assets: Cache-first
  - Patient data: Network-first with cache fallback
  - Real-time data: Network-only with offline indication

#### Scenario: Background sync
- **WHEN** queries are queued while offline
- **THEN** the Service Worker uses Background Sync API
- **AND** executes queued requests when connectivity returns

---

### Requirement: Push Notification Service

The system SHALL support web push notifications for critical alerts.

#### Scenario: Push subscription
- **WHEN** a user enables notifications
- **THEN** the frontend registers a push subscription
- **AND** the subscription is stored server-side

#### Scenario: Alert push delivery
- **WHEN** a critical deterioration alert is generated
- **THEN** a push notification is sent to subscribed devices
- **AND** delivery is attempted even if the app is closed

#### Scenario: Notification payload
- **WHEN** a push notification is delivered
- **THEN** it includes patient identifier and alert summary
- **AND** tapping opens the app to the relevant patient

---

### Requirement: Voice Processing Integration

The system SHALL integrate with speech-to-text and text-to-speech services.

#### Scenario: STT processing
- **WHEN** voice audio is received
- **THEN** it is processed by the STT service
- **AND** transcription is returned with low latency (<500ms)

#### Scenario: TTS generation
- **WHEN** TTS is enabled for a response
- **THEN** response text is converted to audio
- **AND** streamed to the client for playback

#### Scenario: Wake word detection
- **WHEN** continuous listening is active
- **THEN** wake word detection runs locally on client
- **AND** only activates full STT after wake word
