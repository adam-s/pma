# FAA PMA / STC Document System — Concept & Foundation

*A plain-language summary of what we're building, who it's for, and why it can win.*

---

## The opportunity (the gap)

The whole opening is an **asymmetry**: the big players are over-served, and the small players have nothing.

Tools today cluster at **two ends** and leave the middle empty:

- **The heavyweight engineering end** — OEM requirements platforms (**Codebeamer**, DOORS). Powerful, expensive, built for big manufacturers doing full aircraft certification. Overkill for a small shop.
- **The operator end** — maintenance/airworthiness trackers (for airlines running fleets). About operating aircraft, not *getting the approval*.

**Nobody owns the applicant-side middle** — the workspace between "we want to make/modify this" and "the FAA signed off." For a small shop, the incumbent tool is literally **a binder and an Excel spreadsheet**: free, accepted by auditors, and deeply habitual.

The structural holes a binder can't fill:

- **The two-office seam** — design approval (ACO) and production approval (MIDO) live in different drawers; nobody links them.
- **As-shipped vs. as-approved** — proving the part you shipped matches the exact approved design data. Drift here is the cardinal sin.
- **The moving baseline** — when the original maker revises their part, or a new airworthiness directive (AD) lands, the approved baseline shifts under you.
- **Immutable, signed history** at a price a small shop can afford.

*(New to the acronyms? The Background section below defines every term in plain English.)*

---

## In one sentence

We're building a system for **governed change to a protected record** — first for the people who get aircraft parts and modifications approved by the FAA, and who then have to **stay audit-ready forever** afterward.

Everything below is detail on that one idea.

---

## 1. Background in plain English

Think of the FAA as a **building department, but for aircraft**. It approves blueprints, issues permits, and inspects the factory. Two of those "permits" matter to us:

- **PMA — Parts Manufacturer Approval.** A license to **manufacture and sell a replacement part** for an aircraft. It has two halves: the part's design is safe **and** your factory can build it consistently.
- **STC — Supplemental Type Certificate.** A permit to **modify** an already-approved aircraft (e.g. new avionics, a winglet). It rides on top of the original design.

### The two FAA offices (important pair)

- **ACO — Aircraft Certification Office.** The **design reviewers**. They bless the blueprint.
- **MIDO — Manufacturing Inspection District Office.** The **factory inspectors**. They bless the factory and run the recurring **audit**.

A PMA needs **both**: ACO approves the design, MIDO approves the production. This is the "two-office seam" — and nobody's tooling connects the two sides today.

### The "deputies" (the FAA is understaffed, so it delegates)

- **DER — Designated Engineering Representative.** A private engineer the FAA trusts to approve **engineering** compliance on its behalf. Their sign-off is a "finding of compliance."
- **DAR — Designated Airworthiness Representative.** A private person who does **airworthiness/conformity** checks and signs off finished parts.
- **ODA — Organization Designation Authorization.** Same idea, but a whole **company** is delegated instead of one person.

### Other terms you'll see

| Term | Plain meaning |
|---|---|
| **OAH / OEM** | The original maker of the part/aircraft you copy (PMA) or modify (STC) |
| **Compliance matrix** | The master checklist: every rule → how you'll prove it → the evidence → who signed |
| **MOC — Means of Compliance** | *How* you prove a rule: by test, analysis, inspection, or "it's identical" |
| **ICA — Instructions for Continued Airworthiness** | The manual telling mechanics how to maintain your part |
| **AD — Airworthiness Directive** | A mandatory fix-it order the FAA issues when something's found unsafe |
| **8110-12** | The application form that starts a project |
| **8130-3** | The "FAA-approved" tag shipped with each part (a certificate of authenticity) |

**The whole process in one sentence:** *You (often with a DER) prove to the ACO that your part's design is safe, prove to the MIDO that your factory can build it, and forever after ship each part with an 8130-3 tag while surviving recurring MIDO audits.*

```mermaid
flowchart TD
    A[Idea: make a part] --> B[Design data package]
    B --> C{ACO — design review}
    C -->|approved| D[Design approval]
    B --> E[Quality system manual]
    E --> F{MIDO — factory review}
    F -->|approved| G[Production approval]
    D --> H[PMA granted]
    G --> H
    H --> I[Manufacture part]
    I --> J[Ship with 8130-3 tag]
    J --> K{Recurring MIDO audit}
    K -->|prove conformity| I
```

---

## 2. Where this sits: ALM, PLM, and the category gap

### What ALM and PLM are — who uses them, and how

**ALM — Application Lifecycle Management.** Manages the lifecycle of *software*.

- **Who uses it:** software and avionics engineering teams at OEMs and large suppliers (e.g. teams certifying airborne software to DO-178C).
- **How:** they capture requirements, link them to design, code, and tests, and maintain a **traceability matrix** proving every requirement was verified. Tools: **Codebeamer, IBM DOORS, Jama**.
- **Strength:** requirements-to-evidence traceability.

**PLM — Product Lifecycle Management.** Manages the lifecycle of a *physical product*.

- **Who uses it:** mechanical and manufacturing engineering at OEMs and large manufacturers.
- **How:** they manage CAD, **bills of materials**, **part numbers**, configurations, and **engineering change orders** — controlling how a physical product's definition changes over time. Tools: **PTC Windchill, Siemens Teamcenter, Dassault ENOVIA**.
- **Strength:** part configuration and change control.

Both are **big-company, big-budget, big-team** tools. And both are, at heart, systems for *governed change to a protected record* — ALM for software artifacts, PLM for physical-product data.

### What this is

A **certification system of record** — purpose-built for *getting* an FAA approval (PMA/STC) and then *staying audit-ready forever*. Its protected record isn't software or CAD; it's the **compliance and provenance** of an approved part: which rule applied, what evidence satisfied it, who signed, what shipped, and how every change was controlled.

### How it's different

- **Different user.** Not an OEM engineering department — a **small shop's quality manager**, often a team of one.
- **Different center of gravity.** ALM/PLM optimize *building the thing*; this optimizes *proving the thing to a regulator and surviving the audit*.
- **Different output.** The deliverable isn't a build or a release — it's a **regulator-acceptable package** plus a permanent audit trail (the FAA never logs in).
- **Right-sized.** Affordable and opinionated for a shop whose incumbent is a binder, not a six-figure platform.

### The gap

Here's *why* no existing category fits a small cert shop: their work **straddles a seam** that ALM and PLM split between them.

- The **compliance matrix** (rule → means of compliance → evidence → finding) is **ALM-shaped** (requirements traceability).
- The **part configuration** (part numbers, as-shipped vs. as-approved, change control) is **PLM-shaped**.
- The **regulator submission + audit trail** belongs to **neither**.

So a small shop would need *part of an ALM tool* + *part of a PLM tool* + *something for the regulator* — none affordable, none designed for them. They use a binder instead. **That seam is the gap.**

### Where it sits

It's a **sibling** to ALM and PLM, not a subset of either — the same underlying pattern (governed change to a protected record) aimed at **regulatory certification**. It borrows ALM's traceability spine and PLM's configuration-control spine, then adds the one thing neither has: the **regulator boundary** and the **audit-ready provenance**.

```mermaid
flowchart LR
    ALM["ALM<br/>requirements traceability<br/>(Codebeamer, DOORS)"]
    PLM["PLM<br/>part configuration<br/>(Windchill, Teamcenter)"]
    OURS["Certification system of record<br/>compliance + provenance<br/>(this product)"]
    ALM -. borrows traceability spine .-> OURS
    PLM -. borrows config-control spine .-> OURS
    OURS --> GAP["+ regulator boundary &amp; audit trail<br/>neither ALM nor PLM has this"]
```

> **One-line positioning:** *a certification system of record that borrows ALM's traceability and PLM's configuration control, purpose-built for FAA approval — for the small shop, not the OEM.*

**Positioning note:** don't *market* it as "ALM" or "PLM" — those are big-company engineering-IT categories a small shop's quality manager doesn't think in. Sell it as **certification / audit-readiness / compliance management**. Reach for the ALM/PLM framing only with technical or investor audiences who want to know where it sits on the map.

---

## 3. What we're really building (the foundation)

Not "document management." A document system answers *"what is the current file?"* Ours answers a different question: **"how did this record come to be the way it is, and who is accountable for each step?"**

If our product vanished, the customer wouldn't lose their documents (those are backed up everywhere). They'd lose the **defensible narrative** — which rule applied, what evidence satisfied it, who reviewed it, who signed, under what baseline, on what date. In a regulated domain, **that narrative is the asset.** The approved state is almost a byproduct of its provenance.

Stripped of aviation, every instance of this needs exactly seven things:

1. **A baseline** — the currently-authoritative, legally-binding state.
2. **A proposal** — a divergence from the baseline, held separate until judged.
3. **Evidence** — the justification that the proposal is acceptable.
4. **Review** — multi-party, documented scrutiny of proposal vs. baseline.
5. **Provenance** — immutable, attributed, signed record of who decided what, when.
6. **Adjudication** — the governed moment a proposal becomes the baseline (or is rejected).
7. **Afterlife** — obligations that continue after approval (the change keeps living and can be amended or revoked).

```mermaid
flowchart LR
    B[Baseline] --> P[Proposal]
    P --> E[Evidence]
    E --> R[Review]
    R --> A{Adjudication}
    A -->|accepted| B2[New baseline]
    A -->|rejected| P
    B2 --> AF[Afterlife: amend / revoke]
    AF -.-> P
    R -.records.-> PV[(Provenance — immutable log)]
    A -.records.-> PV
    B2 -.records.-> PV
```

For a **PMA shop specifically**, the center of gravity is the **afterlife**: the design approval is only half the grant; the other half is a standing right to manufacture, forever, under FAA surveillance. So we're not selling "get approved faster." We're selling **permanent audit-readiness** — a forever-need, which is a far better business than a one-time tool.

---

## 4. Who it's for

| | |
|---|---|
| **Primary customer** | The **small PMA shop** — sell them "never fear the MIDO audit again." |
| **Reach multiplier** | The **DER consultancy** running many clients' projects — both a high-value account *and* a distribution channel into all their client shops. |

These are **not two products**. They're **one product at two scales** (see §5). Build the shop's product first to harden the core; land a consultancy later as the reach play.

**The competitor isn't software — it's a binder and a spreadsheet.** So we can't be 20% better; we have to be unmistakably better at the one moment that terrifies them: **the audit.**

---

## 5. Who uses it

In a small shop, the people who actually log in number **one to three — often just one.** Don't confuse four different roles:

- **User** (does the work): the **Quality Manager** / engineer. Build the daily product for them.
- **Buyer** (signs the check): the **owner** — barely uses it, buys on *fear of the audit*.
- **Approver** (logs in only to sign): the **DER / DAR** — their signature is the provenance.
- **Beneficiary** (never logs in): the owner sleeps better; the customer gets clean traceability; the FAA gets a tidy package.

**The FAA never logs in.** It receives output only (see §6).

### The two "knobs" that define every customer

The difference between a lone shop and a consultancy is just **two dials, both set to 1 in the simplest case**:

| Who | Users per workspace | Workspaces (clients) |
|---|---|---|
| Lone quality manager | 1 | 1 |
| Bigger in-house team | many | 1 |
| Consultancy | many | many |

- **Knob 1 (users per workspace)** — whether one person wears all hats or several split them. This is *just users + permissions*. Cheap.
- **Knob 2 (workspaces per org)** — how many separate, walled-off clients you hold, plus a view across them. This is the consultancy's extra dimension — real but *additive*.

**Regulatory wrinkle:** sometimes the FAA *requires* at least two people (an inspection must be done by someone other than who built the part). So the permission model must be able to **enforce separation of duties** when the rules demand it. Number-of-users can be a *requirement*, not just a preference.

**Product consequence:** build a calm **single-operator system of record** first — one overworked expert's external brain that never forgets. Team routing and portfolio dashboards are move-upmarket layers, not MVP.

---

## 6. The regulator boundary

The FAA won't log in — and that's a **gift, not a limitation**. It's an **artifact boundary, not an integration boundary**: documents cross it, logins don't. No government API to negotiate, no roadmap to wait on.

The boundary runs **both ways**:

- **Outgoing (you → FAA):** application, data package, compliance matrix, conformity records, 8130-3 tags, ICA. These are **assembled from the structured record** — so validate the *source record* before rendering, never render-to-PDF-then-re-read your own document.
- **Incoming (FAA → you):** the project number, issue papers, requests for data, findings, the final approval. These arrive as emails/letters/PDFs and must be **ingested and threaded** against the project.

This makes the system a **correspondence ledger**, not a printer — outbound packages and inbound responses are two halves of one threaded record. The audit story *is* that thread.

**The magic loop:** because both directions share the same structured record, an ingested FAA finding can automatically light up the exact **compliance-matrix row it threatens**.

```mermaid
flowchart LR
    REC[(Structured record<br/>deterministic, signed)]
    REC -->|assemble package| OUT[AI / OCR membrane<br/>assemble and validate]
    OUT --> FAA[FAA — never logs in]
    FAA --> IN[AI / OCR membrane<br/>ingest and extract]
    IN -->|human confirms| REC
```

---

## 7. The role of AI

AI/OCR is the **membrane at the edges** — it translates between the messy document world and our clean, structured record. The core stays **deterministic and signed**; AI never sits in the core of truth.

- **Structural checks → plain code, not AI.** "Every rule has evidence." "Part numbers match." "Signature present." Must be 100% reliable and auditable.
- **Judgment checks → AI.** "Does this narrative actually address this rule?" "Does this evidence look sufficient?"
- **Incoming documents → OCR + AI** to extract type, dates, deadlines and auto-thread them — but the **original PDF is the record**; the extraction is an overlay; a **human confirms** before anything regulatory-significant commits.

**The hard line:** AI does the **toil and the pre-checks**; the **human (Quality Manager / DER) holds judgment and signature.** AI is the pre-flight inspection, never the certifier — because of liability, because the shop's own quality manual names a human, and because the FAA accepts human signatures, not "the AI said so." Position it as *"catches the errors before the FAA — and the auditor — does."*

---

## 8. The core value (the moat)

The defensible thing is the **provenance spine**:

> **as-shipped part → exact revision of approved design data → conformity/inspection records → the change history connecting them.**

```mermaid
flowchart LR
    S[As-shipped part] --> D[Approved design data revision]
    D --> C[Conformity / inspection records]
    C --> H[Change history]
    H -.audit trace.-> S
```

Two properties a binder physically cannot match:

- **Reproducible** — "generated from baseline X at revision Y," regenerable on demand, still internally consistent after any change.
- **Evidence-backed** — every line clicks through to who signed it, when, against what data.

The pitch isn't "we make your PDFs." It's **"the audit-proof package assembles itself, correctly, from the record, every time — and proves itself."**

---

## 9. Architecture principles

- **The atomic unit is the workspace** — one shop's world (or one client's project). A lone shop is one workspace; a consultancy is many under a roof. Design for the aggregate, ship the unit.
- **Kernel vs. appliance.** The seven primitives (§3) are a domain-agnostic *kernel*. We **sell a ruthlessly PMA-specific appliance** and let the kernel emerge underneath — so the *next* regulated domain becomes a configuration job, not a rewrite. We sell the appliance; we never sell the kernel.
- **Immutable history is non-negotiable.** The day we allow a silent edit, we're a document store again. Everything else can flex; this can't.
- **Build the workspace first; add the consultancy roof when a real consultancy pulls for it.**

---

## 10. Rough build sequence

1. The **workspace** (single-operator system of record)
2. The **compliance matrix** as structured, signable records
3. The **project state machine** + the review/sign thread
4. **Submission packaging** (assemble the FAA-ready package from the record)
5. **AI ingest + pre-check** (the membrane, both directions)
6. The **consultancy roof** (multi-client isolation + portfolio view)
7. **Conflict surfacing** (STC-on-STC interference candidates)
8. **Moving-baseline** handling (re-basing against amended rules / new ADs) — the eventual moat, not the MVP

The project lifecycle (build step 3) as a state machine — the **FindingsOpen → InWork** loop is where most calendar time lives:

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Planned: cert plan accepted
    Planned --> InWork
    InWork --> InReview: package submitted
    InReview --> FindingsOpen: FAA findings
    FindingsOpen --> InWork: revise
    InReview --> ComplianceComplete: no findings
    ComplianceComplete --> ConformityTest: gates
    ConformityTest --> Issued
    Issued --> Superseded: amended
    Issued --> [*]
```

---

## 11. Open questions (still to decide)

- **Which wedge first** — the *design side* (assemble & get the part approved; built-in buying trigger, but episodic and competes with consultancies) or the *production/audit side* (stay audit-ready forever; stickier and truer to the foundation, but harder to sell cold)?
- **Which artifact is the "magic moment"** we build first — the *MIDO audit package* or the *compliance-matrix export*?
- **Which customer do we sell first** — the lone shop (faster, simpler, proves the core) or a consultancy (slower, richer, instant reach)?
- **How high is the integrity bar for v1** — the FAA doesn't mandate strict e-record rules, but the customer's own quality manual might.

---

*This document is the shared starting point. The strategy is settled at the foundation level; the open questions in §11 are the next decisions to make.*
