## Agenda

General:
* Update from [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
  * [MAVLink microservices versioning](https://docs.google.com/document/d/1zK_JcJbhtbRA3W0MgnXSNWMUxOcBu6vXocrjZVMXki4/edit) as means to better control change. 
  * AI @ALL - review RFC in #861 "Local and body frames" for next meeting.
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/labels/Dev%20Call)
* [Pymavlink#237: message CRC checksum is wrong when a mavlink_message_t is converted to a sending buffer](https://github.com/ArduPilot/pymavlink/issues/237)

HamishW:
* Test suite - what are constraints (e.g. language)? "Shape" of proposed design - unit tests, clients vs server, what user stories test will meet, how individual libraries should validate.
* What needs to happen for PX4 and ArduPilot to adopt common parameter and mission protocol specs?
* WIP support: https://github.com/ArduPilot/pymavlink/pull/234
* How do we test? https://github.com/ArduPilot/pymavlink/pull/240

@JulianO Maybe discuss
* Command acknowledgement 
  - request id for absolute acknowledgement? 
  - reliable transport/retransmission

## Notes 
### Call 1


#### AI:

Attendees: 
