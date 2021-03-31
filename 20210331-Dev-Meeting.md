## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

- [Add 'invalid' attribute to messages for invalid, unknown, to be not used, etc, fields #1614](https://github.com/mavlink/mavlink/pull/1614) - OllieW proposal to explicitly identify the "not supported" value for a field/param using attribute.

- [AO JamesP](https://github.com/mavlink/mavlink/pull/1602#issuecomment-801588871): [Common.xml: AIRSPEED_RAW message #1602](https://github.com/mavlink/mavlink/issues/1584) - anything else to add (two new fields)
  - Alternative James? 

- [Doc outdated: Camera Protocol #298](https://github.com/mavlink/mavlink-devguide/issues/298#issuecomment-742179198) - Lorenz says bring Daniele in to discuss technical aspects.
  - Any further thinking [Hamish summarise?]

- [Added Android example #1587](https://github.com/mavlink/mavlink/pull/1587) - Port of mavlink_udp.c linux exmaple to Android
  - Needs CI (we think)
  - Mavlink or own repo?
  - How resource

- FYI Development.xml dev build: https://github.com/PX4/PX4-Autopilot/pull/17158

- [Command to allow geofence action to be set per-fence #1482](https://github.com/mavlink/mavlink/pull/1482)
  - No longer blocked.
  - Two parts - command to set system, mission items to set next fence (same MAV_CMD). Commitment to do both.
  - If we're interested I would move to development.xml. IF not, we close.

- [New CERTIFICATE message for new encryption system #1334](https://github.com/mavlink/mavlink/pull/1334) - Anyone have interest in this? Not sure of value of sharing certificate if rest of infrastructure not agreed and committed by key stakeholders.

- [MOTOR_TEST service updates to common.xml #1065](https://github.com/mavlink/mavlink/pull/1065) - Sanity check on this. Just want to 

- [Add a constant to MAV_AUTOPILOT for a COEX Pelican charging station #1146](https://github.com/mavlink/mavlink/pull/1146) - been around forever. Merge as new autopilot type as they have suggested or close?


## Notes




Attendees: ?HamishW, JulianO, Beatk, JamesP, Lorenz, Kirill Shilov