## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Notes

- [HOME_POSITION Q](https://github.com/mavlink/mavlink/issues/1839) 
  - mark as deprecated/do not use? Or how should it be defined?
  - AO Hamish to create a PR. Either not defined or real values. Not guesses. - https://github.com/mavlink/mavlink/pull/1843

- [Exposing common flight stack defaults](https://github.com/mavlink/mavlink/pull/1297#issuecomment-1118138344) 
  - Many flight stack/vehicle specific values (default mission speed, stall speed etc) must be read by the GCS for mission planning etc. We could create specific getters, but what are the alternatives - standard parameters? 
  - Discussion: We see parameter setting as reasonable. Worth raising next week.

- WIND_COV https://github.com/mavlink/mavlink/issues/1838
 - Yes, m/s

---- 

- [RFC 0018 - Improved Battery Status Reporting #19](https://github.com/mavlink/rfcs/pull/19/files) + [WIP smart battery messages #7](https://github.com/dronecan/DSDL/pull/7) (dronecan)
  - The RFC is now ready for review. More eyes please (have asked JamesP and AlexKlimaj)


- [Mavlink C header length - looks wrong - can we get some eyes?](https://github.com/mavlink/mavlink-devguide/pull/456#issuecomment-1109202130)
  - Yes, this looks wrong. Let's see what Peter says.


- [Figure eight MAV_CMD](https://github.com/mavlink/mavlink/pull/1831)
  - Merged this, enough discussion for it to go into dev
  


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


Attendees: ? Hamish, JamesP,  Apologies: JulianO