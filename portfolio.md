# Individual project - WebsiteTrafficAnalyzer

- Repository: https://github.com/pop9459/WebsiteTrafficAnalyzer
- This file is one section of the semester 3 personal portfolio. The project report, the
  presentation slides and the demonstration video are separate hand-ins; this section
  holds the typed checkpoint-feedback record. Paths are relative to this repository.

## Checkpoint feedback record

- Module book (section 1): "Write down the feedback ... Put the typed feedback record in
  your personal portfolio and use it to write the report section 'Feedback and what I did
  with it'." If a checkpoint is missed, collect and record feedback from two peers.
- Scored at the mid-term and the final ("Individual report and personal portfolio:
  feedback received and addressed"). The U band asks for every checkpoint recorded, a
  traceable account of what changed and where, and at least one justified decision not to
  follow feedback.

| Checkpoint | Date | Feedback recorded | Change traceable |
|---|---|---|---|
| CP1 - topic pitch | weeks 1.3-1.4 (Sep 2026) | yes | yes |
| CP2 - first progress presentation | 20 Oct 2026 | no feedback received | - |
| Mid-term (T1) | 2-6 Nov 2026 | TODO (Peter) | TODO (Peter) |
| CP4 - second progress presentation | week 2.4 (30 Nov-4 Dec 2026) | TODO (Peter) | TODO (Peter) |
| CP5 - final class presentation | week 2.7 (4-8 Jan 2027) | not yet held | - |

### CP1 - Topic pitch

**Feedback (lecturer):** in addition to my own website logs, use external data to compare
my data against, for example public scanner lists and public datasets.

**What I did with it:**

- Researched which public datasets fit (Linear KAP-62): `docs/public_datasets.md`.
- Made it a research question, RQ3 "How does kapsiar.sk compare with public baselines?":
  `docs/research_questions.md`.
- Ran the comparison (Linear KAP-64): `analysis/public_comparison.md` and
  `analysis/public_comparison.R`.
- Public scanner and crawler lists: I used the public crawler-user-agents list to check how
  many of my bot requests it recognises (it also validates the classifier, RQ1). I did not
  use IP-based threat lists (FireHOL, AbuseIPDB) because they need real IP addresses, which
  conflicts with my hash-first privacy rule, and they add little over the probe-path rules.
  Reasoning in `docs/public_datasets.md`.

### CP2 - First progress presentation

Presented on 20 Oct 2026; talk script in `docs/cp2_talk_script.md`.

No feedback was received on CP2.

### Mid-term (T1)

> **TODO (Peter):** type up the feedback received during the mid-term check (2-6 Nov
> 2026) and what was done with it, same format as CP1 above.

### CP4 - Second progress presentation

Presented in week 2.4 (30 Nov - 4 Dec 2026).

> **TODO (Peter):** type up the feedback received (or, if none, note that explicitly as
> with CP2) and what was done with it.

### CP5 - Final class presentation

Scheduled for week 2.7 (4-8 Jan 2027); not yet held.

> **TODO (Peter):** fill in after the session.
