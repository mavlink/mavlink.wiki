## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

- Hamish away for 19th.

- [DISCUSS: MAV_FRAME_BODY_ to MAV_FRAME_MAV_](https://github.com/mavlink/mavlink/pull/1737) - better origin indicator than BODY

  - Not sure that changing body helps - users have to read the description to be sure how things work. 
  - Either way `MAV_FRAME_BODY_FRD` is problematic. 
    - Description means the "FRD _tangent frame_ with origin centered on the vehicle". So this is like NED aligned with the front of the vehicle.
    - But FRD "really" commonly means body post aligned.
    - And we need frames for both FRD as it is now defined and FRD that is body aligned - what do we call them?
    - We can't use RPY as in the RFC because the things that use these frames don't specify angles. 
  - AO Two paths ON team.
    - Find an existing standard for frames and use that naming
    - Agree convention for body aligned.
  - AO HamishW ask for thoughts on issue itself. [DONE](https://github.com/mavlink/mavlink/pull/1737#issuecomment-999912611)
   
- [RFC 0016 - Mavlink Standard Modes](https://github.com/mavlink/rfcs/pull/17) - update to [Proposal: Support for common flight modes #1750](https://github.com/mavlink/mavlink/pull/1750)
  - James, waiting on ArduPilot feedback. 

- What is https://github.com/mavlink/mavlink/tree/master/cmake for - can we delete it? https://github.com/mavlink/mavlink/pull/1760

- Autotuning:
  - now allows axis to be specified. Lets get this supported in respective flight stacks.

- PeterB - external dialects into internal? https://github.com/mavlink/mavlink/pull/1761
  - What are concerns?

- [Extend WINCH_STATUS_FLAG and WINCH_ACTION #1766](https://github.com/mavlink/mavlink/pull/1761) - any objections

- [PUNCTUAL WAYPOINTS](https://github.com/mavlink/mavlink/pull/1763) - any point in a condition_wait_until?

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

Attendees: ?HamishW, JamesP, JulianO, Matej, Lorenz, Ramon, Thomas Debrunner.