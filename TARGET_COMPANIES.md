# Target companies and gate checklist

Two lanes, daily limit 15 (`max_jobs_per_run` in `config.yaml`):

- **Lane 1 — core proven sponsors, ~70% (limit 11):** established employers
  with a track record of sponsoring / relocating.
- **Lane 2 — genuine startups, ~30% (limit 4):** only startups that pass the
  gate checklist below. A startup that cannot sponsor is a trap, not a lane-2
  job.

`config.yaml` cannot express a multi-company allowlist or description-level
keyword exclusions: the Alexandria/Hirebase query accepts a single
`company_name` per query and has no `exclude_keywords` field, and unknown
query fields are sent to the API and can break the run. This file is therefore
the allowlist and the manual gate; `config.yaml` gates what it can (focus
countries, Full Time only, no worldwide remote, title terms).

## Core list (prioritise these)

- Citi
- Wise
- Stripe
- Aiven
- BEC
- Atlassian
- GetYourGuide
- Cohere
- Blue Light
- Billennium
- knowmad
- ebm-papst
- ai-coustics

Focus countries: United Kingdom, Ireland, Germany, Netherlands, Denmark,
Finland, Sweden, Spain, Portugal, Estonia, Poland, and Australia (regional).
Roles: senior backend / search / ranking / AI platform — Java, TypeScript,
Python, AWS, Kafka, OpenSearch.

## Trap phrases — reject before applying

Reject (or do not spend an application) if the posting says any of:

- "no sponsorship" / "visa sponsorship not available"
- "valid work permit required" (i.e. existing right to work only)
- "fluent German" / "German C1"
- "French fluent"
- "SC clearance" / "security clearance"
- "Australian citizenship" required
- Contract role, or remote restricted to LATAM
- Scala as the main stack

## Gate checklist (every job, both lanes)

- [ ] **English:** working language is English; no fluent German / German C1 /
      French fluent requirement.
- [ ] **Salary vs visa threshold:** stated or expected salary clears the
      destination country's skilled-worker / Blue Card / sponsor-licence
      threshold for the role, with headroom.
- [ ] **Visa:** employer can and will sponsor (licensed sponsor, or explicit
      sponsorship in the posting); no "no sponsorship", "visa sponsorship not
      available", "valid work permit required", clearance, or citizenship
      requirement.
- [ ] **Relocation history:** evidence the company has relocated / sponsored
      international hires before (posting wording, careers page, known
      hires), not just "remote friendly".
- [ ] **Founder / referral route (startups):** a named founder, hiring
      manager, or employee referral route exists — do not rely on a cold
      portal application for a lane-2 startup.
- [ ] **Role fit:** senior backend / search / ranking / AI platform;
      Java / TypeScript / Python, AWS, Kafka, OpenSearch; not Scala-led,
      not contract, not remote-LATAM.
