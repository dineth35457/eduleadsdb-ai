# Implementation Roadmap

**Status:** Proposed roadmap. Items are not complete until implemented and verified.

## Phase 0 — Governance and discovery
- [ ] Confirm repository license and intended open-source scope.
- [ ] Define project owners, contributors, and decision process.
- [ ] Inventory existing tools, workflows, accounts, and data sources.
- [ ] Document data categories, lawful basis, consent, retention, and deletion.
- [ ] Create threat model and security requirements.
- [ ] Separate public demo data from real customer data.

**Exit criteria:** approved requirements, security baseline, and architecture decision record.

## Phase 1 — Foundation
- [ ] Select framework and application structure.
- [ ] Create Supabase development project.
- [ ] Configure authentication and role-based access.
- [ ] Establish migrations and schema versioning.
- [ ] Create admin dashboard shell.
- [ ] Add environment variable validation.
- [ ] Configure linting, type checking, tests, and CI.
- [ ] Add structured application logging without secrets or unnecessary personal data.

**Exit criteria:** authenticated development dashboard, repeatable database setup, passing checks.

## Phase 2 — CRM and knowledge base
- [ ] Institutions and organizations.
- [ ] Contacts with consent and suppression state.
- [ ] Leads and opportunities.
- [ ] Service catalogue and approved pricing history.
- [ ] Interaction timeline.
- [ ] Assignment and follow-up tasks.
- [ ] Source provenance and data-quality status.
- [ ] Import/export controls with approval and audit trail.

**Exit criteria:** staff can manage test records end-to-end; access controls and audit events verified.

## Phase 3 — AI employee core
- [ ] Request classifier and router.
- [ ] Sales assistant.
- [ ] Customer support assistant.
- [ ] Lead research assistant.
- [ ] Content assistant.
- [ ] Retrieval from approved knowledge base.
- [ ] Output validation and confidence thresholds.
- [ ] Human handoff and approval queue.

**Exit criteria:** assistants operate on synthetic data and cannot perform unauthorized external actions.

## Phase 4 — Automation and channels
- [ ] n8n development environment.
- [ ] Signed webhook intake and validation.
- [ ] Idempotent event processing.
- [ ] Email integration.
- [ ] WhatsApp provider integration, subject to eligibility and approved APIs.
- [ ] Telegram integration.
- [ ] SMS provider integration.
- [ ] Retry, throttling, opt-out checks, and delivery logging.

**Exit criteria:** sandbox or test-mode flows pass with explicit consent and opt-out handling.

## Phase 5 — Campaign operations
- [ ] Campaign briefs and audience criteria.
- [ ] Draft content and channel adaptation.
- [ ] Preview and approval interface.
- [ ] Scheduled publishing through supported official APIs.
- [ ] Manual fallback for unsupported platforms.
- [ ] Budget and audience approvals.
- [ ] Delivery and performance reports.

**Exit criteria:** approved test campaign can be executed and audited.

## Phase 6 — Service-specific operations
- [ ] Student database product workflow.
- [ ] Student lead-generation service workflow.
- [ ] Social media management workflow.
- [ ] Customer onboarding and service status.
- [ ] Supplier/partner delivery tracking.
- [ ] Quality assurance and customer feedback.

**Exit criteria:** each service has documented scope, owners, customer approvals, and status tracking.

## Phase 7 — International orders and analytics
- [ ] International enquiry handling.
- [ ] Country and product eligibility checks.
- [ ] Payment-provider verification.
- [ ] Order review and fulfilment workflow.
- [ ] Daily management reports.
- [ ] Revenue and campaign analytics.
- [ ] System health dashboard and incident response.

**Exit criteria:** controlled pilot with verified payment and fulfilment records.

## Release discipline
Every phase must include:
1. A written scope and acceptance criteria.
2. Security and privacy review.
3. Tests on synthetic or authorized data.
4. Human review of external side effects.
5. Deployment and rollback notes.
6. Updated documentation.
