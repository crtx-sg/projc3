# Design: Project C3 Clinical Copilot Architecture

## Context

Project C3 targets tertiary care hospitals and multi-specialty clinics where clinicians interact with 5+ disparate systems daily. The platform must integrate with existing hospital infrastructure (EMR, PACS, LIS, PMS, Inventory) without requiring data migration, while meeting strict healthcare compliance requirements (HIPAA, GDPR).

**Stakeholders:**
- Clinicians (primary users): Physicians, nurses, specialists
- Hospital IT: Integration and deployment
- Compliance: Audit and regulatory requirements
- Patients: Data subjects with privacy rights

## Goals / Non-Goals

### Goals
- Provide unified natural language interface to fragmented clinical data
- Automate clinical deterioration detection using NEWS2 framework
- Enable real-time patient prioritization for clinical rounds
- Maintain full audit trail for regulatory compliance
- Support hybrid cloud or on-premise deployment

### Non-Goals
- Replace existing EMR/HIS systems (integration only)
- Provide diagnostic recommendations (information retrieval focus)
- Store primary clinical data (acts as aggregation layer)
- Support non-English languages in v1.0

## Decisions

### Decision 1: Multi-Agent Orchestration Pattern
**Choice:** LangGraph/CrewAI for agent coordination with FastAPI workers

**Rationale:** Clinical queries often require data from multiple sources (e.g., "Is patient ready for discharge?" needs vitals + labs + conditions). A supervisor-worker pattern allows parallel data retrieval and intelligent synthesis.

**Alternatives Considered:**
- Single monolithic LLM: Rejected due to context window limits and inability to handle real-time data streams
- Simple API gateway: Rejected as it lacks intelligent routing and synthesis capabilities

### Decision 2: FHIR-First Data Model
**Choice:** HL7 FHIR R4 as the canonical data format for all agent communication

**Rationale:** FHIR is the healthcare interoperability standard, supported by major EMR vendors (Epic, Cerner). Using FHIR natively avoids costly data transformations and enables vendor-agnostic integration.

**Key Resources:**
- `Patient`, `Encounter` - Core identity
- `Observation` - Vitals and lab results
- `DiagnosticReport` - Lab reports
- `ImagingStudy` - Radiology metadata
- `Condition`, `Procedure`, `AllergyIntolerance` - Clinical history
- `SupplyRequest`, `Medication` - Inventory/Blood Bank

### Decision 3: SMART on FHIR Authentication
**Choice:** OAuth2 with SMART scopes for fine-grained access control

**Rationale:** SMART on FHIR is the healthcare-specific OAuth2 profile. It enables:
- SSO integration with hospital Active Directory
- Per-agent scope restrictions (e.g., VitalAgent only gets `patient/Observation.read`)
- Patient-context launch for EHR-embedded deployments

### Decision 4: Containerized Microservices
**Choice:** Docker Compose with isolated agent containers

**Rationale:**
- Enables independent scaling (e.g., scale VitalAgent during high-load periods)
- Isolates agent failures (LabAgent down doesn't affect VitalAgent)
- Simplifies deployment across varied hospital IT environments
- Supports both cloud and on-premise deployment models

### Decision 5: PostgreSQL with JSONB for Persistence
**Choice:** PostgreSQL for structured data with JSONB columns for FHIR resources

**Rationale:**
- Native JSON querying for FHIR resource storage
- Strong ACID guarantees for audit logs
- Mature ecosystem with hospital IT familiarity
- Avoids document database operational complexity

### Decision 6: WebSocket-Based Real-Time Communication
**Choice:** WebSockets for pushing deterioration alerts and vital updates

**Rationale:** Clinical deterioration alerts require immediate delivery. WebSockets provide:
- Sub-second latency for critical alerts
- Bidirectional communication for interactive chat
- Better resource efficiency than polling for high-frequency vital updates

## Technical Architecture

### System Components

```
┌─────────────────────────────────────────────────────────────────┐
│                         Frontend (React 18)                      │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │  Chat UI    │  │  STT/TTS    │  │  Alerts     │             │
│  └─────────────┘  └─────────────┘  └─────────────┘             │
└─────────────────────────────────────────────────────────────────┘
                              │ WebSocket / REST
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Gateway API (FastAPI)                       │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │  Auth/SSO   │  │  Rate Limit │  │  Routing    │             │
│  └─────────────┘  └─────────────┘  └─────────────┘             │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                   Orchestrator Service (LangGraph)               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Intent Parser → Agent Router → Response Synthesizer    │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
          │           │           │           │           │
          ▼           ▼           ▼           ▼           ▼
┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐
│ Vital   │  │  Lab    │  │ Vision  │  │ Chart   │  │ Supply  │
│ Agent   │  │  Agent  │  │  Link   │  │ Master  │  │  Ops    │
└────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘
     │            │            │            │            │
     ▼            ▼            ▼            ▼            ▼
┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐
│   PMS   │  │   LIS   │  │  PACS   │  │   EMR   │  │Inventory│
│  (FHIR) │  │  (FHIR) │  │(DICOM)  │  │  (FHIR) │  │  (FHIR) │
└─────────┘  └─────────┘  └─────────┘  └─────────┘  └─────────┘
```

### Agent Specifications

| Agent | FHIR Resources | Primary Endpoints | Capabilities |
|-------|---------------|-------------------|--------------|
| VitalAgent | `Observation` (vital-signs), `Device` | `GET /Observation?category=vital-signs` | Real-time vitals, ECG waveforms |
| LabAgent | `DiagnosticReport`, `Observation`, `Specimen` | `GET /DiagnosticReport?category=LAB` | Lab trending, delta analysis |
| VisionLink | `ImagingStudy`, `Endpoint` | `GET /ImagingStudy`, DICOMweb WADO-RS | Image metadata, viewer links |
| ChartMaster | `Patient`, `Condition`, `Procedure`, `AllergyIntolerance` | `GET /Condition`, `GET /AllergyIntolerance` | Clinical history, allergies |
| SupplyOps | `SupplyRequest`, `SupplyDelivery`, `Medication` | `GET /Medication`, `POST /SupplyRequest` | Stock levels, ordering |
| IntelligenceAgent | (Computed) | Internal service | NEWS2 calculation, CDI |

### Docker Service Architecture

```yaml
services:
  frontend:          # React 18 SPA via Nginx (ports: 80, 443)
  gateway-api:       # FastAPI entry point (exposed)
  orchestrator:      # LangGraph/CrewAI brain (internal)
  agent-vitals:      # PMS worker (internal)
  agent-labs:        # LIS worker (internal)
  agent-imaging:     # PACS worker (internal)
  agent-history:     # EMR worker (internal)
  agent-supply:      # Inventory worker (internal)
  agent-intelligence:# NEWS2 calculator (internal)
  db-postgres:       # Primary store (internal)
  cache-redis:       # Vitals buffer, queues (internal)

networks:
  aegis-internal:    # Private bridge for inter-service
  aegis-external:    # Exposed endpoints only
```

## Risks / Trade-offs

### Risk 1: FHIR Endpoint Availability
**Risk:** Hospital FHIR servers may have inconsistent availability or rate limits
**Mitigation:**
- Implement circuit breakers per agent
- Cache recent observations in Redis (TTL: 5 minutes for vitals, 1 hour for labs)
- Graceful degradation with "data unavailable" responses

### Risk 2: LLM Hallucination
**Risk:** LLM may generate clinically incorrect information
**Mitigation:**
- RAG-only responses (all data grounded in retrieved FHIR resources)
- No diagnostic recommendations (information retrieval only)
- Source attribution in all responses
- Audit logging for post-hoc review

### Risk 3: Real-Time Performance
**Risk:** Vital sign streams may overwhelm the system during high-census periods
**Mitigation:**
- Redis-based buffering with configurable sampling
- Horizontal scaling of VitalAgent containers
- NEWS2 calculation throttling (15-minute intervals, not per-observation)

### Risk 4: Vendor Integration Complexity
**Risk:** Each hospital may have different FHIR implementations
**Mitigation:**
- Adapter layer per vendor (Epic, Cerner, etc.)
- Comprehensive integration testing suite
- Configuration-driven endpoint mapping

## Migration Plan

### Phase 1: Core Platform (Foundation)
1. Set up Docker infrastructure and CI/CD
2. Implement Gateway API with SSO stub
3. Deploy PostgreSQL and Redis
4. Create Orchestrator service skeleton

### Phase 2: Agent Development
1. Implement ChartMaster (EMR) - lowest integration complexity
2. Implement LabAgent (LIS) - high clinical value
3. Implement VitalAgent (PMS) - real-time foundation
4. Implement VisionLink (PACS) - DICOMweb integration
5. Implement SupplyOps (Inventory) - operational automation

### Phase 3: Intelligence Layer
1. Implement NEWS2 scoring in IntelligenceAgent
2. Add deterioration alerting via WebSocket
3. Implement patient prioritization logic
4. Add round planning features

### Phase 4: Production Hardening
1. SMART on FHIR authentication integration
2. HIPAA-compliant audit logging
3. Performance optimization and load testing
4. Security penetration testing

### Rollback Strategy
- Docker images tagged with semantic versions
- Database migrations with rollback scripts
- Feature flags for gradual capability enablement
- Blue-green deployment support

## Open Questions

1. **Voice Interface Priority**: Should STT/TTS be included in MVP or deferred?
2. **Vendor Selection**: Which hospital system (Epic, Cerner, etc.) to target for pilot integration?
3. **Alert Escalation**: Should deterioration alerts integrate with hospital paging systems?
4. **Offline Mode**: Is offline capability required for network outage scenarios?
5. **Multi-Language**: Should internationalization be considered in architecture design?
