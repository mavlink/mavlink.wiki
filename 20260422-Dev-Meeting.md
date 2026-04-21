General:

* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Agenda

- [#2461 development.xml: GPS:Add granular noise and jamming fields](https://github.com/mavlink/mavlink/pull/2461/changes#top)
- [#2420 common.xml: adjust description of MAV_CMD_DO_FLIGHTTERMINATION to loosen constraints](https://github.com/mavlink/mavlink/pull/2420/changes#top)
  - ArduPilot put itself out of compliance - termination prior to the change was always assumed to mean "End flight immediately and permanently but with failsafe actions", as opposed to kill switch "Disable FC and crash"
  - We'd prefer the current words, but we want alignment more.
  - AO HamishW to see if compromise weasel words can be found and suggest them. DONE in https://github.com/mavlink/mavlink/pull/2420/changes#r3054745343
- [#2313 GCS Operator control updates](https://github.com/mavlink/mavlink/pull/2313#top) - FYI


? Attendees: HamishW, Julian O, JamesP


<!-- 
Items not discussed: 

- [#2399 [Discussion] MAV_STANDARD_MODE_SAFE_RECOVERY - allow return mode](https://github.com/mavlink/mavlink/pull/2399#top)
  - FWIW great points in that. See https://github.com/mavlink/mavlink/pull/2399#issuecomment-3678721048
  - HamishW - need to understand why existing standard modes hard to create generic UI for before can progress.

-->



