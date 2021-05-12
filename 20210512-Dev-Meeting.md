## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

- [Add simple FSM support to ORBIT_EXECUTION_STATUS message in common.xml #1622](https://github.com/mavlink/mavlink/pull/1622) - happy with proposal?
  - I would like to add better value than NaN for default Position - this adds to COMMAND LONG/INT confusion. What is valid?

- [common: make PARACHUTE_ACTION enum consistent #1633](https://github.com/mavlink/mavlink/pull/1633) - OK to merge. Minor cleanup. Why a component id?

- Common flight modes can we progress (standardisation/another query [share my modes](https://github.com/mavlink/mavlink/issues/1631))
  - We want a GCS to be able to get information about supported flight modes, display the current flight mode, display the supported modes and allow selection of a new mode.
  - We want a GCS to be able to use standard modes, knowing that they will have certain behaviour. A standard mode named "Auto" is different from a mode that happens to be named auto. Is there other metadata about a mode that would influence GCS rendering? Where I'm heading is that modes might require position or RC or whatever, an this could be useful to feed to the GCS as part of the metadata?
  - Separate modes for each type of vehicle or common modes? I.e. should auto be just one mode that is shared by all classes of vehicle. Or would a rover think it is in rover auto mode and an MC think it is in MC auto mode? If we use mode per vehicle we can just liberate mappings direct from ArduPilot e.g.[PLANE_MODE_AUTO](https://mavlink.io/en/messages/ardupilotmega.html#PLANE_MODE_AUTO), [COPTER_MODE_AUTO](https://mavlink.io/en/messages/ardupilotmega.html#COPTER_MODE_AUTO), [SUB_MODE_AUTO](https://mavlink.io/en/messages/ardupilotmega.html#SUB_MODE_AUTO), [ROVER_MODE_AUTO](https://mavlink.io/en/messages/ardupilotmega.html#ROVER_MODE_AUTO).
  - Suggestion
    - start with just two flight modes agreed as common: Auto and Position mode. 
    - use the Ardupilot mode enum values - move into common. These can be set using [MAV_CMD_DO_SET_MODE](https://mavlink.io/en/messages/common.html#MAV_CMD_DO_SET_MODE) and retrieved using the normal way from HEARTBEAT etc.
    - other flight modes "should" be defined in flight_stack dialect but that would be optional. 
    - Use component information json to get supported standard and dialect-specific modes for current airframe under separate keys.
      - For standard modes the info would include the standard id as per mavlink and presumably the base mode (Not sure what else). Point is, if you have this information you can use SET_MODE to set the mode in the normal way without having to know anything else about the system.
      - For other modes the info would have the id value of the custom mode and the base mode (again, point being that you don't need to change anything else to use this). In addition they would have a name for the mode (which could not be a standard mode), and maybe a URL for a link to a description, maybe a short description? Anything else.

- Enum bugs:
  - Propose: Enums are no longer allowed to auto-allocate enum values because potential for nasty bugs.
  - ...

- Get things into flight stacks: 
  - [Geofence action command per-fence](https://github.com/mavlink/mavlink/pull/1482) - merged into development.xml. 
  - [MISSION_CHECKSUM](https://github.com/mavlink/mavlink/pull/1611#issuecomment-833111006) - ArduPilot implementation. PX4? Good to have QGC in place at least.

Queries we didn't cover last time. 

- [common.xml: add fields to smart_battery_info](https://github.com/mavlink/mavlink/pull/1618) - Any objections? Any implementers?
- [MAVLink signature check in C library does not check signing_streams's link_id when creating new stream #1619](https://github.com/mavlink/mavlink/issues/1619) - can I get a technical review please?

## Notes



Attendees: ?HamishW, Lorenz, JulianO, Apologies: JamesP