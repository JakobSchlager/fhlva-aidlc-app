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

