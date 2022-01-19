## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

Notes

- Update on common flight modes? https://github.com/mavlink/rfcs/pull/17
  - James: Cruise sugggestion is ok, position mode/position hold doesn't make sense for fixedwing.
  - Lorenz: Agrees, position hold for multicopter, cruise for things that move forward. What about loiter.
  - James: Loiter in fixedwing is orbit, Loiter in multicopter holds position, differently from position hold mode.
  - Julian: but loiter is an important mode for fixedwing
  - James: circle mode is an emergency mode without GPS (constant bank)
  - James: we could call it orbit

- Thomas Stastny proposal?
- Component information
  - https://github.com/mavlink/mavlink/pull/1785
  - https://github.com/mavlink/mavlink/pull/1786


Attendees: LorenzM, JamesP, JulianO, ThomasS