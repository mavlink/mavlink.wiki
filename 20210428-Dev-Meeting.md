## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

- [Add fastMavlink C library #341](https://github.com/mavlink/mavlink-devguide/pull/341) - New C library 'ala OllieW. Highlighting.
- [Add simple FSM support to ORBIT_EXECUTION_STATUS message in common.xml #1622](https://github.com/mavlink/mavlink/pull/1622) - extension? Who implements. Remove WIP?
- [common.xml: add fields to smart_battery_info](https://github.com/mavlink/mavlink/pull/1618) - Any objections? Any implementers?
- [MAVLink signature check in C library does not check signing_streams's link_id when creating new stream #1619](https://github.com/mavlink/mavlink/issues/1619) - can I get a technical review please?
-[add messages for events interface #1531](https://github.com/mavlink/mavlink/pull/1531) - update? PeterB was reviewing.

- [Geofence action command per-fence](https://github.com/mavlink/mavlink/pull/1482) - merged into development.xml. Action to get it into flight stacks?

- [Add 'invalid' attribute to messages for invalid, unknown, to be not used, etc, fields #1614](https://github.com/mavlink/mavlink/pull/1614)
  - FYI only. Generally seen as a very good thing.
  - Careful review done. Final check requested from Julian.
  - Only concern for me is slightly ambiguous meaning of invalid "not supported by system" vs "data we are sending now is invalid". 

Which [dialects are alive](https://github.com/mavlink/mavlink/tree/master/message_definitions/v1.0)? Specifically - matrixpilot, ualberta, paparazzi have no contact details.

## Notes



Attendees: ? HamishW, Lorenz, JulianO, Apologies: JamesP