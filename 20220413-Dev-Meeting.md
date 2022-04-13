## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Agenda

- [Figure eight MAV_CMD](https://github.com/mavlink/mavlink/pull/1831)
  - Any concerns about being in standard. This is intended for command only.
  - Can we say "intended for command protocol only" in the XSD? Or just say it in text?
- [add COMPONENT_METADATA, deprecate COMPONENT_INFORMATION #1823](https://github.com/mavlink/mavlink/pull/1823) - last chance to comment before merging.

- (Maybe) [GLOBAL_POSITION_INT Altitude MSL reference #1829](https://github.com/mavlink/mavlink/issues/1829) - common altitude reference for swarms - is it MSL?
- [MAV_CMD_DO_CHANGE_ALTITUDE](https://mavlink.io/en/messages/common.html#MAV_CMD_DO_CHANGE_ALTITUDE) - why no one implemented? Is it useful/required? (discussion in https://github.com/mavlink/mavlink/pull/1830)

- [RFC 0018 - Improved Battery Status Reporting #19](https://github.com/mavlink/rfcs/pull/19/files) + [WIP smart battery messages #7](https://github.com/dronecan/DSDL/pull/7) (dronecan)


- [Option to not reset non-configurable params in preflight storage](https://github.com/mavlink/mavlink/pull/1826)  - slight break - who uses this? OK in principle?
  - Its not really a break - the original was weakly specified and the "clear everything" case would actually never be desired.
  - But we'd like an option with proper explanations of how this works.
  - [DONE](https://github.com/mavlink/mavlink/pull/1826#issuecomment-1082792334) AO Add not to this effect.


- [Seq in message header is useless...](https://github.com/mavlink/mavlink/issues/1821#issuecomment-1075753892)
  - AO add documentation. Note is for me. Do it.

Did not cover:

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


Attendees: ?JulianO, Hamish, LorenzM