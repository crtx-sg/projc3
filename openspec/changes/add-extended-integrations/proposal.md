# Change: Add Extended Hospital System Integrations

## Why

Clinical context extends beyond vitals, labs, and imaging. Medication schedules, upcoming procedures, bed availability, and patient location during transport are essential for comprehensive situational awareness. EHR-embedded launch enables seamless workflow integration without context-switching.

## What Changes

### New System Integrations
- **Pharmacy System (RxNorm)**: Active medications, administration times, pending orders
- **Scheduling System**: Upcoming procedures, consults, discharge planning timeline
- **Bed Management**: Real-time bed availability for admissions and transfers
- **Transport Tracking**: Patient location during transfers (OR, radiology, etc.)
- **Nurse Call System**: Correlate call patterns with deterioration indicators

### EHR Embedded Launch
- **SMART App Launch**: Launch Clinical Copilot from within Epic/Cerner with patient context
- **Single Sign-On**: Seamless authentication from EHR session
- **Bi-directional Context**: Pass patient context in, write notes back out

### Enhanced Agents
- **ConsultAgent**: Pending consults, specialist recommendations, response tracking
- **SocialAgent**: Social work notes, discharge barriers, insurance status
- **NutritionAgent**: Dietary orders, NPO status, tube feeding schedules

## Impact

### Workflow Integration (Target)
- Zero context-switching for EHR-embedded workflows
- Complete patient picture without navigating multiple systems
- Real-time bed and transport visibility for care coordination

### Affected Specs
- `clinical-agents` - ConsultAgent, SocialAgent, NutritionAgent
- `integrations` - New capability for external system connectors

### Affected Code/Systems
- New agents: `agent-pharmacy-orders`, `agent-scheduling`, `agent-transport`
- New connectors: Bed management API, nurse call system API
- SMART App Launch: Launch endpoint, context receiver
- Frontend: EHR-embedded view mode
