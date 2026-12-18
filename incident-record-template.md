# Lab 5 — Incident Record and Post-Mortem Template


---

## Part 1 — Incident record (one document per table, kept by whoever is scribe)

```
INCIDENT RECORD — group: ____________   phase: __
IC: ____   OL: ____   CL + scribe: ____            (change at each rotation, write the incident time)

STATUS SUMMARY (top of the page, keep current; this is the handover)
  1. What is wrong, in one sentence:
  2. Who is affected, since when (incident time):
  3. What we think is happening (and how sure we are):
  4. What we have changed so far, and what happened:
  5. What we are doing next, who owns it, and when the next update is due:

LOG   (incident time | what was seen / said / tried | result)
  14:03 | inject slide "T_ · Phase 1 · 14:03" opened |
  hh:mm | theory: ...                  | tested by ... -> confirmed / refuted
  hh:mm | mitigation PROPOSED: ...      | announced on the bridge: yes/no, at hh:mm
  hh:mm | outcome slide opened at hh:mm | what it showed:
  hh:mm | update sent to (CTO / campaign manager): ... |
  hh:mm | hint requested: 1 / 2 / 3     |

BRIDGE NOTES  (what the other groups see, what was agreed, who is overall IC)

OPEN QUESTIONS  (anything you could not answer — these become action items)
```

Rules that make this record usable: write what you *saw*, not only what you concluded; log every card you open and when; a change is not "done" until it is announced on the bridge and logged here.

---

## Part 2 — Post-mortem (one per group, covering the **whole** incident)

Write it **blameless**: what the system allowed and what information was missing, not who changed which setting. Use your own table's numbers *and* what the bridge learned about the other services. Start with the sections you can fill from the record; leave a visible `TODO` rather than guessing.

### 1. Summary
What happened, for how long, how bad — a few sentences. Someone who reads only this should know whether to care.

### 2. Impact
Who and what was affected, **with numbers**: which service steps breached which SLO, from when to when (incident time), how many requests failed, how much of the error budget that consumed. Name the services you could not see and say so.

### 3. Detection
How did we find out: an alert, a person looking, a user report? How long between the first symptom (14:03) and our declaration? What would have found it sooner?

### 4. Timeline
Incident time | what happened | what we did | who. Take it from the scribe's record. Include the wrong turns and when each was ended.

### 5. Root cause(s) and trigger — keep them apart
- **Trigger**: what set it off at that moment?
- **Root cause(s)**: what made the system vulnerable to that trigger?
- **Contributing factors**: what made it worse or slower to resolve (gates, SLOs, capacity, missing timeouts, information that was not shared)?

### 6. What went well · What went poorly · Where we got lucky
Include the roles and the handovers: what did the incoming Incident Commander lack?

### 7. Action items
| Item (a checkable state, not "be more careful") | Type (prevent / detect / mitigate / process) | Priority | Owner | Tracking item |
| --- | --- | --- | --- | --- |
| e.g. "a combined-load test runs in the release gate before more than one fan-out feature can be enabled" | prevent | | | |

### 8. Glossary / background
For a reader outside your team: the services, the feature flags, the SLOs you used.

