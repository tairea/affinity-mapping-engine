# AME Dynamic Profiler — Phase 2 Items

**Created:** 2026-03-07
**Source:** Coherence audit of `ai-profiler-spec.md` (DRAFT v2)
**Status:** Parked — not blocking Phase 1 build, but should be addressed before production

These items were identified during the FOT integration audit. They are real gaps but non-blocking for the initial build sequence (Section 11 of the spec).

---

## API & Endpoints

### P2-1: FOT Readiness API Endpoint
No API endpoint is defined for retrieving FOT readiness scores. The `fot_scores` table exists and RLS is configured, but there's no specification for how the frontend fetches and displays this data.

**Needs:** Supabase RPC or REST endpoint returning current + historical FOT readiness for a member. Community-level aggregate endpoint for facilitators.

### P2-2: FOT Warning Indicator Notifications
The spec defines 5 warning indicators (Section 7.5) — hostile interactions, in-group formation, voice concentration, topic avoidance, benefit extraction — but doesn't specify:
- How often they're computed
- What threshold triggers a notification
- Who receives warnings (facilitators only? affected members?)
- UX for the community health dashboard

**Needs:** Detection frequency, threshold definitions, notification targets, dashboard component spec.

---

## Data Lifecycle

### P2-3: Correlation Decay Over Time
`correlations` rows are created when seed embeddings are similar, but there's no specification for what happens when seeds decay (confidence drops, `is_active` becomes false). Should correlations be pruned when their source seeds decay? Should coherence scores degrade over time if not re-reinforced?

**Needs:** Decay policy — either correlations are recomputed periodically (and stale ones pruned), or they persist indefinitely with a `last_validated` timestamp.

### P2-4: `time_stability` Measurement Definition
The FOT readiness formula uses `time_stability * 0.20` but doesn't define how `time_stability` is calculated. Candidates:
- Ratio of seeds that have passed the 30-day time-lock
- Standard deviation of seed confidence over time (lower = more stable)
- Percentage of seeds that haven't decayed across N sessions

**Needs:** Concrete formula and data source for `time_stability`.

### P2-5: Value Mappings Versioning
The `value_mappings` table holds Vic's 130+ canonical LJMAP values as static reference data. If Vic updates the LJMAP framework (adds values, reclassifies columns), there's no versioning strategy. Existing seeds mapped to old column positions could become inconsistent.

**Needs:** Either a `version` column on `value_mappings` with migration logic, or a policy that LJMAP is immutable once seeded (and any updates require a new migration that remaps affected seeds).

---

## Visualisation

### P2-6: FOT Shield Visualisation in 3D Graph
Section 7.5 describes the FOT as a "red circle enclosing the final Community stage" (shield metaphor). The 3D graph spec (Section 9.2) doesn't describe how FOT emergence would be visualised. Options:
- A translucent sphere/shell that appears around the community cluster when `community_fot` exceeds a threshold
- Colour shift on person-to-person edges when mutual FOT readiness is high
- Ambient glow or particle effect on the graph when FOT conditions are met

**Needs:** Vic's input on what FOT "looks like" in the graph, then a Three.js implementation spec.

---

## Spec Coherence (Minor)

### P2-7: 13 Enfoldments Not Yet Operationalised
`profiles.enfoldment_scores` exists as a JSONB field, but no section describes how the 13 Sacred Enfoldments are detected, scored, or updated. The spec notes this is Phase 2 material (Section 7.5: "Levels 3-4 become measurable as the community grows, through the 13 Sacred Enfoldments framework").

**Needs:** Enfoldment detection logic, scoring algorithm, and which profiling conversations feed into which enfoldments.

### P2-8: 10 Profiling Dimensions vs 13 Micro Dimensions
Open Question Q7 in the spec asks whether both should be tracked from the start. This remains unanswered. Currently neither is operationalised in the session flow or classifier.

**Needs:** Vic's decision (Q7), then integration into the classifier and session flow if applicable.

---

*This document will be updated as Phase 2 items are resolved or new ones are identified.*
