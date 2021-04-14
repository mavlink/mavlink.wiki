## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Agenda

- Common Flight modes, Events Protocol, Component Info, any big picture things we want to progress?

- FYI [Add 'invalid' attribute to messages for invalid, unknown, to be not used, etc, fields #1614](https://github.com/mavlink/mavlink/pull/1614) - OllieW proposal to explicitly identify the "not supported" value for a field/param using attribute.
- [AO JamesP](https://github.com/mavlink/mavlink/pull/1602#issuecomment-801588871): [Common.xml: AIRSPEED_RAW message #1602](https://github.com/mavlink/mavlink/issues/1584) - anything else to add (two new fields)
  - Alternative James? 

- FYI Development.xml dev build: https://github.com/PX4/PX4-Autopilot/pull/17158
- [Command to allow geofence action to be set per-fence #1482](https://github.com/mavlink/mavlink/pull/1482)
  - No longer blocked.
  - Two parts - command to set system, mission items to set next fence (same MAV_CMD). Commitment to do both.
  - If we're interested I would move to development.xml. IF not, we close.

- [MOTOR_TEST service updates to common.xml #1065](https://github.com/mavlink/mavlink/pull/1065) - Sanity check on this. Just want to merge fixes.
- [Add a constant to MAV_AUTOPILOT for a COEX Pelican charging station #1146](https://github.com/mavlink/mavlink/pull/1146) - been around forever. Merge as new autopilot type as they have suggested or close?
- [Doc outdated: Camera Protocol #298](https://github.com/mavlink/mavlink-devguide/issues/298#issuecomment-742179198) - Lorenz says bring Daniele in to discuss technical aspects.
  - Any further thinking?

## Notes

? Attendees: HamishW, Lorenz, Marek Suma. Apologies: JulianO, JamesP, 