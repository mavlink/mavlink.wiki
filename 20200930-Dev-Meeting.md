## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).



## Notes

- Problems with Zoom ID. Set up private meeting to handle. AI Hamish to chase up with Ramon
- [MAVlink Governance Policy](https://docs.google.com/document/d/1Bb0qF_ldeqGpy3OqtECclrKm00TB1rjZNXCmRopgmio/edit) (discussion doc)
  - "Unofficial" discussion of some high level concerns of the participants.
  - Concern of reduced collaboration - "silo" development in dialects delivered as fait accompli.
  - Benefit that people working on first implementation in dialect can focus on the use cases that matter to real world case.
  - Having new functions kept in separate protocols might  make it easier for them to share etc.
- [Command to allow geofence action to be set per-fence](https://github.com/mavlink/mavlink/pull/1482) - [FENCE_ACTION](https://mavlink.io/en/messages/common.html#FENCE_ACTION) - FYI maybe push back to ArduPilot and define GEOFENCE_ACTION. Do we need thrust control on return.
- [common: minor cleanup regarding scaled param5/param6 #1446](https://github.com/mavlink/mavlink/pull/1446) - is there a compromise?

FYI
  - [BATTERY_STATUS add faults, remove SMART_BATTERY_STATUS #1456](https://github.com/mavlink/mavlink/pull/1456) - merged as mode field after much discussion.
  - New instance xml markup. Good feature - was Don looped in?


Not discussed: 


- File-based protocols for params, missions, etc - Next steps Lorenz?


Attendees: ? HamishW, JamesP, JulianO,  ClaudioM, Michael Oborne, Philip Rowse, JonasV.
- Apologies LorenzM