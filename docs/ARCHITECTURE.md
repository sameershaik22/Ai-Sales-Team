# Architecture (`docs/ARCHITECTURE.md`)

**Authoritative Spec:** [docs/SPEC.md](SPEC.md) §4

## End-to-end architecture

```mermaid
flowchart TD
    user[Business user]:::implemented --> web[Next.js web app<br/>apps/web]:::implemented
    web --> api[FastAPI API<br/>auth and tenant context]:::implemented
    api --> director[AISalesDirector<br/>natural-language command to plan JSON]:::implemented
    director --> validator[DirectorPlanValidator<br/>deterministic validation]:::implemented
    validator --> managers[Department managers<br/>Lead Gen / Outreach / Sales Calling / CRM Operations]:::implemented
    managers --> runtime[Shared AgentRuntime<br/>agent_definitions registry]:::implemented
    runtime --> mockllm[Mock LLM<br/>deterministic JSON]:::mocked
    runtime -. provider-dependent .-> gemini[Gemini / real LLM provider]:::provider
    managers --> gates[ComplianceGuard and ApprovalGate<br/>BudgetGovernor and kill switch]:::implemented
    gates --> outbox[(outbox_events)]:::implemented
    outbox --> worker[outbox_worker.py<br/>polling worker]:::implemented
    worker --> mockchannels[Mock email / voice / calendar<br/>simulated replies]:::mocked
    worker -. deferred .-> realchannels[Real email / voice / calendar providers]:::deferred
    worker -. deferred .-> celery[Celery and Redis<br/>Tier 2 DLQ and distributed locks - Phase 8]:::deferred
    api --> db[(PostgreSQL 16 and pgvector<br/>RLS tenant tables)]:::implemented
    managers --> db
    worker --> db
    db --> crm[Internal CRM<br/>leads / deals / pipeline]:::implemented
    crm -. deferred .-> extcrm[External CRM sync<br/>HubSpot / Salesforce]:::deferred
    api --> audit[Audit log and approvals]:::implemented
    classDef implemented fill:#d9f2e3,stroke:#1b7f4d,color:#102a1c;
    classDef mocked fill:#fff3cd,stroke:#b8860b,color:#3d2e00;
    classDef provider fill:#dbeafe,stroke:#2563eb,color:#172554;
    classDef deferred fill:#e5e7eb,stroke:#6b7280,color:#111827,stroke-dasharray:5 5;
```

| Style | Meaning |
| --- | --- |
| Green / solid | Implemented in the current modular monolith |
| Yellow | Mocked or simulated; the default demo path makes no real send or spend |
| Blue / dotted | Provider-dependent; requires a configured external provider and credentials |
| Grey / dashed | Deferred to a later phase |

Agents suggest JSON only and have no direct send, call, or delete tools: every external side effect passes through the deterministic gates above. LinkedIn and social outreach remain draft-only and disabled by policy, so they are not drawn as sending channels.

## Modular Monolith Stack
- **Frontend (`apps/web`):** Next.js 14 App Router, TypeScript, Tailwind CSS, TanStack React Query, Lucide icons, Recharts.
- **Backend (`apps/api`):** Python 3.12, FastAPI, Pydantic v2, SQLAlchemy 2.0, Alembic.
- **Database:** PostgreSQL 16 with `pgvector` (`Vector(1536)` embeddings), non-privileged `app_user` runtime connections, `FORCE ROW LEVEL SECURITY` on all 39 tenant-scoped tables.
- **Coordinator & Agent Runtime:** `AISalesDirector` parses natural-language commands into JSON, validated deterministically by `DirectorPlanValidator` before persisting drafts/approvals. One shared `AgentRuntime` executes agent definitions from `agent_definitions` (`registry.py`), using versioned prompts under `apps/api/prompts/v1.0.0/`.
- **Deterministic Gates:** Every external side effect passes through `ComplianceGuard.can_send`, `ApprovalGate`, and `BudgetGovernor`. LLMs suggest JSON only and have no direct send/call/delete tools.
- **Event & Background Execution:** Phase 1 uses the relational `outbox_events` table and `outbox_worker.py` polling worker. Celery + Redis and Tier 2 DLQ/distributed locks are deferred to Phase 8.
