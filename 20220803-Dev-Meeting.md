## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Notes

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

- [TIMESYNC](https://github.com/mavlink/mavlink-devguide/pull/433)
  - Sync is required mostly for components so ArduPilot approach including system id in timestamp does not fix this.
  - There may be other approaches being used - SYSTEM_TIME, PING.
  - AO: HamishW finish these V1 docs and find out what people are doing. IF needed, create V2 using mavlink approach.

- [Yet another effort towards unified gimbal device messages](https://github.com/mavlink/mavlink/issues/1860)
  - Julian will progress.
- [Adding additional remote ID message definitions #1865](https://github.com/mavlink/mavlink/pull/1865) - OpenID 

These are waiting on feedback:
- [Add HEXADECAROTOR #1864](https://github.com/mavlink/mavlink/pull/1864#)
- [Add post-landed behavior setting for NAV_LAND command #1867](https://github.com/mavlink/mavlink/pull/1867)
  - Any progress
  
Follow ups:
- AO Hamish - Reserve the MAVLink 1 range - Not done yet.  

Attendees: Hamish, JulianO, JamesP, 
