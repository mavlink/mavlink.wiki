## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).


* Big picture discussion for today 
  - Continue Common Flight Modes
  - Common Flight Actions
  - Microservices - discovery



## Notes 
### Call 1

- DennisM : [Feature: Offboard Altitude + Attitude + Yaw-rate #1302](https://github.com/mavlink/mavlink/issues/1302)
  - Prefer extensions over new messages. Recommend try extension.
  - Option 1 no good as not possible to guarantee sync of the messages/that they will both be sent at required rates.
- [ROI supported message #1304](https://github.com/mavlink/mavlink/issues/1304) - Julian thinks gimbal API does what needed, but does not support no gimbal case. He is going to propose something around the gimbal API.
- [Proposal: Prearm check handling](https://github.com/mavlink/mavlink/issues/1305)
  - Right way to handle this is Events interface. JulianO to share this with OllieW.
- Quick update from RomanG on status of his project.
- General discussion on common vs standard vs pixhawk. Action for JamesP to see if can get nested inclusion merged.


Attendees: DennisMannhart, JulianO, HamishW, JonasV, Romangligoki, JamesP