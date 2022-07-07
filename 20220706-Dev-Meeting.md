## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Notes

- AO Hamish - Reserve the MAVLink 1 range 

- [Yet another effort towards unified gimbal device messages](https://github.com/mavlink/mavlink/issues/1860) - general discussion. 

- [Exposing common flight stack defaults](https://github.com/mavlink/mavlink/pull/1297#issuecomment-1118138344) 
  - Many flight stack/vehicle specific values (default mission speed, stall speed etc) must be read by the GCS for mission planning etc. We could create specific getters, but what are the alternatives - standard parameters? 
  - Discussion: This is a good idea in theory but the better approaches depend on component metadata which is still WIP. Until we find a way to "sell" it to the existing flight stacks and a champion to do implementation/prototyping, not yet worth following up.

- Discussion of MAVLink 3 high level requirements

<!-- 

- FYI/Heads up [add joystick to metadata type #1848](https://github.com/mavlink/mavlink/pull/1848)
  - Not clear what the intent is. Need more info to evaluate.
Follow ups

- [Seq in message header is useless...](https://github.com/mavlink/mavlink/issues/1821#issuecomment-1075753892)
  - AO add documentation. HamishW still not done
Follow ups 
- [Document TIMESYNC protocol #433](https://github.com/mavlink/mavlink-devguide/pull/433) - use cases - minor things to close this.
- [Component information protocol - move into standard #1806](https://github.com/mavlink/mavlink/pull/1806)
  - FYI only, are keeping the basics and schema component info.
-->


Attendees: Hamish, JulianO, JamesP, Roche Christoper

