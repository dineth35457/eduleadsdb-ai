# System Architecture (Proposal)

## Principles
- Modular services with explicit ownership and boundaries.
- Human-in-the-loop for high-impact operations.
- Least-privilege access and separation of duties.
- Data minimization, consent tracking, and retention controls.
- Observable workflows with retries, idempotency, and audit events.
- Integrations only through documented, authorized APIs.

## Logical architecture
```text
Communication Channels
  WhatsApp | Email | Telegram | SMS | Social inboxes
                     |
              Channel Adapters
                     |
            n8n Workflow Layer
                     |
        AI Router / Task Orchestrator
          /         |          \
       Sales      Research    Content
       Support    CRM Helper  Reporting
          \         |          /
          Approval & Policy Gate
                     |
             Action Connectors
                     |
     CRM / Knowledge Base / Campaign Logs
                     |
       Dashboard / Analytics / Audit
```

## Components
### Channel adapters
Normalize inbound events into a common message envelope. Verify sender identity where supported, preserve the original channel reference, and reject malformed or unauthenticated webhook events.

### Workflow orchestration
n8n coordinates event-driven workflows. Each workflow should define triggers, validation, idempotency keys, retry behavior, timeout limits, failure routes, and logging. Workflows must not expose secrets in execution logs.

### AI router
Classifies requests and chooses a permitted task module. AI output is advisory until checked against deterministic business rules. The router must not grant permissions or bypass approval gates.

### Specialized assistants
- Sales: classify enquiries, summarize CRM context, draft replies and quotations from approved data.
- Lead research: collect business-level public information, record sources and confidence, and avoid collecting unnecessary personal data.
- Customer support: answer from approved knowledge and hand off uncertain or sensitive cases.
- Content: draft channel-specific copy and creative briefs for human review.
- Reporting: summarize verified operational metrics without inventing results.

### Central CRM
Stores institutions, contacts, leads, opportunities, service requests, orders, consent preferences, interaction events, and assignment history. Sensitive fields should be access-controlled.

### Knowledge and product master
Stores approved service descriptions, current package prices, availability, FAQs, templates, and escalation rules. Every price or availability record should have an owner and last-reviewed timestamp.

### Approval and policy gate
Require explicit human approval before:
- Sending bulk or promotional outbound messages.
- Publishing content to public channels.
- Sending quotations or making contractual commitments.
- Accessing or exporting sensitive customer data.
- Confirming payment, issuing refunds, or fulfilling an order.
- Changing campaign audiences, budgets, or automation policies.

### Action connectors
Use official supported platform APIs and provider-approved mechanisms. Check permissions, platform terms, rate limits, message-template rules, opt-in status, and API availability.

### Monitoring and audit
Record workflow ID, event ID, actor, action, approval reference, timestamp, result, and error category. Avoid storing full message bodies or secrets in logs unless strictly necessary and protected.

## Deployment boundaries (proposed)
- Web application: Vercel.
- Database/auth/storage: Supabase.
- Workflow orchestration: n8n.
- AI providers: pluggable provider adapters.
- Business email and productivity: Google Workspace.
- Secrets: environment variables or managed secrets; never commit them.

## Reliability requirements
- Idempotent processing for webhook retries.
- Bounded retries with exponential backoff and dead-letter handling.
- Rate limiting per provider and channel.
- Explicit message delivery states.
- Manual fallback when an integration is unavailable.
- Backups and tested restoration procedures.

## Open decisions
- Final application framework and hosting topology.
- Supabase project and region.
- n8n hosting model and access boundary.
- AI model providers and data processing settings.
- Supported channel providers and approved scopes.
- Data retention, consent, and deletion policy.
- Open-source license and contribution policy.
