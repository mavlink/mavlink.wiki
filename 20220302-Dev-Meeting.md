## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).



- [Component information protocol - move into standard #1806](https://github.com/mavlink/mavlink/pull/1806) - approval please
  - Anything we can do to move along [COMPONENT_INFORMATION Translation format #1656](https://github.com/mavlink/mavlink/issues/1656#issuecomment-1049467066)

- [Document TIMESYNC protocol #433](https://github.com/mavlink/mavlink-devguide/pull/433) - use cases - minor things to close this.



- [Batteries with more cells](https://github.com/mavlink/mavlink/pull/1747#issuecomment-1048274756)
  - Do the messages actually provide what is needed? i.e. is this information useful/used?
  - Is there a better way to extend? Separate voltage-only message?

- Enums for FTP follow on / FYI https://github.com/mavlink/mavlink/pull/1801

- [camera/component information: URI zero termination](https://github.com/mavlink/mavlink/pull/1807) - just merge. Minor risk. Significant benefit.

Follow ups
- [MAV_WINCH_STATUS_CLUTCH_ENGAGED: clarify definition #1781](https://github.com/mavlink/mavlink/pull/1781) 
  - James to follow up with Randy if this is OK.

## Notes

- [Add WATER_CURRENT and DVL messages #1804](https://github.com/mavlink/mavlink/pull/1804)
  - SebH came along to let us know lots more suggestions coming.
  - Very welcome - ground/sea vehicle domain is "underrepresented".
  - Need to work through development.xml.

- [Rename and document parameter encoding protocol bits](https://github.com/mavlink/mavlink/pull/1799) ([Associated docs update](https://github.com/mavlink/mavlink-devguide/pull/436)) 
  - Proposes MAV_PROTOCOL_CAPABILITY_PARAM_ENCODE_BYTEWISE, MAV_PROTOCOL_CAPABILITY_PARAM_ENCODE_C_CAST
  - Tridge suggested sending param values including encoding. 
  - Following discussion, protocol bits address most cases, are "standard" and can be used _now_.
    They don't preclude adopting Tridge suggestion, which potentially allows a smoother path for adoption and works better for partial logs.
    They also reflect the intent of the bits.
  - Agree to merge PR and ask Tridge about possible RFC for his update.

Attendees: JulianO, Hamish, JamesP, SebH