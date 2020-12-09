## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

- When to hold next meeting? 23 Dec scheduled (I can do). HW away on 6th.
- [Adding STorM32 dialect](https://github.com/mavlink/mavlink/pull/1537) - what's the model here, can we support it?
- Travis-ci.org shuts down 31 December. ArduPilot is transferring some of our relevant CI to github actions ... [is this on track/any other actions for us as team?] - Does this cover generation of the c libraries?
- [add messages for events interface #1531](https://github.com/mavlink/mavlink/pull/1531) - Component information metadata is the basis - needs some rules around change management (probably similar to the ones around standard.xml).
- Autotune - [managing this kind of thing](https://github.com/ArduPilot/mavlink/pull/164#issuecomment-741338822)
- [Mission checksum message](https://github.com/mavlink/mavlink/pull/1172#issuecomment-741526478) - last orders
- [MAVlink Governance Policy](https://docs.google.com/document/d/1Bb0qF_ldeqGpy3OqtECclrKm00TB1rjZNXCmRopgmio/edit) - Lorenz and JamesP - result?


Other/historical
- [Proposal for extending COMMAND_LONG to allow for arbitrary param types #1523](https://github.com/mavlink/mavlink/issues/1523) - Julian not present so could not discuss.
- [NAV_CONTROLLER_OUTPUT: add airspeed setpoint field](https://github.com/mavlink/mavlink/pull/1518) - Silvan did not attend. Parked.
  - If we add this setpoint, do we also need altitude setpoint
  - Would we be better with a separate message, and if so, what would be in it. 
  - FYI only we need to be more consistent in how we refer to setpoint field names. The same concept is referred to as desired, setpoint, target, and other variations. Generally target is probably recommended as "most neutral".
  - What is the intent for this - ie how will it be used. 
- [common: add MAV_CMD to process custom actions on a waypoint #1516](https://github.com/mavlink/mavlink/pull/1516)
- File-based protocols for params, missions, etc - Next steps Lorenz?
- Specific case - COMMAND_ACK extension fields WIP: https://mavlink.io/en/messages/common.html#COMMAND_ACK

## Notes

<!--




Not discussed


--->


Attendees: ? HamishW, JamesP, Michael Oborne, Philip Rowse, kunle Kunle, Ji .Julian.