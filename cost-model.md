# WRBSA Cost Model

> Planning figures carried over from the sister associations' cost models as a starting point,
> pending Belgian Shepherd–specific quotes. Treat as estimates, not commitments.

> **Target: under R100,000 per ACCEPTED prospect.**
> Benchmark to beat: SA Guide-Dogs trains a dog for **>R100,000**. Our breeding+raise
> model should land **well under** that per *accepted* prospect.
> Scope: **Belgian Shepherds only** (all four varieties). All figures below are **planning
> estimates** pending the quotes listed in §5. Nothing here is a commitment or a validated price.

---

## 1. The formula

We track **three separate unit costs** so the board sees the whole pipeline, not just the
headline:

```
cohort_cost        = sum of all costs attributable to one litter/cohort
cost_per_puppy_born   = cohort_cost / puppies_born
cost_per_assessed     = cohort_cost / puppies_surviving_to_assessment
cost_per_accepted     = cohort_cost / prospects_accepted_into_pipeline
```

**Decision metric = `cost_per_accepted`.** That is what must stay **< R100,000**.

---

## 2. Base case (planning assumption)

| Parameter | Value | Note |
|---|---|---|
| Puppies born | 7 | Belgian Shepherd midpoint |
| Alive to 8-week assessment | 6 | mortality/non-start |
| Acceptance rate | 50% | pass all gates → 3 accepted |
| Cohort cost (below) | **R43,800** | estimate pending quotes |

### Base-case cost build (per cohort / litter)

| Category | Estimate (R) | Quote status |
|---|---:|---|
| Dam upkeep (gestation + lactation feed/supplements) | 3,000 | PENDING |
| Whelping + vet assistance | 2,000 | PENDING |
| Puppy feed to 10 weeks (6 alive) | 4,500 | PENDING |
| Puppy vet (vaccines ×3, deworm, checks) | 4,800 | PENDING |
| Microchips (6) | 1,200 | PENDING |
| 8-week assessment (6 × R500) | 3,000 | PENDING |
| 6-month assessment (6 × R800) | 4,800 | PENDING |
| Pre-handover assessment (3 × R1,500) | 4,500 | PENDING |
| Transport | 1,500 | PENDING |
| Insurance (puppy cover) | 1,500 | PENDING |
| Custodian support overhead | 3,000 | PENDING |
| Association overhead (records/admin) | 4,000 | PENDING |
| SPCA audit coordination | 1,000 | PENDING |
| Breeding-stock health panel amortised (per litter) | 5,000 | PENDING |
| **Total cohort cost** | **43,800** | |

### Base-case unit costs

| Metric | Value |
|---|---:|
| cost / puppy born | R6,257 |
| cost / assessed (6) | R7,300 |
| **cost / accepted (3)** | **R14,600** ✅ under R100k |

---

## 3. Sensitivity table

We vary **accepted count** and **cohort cost** (both driven by litter size, survival,
acceptance rate, and price variance). Worst realistic cell still beats target.

| Cohort cost ↓ / Accepted → | 1 accepted | 2 accepted | 3 accepted | 4 accepted |
|---|---:|---:|---:|---:|
| R38,000 (small litter, lean) | **R38,000** | R19,000 | R12,667 | R9,500 |
| R43,800 (base) | R43,800 | R21,900 | **R14,600** | R10,950 |
| R60,000 (price +30% / more overhead) | R60,000 | R30,000 | R20,000 | R15,000 |
| R80,000 (pessimistic) | R80,000 | R40,000 | R26,667 | R20,000 |

**Reading:** even the single-accepted / pessimistic cell (R80,000) is **under R100k**. The
model beats the Guide-Dogs benchmark with wide margin in the base and lean cases. The risk
to watch is **low acceptance rate on a small litter** — mitigate via sire/dam selection
(§4) and honest early failure (dogs exit to rehoming, not forced into the pipeline).

---

## 4. Levers that protect the target

- **Genetics/sire rotation + health panels** raise *acceptance rate* (fewer failures) →
  lowers `cost_per_accepted` more than anything else.
- **Variety discipline** (§0a of `standards.md`) keeps bloodlines and records clean, so
  dogs are traceable and rehomeable rather than ambiguous.
- **Custodian support** (feed/vet) is cheaper than association-kennelled raising.
- **In-kind sponsors** (chips, feed, vet, transport — see `sponsor-playbook.md`) directly
  reduce `cohort_cost`.
- **Honest failure:** a dog that won't make a prospect exits early to the SPCA-aligned
  rehoming pathway; we don't spend pre-handover assessment money on lost causes.

---

## 5. Quotes to validate (open items — no price assumed)

| # | Item | Who to quote | Type |
|---|---|---|---|
| Q1 | Breeding-stock health panel (hips/elbows x-ray, eyes, DNA) | Vet radiology + genetics lab | Cash |
| Q2 | Routine vet panel (vaccines, deworm, checks) per puppy | Local vet group | Cash / in-kind |
| Q3 | Feed (dam + 10 wks puppies) | Feed sponsor or retailer | Cash / in-kind |
| Q4 | Microchips (ISO) | **Chip manufacturer (in-kind target)** | In-kind |
| Q5 | Temperament/behaviour assessments (8wk, 6mo, pre-handover) | Certified assessor | Cash |
| Q6 | Insurance (puppy cover) | Pet insurer | Cash |
| Q7 | Transport (vet/assessment/handover) | Logistics sponsor or own fleet | Cash / in-kind |
| Q8 | SPCA audit coordination | SPCA (welfare auditor) | Non-cash / access |

Once ≥6 of 8 quotes are in, replace the §2 estimates with validated figures and re-run §3.

---

## 6. Reporting cadence

- **Per cohort close:** actual `cohort_cost`, born/alive/accepted counts, and the three unit
  costs, posted to the board and (anonymised) to sponsors.
- **Quarterly:** aggregate `cost_per_accepted` trend vs the R100k target line.
- **Sponsor reporting:** quarterly, hands-on-day friendly, mandate-fit check (see playbook).

---

*Draft — changes adopted by dated board resolution.*
