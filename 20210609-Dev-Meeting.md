## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

- MAVLink router - official repo is https://github.com/mavlink-router/mavlink-router - can we get review resource in there?

- [add a new message about atmosphere #1646](https://github.com/mavlink/mavlink/pull/1646) - CUAV/hygrometer data seems to be related to UAVCAN data. "hygrometer is use to detect other sensor's running status.". 
  - Not sure on this one. We measure temp in multiple ways. We don't have any other measures of humidity. But I don't see why/how that is useful. Also if it is used to detect other sensor running status kind of think you'd just report those other sensors as faulted.

- [Add MAV_CMD_DELETE_IMAGE command #1647](https://github.com/mavlink/mavlink/pull/1647) - seems sensible. Any objection?

- [Add doc on payload control options #362](https://github.com/mavlink/mavlink-devguide/pull/362)
  - [MAV_CMD_PAYLOAD_CONTROL_DEPLOY](https://mavlink.io/en/messages/common.html#MAV_CMD_PAYLOAD_CONTROL_DEPLOY), [MAV_CMD_PAYLOAD_PREPARE_DEPLOY](https://mavlink.io/en/messages/common.html#MAV_CMD_PAYLOAD_PREPARE_DEPLOY), [MAV_CMD_NAV_PAYLOAD_PLACE](https://mavlink.io/en/messages/common.html#MAV_CMD_NAV_PAYLOAD_PLACE) (at least some added in [PR](https://github.com/mavlink/mavlink/pull/235)) - are they implemented anywhere? and if so, how are they supposed to work)
    - These are a bit like the orbit - "non-primitive" type messages. Not clear what payload is. We might now do as separate goto and payload messages.
    - Are they kruft/can the be deprecated and removed?

- [COMMAND_PROGRESS message proposal #1635](https://github.com/mavlink/mavlink/pull/1635) 
  - Was discussed as possible way forward to "rationalise things". Can we agree a way forward for this. 
  - Are we going to far with current protocol - shouldwe instead to COMMAND protocol v2.

- James, did you get these looked at [Fix up enum generation](https://github.com/ArduPilot/pymavlink/pull/544) and [Replace IDX with simple ifndef to remove build order dependencies #537](https://github.com/ArduPilot/pymavlink/pull/537). The first one in particular is blocking safe use of development.xml.


- Any other open issues or PRs we can close?

## Notes



<!-- 
Follow up next meeting
- Get development XML stuff into flight stacks
  -  [MISSION_CHECKSUM](https://github.com/mavlink/mavlink/pull/1611#issuecomment-833111006) - ArduPilot implementation on the way, Julian asked to look at this.
-->

Attendees: ? JulianO, JamesP, Neptune UK. Apologies: HamishW