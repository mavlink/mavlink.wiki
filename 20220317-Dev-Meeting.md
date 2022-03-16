## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

- [common.xml: remove wip from AIS_VESSEL #1817](https://github.com/mavlink/mavlink/pull/1817) - no objections, but we need to rethink "standard".

- [VTOL - define MAV_TYPE for belly-sitting non tiltrotor #1808](https://github.com/mavlink/mavlink/pull/1808) 
  - Reserved values should NOT be used for anything by anyone - confirm!
  - Do we follow deprecation/alt value path for non-pattern values?

- [common: remove option for relative speed change #1812](https://github.com/mavlink/mavlink/pull/1812) - can the relative-speed param be removed from `MAV_CMD_DO_CHANGE_SPEED`

- [Component information protocol - move into standard #1806](https://github.com/mavlink/mavlink/pull/1806) - translations/dynamic update.

- [Rename and document parameter encoding protocol bits](https://github.com/mavlink/mavlink/pull/1799) ([Associated docs update](https://github.com/mavlink/mavlink-devguide/pull/436)) 
  - This went in, as did associated docs. Also created RFC for Tridge proposal. .

- FYI only [Enums for FTP follow on](https://github.com/mavlink/mavlink/pull/1801)
  - Approval?

- [Batteries with more cells](https://github.com/mavlink/mavlink/pull/1747#issuecomment-1048274756) - discussion about continued requests to extend message for more cells.
  - BATTERY_STATUS is too embedded to replace in any kind of short term, so this would have to be done with an extension or something that can live in parallel 
  - Already extended once. We should not do so again in same way as it is not scalable.
  - JamesP. Most systems do not need or use this information, at least not all the time. What they really need is the battery voltage cumulative and the chemistry. If they do need this information they aren't actually interested in the voltage of every battery but more in the ones that are aberrant (i.e. as a fault condition) - so this could perhaps just be a bitmask indicating cells that broken (a much smaller extension). Or it might be a separate voltage message.
  - General agreement that we should discuss again. Also that we can't break BATTERY_STATUS in short term. Whether a new message or extension depends on the final information that is is agreed we need.


Follow ups
- [MAV_WINCH_STATUS_CLUTCH_ENGAGED: clarify definition #1781](https://github.com/mavlink/mavlink/pull/1781) 
  - James to follow up with Randy if this is OK. NOt done yet.
- [Document TIMESYNC protocol #433](https://github.com/mavlink/mavlink-devguide/pull/433) - use cases - minor things to close this.

Attendees: ? JulianO, Hamish, JamesP, SebH