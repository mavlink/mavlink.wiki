## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

Agenda

- [MAVlink Governance Policy](https://docs.google.com/document/d/1Bb0qF_ldeqGpy3OqtECclrKm00TB1rjZNXCmRopgmio/edit) (discussion doc)
- Specific case - COMMAND_ACK extension fields WIP: https://mavlink.io/en/messages/common.html#COMMAND_ACK

## Notes

- Problems with Zoom ID. Set up private meeting to handle. AI Hamish to chase up with Ramon
- [MAVlink Governance Policy](https://docs.google.com/document/d/1Bb0qF_ldeqGpy3OqtECclrKm00TB1rjZNXCmRopgmio/edit) (discussion doc)
  - "Unofficial" discussion of some high level concerns of the participants.
  - Concern of reduced collaboration - "silo" development in dialects delivered as fait accompli. 
    - Benefit that people working on first implementation in dialect can focus on the use cases that matter to real world case.
    - Having new functions kept in separate protocols might  make it easier for them to share etc.
    - Think about ways of encouraging standarisation - that was the intent of "common" - libraries for re-use.
- [Command to allow geofence action to be set per-fence](https://github.com/mavlink/mavlink/pull/1482) - [FENCE_ACTION](https://mavlink.io/en/messages/common.html#FENCE_ACTION)
  - **DONE** AI Hamish Update to just build on top of existing ArduPilot options. 
- New instance xml markup. Good feature - was Don looped in?
  - No - appeared without particular notice. 
  - Similarly some things appeared in common that were not properly shared. Makes coordination difficult.

FYI
  - [BATTERY_STATUS add faults, remove SMART_BATTERY_STATUS #1456](https://github.com/mavlink/mavlink/pull/1456) - merged as mode field after much discussion.


Not discussed: 

- File-based protocols for params, missions, etc - Next steps Lorenz?
- [common: minor cleanup regarding scaled param5/param6 #1446](https://github.com/mavlink/mavlink/pull/1446) - is there a compromise?

Attendees: HamishW, JamesP, JulianO, JonasV.
- Apologies LorenzM