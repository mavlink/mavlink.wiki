## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).


## Notes

- [AO JamesP](https://github.com/mavlink/mavlink/pull/1602#issuecomment-801588871): [Common.xml: AIRSPEED_RAW message #1602](https://github.com/mavlink/mavlink/issues/1584) - anything else to add (two new fields)
  - sideslip/angleattack are computed/not from raw sensor. So if they are added to the message a new name must be proposed - it can't be `AIRSPEED_RAW`.
  - There is potential value in a message for these computed values.
  - James to propose possible alternative message including computed values.

- [Doc outdated: Camera Protocol #298](https://github.com/mavlink/mavlink-devguide/issues/298#issuecomment-742179198) - Lorenz says bring Daniele in to discuss technical aspects.
  - AO - hamish will add a note.

- Component Information and Events Service
  - There are no blockers on these proceeding. Please make it so. - Lorenz and James
  - Beat would appreciate feedback.
  - [COMPONENT_INFORMATION extension and rework #1610](https://github.com/mavlink/mavlink/pull/1610) makes some modifications. 
    - We discussed possible alternatives to the two URLS in message.
  - Component info should provide fallback location for data. Beat to consider.

- [Resolution of GPS / position values #1608](https://github.com/mavlink/mavlink/issues/1608) - Progress?
  - No perceived benefit for current use cases. 
  - Close with reasons (obviously if a use case exists that needs this we can revisit).

- [Add MAVLINK_INCOMPAT_FLAGS to minimal.xml #1593](https://github.com/mavlink/mavlink/pull/1593) or protocol.xml. Ie generally does it make sense to have protocol stuff in the XML?
  - Reasonable concept but fair bit of work. Needs implementation for at least the main languages - C, Java, Python.
  - If someone wants to do the work then sounds reasonable, but we're not able to resource.
  - **[DONE](https://github.com/mavlink/mavlink/pull/1593#issuecomment-801606893)** - AO Hamish to ask OllieW if he wants to do the work (or close)

- [Reduced Bandwidth, Telemetry Optimized Messages  #1605](https://github.com/mavlink/mavlink/issues/1605) - are we interested in a project to update messages? 
  - No. Compatibility cost for little gain on something that works for very broad majority
  - **[DONE](https://github.com/mavlink/mavlink/issues/1605)** AO: Hamish to make note.



In progress (notes not added yet)

- [common.xml: added WiFi network info message #1601](https://github.com/mavlink/mavlink/pull/1601) - any questions? (Kirill Shilov)
- [Added mission checksum message #1172](https://github.com/mavlink/mavlink/pull/1172)
  - Can we merge, as we all plan on implementing?
  - More generally, what is workflow we are recommending for developers while we wait for development etc to be setup/approved.
  - and BTW, how is that going?




- Start cleanup of common.xml (the easy ones?)   - Recreate standard by moving common so we get git history?










Attendees: HamishW, JulianO, Beatk, JamesP, Lorenz, Kirill Shilov