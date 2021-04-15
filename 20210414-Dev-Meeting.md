## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).


## Notes

- [Add a constant to MAV_AUTOPILOT for a COEX Pelican charging station #1146](https://github.com/mavlink/mavlink/pull/1146) - been around forever. 
  - Right MAVLink way is to use a MAV_TYPE, for which MAV_TYPE_CHARGING_STATION exists. The reason for approach was problems with QGC, but the solution is to fix QGC.
  - [**Done**](https://github.com/mavlink/mavlink/pull/1146#issuecomment-819953140) Action HamishW to close issue and notify.

- [Common.xml: AIRSPEED message #1602](https://github.com/mavlink/mavlink/issues/1584)
  - It is worth adding a more up to date message than [SCALED_PRESSURE](https://mavlink.io/en/messages/common.html#SCALED_PRESSURE) and friends
  - Make it airspeed (rather than raw) and include information to allow accuracy/error to be calculated. We decided to allow systems to do this in one of two ways - via enum indicating the "type" of sensor, and via an error value in m/s.
  - **DONE** AO HamishW to update message and give people chance to comment.

- [Add 'invalid' attribute to messages for invalid, unknown, to be not used, etc, fields #1614](https://github.com/mavlink/mavlink/pull/1614)
  - FYI only. Generally seen as a very good thing.
  - Lorenz emphasizes need for care in review of PR. Hamish says will get Julian to do final review when detail resolved.

- [Doc outdated: Camera Protocol #298](https://github.com/mavlink/mavlink-devguide/issues/298#issuecomment-742179198)
  - Julian - this impacts MAVSDK. We'd like to do this right way.
  - AO Julian to take away and assess whether it is worth using as test case for prototyping microservices implementation.


- [Command to allow geofence action to be set per-fence #1482](https://github.com/mavlink/mavlink/pull/1482)
  - No longer blocked.
  - **[DONE](https://github.com/mavlink/mavlink/pull/1482#issuecomment-820015992)** AO HamishW - move into development.xml

Attendees: HamishW, Lorenz, JulianO, JamesP, 