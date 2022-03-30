## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Agenda

- [RFC 0018 - Improved Battery Status Reporting #19](https://github.com/mavlink/rfcs/pull/19/files) + [WIP smart battery messages #7](https://github.com/dronecan/DSDL/pull/7) (dronecan)
  - General discussion/feeling
  - Cell voltages. Pain point is charging status.

- [Add radius to DO_REPOSITION v2](https://github.com/mavlink/mavlink/pull/1825) - radius and speed? What do we think about the flag?

- [Option to not reset non-configurable params in preflight storage](https://github.com/mavlink/mavlink/pull/1826) - slight break - who uses this? OK in principle?


- [MAV_TYPE_VTOL _DUOROTOR and _QUADROTOR renamed to new format #1818](https://github.com/mavlink/mavlink/pull/1818).
  - Break to fix - a good plan?

- [common.xml: remove wip from AIS_VESSEL #1817](https://github.com/mavlink/mavlink/pull/1817)
  - Julian, need comment

- [Seq in message header is useless...](https://github.com/mavlink/mavlink/issues/1821#issuecomment-1075753892)
  - Whats it for? Duplicate message detection and detecting drops.
  - Doesn't detect drops with routing.
  - Better way to detect packet drops?
  - OK for me to add note that this is to allow duplicates to be dropped and that it can only be used for packet loss on systems where all packets are routed between the endpoints?
  - We probably need a register for this kind of stuff - "MAVLink 3 general improvement breaks"


- From above ... remove wip or/deprecate [LINK_NODE_STATUS](https://mavlink.io/en/messages/common.html#LINK_NODE_STATUS)?
  - Marked as WIP and streamed in PX4 [here](https://github.com/PX4/PX4-Autopilot/blob/master/src/modules/mavlink/streams/LINK_NODE_STATUS.hpp)
  - Argument to deprecate is that it [doesn't work in routed configs](https://github.com/mavlink/mavlink/issues/1821) as the whole sequence number approach is broken. 
  - Argument to remove WIP is that it is deployed.
  


Follow ups 
- [MAV_WINCH_STATUS_CLUTCH_ENGAGED: clarify definition #1781](https://github.com/mavlink/mavlink/pull/1781) 
  - James to follow up with Randy if this is OK. NOt done yet.
- [Document TIMESYNC protocol #433](https://github.com/mavlink/mavlink-devguide/pull/433) - use cases - minor things to close this.
- [Component information protocol - move into standard #1806](https://github.com/mavlink/mavlink/pull/1806)
  - FYI only, are keeping the basics and schema component info.
- [Rename and document parameter encoding protocol bits](https://github.com/mavlink/mavlink/pull/1799) ([Associated docs update](https://github.com/mavlink/mavlink-devguide/pull/436)) 
  - Julian, did PX4 start emitting the flag?

<!-- 
- FYI only [Enums for FTP follow on](https://github.com/mavlink/mavlink/pull/1801)
  - Approve. Somewhat ambivalent but good to encourage new contributors. Also several people indicated they would rather use these than the magic numbers. 

- [Batteries with more cells](https://github.com/mavlink/mavlink/pull/1747#issuecomment-1048274756) - 
  - Current approach is not scalable - we can't keep adding cells.
  - Need a new battery messages design. Can live in parallel for a while.
  - Cells largely just accumulated to give total voltage - not generally needed. Some people interested in the cells for fault detection - but they only need to indicate problem with a particular cell, so might not need all data. Might just need cumulative fault data or whatever.
  - AO Propose RFC for new battery. Get buy in from Michael du Breuil as good person affected by current design. 


-->

Attendees: ? JulianO, Hamish, JamesP, Beat.