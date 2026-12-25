# WRBSA Standards

> Status: **DRAFT for adoption by the NPC board.**
> Scope: **Belgian Shepherds only** — all four varieties (Groenendael, Tervuren, Malinois, Laekenois). West Rand Belgian Shepherd Association.
> Companion docs: `custodian-scorecard.md`, `dog-ledger.csv`, `litter-log.csv`, `cost-model.md`.
> This pilot standard applies only to association-controlled breeding, custodian homes, rearing and pre-handover supply.

These standards are the operational backbone. They are written to be **auditable**: every
rule maps to a field in `dog-ledger.csv` or `litter-log.csv` so compliance is a query, not
a promise.

---

## 0. Ownership & custody model

1. **The association owns the breeding stock and all puppies** until an *assessed handover*.
2. Approved **custodians** care for dogs in their homes under a
   **scorecard + home visit**, with **monthly** supervisor and vet checks.
3. Custodians receive **feed / vet / training / cost support**. They are **never** paid in
   puppies. **Puppies are not currency.**
4. Every dog has exactly one `custodian` and one `location` recorded at all times in
   `dog-ledger.csv`.
5. Every dog has its **variety** recorded at all times: `Groenendael`, `Tervuren`,
   `Malinois`, `Laekenois`, or `TBD` where genuinely unknown. Breed integrity is part of
   the record, not a footnote.

## 0a. The breed, and why all four varieties

The Belgian Shepherd Dog (FCI Group 1, standard No. 15) is **one breed with four varieties**
distinguished by coat length, texture and colour:

| Variety | Coat | Colour |
|---|---|---|
| **Groenendael** | Long-haired | Uniform black |
| **Tervuren** | Long-haired | Fawn with black overlay, or grey with black overlay, with black mask |
| **Malinois** | Short-haired | Fawn with black overlay and black mask |
| **Laekenois** | Rough-haired | Fawn with discreet black overlay, chiefly on muzzle and tail |

- The breed was formalised from 1891 (Club du Chien de Berger Belge, Brussels) through the
  Cureghem survey of 117 dogs led by Prof. A. Reul; the four varieties were fixed in the
  1956 standard.
- Under the FCI, **matings between varieties are forbidden** except in exceptional
  circumstances approved by the appropriate breed council (Paris text, 1974).
- **Association rule:** variety is recorded per dog, and **no cross-variety mating** takes
  place without a dated board resolution. Where a variety is unknown, the ledger says
  `TBD` — the association does not guess.
- Our public mark shows a **Malinois**, the variety most often used in working service.
  The mark is illustrative; it does not narrow the scope of the programme.

## 1. Lifecycle gates (the accounting spine)

A dog moves through stages. Each gate has an **explicit exit criterion** and is logged.

| Stage | Meaning | Gate / exit criterion | Ledger field |
|---|---|---|---|
| `FOUNDATION` | Breeding stock owned by association | Health panel complete + board acceptance | `stage` |
| `PREGNANT` | Dam confirmed in whelp | Vet confirmation | `stage` |
| `NEONATE` | 0–8 weeks with dam | Survives to 8-week assessment | `stage` |
| `ASSESSED_8WK` | 8-week temperament/health screen | Pass/fail recorded in `litter-log.csv` | `temperament_last` |
| `RAISING` | 8 weeks – 6 months | Monthly supervisor/vet checks | `last_vet_check` |
| `ASSESSED_6MO` | 6-month assessment | Pass/fail + notes | `temperament_last` |
| `PRE_HANDOVER` | 9 months – 3 years receiving-unit intake window | Final vet + temperament + health panel | `stage` |
| `HANDOVER` | Assessed handover to intake pipeline | Signed handover + chip transfer | `status` |
| `FAILED` | Did not meet prospect standard | Recorded reason; enters rehoming pathway | `status` |
| `RETIRED` | Retired from programme | Association first-refusal then SPCA pathway | `retirement_plan` |

**Hard minimums**
- Puppies stay with the **dam a minimum of 10 weeks** before any placement.
- **Socialisation window:** structured socialisation and habituation during the critical 3 to 14 week period, recorded per puppy.
- Assessments occur at **8 weeks, 6 months, and pre-handover**.
- Our supply targets the receiving-unit intake window of 9 months – 3 years; we do not push younger.

## 2. Welfare non-negotiables

These are **red lines**. Breach = immediate removal + record.

- **NO docking.** Tails are not docked. (Compliant with current SA animal-welfare
  direction; recorded as policy. The Belgian Shepherd is not a docked breed, and no
  cosmetic alteration is permitted.)
- **NO punishment-based training.** Only reward/relationship-based methods. This matters
  especially for a high-drive herding breed: harsh handling produces fear, not reliability.
- **Five Freedoms** applied to every dog, every day (see SPCA pathway §6).
- **Work and outlet:** every dog receives daily exercise and purposeful work or enrichment
  appropriate to the breed's drive, recorded in the monthly check.
- **Monthly** supervisor **and** vet checks for all association-held and custodian-held dogs.
- **Workload red lines** (housing, feeding, health, rest) recorded in the
  association's welfare review and summarised here once signed off.
- **Optional CCTV/livestream** applies **only** to association-housed dogs, and **only** if
  offered and accepted. **Never** imposed inside receiving stations or custodian homes.

## 3. Genetics & breeding rules

- **Health panel for every breeding animal** before first litter:
  hips + elbows (radiograph scored), eyes (clear — including breed-relevant retinal screening),
  breed-relevant DNA health tests, and any epilepsy history recorded. Results go in
  `health_results`; `next_health_due` is scheduled.
- **Pedigree + sire rotation.** No sire used back-to-back on the same dam line without
  board review.
- **Offspring caps per sire** to protect diversity (e.g. a per-year cap, set by the board;
  default proposal: ≤ 3 litters / sire / year pending vet genetics advice).
- **DNA diversity tracked** — sire/dam IDs mandatory in `dog-ledger.csv` and `litter-log.csv`;
  coefficient-of-diversity noted where known.
- **Variety integrity** — see §0a. No cross-variety mating without dated board resolution.
- **Temperament assessment** required before any dog is used as breeding stock
  (`temperament_last`). A dog that will not work calmly is not bred from, however good its
  pedigree.

## 4. Sterilisation protocol (evidence-based, NOT the 8-week default)

- **Pet placements** carry a **no-breeding contract** and sterilisation is **delayed to
  skeletal maturity on a vet protocol**.
- For Belgian Shepherds (medium-to-large breed), sterilisation is **not** performed at
  8 weeks as a default. Orthopaedic evidence supports delaying to **>12 months** where
  clinically appropriate, per the attending vet's written protocol.
- Working/prospect placements remain intact until either retired or placed on a no-breeding
  contract, per veterinary and board decision.
- Every dog's `sterilisation_plan` is explicit in `dog-ledger.csv` and signed by the vet.

## 5. Lifetime accounting (one row per dog, forever)

- `dog-ledger.csv` is the **system of record**. One row per dog, from birth/foundation to
  handover, failure, or retirement.
- Mandatory fields: `dog_id, name, breed, variety, sex, DOB, chip_no, litter_id, sire_id,
  dam_id, custodian, location, status, stage, last_vet_check, next_health_due,
  health_results, temperament_last, sterilisation_plan, retirement_plan, notes`.
- Once a dog leaves (handover/failure/retirement), the row is **closed, not deleted** —
  audit trail preserved.
- **Cost accounting** is separate but linked by `litter_id` / `dog_id` (see `cost-model.md`):
  we track cost per **puppy born**, per **assessed**, and per **accepted** prospect.

## 6. SPCA pathway (welfare auditor, not endorser)

- The SPCA is approached as a **welfare AUDITOR**: Five Freedoms alignment, **inspection
  rights**, and **removal rights** for any dog in our care.
- We **never claim SPCA endorsement** unless and until it is **explicitly granted in writing**.
- **Failed / retired dogs** pathway:
  1. **Association rescue first-refusal** — we take the dog back.
  2. Then an **SPCA-aligned rehoming** pathway (shelter transfer or approved adopter under
     our no-breeding contract).
- All welfare findings are logged; the SPCA's audit notes are attached to the relevant
  dog/litter records.

## 7. Adviser boundary

- **External advisers are ADVISORY ONLY.** Their welfare input informs §2 but does **not**
  constitute operational authority.
- Final standards adoption and any change sit with the **NPC board**, recorded and dated.

## 8. Change control

- Material changes (welfare red lines, genetics caps, sterilisation
  protocol, variety policy) require board resolution and a dated changelog note at the top
  of this file.
- This file references only what the association controls. **Receiving-unit internal
  processes are out of scope and out of this document.**

---

*Draft — changes adopted by dated board resolution.*
