# VeriClaim — Team Plan (2 people, deadline Sat 12 Dec 2026, 12:00)

> Target: **Intermediate level**, built so Advanced features can be added one at a time.
> Rule of thumb: *a complete, measured pipeline beats a wide, shallow one.*
> Internal working document: remove `docs/internal/` before final delivery.
> Companion document: [PIPELINE.md](../PIPELINE.md) explains every stage in depth.

---

## 1. Scope

### Must have (Intermediate — what we are graded on first)
| # | Capability | Done when |
|---|---|---|
| M1 | Claim ingestion + validation | Bad/missing input produces an `invalid_input` state, never a crash |
| M2 | **2 modalities**: form + document (repair estimate) | Both write evidence into the EvidenceStore |
| M3 | EvidenceStore (typed, validated) | Every store validates against `contracts/evidence-store.schema.json` |
| M4 | Contract RAG with clause citations | Correct clauses retrieved for the 4 reference cases |
| M5 | Explainable fraud score | Score in [0,1] plus a list of named signals that point to evidence |
| M6 | Rule-based decision + routing | The 4 reference cases give the expected decision and route |
| M7 | Citation validator | Any decision that cites a non-existent id is rejected |
| M8 | Tests + metrics | pytest on the 4 cases + ≥1 perturbation; `results/metrics.json` |

### Should have (Advanced features, in priority order)
1. **Image modality** (3rd modality): damage zone and severity → cross-checked against the form and document.
2. **Blind arbiter**: the arbiter physically cannot reach the raw files; a test proves it.
3. **Perturbation test generator** + held-out split + automatic report.
4. **Consistency auditor** with conflict detection across modalities.
5. **Settlement letter** (template first, LLM optional).
6. **Review UI** (Streamlit) showing evidence, decision, citations and fraud signals.

### Won't have (documented as limitations)
Audio agent, zero-shot domain routing (auto only), Supabase persistence, Next.js portals, a trained tabular fraud model (unless time is left over).

---

## 2. Team split

The split follows the **EvidenceStore boundary**, the most important line in the architecture.
Everything *before* the store reads raw files; everything *after* reads only the store.
Each of you owns one side, and the schema is the contract between you.

```
            PERSON A — "Perception"                 PERSON B — "Reasoning"
  raw files ──► ingestion ──► specialist agents ──► EvidenceStore ──► contract RAG
                orchestrator   (form, document,          │            fraud aggregator
                               image)                    │            consistency auditor
                                                         │            arbiter + citation validator
                                                         │            letter
                perturbation generator ◄──── evaluation harness ────► metrics + report
```

### Person A — Perception & Pipeline
| Area | Main concepts learned |
|---|---|
| Repo skeleton, packaging, CI | Python packaging, GitHub Actions, pre-commit |
| Claim loader + validator | Pydantic validation, error states, defensive I/O |
| Orchestrator (state machine) | Deterministic orchestration, retries, timeouts, graceful degradation |
| Form agent + policy agent | Structured-data → evidence mapping, stable evidence IDs (the policy agent puts coverage/deductible into the store so the arbiter can stay blind) |
| Document agent | Text/PDF extraction, regex + LLM fallback, confidence scoring |
| Image agent (VehiDE) | Computer vision: zero-shot CLIP → fine-tuned YOLO, evaluation with mAP/accuracy |
| Perturbation generator | Synthetic test generation, label-transfer rules |
| Demo UI (day 3) | Streamlit, presenting traceability |

### Person B — Reasoning & Evaluation
| Area | Main concepts learned |
|---|---|
| Contract chunker + hybrid retriever | RAG: section-aware chunking, BM25, dense embeddings, fusion, reranking |
| Fraud aggregator | Feature engineering, explainable scoring (noisy-OR), thresholds |
| Consistency auditor | Cross-modal conflict detection |
| Arbiter (rules + optional LLM explanation) | Policy engines, rule ordering, structured LLM output |
| Citation validator | Guarding against hallucinated sources, retry-and-reject loops |
| Letter writer | Grounded templated generation |
| Metrics + report | Classification metrics, confusion matrices, latency p95, honest reporting |

### Shared (pair-programmed — the high-leverage parts)
- **Day 0 schema session**: Pydantic models for `Claim`, `Evidence`, `EvidenceStore`, `AgentResult`, `Decision` (§5).
- **Evidence ID naming convention** (see PIPELINE.md §3).
- **Integration checkpoints** (§4) and the final demo rehearsal.
- **Blind authoring of held-out cases**: A writes test cases for B's logic and B writes them for A's agents, *without looking at the other person's code*. This is the most honest evaluation you can get in 3 days.

### How you unblock each other from hour one
B must not wait for A's agents. On day 0, commit **fixtures**:
`tests/fixtures/evidence_store/CLM-SYN-00{1..4}.json`, hand-written EvidenceStores (start from `data/sample-claim/expected-evidence-store.json`).
B builds the whole reasoning side against these fixtures. Once A's agents produce real stores, a test checks that the **real stores match the fixtures**. That test is your integration contract.

---

## 3. Timeline

Times are local. Every milestone ends with a **merge to `main` + green CI + a 10-minute sync**.

```mermaid
gantt
    dateFormat  YYYY-MM-DD HH:mm
    axisFormat  %a %H:%M
    section Shared
    M0 Kickoff + schemas + skeleton      :m0, 2026-12-09 19:00, 4h
    section Person A
    Loader, validator, form agent         :a1, 2026-12-10 09:00, 4h
    Document agent                        :a2, after a1, 3h
    Orchestrator + error states           :a3, after a2, 3h
    Image agent (CLIP baseline)           :a4, 2026-12-11 09:00, 5h
    Perturbation generator                :a5, after a4, 3h
    Streamlit demo                        :a6, after a5, 3h
    section Person B
    Contract chunker + BM25/dense RAG     :b1, 2026-12-10 09:00, 4h
    Fraud signals + scorer                :b2, after b1, 3h
    Arbiter + citation validator          :b3, after b2, 3h
    Consistency auditor + letter          :b4, 2026-12-11 09:00, 4h
    Eval harness + metrics report         :b5, after b4, 4h
    LLM explanation (optional)            :b6, after b5, 3h
    section Milestones
    M1 walking skeleton                   :milestone, 2026-12-10 13:00, 0h
    M2 4 reference cases green            :milestone, 2026-12-10 22:00, 0h
    M3 feature freeze                     :milestone, 2026-12-11 22:00, 0h
    M4 code freeze + rehearsal            :milestone, 2026-12-12 09:00, 0h
    Submission (buffer 1h)                :milestone, 2026-12-12 11:00, 0h
```

| Milestone | When | Exit criteria |
|---|---|---|
| **M0 Kickoff** | Wed 9, evening | Repo skeleton, CI green, schemas merged, fixtures committed, issues created |
| **M1 Walking skeleton** | Thu 10, 13:00 | `vericlaim run CLM-SYN-001` goes end to end with *stub* logic and prints a decision JSON |
| **M2 Reference cases** | Thu 10, 22:00 | All 4 reference cases give the expected decision, route and citations in CI |
| **M3 Feature freeze** | Fri 11, 22:00 | Image agent, perturbation eval, metrics report and demo UI merged. After this: **bug fixes and docs only** |
| **M4 Code freeze** | Sat 12, 09:00 | Rehearsed demo (×2), slides, `SUBMISSION.md` checklist done |
| **Submit** | Sat 12, **11:00** | Pushed to `team-XX` on the central repo, 1 hour before the real deadline |

> **Why build a walking skeleton first?** Integration is where hackathon projects die. Make the *whole* chain
> run with dumb stubs before making any single part smart. From then on, every improvement can be
> measured end to end.

### Scope cut-offs (decide now, not at 3 a.m.)
- Image agent not producing useful output by **Fri 14:00** → keep the CLIP baseline, document the limitation, move on.
- LLM not set up and working by **Fri 16:00** → ship the deterministic template versions (they are the default anyway).
- Anything not merged by **M3** does not ship.

---

## 4. Professional workflow

### 4.1 Git
- `main` is protected: no direct pushes, PRs only, CI must pass, 1 approval from the teammate.
- Short-lived branches: `feat/<area>-<topic>`, `fix/...`, `test/...`, `docs/...`
  (e.g. `feat/rag-hybrid-retriever`). Aim for less than half a day of work per branch.
- **Squash merge**, with a [Conventional Commit](https://www.conventionalcommits.org) title:
  `feat(fraud): add estimate-before-incident signal`.
- Review turnaround: **< 30 minutes** during working hours. Small PRs make this possible.
- Final delivery: push `main` to the `team-XX` branch of the central repo (see `COLLABORATION.md`).

### 4.2 PR template (`.github/pull_request_template.md`)
```markdown
## What / Why
## How to test
## Evidence (test output, metrics delta, screenshot)
## Checklist
- [ ] Tests added/updated  - [ ] Schema unchanged OR both approved
- [ ] No secrets / real data  - [ ] Docs/ADR updated if a design choice changed
```

### 4.3 CI (GitHub Actions, on every PR)
1. `ruff check` + `ruff format --check`
2. `pytest -m "not slow"`: unit tests + the 4 reference cases, **with LLM disabled** (`VERICLAIM_LLM=off`)
3. Schema check: every generated EvidenceStore validates against the JSON Schema
4. Secret scan (`gitleaks`)

The `slow` marker (image model, real LLM) runs locally and before each milestone.

### 4.4 Issue tracking
A GitHub Project board with columns *Backlog → Ready → In progress → Review → Done*, and one GitHub milestone per M0–M4.
Every issue states **acceptance criteria**, for example:
> *Fraud: estimate-before-incident signal.* **AC:** fires on CLM-SYN-003, not on 001;
> signal cites `ev-doc-estimate-date` and `ev-form-incident-date`; unit test added.

### 4.5 Definition of Done
Code merged · tests pass in CI · new evidence ids documented · metrics unchanged or better (or the drop is explained in the PR) · no TODO left without an issue.

### 4.6 Architecture Decision Records (`docs/adr/`)
One short file per significant choice: **Context → Decision → Consequences**. These are excellent material for the
Q&A at the presentation. Write these on day 0/1:
- `0001-deterministic-orchestrator.md`: code decides the steps, not an LLM.
- `0002-rule-based-arbiter-llm-only-explains.md`
- `0003-evidence-id-convention.md`
- `0004-hybrid-retrieval-bm25-dense.md`
- `0005-noisy-or-fraud-score.md`
- `0006-local-llm-optional-deterministic-fallback.md`

### 4.7 Sync rituals
- **Stand-ups (10 min)** at 09:00, 14:00 and 21:00: what's done, what's next, what's blocking.
- **Schema changes** need both people's approval in the PR. The schema is the contract between you.
- Keep a shared `docs/JOURNAL.md` (one line per decision or surprise). It makes writing the limitations section easy at the end.

---

## 5. Contracts to agree on during day 0

```python
# src/vericlaim/schemas/evidence.py  (sketch — finalize together)
class SourceType(str, Enum): form="form"; image="image"; pdf="pdf"; audio="audio"; contract="contract"

class Evidence(BaseModel):
    evidence_id: str = Field(pattern=r"^ev-[a-z0-9-]+$")
    source_type: SourceType
    source_ref: str            # "claim.json#/incident/date", "repair-estimate.txt#L4"
    claim: str                 # human-readable statement
    confidence: float = Field(ge=0, le=1)
    attributes: dict[str, Any] = {}
    produced_by: str           # agent name + version  (extension field)

class AgentStatus(str, Enum):
    ok="ok"; low_quality="low_quality"; extraction_failed="extraction_failed"
    invalid_input="invalid_input"; skipped="skipped"; error="error"

class AgentResult(BaseModel):
    agent: str; status: AgentStatus
    evidences: list[Evidence] = []
    errors: list[str] = []
    latency_ms: float

class Decision(BaseModel):
    claim_id: str
    decision: Literal["covered", "not_covered", "undetermined"]
    route: Literal["automatic", "human_review", "fraud_review"]
    fraud_score: float; fraud_signals: list[FraudSignal]
    eligible_amount_eur: float | None
    citations: list[str]          # ev-* ids AND clause ids (C-0x)
    confidence: float
    needs_human_review: bool
    explanation: str
    status_trail: list[str]       # e.g. ["ok", "needs_human_review"]
```

Every agent implements the same interface. This is what makes the orchestrator generic:
```python
class Agent(Protocol):
    name: str
    def applies_to(self, claim: Claim) -> bool: ...
    def run(self, claim: Claim, files: FileAccess) -> AgentResult: ...
```

---

## 6. Proposed repository layout

```text
pyproject.toml              # deps, ruff, pytest config
src/vericlaim/
  schemas/                  # claim.py, evidence.py, decision.py  (SHARED, change via joint PR)
  ingestion/                # loader.py, validator.py                          (A)
  agents/                   # base.py, form.py, document.py, image.py          (A)
  orchestrator.py           # state machine, retries, timing                   (A)
  contract/                 # chunker.py, retriever.py                         (B)
  fraud/                    # signals.py, scorer.py                            (B)
  consistency.py            #                                                  (B)
  arbiter/                  # rules.py, arbiter.py, citations.py               (B)
  letter.py                 #                                                  (B)
  llm.py                    # LiteLLM wrapper with "off" mode                  (B)
  tracing.py                # trace ids, JSON logs, optional Langfuse          (A)
  cli.py                    # `vericlaim run <claim>` / `vericlaim eval`        (A)
eval/
  perturb.py                # perturbation operators + label transfer          (A)
  run_eval.py, metrics.py   # metrics.json + REPORT.md                         (B)
  heldout/                  # blind-authored cases (A writes B's, B writes A's)
tests/
  fixtures/evidence_store/  # day-0 hand-written stores
  unit/  integration/
app/streamlit_app.py        # review/demo UI                                    (A)
results/                    # example-decision.json, metrics.json, REPORT.md
docs/                       # this plan, PIPELINE.md, adr/, JOURNAL.md
```

---

## 7. Tech choices (and why)

| Need | Choice | Why / alternative |
|---|---|---|
| Language, schemas | Python 3.11, Pydantic v2 | Same models for validation, JSON Schema export and the API |
| CLI / API | Typer CLI first; FastAPI wrapper if time allows | A CLI is enough for evaluation; an API is nice for the UI |
| LLM | **Local** via Ollama (e.g. `qwen2.5:7b-instruct`) behind LiteLLM, **optional** | The project sheet asks for a local model; the pipeline must work with `VERICLAIM_LLM=off` |
| Retrieval | `rank_bm25` + `sentence-transformers` (`BAAI/bge-small-en-v1.5` on CPU), RRF fusion | Hybrid retrieval handles both exact words ("mechanical") and paraphrases ("engine failure") |
| Vision | CLIP zero-shot baseline → YOLOv8n fine-tuned on VehiDE (Kaggle GPU notebook) | CLIP works in an hour on CPU; YOLO is the upgrade if time allows |
| Images in SVG | `cairosvg` to rasterize | The sample images are SVG |
| Fraud | Hand-weighted signals + noisy-OR | Explainable and measurable; a GBM on Kaggle data is a stretch goal |
| Tests | pytest (+ `hypothesis` for validators, optional) | |
| UI | Streamlit | One person can build it in half a day; Next.js would not be worth it in 3 days |
| Tracing | JSON logs with `trace_id`; Langfuse if keys are present | |

---

## 8. Risk register

| Risk | Likelihood | Mitigation |
|---|---|---|
| Integration fails late | High | Walking skeleton at M1, fixtures contract test |
| Vision model is useless on cartoon SVGs | High | Measure it on real VehiDE photos; document the SVG limitation honestly; the decision never depends on the image alone |
| Local LLM too slow or unavailable | Medium | Deterministic default path; LLM only explains or drafts text |
| Overfitting to 4 visible cases | High | Perturbation set + blind-authored held-out cases, reported separately |
| Ambiguity in expected citations (003: `C-04` in RESULTS_EXPECTATIONS vs `C-01`+`C-04` in expected-results.json) | Certain | Cite both; note it in the README |
| Scope creep | High | Cut-offs in §3, feature freeze at M3 |
| Secrets committed | Low | `.gitignore` already covers `.env`; gitleaks in CI |
| Exhaustion | High | Sleep ≥ 6h on Thursday night. Friday's bugs come from Thursday's 4 a.m. code |

---

## 9. Day 0 checklist (tonight, together, ~3–4h)

- [ ] Create the team repo/branch strategy, protect `main`, add each other as reviewers
- [ ] `pyproject.toml`, `src/` layout, ruff, pytest, pre-commit, GitHub Actions CI
- [ ] Pair on `schemas/` (§5) + JSON Schema compatibility test against `contracts/evidence-store.schema.json`
- [ ] Agree on the evidence ID convention (PIPELINE.md §3)
- [ ] Hand-write the 4 fixture EvidenceStores
- [ ] Create issues for M1/M2 with acceptance criteria, assign them
- [ ] Write ADR 0001–0003
- [ ] Install Ollama and pull a model *in the background*. Start the VehiDE download in the background too (2.35 GB)
