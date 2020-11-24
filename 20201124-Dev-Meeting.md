## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

Agenda
- Why so many issues in this list?
- [Added mission checksum message #1172](https://github.com/mavlink/mavlink/pull/1172) and [common: add new_mission extension to MISSION_COUNT message #1527](https://github.com/mavlink/mavlink/pull/1527) - lets get them in. 
- MAV_CMD_REQUEST_MESSAGE back into common.xml?
- [Change EFI_STATUS flow units from g to cm^3 #1526](https://github.com/mavlink/mavlink/pull/1526) - Any objections?
- [Move MAV_CMD_DO_AUTOTUNE_ENABLE to common #1525](https://github.com/mavlink/mavlink/pull/1525) - Michael/James - were you able to work out how completion is detected?
- [Proposal for extending COMMAND_LONG to allow for arbitrary param types #1523](https://github.com/mavlink/mavlink/issues/1523) - Julian, any further thinking on this?
- [generator: mavlink_channel_t with correct length #473](https://github.com/ArduPilot/pymavlink/pull/473) - James - reping Tridge if this is still open. 
- [add pseudo oblique function to 206 CAM_TRIGG_DIST - 1508](https://github.com/mavlink/mavlink/pull/1508) - Merged on basis that IS going into PX4. Can attendee of devcall confirm this was agreed (Igor indicated yes, but not in minutes)
- [common: Add 'Inclusion Group' to fence for 'OR' fences #1510](https://github.com/mavlink/mavlink/pull/1510) - Lorenz - technical opinion required from PX4.
 
- [NAV_CONTROLLER_OUTPUT: add airspeed setpoint field](https://github.com/mavlink/mavlink/pull/1518) - Silvan to comment
  - If we add this setpoint, do we also need altitude setpoint
  - Would we be better with a separate message, and if so, what would be in it. 
  - FYI only we need to be more consistent in how we refer to setpoint field names. The same concept is referred to as desired, setpoint, target, and other variations. Generally target is probably recommended as "most neutral".
  - What is the intent for this - ie how will it be used. 
- WIP usage - report from Julian and James

Other things
- [common: add MAV_CMD to process custom actions on a waypoint #1516](https://github.com/mavlink/mavlink/pull/1516)
- [MAVlink Governance Policy](https://docs.google.com/document/d/1Bb0qF_ldeqGpy3OqtECclrKm00TB1rjZNXCmRopgmio/edit) (discussion doc)
- File-based protocols for params, missions, etc - Next steps Lorenz?
- Specific case - COMMAND_ACK extension fields WIP: https://mavlink.io/en/messages/common.html#COMMAND_ACK


## Notes


Attendees: ? HamishW, JamesP, JulianO, Michael Oborne, Philip Rowse. Apologies from Lorenz.