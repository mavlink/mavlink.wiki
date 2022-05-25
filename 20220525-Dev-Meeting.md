## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Agenda


- [RFC 0018 - Improved Battery Status Reporting #19](https://github.com/mavlink/rfcs/pull/19/files) + [WIP smart battery messages #7](https://github.com/dronecan/DSDL/pull/7) (dronecan)
  - The RFC is now ready for review. More eyes please (have asked JamesP and AlexKlimaj)

- WIND_COV - https://github.com/mavlink/mavlink/pull/1845 revamp to WIND_INFO and fix up the field names?

- [SYS_STATUS battery - path for deprecation?](https://github.com/mavlink/mavlink/pull/1847#issuecomment-1136638696)
  - This points out current field it is too small for currents we now get.
  - We have historical problems with percentage and voltage because they reflect just one battery and a vehicle might have many. They should be getting from a battery status.
  - Some systems use this as an assignable battery via parameter (i.e. this will report battery X). 
  - Some system use this as first battery (same as battery status with id 1)
  - Some systems report lowest battery.
  - Lots of arguments last time I tried to deprecate - only sensible one to my mind was OSD - slow to update.
  - This is crappy. We should either be clear or move to deprecate. 
  - I propose we officially 
    - deprecate 
    - state that the value might reflect any single value or some arbitrary global battery, but cannot be relied on having a specific meaning by a GCS. 
    - state that battery information should come from BATTERY_STATUS.
    - recommend that this should be set to -1 by default
    - recommend that it only be set to a value on single-battery systems.
   


- [HOME_POSITION - quaternion can have an invalid value](https://github.com/mavlink/mavlink/pull/1843/files) (following issue in [HOME_POSITION Q](https://github.com/mavlink/mavlink/issues/1839))
  - Is this OK? Mathematically?

- [Exposing common flight stack defaults](https://github.com/mavlink/mavlink/pull/1297#issuecomment-1118138344) 
  - Many flight stack/vehicle specific values (default mission speed, stall speed etc) must be read by the GCS for mission planning etc. We could create specific getters, but what are the alternatives - standard parameters? 
  - Discussion: We see parameter setting as reasonable. Worth raising next week.

- FYI/Heads up [add joystick to metadata type #1848](https://github.com/mavlink/mavlink/pull/1848)

- [Mavlink C header length - looks wrong - can we get some eyes?](https://github.com/mavlink/mavlink-devguide/pull/456#issuecomment-1109202130)
  - Yes, this looks wrong. Can we get Peter to look at? Someone else?

  


Follow ups 
- [MAV_WINCH_STATUS_CLUTCH_ENGAGED: clarify definition #1781](https://github.com/mavlink/mavlink/pull/1781) 
  - James to follow up with Randy if this is OK.

<!-- 
- [Rename and document parameter encoding protocol bits](https://github.com/mavlink/mavlink/pull/1799) ([Associated docs update](https://github.com/mavlink/mavlink-devguide/pull/436)) 
  - PX4 is now emitting the new flag.
- [Seq in message header is useless...](https://github.com/mavlink/mavlink/issues/1821#issuecomment-1075753892)
  - AO add documentation. HamishW still not done
Follow ups 
- [Document TIMESYNC protocol #433](https://github.com/mavlink/mavlink-devguide/pull/433) - use cases - minor things to close this.
- [Component information protocol - move into standard #1806](https://github.com/mavlink/mavlink/pull/1806)
  - FYI only, are keeping the basics and schema component info.
-->


Attendees: ? Hamish, JulianO, JamesP, Lorenz