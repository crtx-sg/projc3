# Change: Add Project C3 - Coherentix Clinical Copilot Platform

## Why

Clinical environments suffer from fragmented data silos. A patient's journey is split across EMR/HIS (demographics, history), PACS (radiology images), LIS (lab results), PMS (vitals, ECG), and Inventory systems. Physicians waste significant time navigating multiple systems, manually trending data, and calculating risk scores, leading to "click fatigue" and delayed interventions for deteriorating patients.

Project C3 (Coherentix Clinical Copilot) provides an Agentic AI-enabled, unified intelligent layer that allows clinicians to interact with a patient's entire clinical ecosystem via a single natural language interface.

## What Changes

### New Capabilities
- **Multi-Agent Orchestration System**: Supervisor agent (Orchestrator) with specialized domain agents for clinical data retrieval and synthesis
- **VitalAgent**: Real-time vital signs and ECG waveform retrieval from Patient Monitoring Systems
- **LabAgent**: Longitudinal trend analysis and critical delta highlighting from LIS
- **VisionLink Agent**: PACS integration with DICOMweb for radiology image metadata and viewer links
- **ChartMaster Agent**: EMR integration for allergies, conditions, procedures, and patient history
- **SupplyOps Agent**: Inventory and Blood Bank integration for stock levels and ordering
- **IntelligenceAgent**: Clinical Deterioration Index (CDI) calculation using NEWS2 framework
- **Security Layer**: SMART on FHIR OAuth2 with Role-Based Access Control
- **Web Interface**: Responsive chat UI with Voice-to-Text (STT) and Text-to-Speech (TTS)
- **Docker Deployment**: Containerized microservices architecture for hospital deployment

### Technical Foundation
- All data exchange uses **HL7 FHIR** resources
- Integration with Hospital Active Directory (SSO) for authentication
- HIPAA and GDPR compliant logging with RAG-grounded LLM responses
- Non-repudiable audit trail for all queries and agent actions

## Impact

### Clinical Metrics (Target)
- 20% reduction in unexpected cardiac arrests (Code Blue incidence)
- Reduced time-to-intervention for deteriorating patients
- Improved NEWS2 accuracy correlation with actual ICU transfers

### Operational Metrics (Target)
- Reduced Length of Stay (LoS) through faster data access
- Increased clinician efficiency (minutes saved per shift)
- Improved bed turnover and discharge velocity

### Affected Specs
- `orchestrator` - New capability for agent orchestration
- `clinical-agents` - New capability for domain-specific agents
- `clinical-intelligence` - New capability for deterioration detection
- `security-auth` - New capability for SMART on FHIR authentication
- `infrastructure` - New capability for Docker deployment

### Affected Code/Systems
- Frontend: React 18 SPA with Concurrent Mode
- Backend: Python 3.12 FastAPI services
- Agent Framework: LangGraph/CrewAI for orchestration
- Database: PostgreSQL with JSONB for FHIR-native storage
- Cache: Redis for vitals buffering and task queues
- Messaging: WebSockets for real-time alerts
- Deployment: Docker Compose multi-container architecture
