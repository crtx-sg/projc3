# Change: Add Workflow Enhancements and Quick Actions

## Why

Clinicians have limited time and high cognitive load. Typing detailed queries is impractical during rounds. Quick action templates, voice-first input, streaming responses, and pager integration reduce friction and ensure critical information reaches clinicians immediately, wherever they are.

## What Changes

### Quick Actions System
- **Pre-built Query Templates**: "Morning labs for my patients", "Critical results in my ward"
- **Customizable Shortcuts**: Clinicians can save and share frequent queries
- **Contextual Suggestions**: AI-suggested queries based on current patient context

### Voice-First Input
- **Always-On Dictation**: Voice input as primary input method, not secondary
- **Wake Word Support**: "Hey Copilot" activation for hands-free operation
- **Continuous Listening Mode**: For extended dictation during rounds

### Streaming Responses
- **Token-by-Token Streaming**: Display LLM responses as they generate
- **Progressive Data Loading**: Show available data immediately, update as more arrives
- **Cancelable Queries**: Stop long-running queries mid-stream

### Alert Distribution
- **Pager Integration**: Push critical alerts to hospital paging systems
- **SMS/Phone Alerts**: Backup notification channel for urgent deterioration
- **Escalation Chains**: Auto-escalate unacknowledged alerts to supervisors

## Impact

### Efficiency (Target)
- 60% reduction in query input time with templates
- <500ms perceived response latency with streaming
- 95% alert delivery rate within 30 seconds

### Affected Specs
- `orchestrator` - Quick actions, streaming support
- `frontend` - Voice UI, streaming display, alert management
- `infrastructure` - Pager/SMS integration, WebSocket streaming

### Affected Code/Systems
- Orchestrator: Streaming response generation, template engine
- Frontend: Voice SDK integration, streaming UI components
- New service: Alert distribution service with pager/SMS connectors
- Redis: Pub/sub for real-time streaming
