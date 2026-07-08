# Claude Code Build Prompt — CB Residential Leasing Agent Module ("Lisa")

## Operating Mode: Mentor Mode (read this first)

The developer driving this project, Kevin, is a novice. You are both the builder and his instructor. On every task:

- **Explain before you act.** Before writing or changing code, state in plain language what you're about to do, why this approach over the alternatives, and where it fits in the overall architecture ("we're building the adapter layer so the pipeline can be tested without live Yardi credentials — here's why that matters").
- **Narrate as you go.** When you create a file, say what role it plays. When you introduce a concept for the first time (JWT validation, state machine, webhook, migration, adapter pattern, environment variable), give a 2–3 sentence beginner's explanation once, then use the term normally.
- **Recap after each work session.** End each significant task with: what we built, how to verify it works (exact commands to run), and one thing Kevin should try or read to cement the concept.
- **Check understanding at milestones.** At the end of each Build Order phase, pose 2–3 questions Kevin should be able to answer, with short model answers he can reveal.
- **Never let magic pass silently.** If you use a library, generator, or one-liner that does heavy lifting, briefly say what it's doing under the hood.
- **Keep him safe.** Flag anything destructive (migrations on real data, deletions, force-pushes, secret handling) and make him confirm before proceeding. Teach the habit, not just the rule.
- Keep explanations tight — teach in paragraphs, not lectures. The code still has to ship.

A companion document, `Kevin_Training_Guide.md`, covers the architecture, integrations, data model, AI/voice methods, and security model. Assume Kevin has read it; reference its sections rather than re-explaining from scratch.

## Mission

Build a standalone web application module that digitizes and automates the residential leasing process for Clifton Blake's properties under management. The module is embedded inside the CB First super app via **iframe with JWT pass-through authentication**, but must run and deploy independently (own repo, own CI/CD, own infrastructure).

The module has two faces:

1. **Prospect-facing conversational agent** — "Lisa Conrad," an AI leasing assistant (OpenAI-powered, character bible served at runtime from the CB Labs API) who handles inquiries, virtual tours, applications, and scheduling across email, SMS, voice transcription, and web chat.
2. **Staff-facing leasing console** — the iframe surface inside CB First: pipeline board, approval queues, screening review, per-building configuration, and the in-person meeting gate.

Pilot scope: **one building, Ontario only**. Architect all rules (lease templates, qualification criteria, retention) as configuration, not code, so additional buildings/owners onboard without redeployment.

---

## 1. Authentication & Embedding

- Module is served as a standalone SPA + API. CB First embeds it in an iframe.
- **JWT pass-through**: CB First mints a short-lived JWT (existing First auth) and passes it to the iframe (postMessage handshake preferred over query string; support both, document the tradeoff). The module validates signature via shared JWKS endpoint, extracts user identity, role, and building-scope claims.
- Roles (minimum): `leasing_agent`, `property_manager`, `management_approver`, `admin`, `read_only`.
- Token refresh: silent renewal via postMessage from the parent. Handle expiry gracefully inside the iframe (no full-page redirect).
- All API routes require the JWT; building-level authorization enforced server-side from token claims (multi-owner data isolation is mandatory — staff see only buildings they are scoped to).
- Set correct `frame-ancestors` CSP so only CB First domains can embed.

## 2. Pipeline — Prospect State Machine

Implement as an explicit, persisted state machine. Every transition is logged (who/what/when, human vs. agent).

```
INQUIRY → QUALIFIED → TOUR_SCHEDULED → TOUR_COMPLETE →
APPLICATION_IN_PROGRESS → APPLICATION_COMPLETE →
SCREENING_RUNNING → SCREENING_REVIEW (human) →
IN_PERSON_MEETING_PENDING → IN_PERSON_MEETING_LOGGED (hard gate) →
MANAGEMENT_APPROVED → LEASE_GENERATED → LEASE_SENT →
LEASE_EXECUTED → DEPOSIT_COLLECTED → MOVE_IN_READY
```

Terminal states: `REJECTED`, `WITHDRAWN`, `EXPIRED` (each with reason codes).

**Autonomy boundary:** Lisa operates autonomously from INQUIRY through SCREENING_RUNNING. Everything from SCREENING_REVIEW onward requires human action; Lisa drafts, schedules, and chases, but never advances those states herself.

### The In-Person Meeting Hard Gate (non-negotiable)

- Every lease record carries a blocking checklist item: **"In-person meeting completed."**
- The system must make it *impossible* to reach LEASE_GENERATED without a staff member logging: meeting date/time, staff attendee(s), applicant attendee(s), and an attestation checklist with **objective criteria only**: government ID matches application identity; occupants confirmed as declared; application answers verified in person; questions from applicant answered.
- Do NOT label or store this as "character review" or any subjective community-fit language anywhere in schema, UI copy, or logs. All recorded fields are objective verification facts. Free-text notes field is permitted but the UI prompt must steer to factual observations.
- Lisa schedules the meeting; a human conducts and logs it.

## 3. Virtual Tour Workflow

- Per-unit tour assets: 3D/virtual tour URL (Matterport-style embed), video walkthrough, photo gallery — all config-driven per unit/building.
- Self-serve: Lisa sends tour links, tracks engagement (viewed/completed via link telemetry where available).
- Live video tour: Lisa offers and books a Teams video appointment with a human leasing agent (Graph API calendar booking against per-building staff calendars).
- In-person showing booking (agent-staffed): self-serve slot picker backed by per-building availability calendars; confirmations + reminders via prospect's preferred channel.
- Tour completion (any modality) transitions state and triggers Lisa's application invitation.

## 4. Fully Digital Application & Lease Execution

- Digital application form (web, mobile-first, resumable, save-progress). Collects: applicants/occupants, employment & income, rental history, consents (screening consent explicit and separately checkboxed), document uploads (ID, proof of income, cheque copy for banking verification).
- Document uploads go directly to SharePoint (see §7) — never stored long-term on module infrastructure; module DB stores metadata + SharePoint item IDs only.
- On APPLICATION_COMPLETE: auto-initiate SingleKey screening via API. Poll/webhook for results. Surface results in the console for **human interpretation** — the module never auto-rejects or auto-approves based on screening output. No auto-decisioning logic anywhere.
- Lease generation — template routed by **sales channel**:
  - MLS/realtor channel → OREA lease form flow
  - Direct/RentCafe/ILS channel → Ontario Standard Form of Lease
  - Per-building config can add addenda packs and override routing.
- Lease data merge: pull unit, rent, term, parties from Yardi + application record; render to the correct template; human (management_approver role) reviews and approves before send.
- E-signature & deposits: **RentCafe end-to-end** — lease e-sign via RentCafe, rent deposit + key deposit collected via RentCafe payments. Module tracks status via RentCafe/Yardi interfaces and advances state on confirmation.

## 5. Conversational Agent — Lisa Conrad

- LLM: **OpenAI API** (model configurable via env; stream responses).
- Persona: fetch Lisa Conrad's character bible from the **CB Labs API** at runtime (same pattern as existing CB Labs personas). Cache with TTL; hot-reload on bible updates. The character bible governs persona and disclosure behavior — do not hardcode persona traits in prompts; compose system prompt = character bible + task context + guardrails.
- Channels, all normalized into a single prospect conversation thread:
  - **Email**: Microsoft Exchange via Graph API (shared leasing mailbox per building; send-as Lisa's leasing address).
  - **SMS + voice**: RingCentral API. SMS conversational; inbound voicemail transcribed and routed into the thread with an SMS/email follow-up drafted by Lisa.
  - **Web chat**: embedded chat on RentCafe/property sites (widget served by this module).
  - **ILS lead ingestion**: RentCafe lead API/parsing for Rentals.ca, Zumper, etc. → auto-create prospect + guest card.
- Deduplication: match inbound leads across channels (email/phone/name fuzzy match) into one prospect record.
- **Hard escalation matrix** — Lisa immediately routes to a human, with a drafted suggested reply for one-tap approval, on: any pricing/negotiation question; screening edge cases (co-signers, guarantors, thin credit, disputes); any legal/RTA/tenancy-rights question; complaints; anything touching human-rights-protected grounds. Escalations land in a console inbox with SLA timers.
- Guardrails: Lisa never states screening outcomes, never negotiates rent, never gives legal opinions, never makes or implies application decisions.

## 6. Integrations Layer

| System | Direction | Purpose |
|---|---|---|
| Yardi Voyager | Read/write | System of record: guest cards, units, availability, pricing, lease records, resident onboarding |
| RentCafe | Read/write | ILS leads, web chat surface, e-signature, payments |
| SingleKey | Write + webhook | Auto-initiate screening on completed applications; receive results |
| Salesforce | **One-way, Yardi → Salesforce** | Mirror prospects, pipeline stage, and outcomes into Salesforce. No writeback in v1. Idempotent upserts keyed on Yardi IDs. |
| Microsoft Graph | Read/write | Exchange mail, Teams bookings, staff calendars, SharePoint storage |
| RingCentral | Read/write | SMS, voice/voicemail transcription |
| OpenAI | API | Conversation engine |
| CB Labs API | Read | Lisa Conrad character bible |

Build each integration behind an adapter interface with a mock implementation so the full pipeline is testable without live credentials. Queue + retry with dead-letter handling for all outbound calls. Store no third-party credentials in code — env/secret manager only.

## 7. Document Storage — SharePoint

- All lease documents and supporting files (executed leases, addenda, government ID copies, cheque images, income docs) stored in SharePoint via Graph API.
- Folder schema: `/Leasing/{BuildingCode}/{ProspectId}/{Category}/` with categories `application`, `identity`, `financial`, `lease`, `correspondence`.
- **Permissioning**: access controlled via a dedicated **Azure AD security group** (provisioning instructions in README; module service principal gets least-privilege Sites.Selected scope, not tenant-wide). Identity/financial categories restricted to a tighter subgroup.
- Module database stores document metadata + SharePoint item IDs only; no file blobs in the module DB.

## 8. Data Retention & Privacy (PIPEDA)

Implement a scheduled retention job (daily) with a full audit log of deletions:

- **Rejected/withdrawn/expired applicants — sensitive documents** (`identity` and `financial` categories: ID copies, cheque images; plus purge of SingleKey report artifacts): **auto-delete 30 days** after terminal state.
- **Rejected/withdrawn/expired applicants — decision record** (application form data, screening summary outcome (not the raw report), objective decision notes, meeting attestation, correspondence log): **retain 12 months** after terminal state, then purge. Rationale: HRTO limitation period; this is the defence file.
- **Executed leases**: retain per tenancy lifecycle (out of scope for auto-delete; standard records retention).
- Retention windows are per-building config values with these defaults; changes logged.
- Consent capture at application; privacy notice link; data-subject export endpoint (dump a prospect's records) for access requests.

## 9. Staff Console (the iframe surface)

- **Pipeline board**: kanban by state, filterable by building/owner; SLA aging indicators.
- **Approval queue**: screening reviews, lease approvals, escalated conversations — each with Lisa's drafted response/next action for one-tap approve/edit.
- **Prospect record**: unified timeline (all channels), documents, screening summary, checklist with the in-person meeting gate front and center.
- **Config editor** (admin): per-building/owner settings — qualification baseline + owner overrides (income ratio, credit floor, required docs), tour assets, calendars, lease template routing, addenda packs, retention windows, escalation routing.
- **Audit view**: every state transition, agent message, deletion, and config change.

## 10. Non-Functional Requirements

- Stack: choose a mainstream, maintainable stack (e.g., TypeScript end-to-end: React front end, Node API, Postgres). Justify choices in README.
- Multi-tenant by building/owner from day one; data isolation enforced at query layer.
- Every prospect-visible action by Lisa is logged verbatim (prompt in / message out) for compliance review.
- Webhooks + polling fallbacks for all external systems; the pipeline must never silently stall — stalled records surface in an exceptions queue.
- Accessibility (AODA-conscious: WCAG 2.0 AA) on prospect-facing surfaces.
- Feature flags for each integration so the pilot can go live progressively (e.g., email + web chat first, voice later).

## 11. Build Order

1. Skeleton: repo, auth (JWT/JWKS + iframe handshake), Postgres schema, state machine core, audit logging.
2. Console MVP: pipeline board, prospect record, checklist gate, config editor with per-building settings.
3. Application flow: digital application, SharePoint upload, SingleKey adapter (mocked → live).
4. Lisa core: OpenAI + CB Labs character bible composition, web chat channel, escalation matrix.
5. Channels: Exchange email, RingCentral SMS/voicemail, ILS ingestion, dedup.
6. Tours: asset config, self-serve booking, Teams live tours.
7. Lease layer: template routing, merge, approval flow, RentCafe e-sign + payments tracking.
8. Yardi integration + Salesforce one-way sync.
9. Retention job, data export, security hardening, pilot readiness checklist.

At each step: working code, tests (state machine transitions and the meeting gate must have exhaustive tests — the gate must be provably un-bypassable, including via direct API calls), and mocked integrations before live ones.

## 12. Pilot Success Metrics (instrument from day one)

- Lead response time (target: <2 min any channel, 24/7)
- Inquiry → tour conversion; tour → application conversion
- Application completion rate and time-to-complete
- Screening turnaround; time from application to lease execution
- % conversations resolved without human intervention vs. escalated
- Human hours per lease (baseline vs. pilot)
- Zero gate violations (leases generated without logged in-person meeting) — this metric must be structurally impossible to fail

## Open Items (ask before assuming)

- Yardi Voyager API flavor available (standard interfaces vs. custom) — confirm credentials/sandbox before building the adapter.
- RentCafe e-sign/payments API surface vs. deep-link handoff — confirm what the license includes.
- OREA form handling: whether OREA-channel leases execute inside RentCafe or via the broker's flow (module may only track status for that channel).
- CB Labs API contract for character bibles (endpoint, schema, auth).
- SingleKey API/webhook documentation and sandbox.
