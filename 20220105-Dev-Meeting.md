## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

Notes

- Hamish away for 19th. Julian/James to make sure meeting either happens or is visibly cancelled. 
  
- [RFC 0016 - Mavlink Standard Modes](https://github.com/mavlink/rfcs/pull/17) - update to [Proposal: Support for common flight modes #1750](https://github.com/mavlink/mavlink/pull/1750)
  - James, waiting on ArduPilot feedback. 
  - (James) It is important that the names and descriptions of standard modes are intuitive, or at least not counter-intuitive.
    - This is the case for the current description of FW POSITION_HOLD. What this does is hold the current track of the vehicle when sticks released: with that name it should loiter.
    - If we want to use one name for both MC and FW we need to change the name so that it is sensible for both cases
    - Perhaps better to keep this mode but have separate modes for FW. This allows explicit commanding in FW mode.
    - Update discussed in https://github.com/mavlink/rfcs/pull/17#issuecomment-1006204197

- What is https://github.com/mavlink/mavlink/tree/master/cmake for - can we delete it? https://github.com/mavlink/mavlink/pull/1760
  - AO Hamish to delete. We can always restore from history if needed.

- [MAV_PROTOCOL_CAPABILITY_MISSION_FLOAT - deprecate #1768](https://github.com/mavlink/mavlink/pull/1768)
  - This can be deprecated (PR merged) but bit cannot be removed.
  - Hamish - revisited. Discussion continues in PR 

- Autotuning:
  - now allows axis to be specified. 
  - AO Hamish to create bug reports in flight stacks - https://github.com/PX4/PX4-Autopilot/issues/18959 and https://github.com/ArduPilot/ardupilot/issues/19702

- PeterB - external dialects into internal? https://github.com/mavlink/mavlink/pull/1761
  - This would allow Pymavlink to include all.xml dialects (currently broken).
  - Feels inflexible but perhaps short term pragmatic; in particular not clear that the patch would not have worked.
  - General feeling was that we should accept this because it is useful to be able to be able to manage collisions (build all.xml), and the division is only reasonable in the context of the governance model, which has not been formally accepted.

- [Extend WINCH_STATUS_FLAG and WINCH_ACTION #1766](https://github.com/mavlink/mavlink/pull/1766) - any objections
  - Some discussion. Need to see those changes and discuss with Randy, but aim is to update tomorrow (day after meeting). 



Did not cover
- [MAV_PROTOCOL_CAPABILITY_PARAM_FLOAT - redefine meaning](https://github.com/mavlink/mavlink/pull/1769)
  - Did not discuss what this means
- [PUNCTUAL WAYPOINTS](https://github.com/mavlink/mavlink/pull/1763) - any point in a condition_wait_until?
- [DISCUSS: MAV_FRAME_BODY_ to MAV_FRAME_MAV_](https://github.com/mavlink/mavlink/pull/1737) - better origin indicator than BODY

  - Progress on a Find an existing standard for frames and use that naming/agree convention body aligned
  - AO HamishW ask for thoughts on issue itself. [DONE](https://github.com/mavlink/mavlink/pull/1737#issuecomment-999912611)


<!--
Not discussed 

- [new message radio_status_extensions in development #1748](https://github.com/mavlink/mavlink/pull/1748)
  - Messages won't be updated until next year.

- Component support flags should be versioned? (originates here [Component Information Basics: add camera cap flag #1752](https://github.com/mavlink/mavlink/pull/1752)  )
  - HamishW - we keep on adding support flags to things for the reason that we don't have "microservice versioning protocol".
  - We don't have to have that protocol, but we do need to clearly identify how we work with flags 'n'such. 
  - Propose we continue to use flags but we always number them. 
  - Briefly discussed holes in story for camera - need to work out what the old messages are used for/where and document as v1.

- [AP: common: added voltage and current multipliers to BATTERY_STATUS #233](https://github.com/ArduPilot/mavlink/pull/233) and [16-cell support #1747](https://github.com/mavlink/mavlink/pull/1747)
  - Any progress?

- [Common.xml - WIP message review #1669](https://github.com/mavlink/mavlink/issues/1669) - do some more cleanup
-->

Attendees: HamishW, JamesP, JulianO, Jake Dahl