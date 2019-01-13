## Agenda

General:
* Update from [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
  * AI @ALL - review RFC in #861 "Local and body frames" for next meeting.
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/labels/Dev%20Call). A few choice items:
* [Pymavlink#237: message CRC checksum is wrong when a mavlink_message_t is converted to a sending buffer](https://github.com/ArduPilot/pymavlink/issues/237) - quick update.

HamishW
- [QGC special handling for Param](https://github.com/mavlink/qgroundcontrol/issues/7049#issuecomment-447725473)
  - Don wants us to confirm that only messages from component `MAV_COMP_ID_AUTOPILOT1` should be allowed to have special non-specification handling by a GCS. Messages with any other source component id will be handled according to the appropriate MAVLink spec. 
  - FWIW, while in theory MAVLink should say "everything must be to spec", in practice we still need to answer the question for "versions". So I think that we'd be saying something along the lines of:
    > A GCS may provide support for different versions/variants of a protocol. 
      A GCS is only expected to support versions for messages originating from an autopilot (component ID: `MAV_COMP_ID_AUTOPILOT1`). Messages from other components should be treated according to the most recent supported version of the specification. 




CHECK Status
- @JamesP and @MichaelS (or Lorenz/Thomas) to engage with [Local and body frames](https://github.com/mavlink/mavlink/issues/861) and add comments. Discuss next week.
- @WickedShell [File format discussion](https://github.com/mavlink/mavlink/issues/989) - Attempt to re-engage in next two weeks.
- @JulianOes to review and respond to [message CRC checksum is wrong when a mavlink_message_t is converted to a sending buffer](https://github.com/ArduPilot/pymavlink/issues/237) 


## Notes 
### Call 1


#### AI:

<!--
- JamesP - [Pymavlink#237: message CRC checksum is wrong when a mavlink_message_t is converted to a sending buffer](https://github.com/ArduPilot/pymavlink/issues/237) - find out ETA/help needed to progress
- HamishW (**[Done (merged)](https://github.com/mavlink/mavlink/pull/1012#issuecomment-447199506)**) - merge [Clarify Global Frames #1012](https://github.com/mavlink/mavlink/pull/1012) if no further comments.
- HamishW (**[Started](https://github.com/mavlink/mavlink/issues/1027#issuecomment-447212341)**) - [RC channels RSSI definition does not match prior art #1027](https://github.com/mavlink/mavlink/issues/1027) - attempt revert spec to previous version. Will require PX4 and QGC changes.
- HamishW (**[Doing](https://github.com/mavlink/mavlink/issues/988#issuecomment-446882948)**) - [MAVLink battery information #988](https://github.com/mavlink/mavlink/issues/988) - action to engage Pavel for UAVCAN info and generally seek consensus with community (including JeffW)
- **DONE by Amlicar** : HamishW - get - [Proper deprecation of DO_DIGICAM_CONFIGURE and DO_DIGICAM_CONTROL #967](https://github.com/mavlink/mavlink/pull/967) - merged. 
- HamishW (**[Doing](https://github.com/mavlink/mavlink/pull/1032/files#r241618515)**) - [Add rover message to common.xml #1032](https://github.com/mavlink/mavlink/pull/1032) push towards conclusion.
- HamishW (**[Started](https://github.com/mavlink/mavlink/pull/932#issuecomment-446852844)**) - [add CELLULAR_STATUS message to report cellular network status #932](https://github.com/mavlink/mavlink/pull/932) - Kick it off again and seek advice from Auterion.
- HamishW (**[Doing](https://github.com/mavlink/mavlink/pull/1033#discussion_r241277491)**) - [common: Add a relative jump command #1033](https://github.com/mavlink/mavlink/pull/1033) - add notes from meeting to issue. Attempt to get general agreement on this in coming week.
- HamishW (**Doing - [Allow bigger STATUSTEXT messages #1038](https://github.com/mavlink/mavlink/pull/1038)**) - STATUSTEXT propose message extension as PR.
-->

## Attendees: 

??? TBD HamishW, LorenzM, JamesP, JulianO, MichaelDB