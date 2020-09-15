## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).


Agenda
- [BATTERY_STATUS add faults, remove SMART_BATTERY_STATUS #1456](https://github.com/mavlink/mavlink/pull/1456)
  - Which are faults, which are just warnings?
  - what do we think of idea of a mode
- [Clarify Geofence Return point and GF Actions](https://github.com/mavlink/MAVSDK-Python/issues/255#issuecomment-693026520)
@julianoes Yes-ish
  - [MAV_CMD_NAV_FENCE_RETURN_POINT](https://mavlink.io/en/messages/common.html#MAV_CMD_NAV_FENCE_RETURN_POINT) - unintuitive. Who uses it? How? What happens if there are rally points already defined or a vehicle GF Action? Is this kind of first step in mission-specific return points (and if so, why not add mission specific rally points?)
  - GF Action - is vehicle setting, but would help GCS if it could discover the setting and present to user in a flight-stack agnostic way. Best approach?
- [Add some "missing" fields to AUTOPILOT_VERSION, CAMERA_INFORMATION #1469](https://github.com/mavlink/mavlink/pull/1469#discussion_r488288358) - doe this make sense?
- [MAVlink Governance Policy](https://docs.google.com/document/d/1Bb0qF_ldeqGpy3OqtECclrKm00TB1rjZNXCmRopgmio/edit) (discussion doc)
  - Further discussion. 

- File-based protocols for params, missions, etc - Next steps Lorenz?
  - Note from Michael DuB - before choosing bson, or whatever need to evaluate efficiency of alternatives. Bson probably not as efficient as .bz compression for example. 

## Notes


Attendees: ?HamishW, JamesP, JulianO, LorenzM, ClaudioM