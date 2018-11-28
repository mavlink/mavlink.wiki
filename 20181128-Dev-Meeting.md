## Agenda

General:
* Update from [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
  * [MAVLink microservices versioning](https://docs.google.com/document/d/1zK_JcJbhtbRA3W0MgnXSNWMUxOcBu6vXocrjZVMXki4/edit) as means to better control change. 
  * AI @ALL - review RFC in #861 "Local and body frames" for next meeting.
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/labels/Dev%20Call)
* [Pymavlink#237: message CRC checksum is wrong when a mavlink_message_t is converted to a sending buffer](https://github.com/ArduPilot/pymavlink/issues/237) - quick update.

Lorenz/BeatK:
* [RFC 0012 - MAVLink Standard Testing Suite](https://github.com/mavlink/rfcs/pull/12)

CHECK Status (no relevant people present)
- @JamesP and @MichaelS (or Lorenz/Thomas) to engage with [Local and body frames](https://github.com/mavlink/mavlink/issues/861) and add comments. Discuss next week.
- @WickedShell [File format discussion](https://github.com/mavlink/mavlink/issues/989) - Attempt to re-engage in next two weeks.
- @JulianOes to review and respond to [message CRC checksum is wrong when a mavlink_message_t is converted to a sending buffer](https://github.com/ArduPilot/pymavlink/issues/237) 


## Notes 
### Call 1

- [MAVLink microservices versioning](https://docs.google.com/document/d/1zK_JcJbhtbRA3W0MgnXSNWMUxOcBu6vXocrjZVMXki4/edit)
  - JamesP 
    - recognises that it has some merit. But feels ArduPilot unlikely to implement it any time soon.
    - noted that there are cases where vendors are unlikely to agree a standard. Discussion around benefit to them of a standard, even if not perfect.
- [RFC 0012 - MAVLink Standard Testing Suite](https://github.com/mavlink/rfcs/pull/12)
  - Lorenz introduced broad scope. Start with test of Autopilots first for some key services. 1 FTE committed from Auterion to do the work.
  - Where services diverge, propose work together on new spec to make sure it is something that address all our use cases.
  - Note, not necessary for all systems to implement the spec, but if they do, should run against tests and meet requirements captured in docs.
  - @JamesP suggested if tests are anything other than Pymavlink unlikely ArduPilot would contribute.
- Rest of discussion was around open issues - see AIs below. 

#### AI:

- @JamesP 
  - Find what is required to progress [ecalculate crc checksum if zeros in payload are trimmed](https://github.com/ArduPilot/pymavlink/pull/241) - what we can do?
- @HamishW 
  - Fix CI issues for [Add MAV_COMPONENT documentation](https://github.com/mavlink/mavlink/pull/1028) merges and remove mapper component.
  - Fix CI issues for [Update minimal.xml to use definitions in common.xml](https://github.com/mavlink/mavlink/pull/1029)
    - Move in MAV_COMPONENT after 
    - Brief review of how hard to support multiple levels of file inclusion. Ask Beat for support if needed.
- @Lorenz Next week to create RFC for message services versioning.
  - Workshop through at least one service with others


## Attendees: 

? MichaelDuBreuil, JulianOes, HamishWillee, James Pattison, MichaelSchaeuble.