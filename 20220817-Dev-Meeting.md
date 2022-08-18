## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Agenda

## Notes

- Open Drone ID - Can we remove all WIP on the existing set?
  - Yes, with caveat that OPEN_DRONE_ID_ARM_STATUS vs using MAV_STATE is discussed.
    - The `OPEN_DRONE_ID_ARM_STATUS` has a reason. This is considered important.
  - AO HamishW to create PR. 
  - **DONE** - [common: OpenDroneID messages no longer WIP](https://github.com/mavlink/mavlink/pull/1882#top)
#1882

- [common: extend MISSION_CURRENT #1869](https://github.com/mavlink/mavlink/pull/1869) 
  - Extends mission current to allow this to provide all information possibly needed for mission state - total items, mission FSM state, whether the mission is suspended.
  - Julian updated name to remove "FSM" which isn't helpful.
  - This can be merged after final review - **DONE**

- [Extend MAV_CMD_NAV_VTOL_TAKEOFF #1875](https://github.com/mavlink/mavlink/pull/1875)
  - Need to confirm that this behavior does not break anything - i.e. ArduPilot assumptions are met.
  - James going to see advice on best person to help. Probably Michael Du Bruel
  - HamishW. INvited Michael here: https://github.com/mavlink/mavlink/pull/1875#issuecomment-1219002936 . PR needs more work.

--- BELOW STILL BEING UPDATED ---

- [common.xml:TIMESYNC docs and extensions #1878](https://github.com/mavlink/mavlink/pull/1878)
  - Testing some of the discussions that came up in the doc PR [TIMESYNC](https://github.com/mavlink/mavlink-devguide/pull/433) (now paused).
  - Adds target system and component, and documentation on how this is actually used.
    - Timestamps are UNIX Epoch time or time since system boot in nanoseconds. This was never documented before but both ArduPilot and PX4 use time since boot.
  - Peter asked a question about what to do if you get system/component back as 0 in a response, which would indicate that the remote system has not been updates. I have suggested "report error". The old way is broken; we should all update. 
  - What needs to happen to progress this?

- [MISSION_CHECKSUM](https://mavlink.io/en/messages/development.html#MISSION_CHECKSUM) and [MISSION_CHANGED](https://mavlink.io/en/messages/development.html#MISSION_CHANGED)
  - Serve very similar purpose. We should remove one and make sure we do implement the other.
    - Removal: https://github.com/mavlink/mavlink/pull/1879
  - Concern about cost of generating checksum : https://github.com/ArduPilot/ardupilot/pull/20834#issuecomment-1217508046 - possible solutions?
  - Can we get review/thoughts?
  - More generally can we go through development and have a process for removal. I was thinking WIP should be there with a timestamp. No "development forever".

- [Mission item - document values for autocontinue #1868](https://github.com/mavlink/mavlink/pull/1868) - Julian OK with this. How about you James. Note, autocontinue is not implemented on ArduPilot.

- [minimal: try to make component ID less confusing](https://github.com/mavlink/mavlink/pull/1876) - a good idea, OK ?

<!--

- [Mission item - document values for autocontinue #1868](https://github.com/mavlink/mavlink/pull/1868)
  - in agreement on behaviour of set current and autocontinue - just confusing ourselves.
  - concerns about jumps - AO hamish to document:
    - what 0 jumps means
      - Done in https://github.com/mavlink/mavlink/pull/1871
    - note that there are no inherent maximum number of jumps or number of jump items, but there may be autopilot limits.
  - concern about no way to programmatically reset a mission except to upload a new one
    - **DONE** [MAV_CMD_DO_SET_MISSION_CURRENT - allow mission resetting #1870](https://github.com/mavlink/mavlink/pull/1870) AO Hamish to update [MAV_CMD_DO_SET_MISSION_CURRENT](https://mavlink.io/en/messages/common.html#MAV_CMD_DO_SET_MISSION_CURRENT) proposing reset mission and autocontinue options (or other option if on further thought this isn't good).
  - Concern about how systems know the mission state - e.g. when mission is complete, how can a system know the reason it is loitering. 
    - AO Julian to propose [MISSION_CURRENT](https://mavlink.io/en/messages/common.html#MISSION_CURRENT) update to add number of items, and mission state: running, paused, finished. Not started = paused I presume.
      - IN progress in [common: extend MISSION_CURRENT #1869](https://github.com/mavlink/mavlink/pull/1869)



- [Yet another effort towards unified gimbal device messages](https://github.com/mavlink/mavlink/issues/1860)
  - Julian will progress.
- [Adding additional remote ID message definitions #1865](https://github.com/mavlink/mavlink/pull/1865) - OpenID 

These are waiting on feedback:
- [Add HEXADECAROTOR #1864](https://github.com/mavlink/mavlink/pull/1864#)
- [Add post-landed behavior setting for NAV_LAND command #1867](https://github.com/mavlink/mavlink/pull/1867)
  - Any progress
  
Follow ups:
- AO Hamish - Reserve the MAVLink 1 range - Not done yet.  
-->

Attendees: Hamish, JulianO, JamesP, Thomas Debrunner
