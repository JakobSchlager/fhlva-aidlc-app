## Part 2 — Post-mortem (one per group, covering the **whole** incident)

<!--
Write it **blameless**: what the system allowed and what information was missing, not who changed which setting. Use your own table's numbers *and* what the bridge learned about the other services. Start with the sections you can fill from the record; leave a visible `TODO` rather than guessing.
-->

### 1. Summary
<!--
What happened, for how long, how bad — a few sentences. Someone who reads only this should know whether to care.
-->

Trackers recorded 32 minutes of user impact (14:03–14:35). List latency reached 22.9 s at p95, and 190 Tracker requests failed at 14:07. The tabletop deck attributes the Tracker overload to campaign traffic and the extra work added by three feature flags. Database scaling had no observed effect.

### 2. Impact
<!--
Who and what was affected, **with numbers**: which service steps breached which SLO, from when to when (incident time), how many requests failed, how much of the error budget that consumed. Name the services you could not see and say so.
-->

The tracking service received SLO violations for "listEntries" at 14:03. Response time p95 was 1,062 ms, while the target was < 1,000 ms.
This escalated to failures for basically all SLOs at 14:13, while at 14:07 the first failures were observed (98 for getSummary, 69 for listEntries, 23 for createEntry).

Trackers reported recovery at 14:35. Shows list and create p95 below 50 ms six minutes after the flag "FEATURE_ENTRY_DAY_TOTALS" was switched off via GitOps at 14:29, with load unchanged.

The bridge reported timeouts across services, unavailable Auth login and registration, and Frontend/Kubernetes hitting CPU limits. Tracker traces identify Statistics and Health Notification as callers but give no caller-side SLO or recovery metrics.

TODO: Confirm exact breach windows, full-incident failure counts and error-budget burn, and impact and recovery metrics for Auth, Frontend, Statistics, and Health Notification.

### 3. Detection
<!--
How did we find out: an alert, a person looking, a user report? How long between the first symptom (14:03) and our declaration? What would have found it sooner?
-->

A `tracking_list` alert flagged rising latency and CPU at 14:03, three minutes after the campaign push. An overall incident commander was named at 14:09, six minutes after the alert. Caller-specific request-rate alerts could have flagged rising load sooner.

### 4. Timeline
<!--
Incident time | what happened | what we did | who. Take it from the scribe's record. Include the wrong turns and when each was ended.
-->

| Incident time | What happened / response | Who |
| --- | --- | --- |
| 13:40–14:00 | Three campaign flags enabled at 13:40; Auth enabled `FEATURE_STRONG_PASSWORD_HASH` at 13:52. No image changed. The campaign push went out at 14:00. | Deployment change log (deck p. 7) |
| 14:03–14:08 | Latency alert fired. Trackers deprioritized CPU and investigated the database after seeing 20 repeated SELECTs in a trace. CPU was at about 670m of 1,000m at 14:07. | Trackers |
| 14:08 | Database connection waits were interrupted and the Tracker container restarted. | Tracker telemetry |
| 14:09 | Overall incident commander named. | Pascal Stadler |
| 14:10 | Liveness probes failed and the container restarted again. A newly started pod reached about 990m CPU in its first minute. | Tracker telemetry |
| 14:13 | CTO briefed; database scaling proposed on the bridge. Scaling later had no observed effect; execution time was not logged. | Trackers |
| 14:18 | Pod scaling rejected because the database was the suspected bottleneck. | Trackers |
| 14:23 | Trackers proposed disabling `FEATURE_ENTRY_DAY_TOTALS`. The log also records postponing a planned 15:00 marketing push. | Trackers; Jakob Schlager |
| 14:28 | Application rollback proposed and declined. | CTO (decision) |
| 14:29 | Tracker flag disabled. Joint bridge convened; individual bridges were not updated. | Trackers / joint bridge |
| 14:33–14:35 | Handover at 14:33; Tracker service reported healthy at 14:35. | Trackers |
| 14:45 | An update asked whether marketing needed the flags. The outcome slide called for disabling three flags via GitOps, excluding the password-hash flag. Completion was not logged. | Tracker record |

### 5. Root cause(s) and trigger — keep them apart
<!--
- **Trigger**: what set it off at that moment?
- **Root cause(s)**: what made the system vulnerable to that trigger?
- **Contributing factors**: what made it worse or slower to resolve (gates, SLOs, capacity, missing timeouts, information that was not shared)?
-->

- **Trigger:** The 14:00 campaign push increased traffic after the 13:40 configuration release. List traffic rose from 35 to 210 requests/min by 14:03; summary traffic rose from 5,863 to 8,466 requests/min by 14:05.
- **Root cause:** `FEATURE_ENTRY_DAY_TOTALS` added one database query per listed entry (N+1 Bug). This lead to increased database load. `FEATURE_LIVE_TREND` added one call per trend-window day, `FEATURE_LIVE_WARNINGS` added seven per warnings list.
- **Contributing factors:** Testing load was insufficient, even for the individual tracking service, which did not reveal the combined campaign load. The `latest` tag limited rollback options, and individual bridges missed the joint-bridge update. The bridge flagged a potential lockout risk if the separate password-hash flag were disabled.

### 6. What went well · What went poorly · Where we got lucky
<!--
Include the roles and the handovers: what did the incoming Incident Commander lack?
-->

- **Went well:** The bridge received mitigation proposals, and Trackers observed recovery after disabling the flag.
- **Went poorly:** Database scaling had no observed effect, and the joint bridge did not communicate (changes) effectively to the individual bridges.
- **Roles and handover:** IC / operations lead / communications lead and scribe rotated from Pascal Stadler / Jakob Schlager / Stefan Kastenhofer, to Jakob / Stefan / Pascal, then Stefan / Pascal / Jakob.
- **Got lucky:** The password-hash flag was disabled, but did not cause a lockout.

### 7. Action items
<!--
| Item (a checkable state, not "be more careful") | Type (prevent / detect / mitigate / process) | Priority | Owner | Tracking item |
| --- | --- | --- | --- | --- |
| e.g. "a combined-load test runs in the release gate before more than one fan-out feature can be enabled" | prevent | | | |
-->

| Proposed item | Type | Priority | Owner | Tracking item |
| --- | --- | --- | --- | --- |
| Update the load testing scenarios. Increase the load in the testing scenarios to reflect the combined impact of all active features. | prevent | high | everyone | 1 |
| Update the tagging strategy to ensure proper versioning and rollback capabilities. | mitigate | high | everyone | 2 |

### 8. Glossary / background
<!--
For a reader outside your team: the services, the feature flags, the SLOs you used.
-->

- **Trackers:** Service whose GET requests were primarily affected. **Auth:** Handles login and registration.
- **Feature flag:** A configuration switch. The incident log calls the Tracker flag `FEATURE_ENTRY_DAYS_TOTAL`; the deck and deployment use `FEATURE_ENTRY_DAY_TOTALS`.
- **GitOps:** Applying configuration changes through version control. **SLO:** Service-level objective; **p95** is the 95th-percentile latency.
