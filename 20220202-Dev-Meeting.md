## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

- [Add radius to DO_REPOSITION #1787](https://github.com/mavlink/mavlink/pull/1787)
- [MAV_WINCH_STATUS_CLUTCH_ENGAGED: clarify definition #1781](https://github.com/mavlink/mavlink/pull/1781) - Randy?

Notes: (TBD)

From last week
- Update on common flight modes? https://github.com/mavlink/rfcs/pull/17
  - James: Cruise sugggestion is ok, position mode/position hold doesn't make sense for fixedwing.
  - Lorenz: Agrees, position hold for multicopter, cruise for things that move forward. What about loiter.
  - James: Loiter in fixedwing is orbit, Loiter in multicopter holds position, differently from position hold mode.
  - Julian: but loiter is an important mode for fixedwing
  - James: circle mode is an emergency mode without GPS (constant bank)
  - James: we could call it orbit
  - James: mode reporting, in heartbeat makes him nervous.
  - Julian: should be a separate message
  - Lorenz: should set a bit in the custom mode to signal common modes are sent/supported. Custom modes still exist
  - Julian: what about custom modes are still carried, supported for a bit
  - Lorenz: all modes can now also be transmitted with the string value. Subset (common) is for the broader industry that's explicitly listed. Can be used, does not have to.



Attendees: LorenzM, JamesP, JulianO, ThomasS, Manash, Alfred