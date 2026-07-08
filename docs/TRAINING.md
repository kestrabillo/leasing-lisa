# Kevin's Training Guide — Lisa Conrad Leasing Module

*Read this before your first Claude Code session. Claude will reference these sections as you build together. Nothing here requires prior programming experience — where a technical term appears, it's explained the first time.*

---

## 1. The Big Picture

Clifton Blake runs one internal super app, **CB First**, that everyone in the company uses. Rather than cramming every feature into one giant codebase, First acts as a **shell**: it handles login and navigation, and individual capabilities live as **modules** that plug into it. The leasing module you're building — "Lisa Conrad" — is one of those modules.

Lisa is really two applications sharing one brain:

1. **The prospect side** — an AI leasing assistant that talks to potential tenants over email, text message, phone voicemail, and web chat. She answers questions about units, sends virtual tours, books showings, walks people through the application, and kicks off background screening.
2. **The staff side** — a dashboard (the "console") that leasing staff and managers see inside CB First. This is where humans review screening results, log the mandatory in-person meeting, approve leases, and configure the rules for each building.

The single most important design rule: **Lisa automates the paperwork; humans make the decisions.** She can move a prospect from first inquiry all the way through screening on her own. But nothing becomes a lease without a human reviewing the screening, a human logging an in-person meeting, and a human clicking approve. You will build guardrails that make this *structurally impossible* to bypass — not a policy, a property of the code.

## 2. Architecture — How the Module Is Shaped

### The standalone module + iframe pattern

The leasing module is a **standalone web application**: it has its own code repository, its own database, its own server, and its own deployment pipeline. CB First displays it using an **iframe** — an HTML element that embeds one website inside another, like a picture-in-picture window. When a staff member opens "Leasing" in First, First is really loading your app inside a frame.

Why build it this way instead of coding it directly into First?

- **Independence.** Your team can ship updates daily without touching First's release schedule, and a bug in Lisa can't crash the rest of the company app.
- **Clear boundaries.** The module exposes a defined surface (its screens and its API); First doesn't reach into its internals.
- **Reusability.** The same module could later be embedded elsewhere (an owner portal, for example) without rework.

The cost of this pattern is that the module can't piggyback on First's login session automatically — which brings us to JWTs (§6).

### The three layers inside the module

Think of the module as a sandwich:

1. **Front end** (React): what people see — Lisa's web chat widget for prospects, and the console for staff. React is a library for building interfaces out of reusable components; you describe *what* the screen should look like for a given state, and React handles updating it.
2. **Back end / API** (Node + TypeScript): the logic layer. It receives requests from the front end ("advance this prospect," "log this meeting"), enforces the rules, talks to all the outside systems, and reads/writes the database. TypeScript is JavaScript with type checking — the computer catches a whole class of mistakes before the code ever runs, which matters a lot when you're learning.
3. **Database** (Postgres): where the module's own records live — prospects, conversations, checklist states, audit logs. Postgres is a relational database: data lives in tables with rows and columns, and tables link to each other by IDs.

### The state machine — the module's spine

Every prospect moves through a fixed sequence of stages: inquiry → qualified → tour → application → screening → human review → **in-person meeting (the gate)** → approval → lease → signature → deposit → move-in.

In code, this is a **state machine**: a component that knows every legal stage, every legal transition between stages, and refuses anything else. A prospect in `SCREENING_REVIEW` simply cannot jump to `LEASE_GENERATED` — the transition doesn't exist unless the meeting has been logged. This is how the in-person meeting becomes un-bypassable: it's not a reminder or a checkbox someone can skip; the path through the code doesn't exist without it. Every transition is also written to an **audit log** (who or what caused it, and when), which is your compliance record.

When Claude builds this, pay attention — the state machine is the best single concept to deeply understand, because everything else hangs off it.

## 3. Connecting to CB First

Three things connect the module to First:

1. **The iframe embed.** First renders the module's URL inside a frame. The module sets a security header (`frame-ancestors` in its Content Security Policy) that says "only CB First's domains may embed me" — otherwise anyone could wrap our console in their own malicious page.
2. **JWT pass-through for login** (details in §6). The staff member logs into First once; First hands the module a signed token proving who they are. No second login screen.
3. **postMessage** — the official browser mechanism for a page and its iframe to talk to each other. First uses it to hand the module fresh tokens when the old one is about to expire, so sessions renew silently.

The module never reaches into First's database or vice versa. They communicate only through these defined channels. That discipline — systems talking through narrow, documented interfaces — is the theme of this entire project.

## 4. Third-Party Services — How We Talk to the Outside World

The module coordinates eight external systems. Almost all of them speak the same basic language: **REST APIs over HTTPS** — the module sends a structured web request ("create a guest card for this person"), the service sends back a structured response, usually in JSON (a simple text format for nested data). Authentication is via API keys or OAuth tokens stored in a **secret manager**, never written into code.

| Service | What it does for us |
|---|---|
| **Yardi Voyager** | The accounting system of record. Units, availability, pricing, guest cards, lease records all live here. If Yardi and anything else disagree, Yardi wins. |
| **RentCafe** | Yardi's prospect-facing layer: listing leads come in from it, and lease e-signatures and deposit payments happen through it. |
| **SingleKey** | Tenant screening. When an application completes, we call SingleKey to run it; results come back for a *human* to interpret. |
| **Salesforce** | Company CRM. We push a one-way mirror of prospects and pipeline stages from Yardi/module → Salesforce. One-way means no sync conflicts to untangle. |
| **Microsoft Graph** | One API for the whole Microsoft world: Exchange (Lisa's email), Teams (live video tours), staff calendars (booking), and SharePoint (document storage). |
| **RingCentral** | Phone system: Lisa's SMS conversations and voicemail transcription. |
| **OpenAI** | The language model that powers Lisa's conversations. |
| **CB Labs API** | Serves Lisa's *character bible* — the document defining her persona and rules of conduct (§7). |

### Two patterns you'll see everywhere

**The adapter pattern.** We never scatter "call Yardi" code across the app. Instead we write one `YardiAdapter` — a single file that knows how to talk to Yardi — and everything else talks to the adapter. Each adapter also gets a **mock**: a fake version that returns realistic pretend data. This lets you build and test the entire pipeline on your laptop before we have a single live credential, and it means if Yardi changes their API, we fix one file.

**Webhooks vs. polling.** There are two ways to learn something happened in an external system. **Polling**: we ask repeatedly ("is the screening done yet?"). **Webhooks**: we give the service a URL and they call *us* the moment it's done. Webhooks are better; polling is the fallback when a service doesn't offer them or a webhook gets missed. We use both, plus a **queue with retries**: outbound calls that fail (networks fail constantly — plan for it) are retried automatically, and ones that keep failing land in a "dead letter" list a human reviews. Nothing may silently stall.

## 5. How Data Is Organized

Three homes for data, chosen by what the data *is*:

1. **Postgres (module database)** — the operational truth of the pipeline. Core tables, roughly: `prospects` (people and their current state), `conversations` and `messages` (every channel, one unified thread per prospect), `applications`, `screenings` (summary + status, not the raw credit report), `meetings` (the gate attestation), `leases`, `buildings` and `owner_configs` (the per-building rules), `audit_log`, `documents` (metadata only — see next point).
2. **SharePoint (document vault)** — every actual file: executed leases, ID copies, cheque images, income documents. Folder structure is `/Leasing/{Building}/{Prospect}/{Category}/`. The module database stores only a *pointer* (the SharePoint item ID), never the file itself. Why: SharePoint already has enterprise-grade access control, versioning, and legal-hold tooling; duplicating files into our database would double the attack surface for the most sensitive data we hold.
3. **Yardi** — the accounting system of record. The module *mirrors* what it needs (units, pricing) and *pushes* what Yardi owns (guest cards, executed lease data). Salesforce receives a read-only mirror downstream.

**Multi-tenancy.** Different buildings have different owners. A staff member scoped to Building A must never see Building B's prospects — not "the screen hides it," but "the database query itself filters by the buildings in your token." Data isolation is enforced at the lowest layer, always.

**Retention.** Data has a lifespan. For rejected applicants: sensitive documents (ID, cheque images, credit artifacts) auto-delete 30 days after rejection; the decision record (application, screening summary, meeting attestation, notes) is kept 12 months — long enough to defend a human-rights complaint — then purged. A daily scheduled job does this, and every deletion is itself logged. Privacy law (PIPEDA) says keep personal data only as long as you need it; this schedule is that principle turned into code.

## 6. Security Protocols

Security here is layers, each assuming the one before it failed:

**Layer 1 — Identity (JWT).** When First embeds the module, it passes a **JWT — JSON Web Token**: a small package of claims ("this is Kevin, role: leasing_agent, buildings: [101]") that is *cryptographically signed* by First. The module verifies the signature against First's published public keys (a **JWKS** endpoint) — so a token can be *read* by anyone but *forged* by no one. Tokens are short-lived; First silently hands the iframe fresh ones via postMessage. Key habit: the module never trusts anything the browser *says*, only what the signed token *proves*.

**Layer 2 — Authorization.** Identity says who you are; authorization says what you may do. Roles (`leasing_agent`, `property_manager`, `management_approver`, `admin`, `read_only`) and building scopes come from token claims and are enforced **on the server**, on every request. Front-end checks are just courtesy — anyone can bypass a browser; nobody can bypass the API.

**Layer 3 — Secrets.** API keys, database passwords, and OpenAI credentials live in environment variables / a secret manager, never in code, never in Git. The iron rule: if a secret ever appears in a committed file, it is considered burned and gets rotated (replaced) immediately.

**Layer 4 — Transport & embedding.** Everything travels over HTTPS. The `frame-ancestors` policy stops hostile sites from embedding our console (a "clickjacking" defense). Webhook endpoints verify signatures from the sender so an attacker can't fake a "screening complete" event.

**Layer 5 — Least privilege for services.** The module's own identity in Microsoft's world (its *service principal*) gets access only to the specific SharePoint site it needs (`Sites.Selected`), not the whole tenant. Human access to the sensitive document categories is controlled by a dedicated **Azure security group**, with identity/financial folders limited to a tighter subgroup.

**Layer 6 — Audit.** Every state transition, every message Lisa sends, every document deletion, every config change is logged with actor and timestamp. Assume any given action will one day be examined by a regulator, a tribunal, or an angry owner — and build so that the log answers their question.

## 7. The AI Layer — How Lisa Actually Works

A language model (we use OpenAI's) is, at its core, a system that takes text in and produces text out. Lisa is *not* the model — Lisa is the model **plus** everything we wrap around it:

**The character bible.** Lisa's personality, tone, knowledge boundaries, and rules of conduct live in a document served by the CB Labs API — the same persona pattern CB uses elsewhere. At runtime, the module fetches the bible and composes it with the task at hand into the model's instructions: *bible + situation context + guardrails = the prompt*. Persona is never hardcoded; update the bible, and Lisa changes everywhere at once.

**Context assembly.** The model has no memory of its own. Every time Lisa replies, the module hands it the conversation history, the prospect's pipeline state, the unit details from Yardi, and the building's config. Getting the *right* information into that package — no more, no less — is most of the craft of building AI features.

**Guardrails as code, not vibes.** The escalation matrix (pricing questions, screening edge cases, legal/RTA questions, complaints, anything touching protected grounds → human, immediately) is enforced by the application, and Lisa is instructed never to state screening outcomes, negotiate, or give legal opinions. When she escalates, she drafts a suggested reply so the human's job is one tap, not a blank page.

**Everything is logged.** Every prompt in and message out is stored verbatim. If a prospect ever claims "your assistant told me X," we can pull the exact exchange.

## 8. Voice-First and Multi-Channel Methods

Prospects don't pick our channel; they use theirs. The module treats email, SMS, voicemail, and web chat as *surfaces of one conversation*:

- **Normalization.** Whatever the channel, an inbound message becomes the same internal shape: prospect, channel, content, timestamp — appended to one unified thread. Lisa reasons over the thread, not the channel.
- **Voice.** Inbound calls that hit voicemail get transcribed via RingCentral; the transcription enters the thread like any message, and Lisa follows up on the caller's preferred reply channel (usually SMS). Voice is asynchronous in v1 — Lisa doesn't hold live phone conversations yet, but the architecture (thread-based, channel-agnostic) means a live voice channel later is an add-on, not a rebuild.
- **Deduplication.** The same human arrives as an email lead Monday and a text Wednesday. Matching on phone/email/name fuzziness merges them into one prospect record — otherwise Lisa treats one person as three and embarrasses us.
- **Channel etiquette lives in config.** SMS answers are short; emails can carry attachments and tour links; the web chat widget can show rich cards. Same brain, channel-appropriate manners.

## 9. How to Work with Claude Code (your day-to-day)

- **Work in small increments.** Ask for one piece, run it, understand it, commit it (Git commit = a saved snapshot you can always return to). Small steps beat big bangs, especially while learning.
- **Make Claude explain.** It's instructed to teach as it builds — hold it to that. If any line of code is mysterious, ask "explain what this does and why" before moving on. There are no dumb questions, only unread audit logs.
- **Run the tests.** The project will have automated tests — especially for the state machine and the meeting gate. `npm test` before and after changes. Green tests are your safety net.
- **Mocks first, live keys later.** You'll build the whole pipeline against fake adapters. Treat the day we plug in real Yardi/SingleKey credentials as a ceremony: double-check secrets handling, confirm you're pointed at sandboxes, and never test against production data.
- **Confirm before destructive actions.** Database migrations, deletions, anything touching real data — Claude is told to warn you; take the warning seriously and read what it's about to do.
- **When stuck, describe symptoms.** "The screening webhook returns 401" gets a fast fix; "it's broken" doesn't. Copy the exact error message into the chat.

## 10. Vocabulary Cheat Sheet

| Term | Plain meaning |
|---|---|
| API | A defined way for one program to ask another to do something |
| REST / JSON | The common style and text format most web APIs use |
| JWT | A signed, tamper-proof note proving who a user is and what they may do |
| JWKS | The published public keys used to verify JWT signatures |
| iframe | A web page embedded inside another web page |
| postMessage | The safe channel for a page and its iframe to exchange messages |
| State machine | Code that enforces legal stages and legal transitions — the pipeline's spine |
| Adapter / mock | One file that talks to an external service / a fake version for testing |
| Webhook | An external service calling us when something happens (vs. polling: us asking repeatedly) |
| Queue / dead letter | Retry system for failed calls / the list of calls that kept failing |
| Migration | A scripted, versioned change to the database's structure |
| Secret manager / env var | Where credentials live so they never appear in code |
| Service principal | The module's own identity for accessing Microsoft services |
| Least privilege | Every identity gets the minimum access it needs, nothing more |
| Audit log | The permanent record of who did what, when |
| Multi-tenancy | One system serving multiple isolated customers (here: buildings/owners) |
| PIPEDA | Canada's federal privacy law — collect less, keep it briefly, protect it well |

---

*Suggested reading order: skim once end-to-end, then re-read §2 and §6 carefully — architecture and security are the two sections everything else builds on. Then start your first Claude Code session and let it walk you through the repo skeleton.*
