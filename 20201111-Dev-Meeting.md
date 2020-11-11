## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

Agenda

- [Proposal for extending COMMAND_LONG to allow for arbitrary param types #1523](https://github.com/mavlink/mavlink/issues/1523) Ollie idea for tagging intended data type.
- [common: Add 'Inclusion Group' to fence for 'OR' fences #1510](https://github.com/mavlink/mavlink/pull/1510)
- [generator: mavlink_channel_t with correct length #473](https://github.com/ArduPilot/pymavlink/pull/473) - Julian/James
- [NAV_CONTROLLER_OUTPUT: add airspeed setpoint field](https://github.com/mavlink/mavlink/pull/1518)
- [Introduce image groups to allow for correlating images with surveys #1500](https://github.com/mavlink/mavlink/pull/1500)
- [add pseudo oblique function to 206 CAM_TRIGG_DIST - 1508](https://github.com/mavlink/mavlink/pull/1508)

Maybe discuss: 

- File-based protocols for params, missions, etc - Next steps Lorenz?
- [common: minor cleanup regarding scaled param5/param6 #1446](https://github.com/mavlink/mavlink/pull/1446) - is there a compromise?
- Specific case - COMMAND_ACK extension fields WIP: https://mavlink.io/en/messages/common.html#COMMAND_ACK
- [MAVlink Governance Policy](https://docs.google.com/document/d/1Bb0qF_ldeqGpy3OqtECclrKm00TB1rjZNXCmRopgmio/edit) (discussion doc)
  NOTES from last time
  - Lorenz has being trying to act more in spirit of the doc - tagging James, encouraging more complete solutions etc.
  - Action on Lorenz to clarify wording around generator tooling and industry engagement.
  - General agreement on concept of "experimental" xml (or xml folder) for co-development of proposed standards. Ideally granular so can be picked up by dialects and standard.xml when needed.
  - Action to evaluate current use of WIP in prep for moving to this.
    - AO Julian to verify what WIP is supported in MAVSDK and PX4.
    - AO JamesP to confirm no impact of WIP removal on ArduPilot.
  - Aim is to move forward with intent of governance.

Do these ones form last week need a push?
- [common: add MAV_CMD to process custom actions on a waypoint #1516](https://github.com/mavlink/mavlink/pull/1516)


## Notes

- [Move MAV_CMD_DO_AUTOTUNE_ENABLE to common #1525](https://github.com/mavlink/mavlink/pull/1525) - No reason not to do this, but I would like to understand the current message flow.
  - AO Hamish to merge. MichaelO to try find out how ArduPilot knows that autotune is finished.






Not discussed: 
- [NAV_CONTROLLER_OUTPUT: add airspeed setpoint field](https://github.com/mavlink/mavlink/pull/1518)
- [Introduce image groups to allow for correlating images with surveys #1500](https://github.com/mavlink/mavlink/pull/1500)
- File-based protocols for params, missions, etc - Next steps Lorenz?
- [common: minor cleanup regarding scaled param5/param6 #1446](https://github.com/mavlink/mavlink/pull/1446) - is there a compromise?
- Specific case - COMMAND_ACK extension fields WIP: https://mavlink.io/en/messages/common.html#COMMAND_ACK
- 

Attendees: HamishW, JamesP, JulianO, Michael Oborne, Philip Rowse. Apologies from Lorenz.