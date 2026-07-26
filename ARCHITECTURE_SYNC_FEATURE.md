# 🏗️ Architecture Sync — Feature Guide

> **In one line:** When someone changes the real infrastructure (Terraform), Architecture Sync **automatically notices it, reads the architecture document (SAD), and suggests the exact edits** needed to keep the document in sync — as a reviewable diff. Nothing is changed until a human approves.

This guide explains the whole feature in simple English, with diagrams, and lists **every file we added or edited** with the code and what it does.

---

## 1. Why does this feature exist? (The problem)

Our design pipeline normally flows **forward**:

```mermaid
flowchart LR
  D[🎨 Diagrams] --> S[📄 SAD Document] --> T[⚙️ Terraform Code] --> I[☁️ Real Infrastructure]
  classDef a fill:#e3f2fd,stroke:#1565c0,color:#0d47a1;
  class D,S,T,I a;
```

But after go-live, engineers keep **adding real infrastructure** directly in Terraform (a new queue, a new Lambda, a new database…). Nobody goes back to update the diagrams or the SAD. So the documents slowly **rot** — they no longer match reality.

**Architecture Sync is the reverse arrow** — it keeps the docs in sync with the code:

```mermaid
flowchart RL
  I[☁️ New Infra in Terraform] --> DET[🔍 Detect the change]
  DET --> SUG[🤖 Suggest SAD edits]
  SUG --> DOC[📄 SAD stays up-to-date]
  classDef b fill:#fff3e0,stroke:#e65100,color:#bf360c;
  class I,DET,SUG,DOC b;
```

**Everyday analogy:** It's like spell-check for your architecture docs — it watches your code, and whenever the code adds something new, it points at your document and says *"add this line here."* You click Accept.

---

## 2. The big picture (end-to-end)

```mermaid
flowchart TD
  A[👨‍💻 Engineer pushes a Terraform commit] --> B{🔔 Trigger}
  B -->|Webhook real-time| C[🧠 Detection]
  B -->|Polling / Scan button| C
  C --> D[📊 Compare old vs new Terraform<br/>resource-graph diff]
  D --> E{Real architectural change?}
  E -->|No cosmetic tag/memory| X[🚫 Ignore]
  E -->|Yes new/removed/rewired| F[💾 Save a Drift item]
  F --> G[🤖 Suggest SAD edits]
  G --> H[👀 Human reviews Accept/Edit/Reject]
  H --> I[✍️ Apply write-back]
  I --> J[📄 SAD updated in S3 + Confluence]
  I --> K[✅ Drift resolved]

  classDef trig fill:#ede7f6,stroke:#4527a0,color:#311b92;
  classDef det fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20;
  classDef sug fill:#e1f5fe,stroke:#0277bd,color:#01579b;
  classDef app fill:#fff8e1,stroke:#f9a825,color:#e65100;
  classDef stop fill:#ffebee,stroke:#c62828,color:#b71c1c;
  class B,C trig;
  class D,E,F det;
  class G,H sug;
  class I,J,K app;
  class X stop;
```

There are **3 big parts**:

| Part | What it does | Colour |
|---|---|---|
| **1. Detection** | Notices that Terraform added/removed real infrastructure | 🟢 Green |
| **2. Suggestion** | Reads the SAD and drafts the exact edits needed | 🔵 Blue |
| **3. Apply** | Writes the approved edit back to the SAD (S3 + Confluence) | 🟡 Yellow |

---

## 3. Part 1 — Detection (how we know infra changed)

### 3a. The trigger (two ways, both safe)

```mermaid
flowchart LR
  subgraph Real-time
    W[GitHub push webhook] -->|HMAC verified| R[run_detection]
  end
  subgraph Safety-net
    P[Scan button / scheduled poll] --> R
  end
  classDef t fill:#ede7f6,stroke:#4527a0,color:#311b92;
  class W,R,P t;
```

- **Webhook** = instant. GitHub calls us the moment you push. We check a secret signature (**HMAC**) so nobody can fake it.
- **Polling** = backup. A "Scan" button (and a schedule) checks the repo's latest commit. Works even if the webhook can't reach us.
- Both are **idempotent** — a commit is never processed twice, thanks to a saved marker (`last_seen_sha`).

> **HMAC in one line:** GitHub and our server share a secret password. GitHub "stamps" each message using it; our server re-makes the stamp and checks it matches. A hacker without the password can't fake the stamp.

### 3b. What counts as a "real" change (not the LLM's guess)

We compare the **old Terraform vs new Terraform** as a *graph of resources*, not as text. This is **pure code — no AI**:

```mermaid
flowchart LR
  O[Old .tf files] --> PO[Parse to resources]
  N[New .tf files] --> PN[Parse to resources]
  PO --> DIFF[Diff]
  PN --> DIFF
  DIFF --> ADD[➕ added]
  DIFF --> REM[➖ removed]
  DIFF --> MOD[✏️ modified]
  classDef d fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20;
  class O,N,PO,PN,DIFF,ADD,REM,MOD d;
```

Then a **cheap deterministic filter** decides importance:
- ➕ **Added / ➖ Removed** resource → always architectural.
- ✏️ **Modified** with cosmetic keys (`tags`, `memory_size`, `timeout`) → **ignore**.
- ✏️ **Modified** with important keys (`role`, `vpc_config`, `ingress`…) → architectural.
- Anything unclear → ask the LLM to classify.

**Key idea:** *Code decides WHAT changed. The LLM only decides what it MEANS.*

---

## 4. Part 2 — Suggestion (read SAD → suggest edits)

The SAD has ~10–16 sections (Summary, Security View, Infrastructure, Cost, NFRs…). Instead of dumping the whole document into the AI (which makes it "lose focus in the middle"), we do a **smart 3-stage flow**:

```mermaid
flowchart TD
  START[Drift: new SQS queue] --> T

  subgraph T[🟦 STAGE 1 — TRIAGE - LLM judge, parallel]
    direction LR
    B1[Headings 1-5] --> J1[Could change? Y/N]
    B2[Headings 6-10] --> J2[Could change? Y/N]
    B3[Headings 11-16] --> J3[Could change? Y/N]
  end

  T --> PICK[Sections marked YES<br/>e.g. Infra, Security, Cost, NFRs]

  subgraph E[🟩 STAGE 2 — DEEP EDIT - parallel]
    direction LR
    E1[Read full Infra section → edit]
    E2[Read full Cost section → edit]
    E3[Read full Security section → edit]
  end

  PICK --> E
  E --> V[🟨 STAGE 3 — VERIFY<br/>drop unjustified edits]
  V --> OUT[✅ Final suggestions<br/>diff shown to user]

  classDef s1 fill:#e1f5fe,stroke:#0277bd,color:#01579b;
  classDef s2 fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20;
  classDef s3 fill:#fff8e1,stroke:#f9a825,color:#e65100;
  class T,B1,B2,B3,J1,J2,J3,PICK s1;
  class E,E1,E2,E3 s2;
  class V,OUT s3;
```

**Simple explanation of the 3 stages:**

1. **Triage** — Split the section headings into small batches (5 at a time) and, **in parallel**, ask the AI for each heading: *"Could this section need a change for this?"* (yes/no). We're **inclusive** here — if maybe, say yes.
2. **Deep Edit** — For every "yes" section, **in parallel**, the AI reads that **one full section** and writes a **minimal edit** (or nothing, if it turns out no change is needed).
3. **Verify** — A final AI check drops any edit that isn't really justified.

**Result:** Completeness (Security, Cost, NFRs all get considered) **without noise** (only genuine edits survive).

> **Why parallel + batched?** Speed (many small AI calls at once) + accuracy (each call sees only a little text, so it never "gets lost in the middle" of a long document).

---

## 5. Part 3 — Apply (write the approved change back)

When the user clicks **Accept → Apply**, we write the change back and keep everything in sync. Importantly, we **never touch the diagram module** — only the SAD text.

```mermaid
flowchart TD
  A[User clicks Apply] --> B{Does this SAD have a session?}
  B -->|No uploaded/Confluence SAD| C[🆕 PROMOTE:<br/>create session + save SAD to S3]
  B -->|Yes module SAD| D[Update existing S3 SAD<br/>keep previous version]
  C --> E[🔗 Link session to the Terraform]
  D --> E
  E --> F[📤 Re-publish to Confluence<br/>new version]
  F --> G[✅ Mark drift resolved]

  classDef ap fill:#fff8e1,stroke:#f9a825,color:#e65100;
  classDef promo fill:#f3e5f5,stroke:#6a1b9a,color:#4a148c;
  class A,D,E,F,G ap;
  class C promo;
```

**The "promote" idea (important):**
An uploaded or external-Confluence SAD has **no session** in our system. So the first time we edit it, we:
1. Create a new **session** (a record of this SAD),
2. Save the SAD into **S3** as a proper `sad_structure.json` (like the normal generator does),
3. **Link** that session to the Terraform repo,
4. Leave **diagrams empty** (this SAD wasn't drawn by our module).

**Why re-publish to Confluence too?** If we edit only S3 but the Confluence page stays old, then next time we compare, it looks out-of-date again → the **same drift comes back**. So we update **both**, keeping them in sync.

```mermaid
flowchart LR
  BAD[Edit S3 only ❌] --> STALE[Confluence stays old] --> REDRIFT[😖 Drift comes back]
  GOOD[Edit S3 + republish Confluence ✅] --> SYNC[Both match] --> DONE[😀 Drift stays resolved]
  classDef bad fill:#ffebee,stroke:#c62828,color:#b71c1c;
  classDef good fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20;
  class BAD,STALE,REDRIFT bad;
  class GOOD,SYNC,DONE good;
```

---

## 6. Golden rules of the design

| Rule | Meaning |
|---|---|
| 🧮 **Code decides structure, AI decides meaning** | The diff and section boundaries are computed by code. The AI only judges relevance and writes wording. |
| 🔒 **AI on a short leash** | AI sees only one section at a time, must output strict JSON, and self-verifies. Less room to hallucinate. |
| 🎨 **Diagrams are never touched** | Write-back only edits SAD *text*. Diagram files/generation are untouched. |
| 🙋 **Human-in-the-loop** | Nothing is written until a person accepts. Every edit is reviewable and reversible. |
| 🔁 **Keep sources in sync** | S3 SAD and Confluence page are updated together, so drift doesn't reappear. |

---

## 7. Files we ADDED and EDITED (with code)

### 7a. Quick map

```mermaid
flowchart TD
  subgraph BE[⚙️ Backend]
    R[routers/arch_sync.py]
    S1[services/arch_ingest.py]
    S2[services/arch_drift_service.py]
    S3[services/repo_read_service.py]
    S4[services/webhook_verify.py]
    S5[services/arch_link_service.py]
    P1[prompts/arch_bifurcation_prompts.py]
    P2[prompts/arch_sad_amend_prompts.py]
    M[migrations x3]
  end
  subgraph FE[💻 Frontend]
    F1[pages/ArchitectureSyncPage.tsx]
    F2[services/archSyncApi.ts]
  end
  R --> S2 --> S1
  S2 --> S3 & S5 & P1 & P2
  R --> S4
  F1 --> F2 --> R
  classDef be fill:#e8eaf6,stroke:#283593,color:#1a237e;
  classDef fe fill:#e0f2f1,stroke:#00695c,color:#004d40;
  class R,S1,S2,S3,S4,S5,P1,P2,M be;
  class F1,F2 fe;
```

### 7b. NEW files (added)

| File | What it does |
|---|---|
| `backend/services/arch_ingest.py` | Parses Terraform (HCL) and diffs old vs new as a resource graph |
| `backend/services/repo_read_service.py` | Reads GitHub — latest commit, changed `.tf` files, registers webhook |
| `backend/services/webhook_verify.py` | Verifies the GitHub webhook signature (HMAC) |
| `backend/services/arch_link_service.py` | Stores/loads the link (which SAD ↔ which Terraform), locks, watermark |
| `backend/services/arch_drift_service.py` | The brain: detection + triage + edit + verify + apply |
| `backend/routers/arch_sync.py` | All the API endpoints |
| `backend/prompts/arch_bifurcation_prompts.py` | Prompt: is a change architectural or cosmetic? |
| `backend/prompts/arch_sad_amend_prompts.py` | Prompts: triage / section-edit / verify |
| `backend/migrations/*.py` (×3) | DB tables: `architecture_links`, `arch_drift_items`, webhook columns |
| `frontend/src/pages/ArchitectureSyncPage.tsx` | The UI: Scan, drift cards, suggestions, Accept/Apply |
| `frontend/src/services/archSyncApi.ts` | Frontend API client |

### 7c. EDITED files (existing)

| File | What we changed |
|---|---|
| `backend/routers/terraform_generator.py` | On push, save the link (SAD ↔ repo) + register webhook (`_record_arch_link`) |
| `backend/auth.py` | Added `arch-sync` module id |
| `backend/app.py` | Registered the `arch_sync` router |
| `frontend/src/App.tsx` | Added the `/architecture-sync` route |
| `frontend/src/components/dashboard/DriftAlignmentDashboard.tsx` | Added the "Architecture Sync" card |

---

## 8. The important code (explained simply)

### 🟢 Detection — resource-graph diff (`arch_ingest.py`)
```python
def diff_maps(old_map, new_map):
    old_keys, new_keys = set(old_map), set(new_map)
    added   = {k: new_map[k] for k in new_keys - old_keys}   # new resources
    removed = {k: old_map[k] for k in old_keys - new_keys}   # deleted resources
    modified = {k: ... for k in old_keys & new_keys if changed(k)}
    return {"added": added, "removed": removed, "modified": modified}
```
**Plain English:** compare the two sets of resources; whatever is only in "new" was added, only in "old" was removed.

### 🔵 Triage — LLM judge, batched + parallel (`arch_drift_service.py`)
```python
_TRIAGE_BATCH = 5   # headings per AI call

def _route_sections(sections, drift, user_id):
    batches = [sections[i:i+_TRIAGE_BATCH] for i in range(0, len(sections), _TRIAGE_BATCH)]
    picked = []
    # run all batches AT THE SAME TIME
    with ThreadPoolExecutor(max_workers=min(len(batches), 8)) as pool:
        for res in pool.map(lambda b: _triage_batch(b, drift, user_id), batches):
            for item in res:
                if item["could_change"]:          # AI said "yes, this section might change"
                    picked.append(item["number"])
    return {"sections": picked, ...}
```
**Plain English:** split headings into groups of 5, ask the AI about each group **in parallel**, collect the sections it flags.

### 🟩 Deep edit — one section, in parallel (`arch_drift_service.py`)
```python
targets = [by_num[n] for n in route["sections"]]
with ThreadPoolExecutor(max_workers=min(len(targets), 8)) as pool:
    for edits in pool.map(lambda sec: _edit_section(sec, drift, uid), targets):
        suggestions.extend(edits)     # each section edited independently, at the same time
```
**Plain English:** for each flagged section, the AI reads that one section and writes an edit — all sections at once.

### 🟡 Apply — promote + save + sync (`arch_drift_service.py`)
```python
def apply_sad_changes(drift_id, user_id, accepted):
    sections = _split_sad_into_sections(sad["content"])
    _apply_suggestions_to_sections(sections, accepted)      # put the new text in

    if not session_id:                                       # uploaded/Confluence SAD → PROMOTE
        session_id = str(uuid.uuid4())
        s3_put_object(_sad_key(session_id), sad_structure)   # save to S3 like the generator
        create_design_session(session_id, project_id, user_id, ...)
        arch_link_service.set_session(link_id, session_id)   # link it
    else:
        s3_put_object(_sad_key(session_id), sad_structure)   # update existing (keeps old version)

    if page_id:                                              # keep Confluence in sync
        svc.update_page(page_id, title, html, version)       # new version

    _set_drift_status(drift_id, "resolved", ...)             # done
```
**Plain English:** apply the text, create + save the SAD in S3 (making a session if needed), re-publish to Confluence, mark the drift done. Diagrams are never touched.

### 🔗 Link the SAD to the Terraform (`arch_link_service.py`)
```python
def set_session(link_id, session_id):
    UPDATE architecture_links
       SET session_id = %s, sad_source = 'module'
     WHERE id = %s
```
**Plain English:** remember which SAD (session) belongs to which Terraform repo.

### 🔒 Webhook signature check (`webhook_verify.py`)
```python
def verify_github_signature(raw_body, signature_header, secret):
    expected = "sha256=" + hmac.new(secret.encode(), raw_body, sha256).hexdigest()
    return hmac.compare_digest(expected, signature_header)   # fake requests fail here
```

### 🧹 Clean section titles (`arch_drift_service.py`)
```python
def _strip_leading_number(title):
    # "2. 2. Summary" -> "Summary"  (repeatedly strips leading "N.")
    while _LEADING_NUM_RE.match(title):
        title = _LEADING_NUM_RE.sub("", title, count=1)
    return title.strip()
```
**Plain English:** avoids section numbers piling up like "2. 2. Summary".

---

## 9. API endpoints (`routers/arch_sync.py`)

| Method | Route | What it does |
|---|---|---|
| `POST` | `/api/arch-sync/scan` | Manually scan linked repos for new infra |
| `POST` | `/api/arch-sync/commit-event` | GitHub webhook receiver (HMAC-verified) |
| `GET`  | `/api/arch-sync/pulse` | List open drift suggestions |
| `GET`  | `/api/arch-sync/links/{id}` | Link details + webhook status |
| `GET`  | `/api/arch-sync/drift/{id}` | One drift item |
| `GET`  | `/api/arch-sync/drift/{id}/sad` | The connected SAD's full text |
| `POST` | `/api/arch-sync/drift/{id}/suggest` | Triage → edit → verify → suggestions |
| `POST` | `/api/arch-sync/drift/{id}/apply` | Write approved edits back (S3 + Confluence) |

---

## 10. Data model (how things link)

```mermaid
erDiagram
  architecture_links ||--o| design_sessions : "session_id (optional)"
  architecture_links ||--o{ arch_drift_items : "link_id"
  design_sessions ||--|| S3_sad_structure : "sessions/{id}/sad/..."

  architecture_links {
    uuid id
    text repo_url
    text sad_confluence_page_id
    uuid session_id "set when SAD is a module SAD"
    text last_seen_sha "drift watermark"
  }
  arch_drift_items {
    uuid id
    text change_type "new_service / removed / rewire"
    text component_key "e.g. aws_sqs_queue.orders"
    text status "open / resolved"
  }
```

- **`architecture_links`** = one row per (SAD ↔ Terraform) pair. This is the anchor.
- **`session_id`** = filled only when the SAD lives in our module (S3). A simple `LEFT JOIN` brings the diagrams when present, or nothing when absent — no special cases.
- **`arch_drift_items`** = one row per detected change (the suggestion cards you see).

---

## 11. Glossary (easy words)

| Term | Meaning |
|---|---|
| **Drift** | The docs no longer match the real infrastructure |
| **SAD** | Software Architecture Document (the doc we keep in sync) |
| **Terraform** | Code that defines the real cloud infrastructure |
| **Webhook** | GitHub instantly notifies our server on a push |
| **HMAC** | A secret "stamp" that proves a message really came from GitHub |
| **Triage** | Quick yes/no on each section: "could this need a change?" |
| **Promote** | Turn an uploaded/Confluence SAD into a proper module SAD (session + S3) |
| **Watermark (`last_seen_sha`)** | The last commit we already processed, so we never repeat |

---

### ✅ Summary
Architecture Sync watches your Terraform, detects real new infrastructure with plain code, uses AI **only** to judge relevance and word the edits (section-by-section, in parallel, verified), and — on your approval — writes the change back to the SAD in both S3 and Confluence, **without ever touching the diagrams**. Docs stay fresh, humans stay in control.
