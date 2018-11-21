## Agenda

General:
* Update from [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
  * [MAVLink microservices versioning](https://docs.google.com/document/d/1zK_JcJbhtbRA3W0MgnXSNWMUxOcBu6vXocrjZVMXki4/edit) as means to better control change. 
  * AI @ALL - review RFC in #861 "Local and body frames" for next meeting.
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/labels/Dev%20Call)
* [Pymavlink#237: message CRC checksum is wrong when a mavlink_message_t is converted to a sending buffer](https://github.com/ArduPilot/pymavlink/issues/237) - quick update.

ThomasG/BeatK:
* [RFC 0012 - MAVLink Standard Testing Suite](https://github.com/mavlink/rfcs/pull/12)

@JulianO Maybe discuss
* Command acknowledgement 
  - request id for absolute acknowledgement? 
  - reliable transport/retransmission

## Notes 
### Call 1


#### AI:

CHECK
@JamesP and @MichaelS (or Lorenz/Thomas) to engage with [Local and body frames](https://github.com/mavlink/mavlink/issues/861) and add comments. Discuss next week.

@WickedShell [File format discussion](https://github.com/mavlink/mavlink/issues/989) - Attempt to re-engage in next two weeks.

@JulianOes to review and respond to [message CRC checksum is wrong when a mavlink_message_t is converted to a sending buffer](https://github.com/ArduPilot/pymavlink/issues/237) 

## Attendees: 

? MichaelDuBreuil, JulianOes, HamishWillee, James Pattison, MichaelSchaeuble.