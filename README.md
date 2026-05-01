# FinAgent Analytics v2.0 — Recovery-Driven Architecture

**A metadata-driven, backloop-powered semantic analytics system with human review checkpoints.**

---

## Overview

This is a complete redesign of the analytics platform from a **linear pipeline** to a **recovery-driven orchestrator** with built-in feedback loops, failure classification, and human-in-the-loop checkpoints.

### Key Principles

1. **Failures become evidence** — Each failure feeds back into planning
2. **Metadata-driven** — Datasets onboarded via semantic contracts, not code edits
3. **Bounded recovery** — Intelligent retries with budget tracking
4. **Human checkpoints** — Escalation only when truly needed (not for every query)
5. **API-first** — Complete separation of backend orchestration and frontend UI

---

## Architecture

### Control Flow

```
User Question
    ↓
┌─────────────────────────────┐
│ Intent Router               │
│ (analytics vs general)      │
└──────┬──────────────────────┘
       │
       ├─→ [GENERAL] → LLM Reply → END
       │
       └─→ [ANALYTICS]
           ↓
    ┌──────────────────────┐
    │ Dataset Resolver     │
    │ Load manifest & schema
    └──────┬───────────────┘
           ↓
    ┌──────────────────────┐
    │ Planner              │◄─┐ (Backloop: retry with failure feedback)
    │ Extract metric/dims  │  │
    └──────┬───────────────┘  │
           ↓                   │
    ┌──────────────────────┐  │
    │ SQL Validator        │──┤ (Confidence low? Retry planning)
    │ Check schema safety  │  │
    └──────┬───────────────┘  │
           ↓                   │
    ┌──────────────────────┐  │
    │ Query Executor       │──┤ (Execution failed? Retry planning)
    │ Run on Synapse       │  │
    └──────┬───────────────┘  │
           ↓                   │
    ┌──────────────────────┐  │
    │ Result Critic        │──┤ (Empty/poor result? Retry planning)
    │ Quality assessment   │  │
    └──────┬───────────────┘  │
           ↓                   │
    ┌──────────────────────┐  │
    │ Chart Planner        │  │
    │ Choose visualization │  │
    └──────┬───────────────┘  │
           ↓                   │
    ┌──────────────────────┐  │
    │ Answer Formatter     │  │
    │ Build response       │  │
    └──────┬───────────────┘  │
           ↓                   │
         [END]                 │
                               │
    ┌──────────────────────┐  │
    │ Human Review Queue   │←─┘ (Retry budget exhausted)
    │ Escalate for approval│
    └──────────────────────┘
```

---

## Components

### Backend

#### Core Orchestration
- **`agents/backloop_orchestrator.py`** — Main LangGraph workflow with all nodes and routing
- **`failure_broker.py`** — Capture, classify, and summarize failures
- **`human_review.py`** — Review request management and approval workflows

#### Semantic Layer
- **`models/manifest.py`** — Dataset manifest schema and failure models
- **`dataset_registry.py`** — Cosmos-backed registry of approved datasets
- **`semantic_resolver.py`** — Fuzzy matching of user terms to metrics/dimensions
- **`schema_mapper.py`** — Auto-mapping raw schema to semantic definitions

#### API & Config
- **`api_v2.py`** — FastAPI routes for chat, reviews, datasets, traces
- **`main.py`** — App initialization
- **`settings.py`** — Configuration (unchanged from v1)

#### Storage
- **Azure Cosmos DB** containers:
  - `dataset_manifests` — Semantic contracts
  - `sessions` — User sessions (from auth)
  - `failure_logs` — Structured failure records
  - `review_requests` — Human review queue
  - `query_cache` — Results (from synapse.py)

### Frontend

#### Components
- **`Chat.svelte`** — Main chat interface, integrates with new backloop API
- **`Trace.svelte`** — Enhanced execution trace showing backloops and failures
- **`Review.svelte`** — Full human review UI (modal) with approve/reject
- **`Chart.svelte`** — Placeholder for D3-based visualizations

#### API Client
- **`api.js`** — New client functions for chat, datasets, reviews, failures

---

## Key Features

### 1. Backloop Recovery

When validation fails, SQL is risky, execution fails, or results are poor:
- Failure is classified and logged
- Feedback is added to planner context
- Planner gets another attempt with explicit failure reason
- Budget limited (default: 3 retries before escalation)

**Example**: "SQL syntax invalid → Feed error back → Planner simplifies query → Try again"

### 2. Metadata-Driven Datasets

Datasets are no longer hardcoded. Each has a **manifest** defining:
- **Metrics** (what to measure): id, aggregation, column, aliases, validity scope
- **Dimensions** (how to group): id, cardinality, hierarchy, aliases
- **Time dimensions**: grain, aliases
- **Policies**: which joins allowed, which filters need approval
- **Status**: draft/approved/restricted

New datasets → Create manifest → Human approval → Auto-available to agents

### 3. Semantic Resolution

User says "employee count by dept" → System:
1. Resolves "employee count" → metric `headcount` (confidence 0.95)
2. Resolves "dept" → dimension `department` (confidence 0.98)
3. Checks validity (is `department` allowed for `headcount`?)
4. If ambiguous or low confidence, asks for clarification

### 4. Human Review Checkpoints

Automatically escalate when:
- Retry budget exhausted
- Confidence too low after retries
- Restricted metrics/filters involved
- Schema mapping ambiguous
- Result quality severely degraded

Review UI shows:
- Original question
- Failure history
- Current plan
- Last execution attempt
- Approval authority can reject or approve with optional modifications

### 5. Structured Failure Logging

Every failure recorded with:
- Type (e.g., `sql_syntax_invalid`, `result_empty`, `confidence_low`)
- Description and location (which node)
- Recovery suggestion (actionable hint)
- Context (what was attempted)
- Timestamp

Can replay failure chain in UI or use for ML-driven improvements.

---

## API Endpoints (v2)

### Chat
```
POST /chat
{
  "question": "Show headcount by department",
  "dataset_id": "workforce_current",
  "session_id": "optional-session-id"
}

Response:
{
  "answer": { /* analytics or general response */ },
  "trace": [ /* execution stages */ ],
  "review_required": false,
  "review_id": "optional-uuid"
}
```

### Datasets
```
GET /datasets                          # List approved datasets
GET /datasets/{dataset_id}             # Get manifest
POST /datasets/{dataset_id}/approve    # Admin: approve manifest
GET /schema/{dataset_id}               # Get physical schema for dataset
```

### Human Review
```
GET /reviews/pending                   # List pending reviews
GET /reviews/{review_id}               # Get specific review
POST /reviews/{review_id}/approve      # Approve with optional changes
POST /reviews/{review_id}/reject       # Reject with comments
```

### Debugging
```
GET /session/{session_id}/failures     # Get failure history for session
GET /trace/{session_id}                # Get execution trace
GET /health                            # Health check
```

---

## Setup & Usage

### Prerequisites
```
Python 3.10+
Azure Synapse Analytics
Azure Cosmos DB
Azure OpenAI (GPT-4 and GPT-3.5)
Microsoft Entra ID (for auth)
```

### Install Dependencies
```bash
cd backend
pip install -r requirements.txt
```

### Environment Variables
```
# (Copy from .env template, no changes needed for v2)
AZURE_OPENAI_API_KEY=...
SYNAPSE_SERVER=...
COSMOS_DB_URL=...
ENTRA_TENANT_ID=...
# ... etc
```

### Run Backend
```bash
cd backend
python main.py
# Listens on http://localhost:8000
```

### Run Frontend
```bash
cd frontend
npm run dev
# Listens on http://localhost:3000
```

### Seed Example Datasets
```bash
python -c "from fixtures.example_manifests import seed_example_manifests; seed_example_manifests()"
```

---

## Dataset Onboarding Workflow

### Step 1: Create Manifest Draft
```python
from schema_mapper import auto_map_schema_to_manifest

# Auto-generate from raw schema
manifest = auto_map_schema_to_manifest(
    dataset_id="sales_2024",
    table_name="transactions",
    columns_metadata={
        "transaction_id": ("bigint", False, 1000000),
        "amount": ("decimal", False, 100000),
        "product": ("string", False, 500),
        "region": ("string", False, 10),
        "transaction_date": ("date", False, 365),
    },
    owner="Sales Analytics",
    owner_email="sales@company.com"
)
```

### Step 2: Refine & Enrich (Manual)
```python
# Adjust metrics, dimensions, policies, aliases, hierarchy
manifest.metrics["revenue"].restricted = True
manifest.metrics["revenue"].unit = "USD"
manifest.dimensions["region"].hierarchy = ["north", "south", "east", "west"]
```

### Step 3: Register
```python
from dataset_registry import get_registry

registry = get_registry()
registry.register_manifest(manifest)
print(f"Registered {manifest.id} (pending approval)")
```

### Step 4: Human Approval
```python
# Admin approves via API or UI
registry.approve_manifest("sales_2024", approved_by="admin@company.com")
```

### Step 5: Available to Agents
```
POST /chat
{
  "question": "What is revenue by region?",
  "dataset_id": "sales_2024"
}
```

---

## Backloop Behavior Examples

### Example 1: Low Confidence Plan
```
Q: "Show me something about workers"
Planner: confidence=0.4 (ambiguous, could mean "headcount", "salary", "tenure")
Validator: Rejects (confidence < 0.6)
Planner (2nd attempt): Uses feedback "term was ambiguous"
Planner: Asks user via system message for clarification
Escalates to review if still unclear
```

### Example 2: Empty Result Recovery
```
Q: "Headcount in Narnia"
Plan: metric=headcount, dimension=location, filter=location IN ("Narnia")
Execute: Returns 0 rows
Critic: "Result is empty"
Planner (2nd attempt): Uses feedback "location filter returned no data"
Planner: Expands filter to nearby locations or removes filter
Execute: Returns sensible data
Success
```

### Example 3: Budget Exhaustion
```
Q: "Show me the foobar metric"
Attempt 1: metric "foobar" not found → Planner retries
Attempt 2: Suggests "foo_bar", low confidence → Validator rejects
Attempt 3: Simplifies plan but still unsure → Critic disagrees
Retries exhausted (3/3)
Escalates to human review
Review queue notifies analyst
Analyst approves or clarifies
```

---

## Configuration & Tuning

### Retry Budget
```python
# In backloop_orchestrator.py or state init
retry_budget = {
    "max_retries": 3,  # Increase for complex queries
    "retries_used": 0,
    "failures": [],
    "exhausted": False
}
```

### Confidence Thresholds
```python
# In backloop_orchestrator.py nodes
if plan_confidence < 0.6:  # Lower = more lenient
    # Reject plan, retry
```

### Auto-Mapper Patterns
```python
# In schema_mapper.py
MEASURE_PATTERNS = [
    r'.*_amount$', r'.*_count$', ...  # Add custom patterns
]
```

---

## Monitoring & Observability

### Failure Dashboard
```
GET /session/{session_id}/failures
{
  "total": 3,
  "types": {
    "confidence_low": 2,
    "result_empty": 1
  },
  "locations": {
    "planner": 2,
    "critic": 1
  },
  "primary_failure": "confidence_low",
  "recovery_actions": [...]
}
```

### Trace Visualization
```
Trace panel shows:
- Each execution stage with timestamps
- Backloop count
- Failure markers with types
- Total elapsed time
- Recovery suggestions
```

### Review Stats
```python
from human_review import get_review_manager

manager = get_review_manager()
stats = manager.get_review_stats()
# { "pending": 5, "approved": 42 }
```

---

## Migration from v1

### Backward Compatibility
- Original `api.py` removed
- Original `agents/analytics.py` and `orchestrator.py` removed
- All endpoints use new v2 API
- Session/auth model unchanged

### Data Migration
- Existing query cache remains in Cosmos
- Sessions automatically compatible
- No user data loss

---

## Future Enhancements

1. **ML-based confidence** — Train model on approved vs rejected plans
2. **Failure prediction** — Pre-emptively simplify risky queries
3. **Schema evolution** — Auto-detect and adapt to schema changes
4. **Multi-dataset joins** — Cross-dataset semantic resolution
5. **Natural language generation** — Answer summaries as prose
6. **Audit trail** — Full lineage from question to final answer

---

## File Structure

```
backend/
├── main.py                        # App entry point (v2)
├── api_v2.py                      # FastAPI routes (v2)
├── settings.py                    # Configuration
├── backloop_orchestrator.py        # Main graph
├── failure_broker.py              # Failure management
├── human_review.py                # Review workflow
├── dataset_registry.py            # Manifest storage
├── semantic_resolver.py           # Term resolution
├── schema_mapper.py               # Auto-mapping
├── agents/
│   └── backloop_orchestrator.py   # (same as above)
├── models/
│   ├── __init__.py
│   └── manifest.py                # Semantic contracts
├── fixtures/
│   ├── __init__.py
│   └── example_manifests.py       # Example datasets
├── utils/
│   └── semantic.py                # (unchanged from v1)
├── synapse.py                     # (unchanged from v1)
├── auth.py                        # (unchanged from v1)
└── requirements.txt

frontend/
├── src/
│   ├── components/
│   │   ├── Chat.svelte            # (updated for v2)
│   │   ├── Trace.svelte           # (new)
│   │   ├── Review.svelte          # (new)
│   │   └── Chart.svelte           # (updated)
│   ├── layouts/
│   │   └── Base.astro
│   ├── pages/
│   │   └── index.astro
│   └── styles/
│       └── style.css
├── public/
│   ├── script.js                  # (unchanged from v1)
│   └── api.js                     # (new v2 client)
├── astro.config.js
├── tsconfig.json
└── package.json
```

---

## License & Contact

Internal use only.

For questions or issues, contact the engineering team.

---

**Version 2.0.0** — May 2026  
Recovery-driven, metadata-powered analytics with human-in-the-loop checkpoints.
