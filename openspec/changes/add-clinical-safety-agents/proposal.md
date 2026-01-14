# Change: Add Clinical Safety Agents and Scoring

## Why

The current NEWS2-only approach misses critical clinical safety scenarios. Drug-drug interactions, sepsis detection, fall risk, and VTE prophylaxis are essential safety concerns not addressed by vital sign monitoring alone. Adding specialized safety agents and additional scoring systems significantly improves patient safety outcomes.

## What Changes

### New Agents
- **PharmAgent**: Medication reconciliation, drug-drug interaction checking, allergy cross-reference
- **MicroAgent**: Microbiology results, culture status, antibiogram data for infection management

### New Scoring Systems
- **qSOFA/SOFA Score**: Sepsis early warning complementing NEWS2
- **Morse Fall Scale**: Fall risk assessment for hospitalized patients
- **Padua/Caprini Score**: VTE risk for thromboprophylaxis decisions

### Safety Alerts
- **Contraindication Detection**: Flag imaging contrast orders for renal impairment (eGFR-based)
- **Drug Interaction Alerts**: Real-time warnings when medications conflict
- **Allergy Verification**: Pre-order safety checks against documented allergies

## Impact

### Clinical Safety (Target)
- 30% reduction in adverse drug events
- Earlier sepsis identification (2-4 hours before clinical deterioration)
- Reduced preventable falls and VTE events

### Affected Specs
- `clinical-agents` - New PharmAgent and MicroAgent
- `clinical-intelligence` - Additional scoring algorithms

### Affected Code/Systems
- New agent containers: `agent-pharmacy`, `agent-microbiology`
- IntelligenceAgent: qSOFA, Morse, Padua scoring logic
- Orchestrator: Safety check routing before orders
- Frontend: Safety alert display components
