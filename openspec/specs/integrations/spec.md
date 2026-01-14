# Integrations Specification

## Overview

This specification defines the multi-protocol adapter framework, EHR embedded launch capabilities, and standardized agent interfaces for integrating Project C3 with diverse hospital systems.

---

## Requirements

### Requirement: Multi-Protocol Adapter Framework

The system SHALL provide a standardized adapter framework supporting HL7 FHIR, HL7 v2.x, and custom interfaces.

#### Scenario: Adapter registration
- **WHEN** deploying an agent
- **THEN** the agent registers its required adapters
- **AND** adapters are loaded based on site configuration

#### Scenario: Protocol auto-detection
- **WHEN** connecting to a hospital system
- **THEN** the adapter layer detects supported protocols
- **AND** selects the optimal adapter (FHIR preferred)

#### Scenario: Fallback chain
- **WHEN** primary protocol is unavailable
- **THEN** the adapter attempts fallback protocols in order:
  1. FHIR R4
  2. FHIR STU3
  3. HL7 v2.x
  4. Custom REST API
- **AND** logs the protocol used for debugging

---

### Requirement: FHIR Adapter Interface

Each agent SHALL implement a standardized FHIR adapter interface.

#### Scenario: FHIR R4 support
- **WHEN** connecting to a FHIR R4 server
- **THEN** the adapter uses native FHIR R4 resource queries
- **AND** handles pagination, includes, and search parameters

#### Scenario: FHIR STU3 compatibility
- **WHEN** only FHIR STU3 is available
- **THEN** the adapter translates R4 queries to STU3
- **AND** maps response resources to R4 format

#### Scenario: SMART on FHIR authentication
- **WHEN** the FHIR server requires SMART authentication
- **THEN** the adapter handles OAuth2 token acquisition
- **AND** manages token refresh transparently

---

### Requirement: HL7 v2.x Adapter Interface

Agents SHALL support HL7 v2.x messaging for legacy system integration.

#### Scenario: HL7 v2 message parsing
- **WHEN** receiving HL7 v2 messages (ADT, ORU, ORM)
- **THEN** the adapter parses segments and fields
- **AND** maps data to internal FHIR-like structures

#### Scenario: HL7 v2 query generation
- **WHEN** querying a v2-only system
- **THEN** the adapter generates appropriate QRY messages
- **AND** handles synchronous or asynchronous responses

#### Scenario: MLLP transport
- **WHEN** connecting via MLLP (Minimal Lower Layer Protocol)
- **THEN** the adapter handles connection management
- **AND** implements proper framing and acknowledgments

#### Scenario: HL7 v2 to FHIR mapping
- **WHEN** v2 data is received
- **THEN** the adapter maps to equivalent FHIR resources:
  - PID → Patient
  - OBX → Observation
  - OBR → DiagnosticReport
  - RXA → MedicationAdministration
- **AND** preserves original data for audit

---

### Requirement: Custom REST Adapter Interface

Agents SHALL support custom REST APIs for vendor-specific integrations.

#### Scenario: Custom endpoint configuration
- **WHEN** a custom API is configured
- **THEN** the adapter loads endpoint mappings from configuration
- **AND** applies custom authentication methods

#### Scenario: Response transformation
- **WHEN** receiving custom API responses
- **THEN** the adapter applies configured transformers
- **AND** normalizes data to internal format

#### Scenario: Vendor-specific adapters
- **WHEN** integrating with specific vendors (Epic MyChart API, Cerner Millennium)
- **THEN** pre-built adapter templates are available
- **AND** require only credential configuration

---

### Requirement: Adapter Configuration Schema

The system SHALL use a standardized configuration schema for adapter setup.

#### Scenario: Configuration structure
- **WHEN** configuring an adapter
- **THEN** the configuration follows this schema:
```yaml
adapter:
  type: fhir|hl7v2|custom
  endpoint: <url>
  auth:
    method: oauth2|basic|api_key|certificate
    credentials: <secret_reference>
  mappings:
    resource_type: <local_to_remote_mapping>
  options:
    timeout: <ms>
    retry_count: <int>
    circuit_breaker: <config>
```
- **AND** configuration is validated on startup

#### Scenario: Hot reload
- **WHEN** adapter configuration is updated
- **THEN** changes can be applied without restart
- **AND** active connections are gracefully migrated

---

### Requirement: EHR Embedded Launch (SMART App Launch)

The system SHALL support SMART App Launch for EHR integration.

#### Scenario: EHR launch initiation
- **WHEN** a user launches the app from within Epic/Cerner
- **THEN** the system receives launch context (patient, encounter, user)
- **AND** initializes with the provided context

#### Scenario: Token exchange
- **WHEN** receiving a launch request
- **THEN** the system exchanges the authorization code for access token
- **AND** validates the token issuer against configuration

#### Scenario: Standalone launch
- **WHEN** launching outside the EHR
- **THEN** the system supports standalone authorization
- **AND** prompts for patient selection if needed

#### Scenario: Context write-back
- **WHEN** the clinician takes an action (e.g., orders)
- **THEN** the action can be written back to the EHR
- **AND** uses appropriate FHIR write scopes

---

### Requirement: Agent Interface Contract

All agents SHALL implement a standardized interface contract.

#### Scenario: Common interface methods
- **WHEN** implementing an agent
- **THEN** it implements these standard methods:
```python
class AgentInterface:
    async def query(self, request: AgentRequest) -> AgentResponse
    async def health_check(self) -> HealthStatus
    def get_capabilities(self) -> List[Capability]
    def get_required_scopes(self) -> List[str]
```
- **AND** methods are documented in OpenAPI spec

#### Scenario: Request/Response format
- **WHEN** agents communicate
- **THEN** they use standardized request/response envelopes:
```json
{
  "request_id": "uuid",
  "patient_id": "fhir_id",
  "query_type": "enum",
  "parameters": {},
  "context": {}
}
```
- **AND** responses include source attribution and timestamps

#### Scenario: Error contract
- **WHEN** an agent encounters an error
- **THEN** it returns a standardized error response:
  - `source_unavailable`: External system unreachable
  - `authorization_failed`: Insufficient permissions
  - `patient_not_found`: Invalid patient identifier
  - `rate_limited`: Throttling in effect
  - `internal_error`: Agent processing failure
- **AND** errors include suggested retry behavior

---

### Requirement: Adapter Health Monitoring

The system SHALL monitor adapter connectivity and performance.

#### Scenario: Connection health
- **WHEN** an adapter is active
- **THEN** it reports connection status periodically
- **AND** alerts on connectivity loss

#### Scenario: Latency tracking
- **WHEN** requests pass through adapters
- **THEN** response times are tracked per adapter
- **AND** degraded performance triggers alerts

#### Scenario: Circuit breaker status
- **WHEN** an adapter circuit breaker trips
- **THEN** the status is reported to monitoring
- **AND** fallback behavior is logged

---

### Requirement: Data Synchronization

The system SHALL support efficient data synchronization for offline and caching scenarios.

#### Scenario: ETag support
- **WHEN** clients request patient data
- **THEN** responses include ETag headers
- **AND** clients can use If-None-Match for conditional requests

#### Scenario: Delta sync
- **WHEN** syncing cached patient lists
- **THEN** only changed records are transferred
- **AND** deletions are communicated via sync tokens

#### Scenario: Compression
- **WHEN** transferring data to mobile clients
- **THEN** responses are gzip/brotli compressed
- **AND** bandwidth usage is minimized
