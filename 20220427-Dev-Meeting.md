## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Agenda

- A couple of deprecations in favour of generic requestors MAV_CMD_GET_HOME_POSITION [](https://github.com/mavlink/mavlink/pull/1834), [MAV_CMD_GET_MESSAGE_INTERVAL](https://github.com/mavlink/mavlink/pull/1835)


- [RFC 0018 - Improved Battery Status Reporting #19](https://github.com/mavlink/rfcs/pull/19/files) + [WIP smart battery messages #7](https://github.com/dronecan/DSDL/pull/7) (dronecan)
  - The RFC is now ready for review. Can we get some eyes on it/approval?

- [Mavlink C header length - looks wrong - can we get some eyes?](https://github.com/mavlink/mavlink-devguide/pull/456#issuecomment-1109202130)

A few points:
- [Figure eight MAV_CMD](https://github.com/mavlink/mavlink/pull/1831) - I think good to go. They stuck with pi. Can't argue.


Follow ups 
- [Allow disabling signing for v2.0 C generator #658](https://github.com/ArduPilot/pymavlink/pull/658) 
- [MAV_WINCH_STATUS_CLUTCH_ENGAGED: clarify definition #1781](https://github.com/mavlink/mavlink/pull/1781) 
  - James to follow up with Randy if this is OK.
- [Rename and document parameter encoding protocol bits](https://github.com/mavlink/mavlink/pull/1799) ([Associated docs update](https://github.com/mavlink/mavlink-devguide/pull/436)) 
  - PX4 is now emitting the new flag.
- [Seq in message header is useless...](https://github.com/mavlink/mavlink/issues/1821#issuecomment-1075753892)
  - AO add documentation. HamishW still not done


<!-- 
Follow ups 
- [Document TIMESYNC protocol #433](https://github.com/mavlink/mavlink-devguide/pull/433) - use cases - minor things to close this.
- [Component information protocol - move into standard #1806](https://github.com/mavlink/mavlink/pull/1806)
  - FYI only, are keeping the basics and schema component info.

-->


Attendees: ? Hamish, JamesP, ThomasDebrunner , Apologies: JulianO