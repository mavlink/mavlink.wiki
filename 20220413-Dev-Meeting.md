## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Notes

- [Figure eight MAV_CMD](https://github.com/mavlink/mavlink/pull/1831)
  - No particular concern about this being in the standard - it is broadly useful (though is a software fix for a hardware problem)
  - Why radians for orbit - degrees are more user friendly and conversion needs to be done by someone. Quick straw poll indicates that there are many instances of both - more deg and degE7, mostly because degrees used for GPS position.
  - JamesP added question issue

- [add COMPONENT_METADATA, deprecate COMPONENT_INFORMATION #1823](https://github.com/mavlink/mavlink/pull/1823)
  - General discussion about how it works. All OK to merge.
  - Will not be able to enter standard (WIP removal) until the dymamic messages are added.
  - **DONE**: AO Hamish to merge


- [GLOBAL_POSITION_INT Altitude MSL reference #1829](https://github.com/mavlink/mavlink/issues/1829) - common altitude reference for swarms - is it MSL?
  - As a data point: PX4 with Ublox dumps WGS84 ellipsoid into GPS_RAW alt and the "MSL" value into GLOBAL_POSITION_INT alt. The GLOBAL_POSITION_INT value of alt is then fused with other alt sources.
  - We are not sure this is a "real" problem. The issue is that we need a common altitude reference for swarms and multi-vehicle network control. In most swarms you use the same vehicle/GPS so you have a common MSL value.
  - A single consistent ellipsoid reference is needed to meet this use case generically. Pretty much all systems provide WGS84 ellipsoid so that could be used
   - GCS could convert that to whatever geoid it liked or consistent MSL 
   - The existing `alt` is documented as MSL. This is a different value for different modules. We could standardize it as WGS84 but this would likely cause a lot of churn.
   - If we're going to do this the proposal is to add a new extension field `wgs84_ellipsoid_alt` that categorically dumps that value. This can be used as absolutely consistent reference if supplied and required. That would be up to the flight stack, but would be recommended to make things consistent for GPS.
  - To progress this we suggest creating a PR with the field that we will share for broader discussion. Request posted to issue: https://github.com/mavlink/mavlink/issues/1829#issuecomment-1097685641


- [RFC 0018 - Improved Battery Status Reporting #19](https://github.com/mavlink/rfcs/pull/19/files) + [WIP smart battery messages #7](https://github.com/dronecan/DSDL/pull/7) (dronecan)
  - Just a heads up that this is progressing and will be shared more widely soon.

- [Allow disabling signing for v2.0 C generator #658](https://github.com/ArduPilot/pymavlink/pull/658) 
  - JulianO suggestion
  - JamesP "yes, we will look at it"

Follow ups 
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

Did not cover:

- From above ... remove wip or/deprecate [LINK_NODE_STATUS](https://mavlink.io/en/messages/common.html#LINK_NODE_STATUS)?
  - Marked as WIP and streamed in PX4 [here](https://github.com/PX4/PX4-Autopilot/blob/master/src/modules/mavlink/streams/LINK_NODE_STATUS.hpp)
  - Argument to deprecate is that it [doesn't work in routed configs](https://github.com/mavlink/mavlink/issues/1821) as the whole sequence number approach is broken. 
  - Argument to remove WIP is that it is deployed.
-->


Attendees: JulianO, Hamish, JamesP, ThomasDebrunner