# Project C3: Coherentix Clinical Copilot
## Complete System Specification

**Version:** 1.0
**Status:** Draft / Requirements Specification
**Last Updated:** January 2026
**Target Environment:** Tertiary Care Hospitals, Multi-specialty Clinics

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement](#2-problem-statement)
3. [System Overview](#3-system-overview)
4. [Architecture](#4-architecture)
5. [Capability Specifications](#5-capability-specifications)
   - 5.1 [Orchestrator](#51-orchestrator)
   - 5.2 [Clinical Data Agents](#52-clinical-data-agents)
   - 5.3 [Clinical Intelligence](#53-clinical-intelligence)
   - 5.4 [Security & Authentication](#54-security--authentication)
   - 5.5 [Infrastructure](#55-infrastructure)
   - 5.6 [Integrations](#56-integrations)
   - 5.7 [Analytics](#57-analytics)
   - 5.8 [Frontend](#58-frontend)
6. [Technical Design](#6-technical-design)
7. [Success Metrics](#7-success-metrics)
8. [Implementation Roadmap](#8-implementation-roadmap)
9. [Open Questions](#9-open-questions)
10. [Appendices](#10-appendices)

---

## 1. Executive Summary

**Project C3** (Coherentix Clinical Copilot) is an Agentic AI-enabled, web-based platform designed to solve the "Data Silo" problem in modern clinical settings. By acting as a unified intelligent layer over disparate hospital systems (EMR, PACS, LIS, PMS, and Inventory), Project C3 allows clinicians to interact with a patient's entire clinical ecosystem via a single natural language interface.

### Key Capabilities

| Capability | Description |
|------------|-------------|
| **Unified Data Access** | Natural language queries across EMR, labs, imaging, vitals, and inventory |
| **Clinical Intelligence** | Automated NEWS2/qSOFA scoring, ML-based deterioration prediction |
| **Patient Safety** | Drug interaction checking, allergy verification, contraindication detection |
| **Workflow Optimization** | Quick actions, voice input, streaming responses, pager integration |
| **Mobile-First** | Progressive Web App with offline support |
| **Flexible Integration** | Multi-protocol adapters (FHIR, HL7 v2.x, custom APIs) |

### Target Outcomes

- **20% reduction** in unexpected cardiac arrests (Code Blue)
- **4-8 hour earlier** deterioration detection via ML models
- **30% reduction** in adverse drug events
- **60% reduction** in query input time with quick actions

---

## 2. Problem Statement

### Current State

Clinical environments suffer from fragmented data. A single patient's journey is split across:

| System | Data Type | Access Method |
|--------|-----------|---------------|
| **EMR/HIS** | Demographics, history, allergies | Portal login |
| **PACS** | X-Ray, Ultrasound, MRI, CT | Separate viewer |
| **LIS** | Pathology, lab results | Different interface |
| **PMS** | Real-time vitals, ECG waveforms | Bedside monitors |
| **Inventory** | Blood bank, medical supplies | Logistics system |
| **Pharmacy** | Medications, interactions | Pharmacy portal |

### Impact

- **Click Fatigue**: Physicians navigate 5+ systems per patient
- **Delayed Interventions**: Manual data correlation delays deterioration detection
- **Safety Risks**: Interaction checking requires cross-referencing multiple sources
- **Inefficiency**: 30-60 minutes per shift wasted on data retrieval

### Solution

Project C3 provides a unified intelligent layer that:
1. Aggregates data from all sources via standardized adapters
2. Presents information through natural language interface
3. Proactively identifies risks using automated clinical scoring
4. Optimizes workflows through intelligent automation

---

## 3. System Overview

### 3.1 The Agentic Workforce

```
                    ┌─────────────────────────────┐
                    │      User Interface         │
                    │  (Chat, Voice, Quick Actions)│
                    └─────────────┬───────────────┘
                                  │
                    ┌─────────────▼───────────────┐
                    │       ORCHESTRATOR          │
                    │  (Intent Parsing, Routing,  │
                    │   Synthesis, Context Mgmt)  │
                    └─────────────┬───────────────┘
                                  │
        ┌─────────┬───────┬───────┼───────┬───────┬─────────┐
        ▼         ▼       ▼       ▼       ▼       ▼         ▼
    ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐
    │Vital  │ │ Lab   │ │Vision │ │Chart  │ │Supply │ │Pharm  │
    │Agent  │ │Agent  │ │Link   │ │Master │ │Ops    │ │Agent  │
    └───┬───┘ └───┬───┘ └───┬───┘ └───┬───┘ └───┬───┘ └───┬───┘
        │         │         │         │         │         │
        ▼         ▼         ▼         ▼         ▼         ▼
    ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐
    │  PMS  │ │  LIS  │ │ PACS  │ │  EMR  │ │Invent.│ │Pharmacy│
    └───────┘ └───────┘ └───────┘ └───────┘ └───────┘ └───────┘
```

### 3.2 Agent Inventory

| Agent | Purpose | Data Sources |
|-------|---------|--------------|
| **Orchestrator** | Query parsing, agent routing, response synthesis | All agents |
| **VitalAgent** | Real-time vitals, ECG waveforms | Patient Monitoring Systems |
| **LabAgent** | Lab results, trending, delta analysis | Laboratory Information System |
| **VisionLink** | Imaging metadata, viewer deep-links | PACS via DICOMweb |
| **ChartMaster** | Patient history, conditions, allergies | EMR/HIS |
| **SupplyOps** | Blood bank, inventory, ordering | Inventory Management |
| **PharmAgent** | Medications, interactions, allergies | Pharmacy System |
| **MicroAgent** | Cultures, sensitivities, antibiogram | Microbiology LIS |
| **ConsultAgent** | Pending consults, responses | EMR Consult Module |
| **SocialAgent** | Social work notes, discharge barriers | EMR Social Services |
| **NutritionAgent** | Diet orders, NPO status | EMR Nutrition |
| **ScheduleAgent** | Procedures, appointments | Scheduling System |
| **TransportAgent** | Patient location, transport status | Transport Tracking |
| **BedAgent** | Bed availability, transfers | Bed Management |
| **IntelligenceAgent** | Clinical scoring, ML predictions | Computed from agent data |

### 3.3 Technical Foundation

| Component | Technology | Purpose |
|-----------|------------|---------|
| Data Standard | HL7 FHIR R4 | Canonical data format |
| Backend | Python 3.12, FastAPI | High-performance async API |
| Agent Framework | LangGraph / CrewAI | Multi-agent orchestration |
| Database | PostgreSQL (JSONB) | FHIR-native storage |
| Cache | Redis | Vitals buffering, task queues |
| Messaging | WebSockets | Real-time alerts, streaming |
| Frontend | React 18 | Concurrent Mode, PWA |
| Deployment | Docker Compose | Containerized microservices |

---

## 4. Architecture

### 4.1 System Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         FRONTEND (React 18 PWA)                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐            │
│  │ Chat UI  │  │ Voice I/O│  │ Alerts   │  │Dashboards│            │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘            │
│  ┌──────────────────────────────────────────────────────┐          │
│  │ Service Worker (Offline Cache, Background Sync)      │          │
│  └──────────────────────────────────────────────────────┘          │
└─────────────────────────────────┬───────────────────────────────────┘
                                  │ WebSocket / REST
┌─────────────────────────────────▼───────────────────────────────────┐
│                         GATEWAY API (FastAPI)                        │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐            │
│  │SMART Auth│  │Rate Limit│  │ Routing  │  │ Streaming│            │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘            │
└─────────────────────────────────┬───────────────────────────────────┘
                                  │
┌─────────────────────────────────▼───────────────────────────────────┐
│                    ORCHESTRATOR (LangGraph/CrewAI)                   │
│  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐        │
│  │ Intent Parser  │  │ Agent Router   │  │ RAG Synthesizer│        │
│  └────────────────┘  └────────────────┘  └────────────────┘        │
│  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐        │
│  │Context Manager │  │Template Engine │  │Stream Manager  │        │
│  └────────────────┘  └────────────────┘  └────────────────┘        │
└─────────────────────────────────┬───────────────────────────────────┘
                                  │
┌─────────────────────────────────▼───────────────────────────────────┐
│                         AGENT LAYER                                  │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐       │
│  │ Vital   │ │  Lab    │ │ Vision  │ │ Chart   │ │ Supply  │       │
│  │ Agent   │ │ Agent   │ │  Link   │ │ Master  │ │  Ops    │       │
│  └─────────┘ └─────────┘ └─────────┘ └─────────┘ └─────────┘       │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐       │
│  │ Pharm   │ │ Micro   │ │ Consult │ │ Social  │ │Nutrition│       │
│  │ Agent   │ │ Agent   │ │ Agent   │ │ Agent   │ │ Agent   │       │
│  └─────────┘ └─────────┘ └─────────┘ └─────────┘ └─────────┘       │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐                               │
│  │Schedule │ │Transport│ │   Bed   │   ┌─────────────────────┐     │
│  │ Agent   │ │ Agent   │ │  Agent  │   │ Intelligence Agent  │     │
│  └─────────┘ └─────────┘ └─────────┘   │ (NEWS2, ML, Scoring)│     │
│                                         └─────────────────────┘     │
└─────────────────────────────────┬───────────────────────────────────┘
                                  │
┌─────────────────────────────────▼───────────────────────────────────┐
│                      ADAPTER LAYER                                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │ FHIR R4/STU3 │  │  HL7 v2.x    │  │ Custom REST  │              │
│  │   Adapter    │  │   Adapter    │  │   Adapter    │              │
│  └──────────────┘  └──────────────┘  └──────────────┘              │
└─────────────────────────────────┬───────────────────────────────────┘
                                  │
┌─────────────────────────────────▼───────────────────────────────────┐
│                    HOSPITAL SYSTEMS                                  │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐   │
│  │ EMR  │ │ LIS  │ │ PACS │ │ PMS  │ │Pharm │ │ Bed  │ │ More │   │
│  └──────┘ └──────┘ └──────┘ └──────┘ └──────┘ └──────┘ └──────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

### 4.2 Docker Service Architecture

```yaml
services:
  # Exposed Services
  frontend:          # React 18 PWA via Nginx (80, 443)
  gateway-api:       # FastAPI entry point (8080)

  # Core Services (Internal)
  orchestrator:      # LangGraph brain
  alert-distributor: # Pager/SMS/Push service
  ml-inference:      # Prediction models

  # Clinical Agents (Internal)
  agent-vitals:      # PMS integration
  agent-labs:        # LIS integration
  agent-imaging:     # PACS integration
  agent-history:     # EMR integration
  agent-supply:      # Inventory integration
  agent-pharmacy:    # Pharmacy integration
  agent-micro:       # Microbiology integration
  agent-consult:     # Consult tracking
  agent-social:      # Social services
  agent-nutrition:   # Dietary orders
  agent-schedule:    # Scheduling
  agent-transport:   # Patient location
  agent-bed:         # Bed management
  agent-intelligence:# Clinical scoring

  # Data Stores (Internal)
  db-postgres:       # Primary store
  cache-redis:       # Caching, queues

networks:
  c3-internal:       # Private bridge
  c3-external:       # Exposed endpoints
```

### 4.3 Data Flow Example

**Query:** "Is the patient in 302 stable enough for discharge?"

```
1. INPUT
   User → Gateway API → Orchestrator

2. INTENT PARSING
   Orchestrator identifies needs:
   - Patient resolution (bed 302)
   - Stability assessment (vitals, NEWS2)
   - Discharge criteria (labs, conditions)

3. PARALLEL AGENT EXECUTION
   ┌─ VitalAgent → GET /Observation (vitals) → NEWS2 = 1
   │
   ├─ LabAgent → GET /Observation (labs) → WBC normal
   │
   └─ ChartMaster → GET /Condition → Post-Op Day 3

4. SYNTHESIS (RAG)
   Orchestrator combines data:
   "NEWS2 is 1 (low risk), labs are within normal limits,
    and patient is 3 days post-op with stable recovery.
    Patient meets standard discharge criteria."

5. OUTPUT
   Orchestrator → Gateway API → User
   (with source attribution)
```

---

## 5. Capability Specifications

### 5.1 Orchestrator

The Orchestrator is the central intelligence that parses queries, routes to agents, and synthesizes responses.

#### Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| ORC-001 | Parse natural language clinical queries and identify required data domains | Must |
| ORC-002 | Execute independent agent requests in parallel | Must |
| ORC-003 | Handle sequential dependencies between agents | Must |
| ORC-004 | Synthesize multi-agent data using RAG with source attribution | Must |
| ORC-005 | Maintain conversation context for follow-up queries | Must |
| ORC-006 | Support quick action templates with variable substitution | Should |
| ORC-007 | Stream responses token-by-token | Should |
| ORC-008 | Support voice-first input with wake word detection | Should |
| ORC-009 | Generate contextual query suggestions | Could |

#### Key Scenarios

**ORC-001: Multi-Domain Query Routing**
```
WHEN user asks "Is the patient in 302 stable enough for discharge?"
THEN Orchestrator identifies requirements for vitals, labs, and conditions
AND routes requests to VitalAgent, LabAgent, and ChartMaster in parallel
```

**ORC-004: RAG Synthesis**
```
WHEN multiple agents return data for a query
THEN Orchestrator combines data into a unified response
AND response is grounded in retrieved FHIR resources
AND includes source attribution for each data point
```

**ORC-006: Quick Action Templates**
```
WHEN user selects "Morning labs for my patients" template
THEN Orchestrator expands template with current context (user's ward, current time)
AND executes the query without additional input
```

**ORC-007: Streaming Responses**
```
WHEN Orchestrator generates a response
THEN tokens are sent to client as they are produced
AND client displays partial responses progressively
```

---

### 5.2 Clinical Data Agents

Specialized agents that interface with hospital systems to retrieve clinical data.

#### 5.2.1 VitalAgent (Patient Monitoring)

| ID | Requirement | Priority |
|----|-------------|----------|
| VIT-001 | Retrieve current vital signs via FHIR Observation | Must |
| VIT-002 | Retrieve ECG waveform data (10/12-lead) | Must |
| VIT-003 | Provide historical vital trends | Must |
| VIT-004 | Buffer high-frequency vitals in Redis | Should |

**Key Endpoints:**
- `GET /Observation?patient={id}&category=vital-signs&_lastn=5`
- `GET /Binary/{id}` (ECG waveforms)

**Scenario: Current Vitals**
```
WHEN VitalAgent receives request for patient vitals
THEN queries Observation resources with vital-signs category
AND returns HR, BP, SpO2, Temp, RR with timestamps
```

#### 5.2.2 LabAgent (Laboratory Information)

| ID | Requirement | Priority |
|----|-------------|----------|
| LAB-001 | Retrieve diagnostic reports from LIS | Must |
| LAB-002 | Perform delta calculations between results | Must |
| LAB-003 | Flag critical values outside reference ranges | Must |
| LAB-004 | Support LOINC code lookups | Should |

**Key Endpoints:**
- `GET /DiagnosticReport?patient={id}&category=LAB`
- `GET /Observation?patient={id}&code={LOINC}&_sort=-date`

**Scenario: Delta Calculation**
```
WHEN user asks "How is his potassium?"
THEN LabAgent fetches last two Observation resources
AND calculates percentage change
AND returns "Value changed from 3.8 to 4.2 (+10.5%)"
```

#### 5.2.3 VisionLink Agent (PACS/Radiology)

| ID | Requirement | Priority |
|----|-------------|----------|
| IMG-001 | Retrieve imaging study metadata | Must |
| IMG-002 | Generate WADO-RS viewer deep-links | Must |
| IMG-003 | Return study modality, date, body site | Must |

**Key Endpoints:**
- `GET /ImagingStudy?patient={id}`
- DICOMweb WADO-RS for viewer links

**Scenario: Viewer Link Generation**
```
WHEN VisionLink retrieves an imaging study
THEN extracts WADO-RS URI from ImagingStudy.endpoint
AND generates one-click viewing link for clinician
```

#### 5.2.4 ChartMaster Agent (EMR/History)

| ID | Requirement | Priority |
|----|-------------|----------|
| CHT-001 | Retrieve patient demographics | Must |
| CHT-002 | Retrieve allergies with severity | Must |
| CHT-003 | Retrieve active conditions | Must |
| CHT-004 | Retrieve surgical/procedure history | Must |
| CHT-005 | Retrieve encounter history | Should |

**Key Endpoints:**
- `GET /Patient/{id}`
- `GET /AllergyIntolerance?patient={id}`
- `GET /Condition?patient={id}&clinical-status=active`
- `GET /Procedure?patient={id}`

#### 5.2.5 SupplyOps Agent (Inventory/Blood Bank)

| ID | Requirement | Priority |
|----|-------------|----------|
| SUP-001 | Check blood product availability | Must |
| SUP-002 | Create supply order requests | Must |
| SUP-003 | Flag low stock levels | Should |

**Key Endpoints:**
- `GET /Medication?code={Blood_Group_Code}`
- `POST /SupplyRequest`

**Scenario: Blood Order**
```
WHEN clinician says "Order 2 units of O-negative"
THEN SupplyOps creates POST /SupplyRequest
AND returns confirmation with order ID and ETA
```

#### 5.2.6 PharmAgent (Pharmacy)

| ID | Requirement | Priority |
|----|-------------|----------|
| PHR-001 | Retrieve active medications | Must |
| PHR-002 | Check drug-drug interactions | Must |
| PHR-003 | Cross-reference allergies before orders | Must |
| PHR-004 | Track administration schedules | Should |
| PHR-005 | Classify interaction severity | Should |

**Key Resources:** `MedicationRequest`, `MedicationAdministration`, `AllergyIntolerance`

**Scenario: Drug Interaction Check**
```
WHEN PharmAgent verifies medication safety
THEN cross-references all active medications against interaction database
AND returns interactions with severity (minor/moderate/major/contraindicated)
```

#### 5.2.7 MicroAgent (Microbiology)

| ID | Requirement | Priority |
|----|-------------|----------|
| MIC-001 | Retrieve culture results with organisms | Must |
| MIC-002 | Retrieve sensitivity/resistance (S/I/R) | Must |
| MIC-003 | Track pending culture status | Should |
| MIC-004 | Provide antibiogram data | Should |

**Key Resources:** `DiagnosticReport` (category: microbiology)

#### 5.2.8 ConsultAgent (Consultations)

| ID | Requirement | Priority |
|----|-------------|----------|
| CON-001 | Retrieve pending consultations | Must |
| CON-002 | Link to consultation responses | Must |
| CON-003 | Track consultation urgency | Should |

**Key Resources:** `ServiceRequest`, `DiagnosticReport`

#### 5.2.9 SocialAgent (Social Services)

| ID | Requirement | Priority |
|----|-------------|----------|
| SOC-001 | Retrieve social work notes | Should |
| SOC-002 | Identify discharge barriers | Should |
| SOC-003 | Retrieve insurance coverage status | Could |

**Key Resources:** `Coverage`, clinical notes

#### 5.2.10 NutritionAgent (Dietary)

| ID | Requirement | Priority |
|----|-------------|----------|
| NUT-001 | Retrieve current diet orders | Should |
| NUT-002 | Flag NPO status prominently | Should |
| NUT-003 | Track tube feeding schedules | Could |

**Key Resources:** `NutritionOrder`

#### 5.2.11 ScheduleAgent (Scheduling)

| ID | Requirement | Priority |
|----|-------------|----------|
| SCH-001 | Retrieve scheduled procedures | Should |
| SCH-002 | Retrieve upcoming appointments | Should |
| SCH-003 | Support discharge planning timeline | Could |

**Key Resources:** `Appointment`

#### 5.2.12 TransportAgent (Patient Location)

| ID | Requirement | Priority |
|----|-------------|----------|
| TRN-001 | Track current patient location | Could |
| TRN-002 | Provide transport status and ETA | Could |
| TRN-003 | Alert on arrival at critical locations | Could |

#### 5.2.13 BedAgent (Bed Management)

| ID | Requirement | Priority |
|----|-------------|----------|
| BED-001 | Query bed availability by unit | Could |
| BED-002 | Identify beds with specific attributes | Could |
| BED-003 | Initiate transfer requests | Could |

---

### 5.3 Clinical Intelligence

The IntelligenceAgent provides clinical scoring, ML predictions, and automated intelligence.

#### 5.3.1 Clinical Scoring

| ID | Requirement | Priority |
|----|-------------|----------|
| INT-001 | Calculate NEWS2 score from vitals | Must |
| INT-002 | Support SpO2 Scale 1 and Scale 2 | Must |
| INT-003 | Handle partial scores for missing vitals | Must |
| INT-004 | Calculate qSOFA for sepsis screening | Should |
| INT-005 | Calculate full SOFA score when data available | Should |
| INT-006 | Calculate Morse Fall Scale | Should |
| INT-007 | Calculate VTE risk (Padua/Caprini) | Should |

**NEWS2 Scoring:**
```
Parameters (0-3 points each):
- Respiration Rate
- SpO2 (Scale 1 or Scale 2)
- Systolic Blood Pressure
- Pulse Rate
- Consciousness (AVPU)
- Temperature

Total: 0-20 (0-4: Low, 5-6: Medium, 7+: High risk)
```

**qSOFA Scoring:**
```
Criteria (1 point each):
- Respiratory rate ≥ 22/min
- Altered mentation (GCS < 15)
- Systolic BP ≤ 100 mmHg

Score ≥ 2: Sepsis screening alert
```

#### 5.3.2 Deterioration Detection

| ID | Requirement | Priority |
|----|-------------|----------|
| INT-010 | Recalculate NEWS2 every 15 minutes | Must |
| INT-011 | Generate alerts based on NEWS2 thresholds | Must |
| INT-012 | Compute Clinical Deterioration Index (CDI) | Should |
| INT-013 | Detect trending deterioration (2+ point increase) | Should |

**Alert Thresholds:**
| NEWS2 Score | Risk Level | Response |
|-------------|------------|----------|
| 0-4 | Low | Routine monitoring |
| 5-6 or single 3 | Medium | Urgent assessment within 1 hour |
| 7+ | High | Immediate clinical review |

#### 5.3.3 ML-Based Predictions

| ID | Requirement | Priority |
|----|-------------|----------|
| INT-020 | Predict ICU transfer/Code Blue 4-8 hours ahead | Should |
| INT-021 | Provide prediction confidence scores | Should |
| INT-022 | Identify top contributing factors (explainability) | Should |
| INT-023 | Detect vital sign anomalies outside threshold alerts | Should |
| INT-024 | Predict 30-day readmission risk | Could |
| INT-025 | Fall back to NEWS2 when ML data insufficient | Must |

**Scenario: ML Deterioration Prediction**
```
WHEN sufficient patient data is available (vitals, labs, history)
THEN ML model predicts ICU transfer probability
AND provides 4-8 hour prediction window
AND includes confidence score and top contributing factors
```

#### 5.3.4 Patient Prioritization

| ID | Requirement | Priority |
|----|-------------|----------|
| INT-030 | Rank patients by NEWS2/CDI for rounds | Must |
| INT-031 | Support ward-level prioritization | Must |
| INT-032 | Include pending critical labs in prioritization | Should |
| INT-033 | Generate doctor round plans | Should |

**Scenario: Ward Prioritization**
```
WHEN user asks "Show patients in Ward 5B by deteriorating status"
THEN retrieves all patients in ward
AND calculates NEWS2 for each
AND returns sorted list (highest risk first)
```

#### 5.3.5 Automated Summaries

| ID | Requirement | Priority |
|----|-------------|----------|
| INT-040 | Generate shift handoff summaries (SBAR format) | Should |
| INT-041 | Create natural language trend narratives | Should |
| INT-042 | Detect care gaps (overdue screenings, vaccinations) | Could |

#### 5.3.6 Safety Scoring

| ID | Requirement | Priority |
|----|-------------|----------|
| INT-050 | Classify drug interaction severity | Should |
| INT-051 | Detect contraindications (contrast + low eGFR) | Should |
| INT-052 | Flag prophylaxis gaps (VTE) | Should |

---

### 5.4 Security & Authentication

#### 5.4.1 Authentication

| ID | Requirement | Priority |
|----|-------------|----------|
| SEC-001 | Implement SMART on FHIR OAuth2 | Must |
| SEC-002 | Integrate with hospital SSO/Active Directory | Must |
| SEC-003 | Validate and refresh access tokens | Must |
| SEC-004 | Support SMART App Launch from EHR | Should |

**Scenario: SSO Login**
```
WHEN clinician accesses the system
THEN redirected to hospital SSO
AND upon success, receive OAuth2 access token with SMART scopes
```

#### 5.4.2 Authorization

| ID | Requirement | Priority |
|----|-------------|----------|
| SEC-010 | Enforce Role-Based Access Control (RBAC) | Must |
| SEC-011 | Restrict agent scopes to minimum necessary | Must |
| SEC-012 | Support ward-based access restrictions | Should |
| SEC-013 | Implement break-the-glass with enhanced logging | Could |

**Agent Scope Examples:**
| Agent | Scopes |
|-------|--------|
| VitalAgent | `patient/Observation.read` |
| SupplyOps | `patient/Observation.read`, `user/SupplyRequest.write` |
| ChartMaster | `patient/Patient.read`, `patient/Condition.read`, `patient/AllergyIntolerance.read` |

#### 5.4.3 Audit Logging

| ID | Requirement | Priority |
|----|-------------|----------|
| SEC-020 | Log all clinical data queries | Must |
| SEC-021 | Log all agent FHIR API calls | Must |
| SEC-022 | Log supply orders with full context | Must |
| SEC-023 | Store logs immutably for 6+ years (HIPAA) | Must |
| SEC-024 | Support GDPR data access reporting | Should |

**Audit Log Entry:**
```json
{
  "timestamp": "2026-01-14T10:30:00Z",
  "user_id": "dr.smith",
  "patient_id": "Patient/12345",
  "action": "query",
  "query_type": "status_retrieval",
  "agents_invoked": ["VitalAgent", "LabAgent"],
  "data_accessed": ["Observation", "DiagnosticReport"],
  "source_ip": "10.0.1.50"
}
```

#### 5.4.4 Compliance

| ID | Requirement | Priority |
|----|-------------|----------|
| SEC-030 | Encrypt data in transit (TLS 1.2+) | Must |
| SEC-031 | Encrypt data at rest (AES-256) | Must |
| SEC-032 | Enforce minimum necessary data access | Must |
| SEC-033 | Ground all LLM responses in retrieved data (RAG) | Must |
| SEC-034 | Prohibit AI-generated diagnostic recommendations | Must |
| SEC-035 | Include source attribution in all responses | Must |

**Scenario: RAG Enforcement**
```
WHEN Orchestrator generates a clinical response
THEN all clinical facts are sourced from retrieved FHIR resources
AND response includes citations
AND no AI-originated medical advice is generated
```

---

### 5.5 Infrastructure

#### 5.5.1 Containerization

| ID | Requirement | Priority |
|----|-------------|----------|
| INF-001 | Deploy as Docker Compose microservices | Must |
| INF-002 | Isolate services with resource limits | Must |
| INF-003 | Support independent agent scaling | Should |
| INF-004 | Implement network segmentation (internal/external) | Must |

#### 5.5.2 Data Stores

| ID | Requirement | Priority |
|----|-------------|----------|
| INF-010 | Use PostgreSQL with JSONB for FHIR storage | Must |
| INF-011 | Use Redis for vitals buffering and queues | Must |
| INF-012 | Implement cache TTL (5min vitals, 1hr labs) | Should |

#### 5.5.3 Real-Time Communication

| ID | Requirement | Priority |
|----|-------------|----------|
| INF-020 | Use WebSockets for alert delivery (<1s latency) | Must |
| INF-021 | Support response streaming | Should |
| INF-022 | Implement connection recovery | Should |

#### 5.5.4 Health Monitoring

| ID | Requirement | Priority |
|----|-------------|----------|
| INF-030 | Provide health check endpoints | Must |
| INF-031 | Implement liveness and readiness probes | Must |
| INF-032 | Verify dependencies on startup | Should |

#### 5.5.5 Deployment

| ID | Requirement | Priority |
|----|-------------|----------|
| INF-040 | Support on-premise deployment | Must |
| INF-041 | Support hybrid cloud deployment | Should |
| INF-042 | Use environment variables for configuration | Must |
| INF-043 | Never hardcode secrets in images | Must |

---

### 5.6 Integrations

#### 5.6.1 Multi-Protocol Adapter Framework

| ID | Requirement | Priority |
|----|-------------|----------|
| ADT-001 | Support FHIR R4 as primary protocol | Must |
| ADT-002 | Support FHIR STU3 with R4 translation | Should |
| ADT-003 | Support HL7 v2.x messaging | Should |
| ADT-004 | Support custom REST APIs | Should |
| ADT-005 | Implement protocol auto-detection | Could |
| ADT-006 | Implement fallback chain (FHIR R4 → STU3 → v2 → custom) | Could |

**HL7 v2 to FHIR Mapping:**
| HL7 v2 Segment | FHIR Resource |
|----------------|---------------|
| PID | Patient |
| OBX | Observation |
| OBR | DiagnosticReport |
| RXA | MedicationAdministration |

**Adapter Configuration Schema:**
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
    timeout: 30000
    retry_count: 3
    circuit_breaker:
      failure_threshold: 5
      reset_timeout: 60000
```

#### 5.6.2 EHR Embedded Launch

| ID | Requirement | Priority |
|----|-------------|----------|
| ADT-010 | Support SMART App Launch from Epic/Cerner | Should |
| ADT-011 | Exchange authorization codes for tokens | Should |
| ADT-012 | Extract patient/encounter context from launch | Should |
| ADT-013 | Support standalone launch | Should |
| ADT-014 | Support write-back to EHR (if scopes permit) | Could |

#### 5.6.3 Agent Interface Contract

All agents implement a standardized interface:

```python
class AgentInterface:
    async def query(self, request: AgentRequest) -> AgentResponse
    async def health_check(self) -> HealthStatus
    def get_capabilities(self) -> List[Capability]
    def get_required_scopes(self) -> List[str]
```

**Request/Response Format:**
```json
// Request
{
  "request_id": "uuid",
  "patient_id": "fhir_patient_id",
  "query_type": "current_vitals|lab_history|...",
  "parameters": {},
  "context": {"user_id": "...", "ward": "..."}
}

// Response
{
  "request_id": "uuid",
  "status": "success|error",
  "data": {...},
  "sources": [{"resource": "...", "timestamp": "..."}],
  "errors": []
}
```

**Standardized Error Codes:**
| Code | Meaning | Retry |
|------|---------|-------|
| `source_unavailable` | FHIR endpoint unreachable | Yes (backoff) |
| `authorization_failed` | Insufficient permissions | No |
| `patient_not_found` | Invalid patient ID | No |
| `rate_limited` | Throttling in effect | Yes (backoff) |
| `internal_error` | Agent processing failure | Maybe |

---

### 5.7 Analytics

#### 5.7.1 Clinical Outcomes Dashboard

| ID | Requirement | Priority |
|----|-------------|----------|
| ANA-001 | Track Code Blue rates and trends | Should |
| ANA-002 | Correlate events with NEWS2/ML predictions | Should |
| ANA-003 | Display prediction accuracy metrics | Should |
| ANA-004 | Track time-to-intervention | Should |

#### 5.7.2 Usage Analytics

| ID | Requirement | Priority |
|----|-------------|----------|
| ANA-010 | Track query patterns and types | Should |
| ANA-011 | Measure user engagement by role | Should |
| ANA-012 | Track feature adoption rates | Should |

#### 5.7.3 Population Health Views

| ID | Requirement | Priority |
|----|-------------|----------|
| ANA-020 | Aggregate metrics by ward/unit | Should |
| ANA-021 | Provide hospital-wide views | Should |
| ANA-022 | Support drill-down to patients | Should |

#### 5.7.4 Bias Monitoring

| ID | Requirement | Priority |
|----|-------------|----------|
| ANA-030 | Stratify model performance by demographics | Should |
| ANA-031 | Alert on significant accuracy disparities | Should |
| ANA-032 | Document remediation actions | Should |

---

### 5.8 Frontend

#### 5.8.1 Chat Interface

| ID | Requirement | Priority |
|----|-------------|----------|
| FRN-001 | Provide conversational chat UI | Must |
| FRN-002 | Display streaming responses progressively | Should |
| FRN-003 | Show loading indicators for pending data | Should |
| FRN-004 | Support query cancellation | Should |

#### 5.8.2 Mobile-First Design

| ID | Requirement | Priority |
|----|-------------|----------|
| FRN-010 | Responsive layout for all screen sizes | Should |
| FRN-011 | Touch-optimized interactions | Should |
| FRN-012 | Implement as Progressive Web App | Should |
| FRN-013 | Support home screen installation | Should |

#### 5.8.3 Offline Support

| ID | Requirement | Priority |
|----|-------------|----------|
| FRN-020 | Cache patient data via Service Workers | Should |
| FRN-021 | Queue queries made offline | Should |
| FRN-022 | Display sync status and data freshness | Should |
| FRN-023 | Support push notifications | Should |

#### 5.8.4 Voice Interface

| ID | Requirement | Priority |
|----|-------------|----------|
| FRN-030 | Support Speech-to-Text input | Should |
| FRN-031 | Support Text-to-Speech output | Could |
| FRN-032 | Implement wake word activation | Could |
| FRN-033 | Support voice navigation commands | Could |

#### 5.8.5 Quick Actions

| ID | Requirement | Priority |
|----|-------------|----------|
| FRN-040 | Display quick action panel | Should |
| FRN-041 | Support one-tap execution | Should |
| FRN-042 | Allow custom template creation | Could |
| FRN-043 | Show contextual suggestions | Could |

#### 5.8.6 Alert Management

| ID | Requirement | Priority |
|----|-------------|----------|
| FRN-050 | Display alert notifications prominently | Must |
| FRN-051 | Support one-tap acknowledgment | Must |
| FRN-052 | Provide alert history view | Should |
| FRN-053 | Allow alert filtering and search | Should |

#### 5.8.7 Clinical Data Display

| ID | Requirement | Priority |
|----|-------------|----------|
| FRN-060 | Vital signs display with trends | Must |
| FRN-061 | Lab results table with delta highlighting | Must |
| FRN-062 | Imaging study list with viewer links | Must |
| FRN-063 | Patient summary card | Must |
| FRN-064 | NEWS2 score badge with color coding | Must |

---

## 6. Technical Design

### 6.1 Design Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Agent Pattern | LangGraph Supervisor | Handles parallel execution and complex routing |
| Data Format | FHIR R4 | Healthcare standard, vendor agnostic |
| Authentication | SMART on FHIR | Healthcare-specific OAuth2 with scopes |
| Deployment | Docker Compose | Portable, hospital IT friendly |
| Database | PostgreSQL JSONB | Native JSON queries for FHIR |
| Cache | Redis | High-frequency vitals, pub/sub |
| Streaming | WebSocket | Sub-second latency for alerts |

### 6.2 Technology Stack

| Layer | Technology | Version |
|-------|------------|---------|
| Frontend | React | 18.x |
| State Management | TanStack Query | 5.x |
| Backend | FastAPI | 0.100+ |
| Agent Framework | LangGraph | 0.1+ |
| ML Inference | scikit-learn / ONNX | Latest |
| Database | PostgreSQL | 15+ |
| Cache | Redis | 7+ |
| Container | Docker | 24+ |
| Orchestration | Docker Compose | 2.x |

### 6.3 API Specifications

**Agent FHIR Endpoints:**

| Agent | Primary Endpoints |
|-------|-------------------|
| VitalAgent | `GET /Observation?category=vital-signs` |
| LabAgent | `GET /DiagnosticReport?category=LAB`, `GET /Observation?code={LOINC}` |
| VisionLink | `GET /ImagingStudy`, DICOMweb WADO-RS |
| ChartMaster | `GET /Patient`, `/AllergyIntolerance`, `/Condition`, `/Procedure` |
| SupplyOps | `GET /Medication`, `POST /SupplyRequest` |
| PharmAgent | `GET /MedicationRequest`, `/MedicationAdministration` |
| MicroAgent | `GET /DiagnosticReport?category=microbiology` |

### 6.4 Security Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Hospital SSO / AD                         │
└──────────────────────────┬──────────────────────────────────┘
                           │ OAuth2 / OIDC
┌──────────────────────────▼──────────────────────────────────┐
│                    SMART on FHIR                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │ Token Mgmt  │  │ Scope Check │  │ Patient Ctx │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                    Gateway API                               │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │Token Verify │  │Rate Limiting│  │ RBAC Check  │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                    Audit Logger                              │
│  All requests logged with: user, patient, action, timestamp │
└─────────────────────────────────────────────────────────────┘
```

---

## 7. Success Metrics

### 7.1 Clinical Outcomes

| Metric | Target | Measurement |
|--------|--------|-------------|
| Code Blue Reduction | 20% | Compare pre/post implementation |
| Earlier Deterioration Detection | 4-8 hours | ML prediction vs. actual event |
| Adverse Drug Event Reduction | 30% | Interaction alerts → prevented events |
| NEWS2-ICU Correlation | >80% | Score accuracy vs. actual transfers |

### 7.2 Operational Efficiency

| Metric | Target | Measurement |
|--------|--------|-------------|
| Query Input Time | 60% reduction | Template vs. manual query timing |
| Data Retrieval Time | 5 min/shift saved | User surveys |
| Alert Response Time | <1 minute | Alert generation to acknowledgment |
| Mobile Adoption | 50%+ sessions | Analytics tracking |

### 7.3 System Performance

| Metric | Target | Measurement |
|--------|--------|-------------|
| Query Response Time | <3 seconds (p95) | Latency monitoring |
| Alert Delivery Latency | <1 second | WebSocket timing |
| System Uptime | 99.9% | Health monitoring |
| Offline Functionality | 100% cached patients | PWA testing |

---

## 8. Implementation Roadmap

### Phase 1: Foundation (MVP)
- Docker infrastructure and CI/CD
- Gateway API with authentication stub
- Core agents: ChartMaster, LabAgent, VitalAgent
- NEWS2 scoring and basic alerting
- Basic chat interface

### Phase 2: Clinical Intelligence
- VisionLink (PACS) integration
- SupplyOps (Inventory) integration
- Full NEWS2 alerting with WebSocket delivery
- Patient prioritization and round planning
- Response streaming

### Phase 3: Safety & Workflow
- PharmAgent with drug interaction checking
- MicroAgent for microbiology
- qSOFA/SOFA scoring
- Quick action templates
- Mobile-responsive UI

### Phase 4: Advanced Features
- ML deterioration prediction
- Anomaly detection
- Voice interface
- PWA with offline support
- Pager/SMS alert distribution

### Phase 5: Extended Integration
- Multi-protocol adapter framework
- Additional agents (Consult, Social, Nutrition, etc.)
- SMART App Launch for EHR embedding
- Analytics dashboards
- Bias monitoring

### Phase 6: Production Hardening
- Full SMART on FHIR authentication
- HIPAA-compliant audit logging
- Performance optimization
- Security penetration testing
- Documentation and training

---

## 9. Open Questions

| # | Question | Impact | Owner |
|---|----------|--------|-------|
| 1 | Voice interface priority: Include in MVP or defer? | Scope | Product |
| 2 | Pilot hospital: Epic or Cerner environment? | Integration | Business |
| 3 | Alert escalation: Integrate with hospital paging? | Architecture | IT |
| 4 | Offline mode: Required for network outages? | Architecture | IT |
| 5 | Multi-language: Support non-English in v1? | Scope | Product |
| 6 | ML training data: Access to historical outcomes? | ML Features | Clinical |
| 7 | Write-back: Allow orders from Copilot? | Safety/Legal | Compliance |

---

## 10. Appendices

### Appendix A: Glossary

| Term | Definition |
|------|------------|
| FHIR | Fast Healthcare Interoperability Resources - HL7 standard for healthcare data exchange |
| NEWS2 | National Early Warning Score 2 - standardized vital sign scoring system |
| qSOFA | Quick Sequential Organ Failure Assessment - sepsis screening tool |
| SMART | Substitutable Medical Applications, Reusable Technologies - app launch framework |
| RAG | Retrieval Augmented Generation - grounding LLM responses in retrieved data |
| CDI | Clinical Deterioration Index - composite risk score |
| WADO-RS | Web Access to DICOM Objects by RESTful Services |
| MLLP | Minimal Lower Layer Protocol - HL7 v2 transport |

### Appendix B: FHIR Resource Reference

| Resource | Usage |
|----------|-------|
| Patient | Demographics, identifiers |
| Observation | Vitals, lab results |
| DiagnosticReport | Lab reports, imaging reports |
| Condition | Diagnoses |
| Procedure | Surgical history |
| AllergyIntolerance | Allergies |
| MedicationRequest | Active medications |
| ImagingStudy | Radiology studies |
| Encounter | Admissions |
| ServiceRequest | Consultations |
| SupplyRequest | Supply orders |
| NutritionOrder | Diet orders |
| Appointment | Scheduled procedures |
| Coverage | Insurance |

### Appendix C: NEWS2 Scoring Table

| Parameter | 3 | 2 | 1 | 0 | 1 | 2 | 3 |
|-----------|---|---|---|---|---|---|---|
| Resp Rate | ≤8 | | 9-11 | 12-20 | | 21-24 | ≥25 |
| SpO2 Scale 1 | ≤91 | 92-93 | 94-95 | ≥96 | | | |
| SpO2 Scale 2 | ≤83 | 84-85 | 86-87 | 88-92 | 93-94 | 95-96 | ≥97 |
| Air/O2 | | O2 | | Air | | | |
| Systolic BP | ≤90 | 91-100 | 101-110 | 111-219 | | | ≥220 |
| Pulse | ≤40 | | 41-50 | 51-90 | 91-110 | 111-130 | ≥131 |
| Consciousness | | | | A | | | V/P/U |
| Temperature | ≤35.0 | | 35.1-36.0 | 36.1-38.0 | 38.1-39.0 | ≥39.1 | |

### Appendix D: Related Documents

| Document | Location |
|----------|----------|
| Orchestrator Spec | `openspec/specs/orchestrator/spec.md` |
| Clinical Agents Spec | `openspec/specs/clinical-agents/spec.md` |
| Clinical Intelligence Spec | `openspec/specs/clinical-intelligence/spec.md` |
| Security Spec | `openspec/specs/security-auth/spec.md` |
| Infrastructure Spec | `openspec/specs/infrastructure/spec.md` |
| Integrations Spec | `openspec/specs/integrations/spec.md` |
| Analytics Spec | `openspec/specs/analytics/spec.md` |
| Frontend Spec | `openspec/specs/frontend/spec.md` |

---

## Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | Jan 2026 | AI Assistant | Initial consolidated specification |

---

**End of Specification**
