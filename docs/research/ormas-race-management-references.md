# ORMAS — Race management software references

**Status:** Internal research working note — not an approved requirement or architecture decision.  
**Reviewed:** 2026-12-16  
**Related issues:** ORMAS #22 (application architecture), #23 (start detection API), #24 (manual and assisted workflow), #25 (simulated provider).

## Purpose and scope

ORMAS remains a project for optical boat identification and race committee assistance. A manual and simulated-provider race-officer application is a possible initial proof of concept (PoC), enabling software and usability validation independently of long-range optical feasibility. Starts are the first priority; finish recording and mark passage are later candidates. No change to release scope or implementation authorisation is implied.

## Reference catalogue

The priorities below are proposed research priorities, not product rankings. Features are based on publicly available descriptions, documentation and source repository information; applications have not been installed or tested.

| Reference | Category | Why investigate | Proposed priority |
|---|---|---|---|
| [Sailrace](https://sailrace.app/) | Race officer workflow | Offline operation, competitor selection, starting procedures, individual recalls, timing, Sailwave-compatible CSV | P1 |
| [Regatta Score](https://apps.apple.com/us/app/regatta-score/id979994804) | Race officer workflow | iPad/iPhone interface; OCS marking, start and finish recording | P1 |
| [Eclipse Azimuth Sailing Analytics](https://projects.eclipse.org/projects/technology.sailing-analytics) (formerly SAP Sailing Analytics) | Open-source technical reference | Race Manager and Buoy Pinger apps; event model, application boundaries, APIs and architecture | P1 |
| [Vakaros RaceSense](https://www.vakaros.com/pages/racesense) | Assisted starting detection | Tablet-based Race Control, interaction between detector and official | P1 |
| [Sailwave](https://sailwave.com/) | External scoring and interoperability | Competitor and result exchange, timing, scoring codes, fleet context; avoid reimplementing full scoring | P1 |
| [Scoring Assistant](https://play.google.com/store/apps/details?id=dk.martinschultz.boatrace) | Race timing and scoring exchange | Roster handling, finish recording and Sailwave interoperability | P2 |
| [RaceTac Committee](https://www.racetac.com/mobile_products.htm) | Committee operations | Race timing, roles and committee/mark boat station concepts | P2 |
| [Regatta Committee](https://www.regattacommittee.com/) | Race officer workflow | Simple mobile finish capture and results sharing | P2 |
| [Roundings — Sailing Scorer](https://apps.apple.com/es/app/roundings-sailing-scorer/id6808292244) | Mark observation and scoring | Mark passage recording and offline operation; later-phase reference | P3 |

## Source links and research questions

### Sailrace
- [Official documentation](https://sailrace.app/docs)
- [FAQ — offline use and Sailwave export](https://sailrace.app/faq)
- [King George Sailing Club — practical officer instructions](https://www.kgsc.org.uk/using-the-sailrace-app)
- Investigate: task sequence, recall workflow, recording an unidentified observation, correction workflow, offline preparation and export. Verify features hands-on before treating them as established.

### Regatta Score
- [App Store listing](https://apps.apple.com/us/app/regatta-score/id979994804)
- Investigate: number selection, simultaneous events, correction, OCS entry, tablet ergonomics and voice control.

### Eclipse Azimuth / SAP Sailing Analytics
- [Eclipse project](https://projects.eclipse.org/projects/technology.sailing-analytics)
- [SAP downstream GitHub repository](https://github.com/SAP/sailing-analytics)
- [Developer Hub](https://docs.sapsailing.com/)
- [SAP announcement of open sourcing](https://community.sap.com/t5/technology-blog-posts-by-sap/sailing-analytics-goes-open-source/ba-p/14268880)
- Investigate: domain terminology, race manager clients, APIs, synchronization and architecture. The project is substantially broader than ORMAS; do not adopt its architecture by default. Apache 2.0 publication is documented; check current upstream, individual files, dependencies, headers and notices before any reuse in MPL-2.0 ORMAS.

### RaceSense
- [Product](https://www.vakaros.com/pages/racesense)
- [Resources / Race Control](https://www.vakaros.com/en-eu/pages/racesense-resources)
- Investigate: setup, start procedure, candidate/OCS presentation, operator confirmation and failure recovery. A comparable open API is not established by these sources.

### Sailwave
- [Official reference](https://www.sailwave.com/help-reference)
- [Import race results](https://www.sailwave.com/how-do-i-import-a-list-of-race-results)
- [Scoring system](https://sailwave.com/scoring-system)
- [Third-party resources](https://www.sailwave.com/thirdparty)
- Investigate: competitor matching, supported result import fields (position, elapsed time, laps, start/finish times and codes), CSV syntax, race/fleet mapping, leading zeros and corrections. Validate with synthetic data before claiming compatibility. ORMAS should export reviewed operational records, not automatically turn raw detector suggestions into scoring codes. No native Sailwave API is assumed.

### Other references
- [Scoring Assistant — Android](https://play.google.com/store/apps/details?id=dk.martinschultz.boatrace)
- [RaceTac Committee — manual](https://www.racetac.com/committeehelp.htm)
- [Regatta Committee — FAQ](https://www.regattacommittee.com/faq.html)
- [Roundings — App Store](https://apps.apple.com/es/app/roundings-sailing-scorer/id6808292244)

## Suggested comparison dimensions

- Manual operation without a detector; assisted workflow and official authority.
- Roster and boat identity; unknown, ambiguous and corrected identities.
- Start attempts, recalls and corrections; finish and mark passage as later topics.
- Tablet usability, outdoor visibility, interaction cost and operator workload.
- Offline readiness, recovery, synchronization and preservation of observations.
- Evidence and audit history; separation between detection suggestions and official decisions.
- Import/export and scoring-system boundaries; multilingual UX (EN/ES first, IT/PT later).
- Reuse rights, licensing, availability, integration cost and observed limitations.

## Validation and handling

Compare published claims with hands-on tests and interviews with race officers. Keep sources, versions, dates, and actual test outcomes distinct. Do not copy proprietary code, assets, interface artwork or documentation; independently design solutions and verify rights before reusing licensed code. Record interview material and non-public event data only with appropriate permission and access control. This note contains public references only but is intended for internal working use pending a storage decision. No repository mutation is implied.
