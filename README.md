# NoorCare Pre-Authorization Triage Agent

An AI agent built on **Azure AI Foundry** that automates health-insurance pre-authorization decisions. Given a member's treatment request, it checks the request against the insurer's policy handbook and returns an auditable decision — **Approve**, **Deny**, or **Refer to human** — citing the exact policy clause behind it.

> ⚠️ Built entirely on **synthetic data**. No real patient, member, or client information is used anywhere in this project.

---

## Purpose

Insurers manually review large volumes of pre-authorization requests against fixed policy rules. The process is slow, inconsistent between reviewers, and expensive. Because the rules themselves (waiting periods, exclusions, coverage limits, referral criteria) are well-documented, this is a strong candidate for a **grounded AI agent** that decides consistently and shows its reasoning.

This project demonstrates the full lifecycle of building a trustworthy AI agent:
- Grounded retrieval (RAG) so decisions cite real policy, not hallucinated rules
- Multiple knowledge sources with routing between them
- Secure, key-free access via managed identity and Azure RBAC
- **Formal evaluation** against a ground-truth dataset — not just a demo

---

## What the agent does

For any request ID, the agent:

1. **Looks up the request** — searches the requests knowledge base for tier, procedure, diagnosis code, estimated cost, provider, and membership age.
2. **Retrieves policy** — searches the policy handbook (vector RAG) for the relevant clauses.
3. **Decides** — applies priority-ordered rules and returns a structured decision with the citing clause and a short rationale.

### Example decision (JSON output)

```json
{
  "request_id": "REQ-0005",
  "decision": "DENY",
  "confidence": 0.82,
  "policy_clause": "Section 3.1 — Waiting Periods",
  "reason": "Member has 74 days of membership (<90); non-emergency procedures are denied during the waiting period. Provider is also out-of-network."
}
```

---

## Architecture

```
   Pre-auth request (by request_id)
              |
              v
   +----------------------+        +------------------------------+
   |  Foundry Agent       |  --->  |  Requests knowledge base     |
   |  (GPT-5 mini,        |        |  (Azure AI Search)           |
   |   temperature 0.2)   |        +------------------------------+
   |                      |
   |  system prompt +     |        +------------------------------+
   |  priority rules      |  --->  |  Policy handbook KB (RAG)    |
   +----------------------+        |  (Azure AI Search, vector,   |
              |                    |   text-embedding-3-small)    |
              v                    +------------------------------+
   Structured decision + policy citation (JSON)
              |
              v
   Foundry Evaluation
   (groundedness, relevance, task completion, tool-call accuracy)
```

**Access model:** the agent connects to Azure AI Search as a **managed identity** (no API keys), granted `Search Index Data Reader` and `Search Service Contributor` roles via Azure RBAC.

---

## Decision logic (grounded in the handbook)

Rules are applied in **priority order** so the highest-severity rule wins:

| # | Condition | Decision | Clause |
|---|---|---|---|
| 1 | Membership < 90 days, non-emergency | DENY | 3.1 |
| 2 | Cosmetic and not reconstructive | DENY | 2.3 / 4.1 |
| 3 | Experimental / investigational | DENY | 4.2 |
| 4 | Maternity on Bronze tier | DENY | 3.2 |
| 5 | Diagnosis code missing / invalid | REFER | 6.2 |
| 6 | Out-of-network provider | REFER | 4.3 / 6.3 |
| 7 | Cost exceeds annual tier limit | REFER | 6.1 |
| 8 | All pre-auth rules satisfied | APPROVE | 2.1 |

---

## Tech stack

- **Azure AI Foundry** — agent orchestration, playground, tracing, evaluations
- **GPT-5 mini** — reasoning model (also the evaluation judge model)
- **Azure AI Search** — two vector indexes (policy handbook + requests), `text-embedding-3-small` embeddings
- **Foundry Evaluations** — automated scoring against a ground-truth dataset
- **Managed identity + Azure RBAC** — secure, key-free resource access

---

## Evaluation & results

Rather than stopping at a working demo, the agent was tested against a hand-built **15-case ground-truth dataset** covering every decision path (4 Approve, 5 Deny, 6 Refer), including deliberate multi-rule edge cases.

| Metric | Score |
|---|---|
| **Overall** | **94%** (85/90) |
| Relevance | **100%** (15/15) |
| Task completion | **87%** (13/15) |
| Tool-call accuracy | **87%** (13/15) |

**Reading the results:** the two lower-scoring cases are genuine edge cases where *deny* vs *refer* are both defensible (a request that fails the waiting period **and** uses an out-of-network provider — rule priority decides, but either answer is reasonable). The evaluation also surfaced a case where the model inferred a policy rule not present in the handbook — exactly the kind of grounding failure that must be caught before production. Measuring the agent mattered as much as building it.

---

## Repository contents

```
noorcare-preauth-agent/
├── README.md                          # This file
├── agent-instructions.md              # Full system prompt + config
├── data/
│   ├── NoorCare_Policy_Handbook.pdf   # Policy source for RAG
│   └── noorcare_preauth_requests.csv  # 500 synthetic requests
├── evaluation/
│   ├── noorcare_eval_dataset.jsonl    # 15-case ground-truth set (Foundry)
│   └── noorcare_eval_dataset.csv      # Readable version
└── screenshots/
    ├── agent-decision.png             # Agent answering REQ-0005 with citation
    └── eval-scorecard.png             # 94% / 100% evaluation results
```

*(Keep files flat in the root if you prefer — adjust paths above to match.)*

---

## Key takeaways

- **Grounded RAG** — every decision cites a real policy clause instead of hallucinating.
- **Multi-source routing** — the agent picks the right knowledge base for policy vs request lookups.
- **Secure by design** — managed identity and RBAC, no API keys in code or config.
- **Measured reliability** — a ground-truth eval turns "it works" into a defensible number.

## Next steps

- Replace the requests knowledge base with a proper **function-calling tool** for exact row lookups.
- Add a **human-in-the-loop** escalation flow for referred cases.
- Expand the evaluation set and add a decision-label accuracy scorer.

---

*Synthetic-data portfolio project. Not affiliated with any real insurer or health authority.*
