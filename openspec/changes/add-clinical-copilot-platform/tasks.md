# Implementation Tasks: Project C3 Clinical Copilot Platform

## Phase 1: Infrastructure Foundation

### 1.1 Docker Environment Setup
- [ ] 1.1.1 Create base `docker-compose.yml` with service definitions
- [ ] 1.1.2 Configure internal bridge network (`aegis-internal`)
- [ ] 1.1.3 Configure external network for exposed services
- [ ] 1.1.4 Set up PostgreSQL container with volume persistence
- [ ] 1.1.5 Set up Redis container for caching and queuing
- [ ] 1.1.6 Create `.env.example` template for configuration
- [ ] 1.1.7 Add health check configurations for all services

### 1.2 Database Schema
- [ ] 1.2.1 Design audit log table schema
- [ ] 1.2.2 Design user preferences table schema
- [ ] 1.2.3 Design FHIR resource cache table with JSONB columns
- [ ] 1.2.4 Create database migration scripts
- [ ] 1.2.5 Add seed data for development/testing

### 1.3 Gateway API Service
- [ ] 1.3.1 Initialize FastAPI project structure
- [ ] 1.3.2 Implement authentication middleware stub
- [ ] 1.3.3 Add CORS configuration
- [ ] 1.3.4 Implement rate limiting middleware
- [ ] 1.3.5 Create health check endpoints (`/health/live`, `/health/ready`)
- [ ] 1.3.6 Set up request routing to Orchestrator
- [ ] 1.3.7 Configure Dockerfile for gateway-api service

## Phase 2: Agent Development

### 2.1 FHIR Client Library
- [ ] 2.1.1 Create base FHIR client with async HTTP support
- [ ] 2.1.2 Implement SMART on FHIR token management
- [ ] 2.1.3 Add retry logic with exponential backoff
- [ ] 2.1.4 Implement circuit breaker pattern
- [ ] 2.1.5 Add request/response logging for audit
- [ ] 2.1.6 Create FHIR resource parsers (Patient, Observation, etc.)
- [ ] 2.1.7 Write unit tests for FHIR client

### 2.2 ChartMaster Agent (EMR)
- [ ] 2.2.1 Initialize ChartMaster FastAPI service
- [ ] 2.2.2 Implement `/agent/history/patient/{id}` - demographics
- [ ] 2.2.3 Implement `/agent/history/allergies/{patient_id}` - allergies
- [ ] 2.2.4 Implement `/agent/history/conditions/{patient_id}` - active conditions
- [ ] 2.2.5 Implement `/agent/history/procedures/{patient_id}` - surgical history
- [ ] 2.2.6 Implement `/agent/history/encounters/{patient_id}` - admissions
- [ ] 2.2.7 Add error handling for FHIR failures
- [ ] 2.2.8 Configure Dockerfile for agent-history service
- [ ] 2.2.9 Write integration tests with mock FHIR server

### 2.3 LabAgent (LIS)
- [ ] 2.3.1 Initialize LabAgent FastAPI service
- [ ] 2.3.2 Implement `/agent/labs/reports/{patient_id}` - diagnostic reports
- [ ] 2.3.3 Implement `/agent/labs/test/{patient_id}` - specific test history
- [ ] 2.3.4 Implement `/agent/labs/compare` - delta calculation logic
- [ ] 2.3.5 Add critical value flagging based on reference ranges
- [ ] 2.3.6 Implement LOINC code lookup utilities
- [ ] 2.3.7 Configure Dockerfile for agent-labs service
- [ ] 2.3.8 Write integration tests with mock LIS data

### 2.4 VitalAgent (PMS)
- [ ] 2.4.1 Initialize VitalAgent FastAPI service
- [ ] 2.4.2 Implement `/agent/vitals/current/{patient_id}` - latest vitals
- [ ] 2.4.3 Implement `/agent/vitals/history/{patient_id}` - vital trends
- [ ] 2.4.4 Implement `/agent/vitals/ecg/{patient_id}` - ECG waveform retrieval
- [ ] 2.4.5 Add Redis buffering for high-frequency vitals
- [ ] 2.4.6 Implement vital sign parsing (HR, BP, SpO2, Temp, RR)
- [ ] 2.4.7 Configure Dockerfile for agent-vitals service
- [ ] 2.4.8 Write integration tests with mock PMS data

### 2.5 VisionLink Agent (PACS)
- [ ] 2.5.1 Initialize VisionLink FastAPI service
- [ ] 2.5.2 Implement `/agent/imaging/studies/{patient_id}` - study list
- [ ] 2.5.3 Implement `/agent/imaging/study/{study_id}` - study metadata
- [ ] 2.5.4 Implement DICOMweb WADO-RS URL generation
- [ ] 2.5.5 Add viewer deep-link construction
- [ ] 2.5.6 Configure Dockerfile for agent-imaging service
- [ ] 2.5.7 Write integration tests with mock PACS data

### 2.6 SupplyOps Agent (Inventory)
- [ ] 2.6.1 Initialize SupplyOps FastAPI service
- [ ] 2.6.2 Implement `/agent/supply/blood/availability` - stock check
- [ ] 2.6.3 Implement `/agent/supply/order` - supply request creation
- [ ] 2.6.4 Add low stock threshold alerting
- [ ] 2.6.5 Configure Dockerfile for agent-supply service
- [ ] 2.6.6 Write integration tests with mock inventory data

## Phase 3: Intelligence Layer

### 3.1 IntelligenceAgent (NEWS2)
- [ ] 3.1.1 Initialize IntelligenceAgent service
- [ ] 3.1.2 Implement NEWS2 scoring algorithm
- [ ] 3.1.3 Implement SpO2 Scale 1 vs Scale 2 logic
- [ ] 3.1.4 Add partial score handling for missing vitals
- [ ] 3.1.5 Implement CDI (Clinical Deterioration Index) calculation
- [ ] 3.1.6 Add trend analysis for deterioration detection
- [ ] 3.1.7 Configure 15-minute recalculation scheduling
- [ ] 3.1.8 Write unit tests for NEWS2 calculation accuracy

### 3.2 Alerting System
- [ ] 3.2.1 Define alert severity levels (Low/Medium/High)
- [ ] 3.2.2 Implement alert generation based on NEWS2 thresholds
- [ ] 3.2.3 Create WebSocket alert broadcasting mechanism
- [ ] 3.2.4 Add alert persistence for audit trail
- [ ] 3.2.5 Implement alert acknowledgment tracking

### 3.3 Patient Prioritization
- [ ] 3.3.1 Implement ward-level patient ranking
- [ ] 3.3.2 Add multi-factor priority weighting (NEWS2, pending labs, last review)
- [ ] 3.3.3 Create round plan generation endpoint
- [ ] 3.3.4 Write tests for prioritization accuracy

## Phase 4: Orchestrator Development

### 4.1 Core Orchestrator
- [ ] 4.1.1 Initialize Orchestrator service with LangGraph/CrewAI
- [ ] 4.1.2 Implement intent parsing for clinical queries
- [ ] 4.1.3 Create agent routing logic
- [ ] 4.1.4 Implement parallel agent execution
- [ ] 4.1.5 Add sequential dependency handling
- [ ] 4.1.6 Implement response synthesis with RAG grounding
- [ ] 4.1.7 Add source attribution to responses
- [ ] 4.1.8 Configure Dockerfile for orchestrator service

### 4.2 Query Handlers
- [ ] 4.2.1 Implement status retrieval query handler
- [ ] 4.2.2 Implement comparative analysis query handler
- [ ] 4.2.3 Implement visual retrieval query handler
- [ ] 4.2.4 Implement round plan query handler
- [ ] 4.2.5 Add patient identifier resolution

### 4.3 Context Management
- [ ] 4.3.1 Implement conversation context storage
- [ ] 4.3.2 Add follow-up query handling
- [ ] 4.3.3 Implement context switching on patient change
- [ ] 4.3.4 Add session timeout handling

## Phase 5: Frontend Development

### 5.1 React Application Setup
- [ ] 5.1.1 Initialize React 18 project with Concurrent Mode
- [ ] 5.1.2 Set up TanStack Query for server state management
- [ ] 5.1.3 Configure WebSocket client for real-time updates
- [ ] 5.1.4 Set up authentication flow with OAuth2
- [ ] 5.1.5 Create Nginx Dockerfile for frontend serving

### 5.2 Chat Interface
- [ ] 5.2.1 Design and implement chat message components
- [ ] 5.2.2 Add message input with send functionality
- [ ] 5.2.3 Implement response streaming display
- [ ] 5.2.4 Add loading states and error handling
- [ ] 5.2.5 Implement conversation history display

### 5.3 Clinical Data Display
- [ ] 5.3.1 Create vital signs display component
- [ ] 5.3.2 Create lab results table component with delta highlighting
- [ ] 5.3.3 Create imaging study list with viewer links
- [ ] 5.3.4 Create patient summary card component
- [ ] 5.3.5 Create NEWS2 score badge component

### 5.4 Alert System UI
- [ ] 5.4.1 Implement alert notification component
- [ ] 5.4.2 Add alert badge/indicator in navigation
- [ ] 5.4.3 Create alert history panel
- [ ] 5.4.4 Implement alert acknowledgment UI

### 5.5 Voice Interface (Optional MVP)
- [ ] 5.5.1 Integrate Speech-to-Text (STT) API
- [ ] 5.5.2 Integrate Text-to-Speech (TTS) API
- [ ] 5.5.3 Add voice input toggle button
- [ ] 5.5.4 Implement hands-free response playback

## Phase 6: Security Implementation

### 6.1 Authentication
- [ ] 6.1.1 Implement SMART on FHIR OAuth2 flow
- [ ] 6.1.2 Integrate with hospital SSO/Active Directory
- [ ] 6.1.3 Add token validation middleware
- [ ] 6.1.4 Implement token refresh mechanism
- [ ] 6.1.5 Add session management

### 6.2 Authorization
- [ ] 6.2.1 Implement RBAC role definitions
- [ ] 6.2.2 Add scope enforcement per agent
- [ ] 6.2.3 Implement ward-based access restrictions
- [ ] 6.2.4 Add permission checking middleware

### 6.3 Audit Logging
- [ ] 6.3.1 Implement query audit logging
- [ ] 6.3.2 Add agent action logging
- [ ] 6.3.3 Implement supply order logging
- [ ] 6.3.4 Create audit log query API for compliance
- [ ] 6.3.5 Add log retention policy enforcement

### 6.4 Compliance
- [ ] 6.4.1 Enable TLS for all service communication
- [ ] 6.4.2 Configure encrypted volume storage
- [ ] 6.4.3 Implement minimum necessary data access
- [ ] 6.4.4 Add GDPR data access reporting
- [ ] 6.4.5 Document compliance controls

## Phase 7: Testing and Quality

### 7.1 Unit Testing
- [ ] 7.1.1 Write unit tests for NEWS2 calculation
- [ ] 7.1.2 Write unit tests for delta calculation
- [ ] 7.1.3 Write unit tests for intent parsing
- [ ] 7.1.4 Achieve >80% code coverage

### 7.2 Integration Testing
- [ ] 7.2.1 Create mock FHIR server for testing
- [ ] 7.2.2 Write integration tests for each agent
- [ ] 7.2.3 Test Orchestrator end-to-end flows
- [ ] 7.2.4 Test WebSocket alert delivery

### 7.3 Performance Testing
- [ ] 7.3.1 Load test Gateway API endpoints
- [ ] 7.3.2 Stress test vital sign ingestion
- [ ] 7.3.3 Benchmark response latency targets
- [ ] 7.3.4 Document performance baselines

### 7.4 Security Testing
- [ ] 7.4.1 Conduct authentication bypass testing
- [ ] 7.4.2 Test scope enforcement edge cases
- [ ] 7.4.3 Perform penetration testing
- [ ] 7.4.4 Audit dependency vulnerabilities

## Phase 8: Documentation and Deployment

### 8.1 Documentation
- [ ] 8.1.1 Write API documentation (OpenAPI specs)
- [ ] 8.1.2 Create deployment guide
- [ ] 8.1.3 Write operator runbook
- [ ] 8.1.4 Create user guide for clinicians

### 8.2 Deployment Preparation
- [ ] 8.2.1 Create production docker-compose.yml
- [ ] 8.2.2 Set up CI/CD pipeline
- [ ] 8.2.3 Create rollback procedures
- [ ] 8.2.4 Configure monitoring and alerting
- [ ] 8.2.5 Prepare pilot deployment environment
