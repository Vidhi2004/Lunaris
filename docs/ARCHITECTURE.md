# Lunaris — System Architecture

## 1. Architectural Overview

Lunaris follows a cloud-native, event-driven microservices architecture.

The platform is divided into:

1. Application and infrastructure data plane.
2. Observability pipeline.
3. Intelligence and event processing layer.
4. Reliability control plane.
5. Governed remediation layer.
6. User interaction layer.

The architecture is designed to support modular development, independent service deployment, horizontal scalability, and hybrid Kubernetes environments.

## 2. Component Responsibilities

### API Gateway
- Exposes platform APIs.
- Handles authentication and request validation.
- Routes requests to internal services.
- Enforces API-level access controls.

### Cluster Collector
- Communicates with the Kubernetes API.
- Collects workload and cluster metadata.
- Tracks pod and deployment status.
- Collects infrastructure events.
- Uses read-only permissions wherever possible.

### Telemetry Processor
- Receives telemetry from OpenTelemetry.
- Normalises telemetry metadata.
- Associates signals with services and workloads.
- Publishes relevant events.

### Incident Manager
- Creates incidents.
- Manages incident states and severity.
- Deduplicates alerts.
- Maintains incident history.
- Tracks investigation and recovery.

### Correlation Engine
- Connects related incidents.
- Analyses service dependencies.
- Uses timestamps and distributed trace relationships.
- Produces investigation context.

### Anomaly Detection Engine
- Processes numerical telemetry.
- Applies statistical detection methods.
- Identifies abnormal behaviour.
- Produces structured anomaly events.

### AI Investigator
- Receives curated incident evidence.
- Analyses logs, metrics, traces, and infrastructure events.
- Generates root-cause hypotheses.
- Produces remediation recommendations.
- Reports confidence and supporting evidence.

### Policy Engine
- Validates remediation requests.
- Checks permissions and predefined limits.
- Enforces human approval requirements.
- Rejects unauthorised operations.

### Remediation Controller
- Watches approved remediation resources.
- Executes allow-listed Kubernetes operations.
- Maintains execution status.
- Verifies the resulting infrastructure state.

### Dashboard
- Displays platform health.
- Presents incidents and service topology.
- Provides investigation reports.
- Supports approval workflows.
- Displays remediation history.

## 3. Communication Architecture

| Communication | Protocol |
|---|---|
| External dashboard APIs | REST |
| Internal synchronous services | gRPC where useful |
| Asynchronous events | NATS JetStream |
| Observability ingestion | OpenTelemetry |
| Kubernetes interaction | Kubernetes API |
| Persistent storage | PostgreSQL |
| Cache | Redis |

Services must not rely on direct database access to another service's private data. Use defined APIs or events for cross-service communication.

## 4. Event Architecture

Initial event categories:

- `telemetry.anomaly.detected`
- `infrastructure.pod.unhealthy`
- `infrastructure.deployment.changed`
- `incident.created`
- `incident.updated`
- `incident.investigation.completed`
- `remediation.requested`
- `remediation.approved`
- `remediation.executed`
- `remediation.verified`

Event design requirements:

- Versioned schemas.
- Unique event identifiers.
- Timestamps.
- Correlation identifiers.
- Idempotent consumers.
- Retry handling.
- Dead-letter handling where appropriate.

## 5. Data Architecture

PostgreSQL will initially store:

- Incident records.
- Incident events.
- Service metadata.
- Investigation reports.
- Remediation requests.
- Approval records.
- Audit history.

Redis may be used for:

- Caching.
- Short-lived coordination data.
- Frequently accessed metadata.

Prometheus, Loki and Tempo will retain their respective observability data.

Do not store all telemetry permanently in PostgreSQL.

## 6. Kubernetes Architecture

Local development will use Kind.

The cloud deployment target will be Azure Kubernetes Service.

Recommended namespaces:

- `lunaris-system`
- `lunaris-observability`
- `lunaris-data`
- `lunaris-apps`
- `lunaris-security`

The exact namespace structure may evolve as deployment requirements become clearer.

Workloads must use:

- Resource requests and limits.
- Readiness, liveness and startup probes where appropriate.
- Non-root container execution.
- Restricted service accounts.
- Explicit security contexts.
- Network policies.
- Pod disruption controls where justified.

## 7. Control Plane and Data Plane Separation

The monitored application must not depend on Lunaris being healthy to continue serving its normal traffic.

The control plane should be independently deployable.

Where possible, telemetry should be buffered and processed asynchronously to reduce the impact of temporary control-plane outages.

Remediation must not become an uncontrolled feedback loop.

## 8. AI Investigation Contract

The AI Investigator receives a bounded investigation context.

Its output must follow a validated structured format:

- Incident identifier.
- Summary.
- Candidate root causes.
- Supporting evidence references.
- Confidence level.
- Missing evidence.
- Recommended actions.
- Risk assessment.

The AI Investigator must not directly execute Kubernetes operations.

## 9. Remediation Architecture

Remediation follows this sequence:

1. Generate a recommendation.
2. Validate the action against an allowlist.
3. Check target resource and namespace.
4. Evaluate risk and limits.
5. Obtain approval where required.
6. Create an authorised remediation request.
7. Execute through the Kubernetes controller.
8. Record the outcome.
9. Verify system health.
10. Escalate if recovery is unsuccessful.

## 10. Reliability and Failure Handling

Every service should consider:

- Timeouts.
- Retries with backoff.
- Circuit breaking where appropriate.
- Graceful shutdown.
- Health endpoints.
- Structured logging.
- Distributed tracing.
- Idempotent event handling.

The platform should be designed to tolerate individual service failures without losing critical incident records or executing duplicate remediation actions.

## 11. Architecture Decision Records

Important design decisions should be documented in `docs/adr/`.

Each ADR should contain:

- Context.
- Problem.
- Options considered.
- Decision.
- Consequences.
- Date and status.

Initial ADRs:

- ADR-001: Go for infrastructure-facing services.
- ADR-002: Python for intelligence and ML.
- ADR-003: NATS JetStream for event messaging.
- ADR-004: OpenTelemetry as the instrumentation standard.
- ADR-005: Kind for local Kubernetes development.
- ADR-006: Azure AKS as the initial cloud deployment target.
- ADR-007: Human-approved remediation for initial releases.

## 12. Architectural Evolution

The architecture must evolve based on demonstrated requirements.

Avoid introducing Kafka, Istio, multi-cluster orchestration, or additional databases without a concrete engineering justification.

The priority is a reliable, understandable and testable platform.