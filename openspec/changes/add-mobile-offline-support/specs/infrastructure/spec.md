# Infrastructure - Mobile and Offline Support

## ADDED Requirements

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

### Requirement: Efficient Data Synchronization
The Gateway API SHALL support efficient incremental data synchronization.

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
