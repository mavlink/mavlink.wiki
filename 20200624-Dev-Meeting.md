## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

Agenda
- Julian - Update on Gimbal?
- Hamish [Command: Clarify progress reporting](https://github.com/mavlink/mavlink-devguide/pull/243) - maybe. How to handle missed completion. Maybe yet another message to check progress forces either in progress or the last termination ACK to be resent?
- Nicolas de Palezieux [COMPONENT_INFORMATION: add actual_compid field #1394](https://github.com/mavlink/mavlink/pull/1394) - How to get component metadata for non-MAVLink components.
  - started process of merging, and then Don PR made this untennable "as is".
- Hamish [Separate repository for XML files #934](https://github.com/mavlink/mavlink/issues/934) - hot or not?
- Check out [Ardupilot Alerts](https://docs.google.com/document/d/1vLX0uRuPjPImEvvol0YnI2afBFTTNbcackr2JBIw_yc/edit#heading=h.e11al7ek8xy8)
- Hamish [MAV_CMD_NAV_LOITER_TIME: xtrack, improve definition #1402](https://github.com/mavlink/mavlink/pull/1402) - can we make MAV_CMD_NAV_LOITER_TO_ALT consistent?
- Hamish [MAV_PROTOCOL_CAPABILITY_TERRAIN - to mean "supports frame type"](https://github.com/mavlink/mavlink/issues/1339#issuecomment-648521089)?
- Hamish [using with pymavlink with dialects](https://github.com/mavlink/mavlink-devguide/pull/252#issuecomment-646725978)
- Hamish [Message range for private networks

## Notes 
### Call 1


  

Attendees: ? HamishW, JulianO, Lorenz, JamesP, Jonas, BazookaJoe,