# Project Context

## Purpose
Project C3 (Coherentix Clinical Copilot) is an Agentic AI-enabled, web-based platform designed to solve the "Data Silo" problem in clinical settings. It provides a unified intelligent layer over disparate hospital systems (EMR, PACS, LIS, PMS, Inventory), allowing clinicians to interact with a patient's entire clinical ecosystem via a single natural language interface.

## Tech Stack
- **Frontend**: React 18 with Concurrent Mode, TanStack Query
- **Backend API**: Python 3.12, FastAPI
- **Agent Framework**: LangGraph / CrewAI
- **Database**: PostgreSQL with JSONB for FHIR-native storage
- **Cache/Queue**: Redis
- **Messaging**: WebSockets for real-time communication
- **Deployment**: Docker Compose, Nginx
- **Data Standard**: HL7 FHIR R4

## Project Conventions

### Code Style
- Python: Follow PEP 8, use type hints, async/await patterns
- React: Functional components with hooks, TypeScript preferred
- API: RESTful design with OpenAPI documentation
- All clinical data exchange uses FHIR resources

### Architecture Patterns
- Multi-agent orchestration with supervisor pattern
- Microservices containerized in Docker
- Event-driven alerting via WebSocket
- RAG (Retrieval Augmented Generation) for LLM grounding

### Testing Strategy
- Unit tests for clinical calculations (NEWS2, delta analysis)
- Integration tests with mock FHIR servers
- >80% code coverage target
- Security and penetration testing before deployment

### Git Workflow
- Feature branches from main
- PR review required before merge
- Conventional commits for changelog generation

## Domain Context
- **Target Users**: Physicians, nurses, clinical staff in tertiary care hospitals
- **Clinical Scoring**: NEWS2 (National Early Warning Score 2) for deterioration detection
- **Data Sources**: EMR/HIS, PACS, LIS, PMS (Patient Monitoring), Inventory/Blood Bank
- **Compliance Requirements**: HIPAA, GDPR for applicable jurisdictions

## Important Constraints
- No diagnostic recommendations - information retrieval only
- All LLM responses must be grounded in retrieved FHIR data (RAG)
- Audit trail required for all clinical data access
- Support for hybrid cloud and on-premise deployment
- SMART on FHIR scopes for minimum necessary access

## External Dependencies
- Hospital FHIR servers (Epic, Cerner, or compatible)
- DICOMweb/PACS for radiology imaging
- Hospital SSO/Active Directory for authentication
- LLM API (Claude, GPT-4, or compatible)
