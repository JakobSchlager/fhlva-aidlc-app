
INCIDENT RECORD — group: Trackers   phase: 01
IC: Pascal Stadler   OL: Jakob Schlager   CL + scribe: Stefan Kastenhofer

STATUS SUMMARY (top of the page, keep current; this is the handover)
  1. What is wrong, in one sentence: RESponse Time and failed slos failed; restart loop; 
  2. Who is affected, since when (incident time): all services (at our tracker service the db calls)
  3. What we think is happening (and how sure we are): Select calls to db take to long, because 20 calls per request
  4. What we have changed so far, and what happened: scaled db, nothing happened
  5. What we are doing next, who owns it, and when the next update is due: check last changes; team trackers; asap

LOG   (incident time | what was seen / said / tried | result)
  14:03 | inject slide "T_ · Phase 1 · 14:03" opened |
  14:03 | theory: not cpu                   | tested by  -> confirmed 14:08
  14:08 | theory: db is problem (20 select in trace) 
  14:09 | commander bridge -> overall incident manager: Pascal Stadler(trackers)
  14:13 | update sent to CTO: requests langsam, alle services betroffen, es failen requests |
  14:13 | mitigation PROPOSED: DB scaling      | announced on the bridge: yes, at 14:13
  hh:mm | theory:    | tested by ... -> confirmed / refuted
  hh:mm | mitigation PROPOSED: ...      | announced on the bridge: yes/no, at hh:mm
  hh:mm | outcome slide opened at hh:mm | what it showed:
  hh:mm | update sent to (CTO / campaign manager): ... |
  hh:mm | hint requested: 1 / 2 / 3     |

BRIDGE NOTES  (what the other groups see, what was agreed, who is overall IC)
Overall IC: Pascal Stadler - All see failing requests / timeouts - No more logins / register by auth service

OPEN QUESTIONS  (anything you could not answer — these become action items)

---

INCIDENT RECORD — group: Trackers   phase: 02
IC: Jakob Schlager   OL: Stefan Kastenhofer   CL + scribe: Pascal Stadler

STATUS SUMMARY (top of the page, keep current; this is the handover)
  1. What is wrong, in one sentence: Seem liked it was caused by FF - Service seems to be recoverd
  2. Who is affected, since when (incident time): Users (primarily get requests) from 14:03 - 14:35 -> Then healthy again
  3. What we think is happening (and how sure we are): Pretty sure caused by FF
  4. What we have changed so far, and what happened: Scaled DB - No effect ; Disabled FF
  5. What we are doing next, who owns it, and when the next update is due: Service currently healthy - Observing

LOG   (incident time | what was seen / said / tried | result)
  14:03 | inject slide "T_ · Phase 1 · 14:03" opened |
  14:03 | theory: not cpu                   | tested by  -> confirmed 14:08
  14:08 | theory: db is problem (20 select in trace) 
  14:09 | commander bridge -> overall incident manager: Pascal Stadler(trackers)
  14:13 | update sent to CTO: requests langsam, alle services betroffen, es failen requests |
  14:13 | mitigation PROPOSED: DB scaling      | announced on the bridge: yes, at 14:13
  14:18 | mitigation: POD scaling -> No, as db is bottleneck (Assumption it would get worse by scaling) | announced on the bridge: no, as not doing it
  14:23 | Marketing wants push at 15:00 -> Decision No - Verschieben -   | As we would assume more user would make it worse
  14:23 | mitigation PROPOSED: Disable FF 'FEATURE_ENTRY_DAYS_TOTAL', assumption: Reduces DB load      | announced on the bridge: yes, at 14:23 (Not done until 14:29)
  14:28 | mitigation PROPOSED: Rollback application,      | input on the bridge from CTO: no, at 14:28 
  14:29 | Toggled FF 'FEATURE_ENTRY_DAYS_TOTAL' | Outcome: Service again healthy (after T+6)
  14:29 |  Joint bridge | no communication to individual bridges
  14:33 |  Handover


BRIDGE NOTES  (what the other groups see, what was agreed, who is overall IC)
  Overall IC: Jakob Schlager
  The other groups identified that the used image is "latest", i.e. a rollback is not easy.
  Furthermore, the password hash feature flag was identified as a potential problem. However, other teams also noticed that turning this flag off could lead to issues (i.e. incompatible hashing -> users are locked out if the old system is switched on again.).
  In the frontend / Kubernetes team the CPU hit limits. However, scaling this was determined to not be a reasonable action.
  
OPEN QUESTIONS  (anything you could not answer — these become action items)

---

INCIDENT RECORD — group: Trackers   phase: 03
IC: Stefan Kastenhofer   OL: Pascal Stadler   CL + scribe: Jakob Schlager

STATUS SUMMARY (top of the page, keep current; this is the handover)
  1. What is wrong, in one sentence:
  2. Who is affected, since when (incident time):
  3. What we think is happening (and how sure we are):
  4. What we have changed so far, and what happened:
  5. What we are doing next, who owns it, and when the next update is due:

LOG   (incident time | what was seen / said / tried | result)
  14:03 | inject slide "T_ · Phase 1 · 14:03" opened |
  14:03 | theory: not cpu                   | tested by  -> confirmed 14:08
  14:08 | theory: db is problem (20 select in trace) 
  14:09 | commander bridge -> overall incident manager: Pascal Stadler(trackers)
  14:13 | update sent to CTO: requests langsam, alle services betroffen, es failen requests |
  14:13 | mitigation PROPOSED: DB scaling      | announced on the bridge: yes, at 14:13
  14:18 | mitigation: POD scaling -> No, as db is bottleneck (Assumption it would get worse by scaling) | announced on the bridge: no, as not doing it
  14:23 | Marketing wants push at 15:00 -> Decision No - Verschieben -   | As we would assume more user would make it worse
  14:23 | mitigation PROPOSED: Disable FF 'FEATURE_ENTRY_DAYS_TOTAL', assumption: Reduces DB load      | announced on the bridge: yes, at 14:23 (Not done until 14:29)
  14:28 | mitigation PROPOSED: Rollback application,      | input on the bridge from CTO: no, at 14:28 
  14:29 | Toggled FF 'FEATURE_ENTRY_DAYS_TOTAL' | Outcome: Service again healthy (after T+6)
  14:29 |  Joint bridge | no communication to individual bridges
  14:33 |  Handover
  14:45 | update sent to (CTO / campaign manager): Relevanz der Feature flags für Marketing Push. Muss das jetzt umgesetzt werden oder werden die Code Changes auf kommende Woche verschoben? |
  14:45 | outcome slide opened at 14:29 | what it showed: Switch the three feature flags off by configuration commit (GitOps).

BRIDGE NOTES  (what the other groups see, what was agreed, who is overall IC)
  Die 3 feature flags (außer password hash) sollen deaktiviert werden, hat irgendein Team etwas dagegen? Relevanz der Feature flags für Marketing Push. Muss das jetzt umgesetzt werden oder werden die Code Changes auf kommende Woche verschoben?
  

OPEN QUESTIONS  (anything you could not answer — these become action items)
