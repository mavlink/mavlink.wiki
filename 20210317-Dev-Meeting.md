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

In progress (notes not added yet)

- [common.xml: added WiFi network info message #1601](https://github.com/mavlink/mavlink/pull/1601) - any questions? (Kirill Shilov)
- [Added mission checksum message #1172](https://github.com/mavlink/mavlink/pull/1172)
  - Can we merge, as we all plan on implementing?
  - More generally, what is workflow we are recommending for developers while we wait for development etc to be setup/approved.
  - and BTW, how is that going?

-  [COMPONENT_INFORMATION extension and rework #1610](https://github.com/mavlink/mavlink/pull/1610) (how relate to [Discussion: COMPONENT_INFORMATION extension #1588](https://github.com/mavlink/mavlink/issues/1588)?) - Beat: update / anything else needed before we start?
- Events Interface: Beat - confirm next steps/approval


- Start cleanup of common.xml (the easy ones?)   - Recreate standard by moving common so we get git history?
- [Add MAVLINK_INCOMPAT_FLAGS to minimal.xml #1593](https://github.com/mavlink/mavlink/pull/1593) or protocol.xml. Ie generally does it make sense to have protocol stuff in the XML?

- [Resolution of GPS / position values #1608](https://github.com/mavlink/mavlink/issues/1608) -  Progress
- [Reduced Bandwidth, Telemetry Optimized Messages  #1605](https://github.com/mavlink/mavlink/issues/1605) - are we interested in a project to update messages? More I should have said?


<!--
- FENCE_STATUS - what do we need for the geofence "running" protocol? 
  - Is used in ArduPlane but not really seen as essential/part of core protocol. Essentially geofence protocol defines what can be uploaded (form of a plan) and there is an assumption that the fence will act according to those instructions, but how it acts is defined by the flight stack. 
  - AO hamish to update https://px4.slack.com/archives/C52DXKYLV/p1614729704024500?thread_ts=1614698238.024000&cid=C52DXKYLV

- [Support for 2 airspeed sensors](https://github.com/mavlink/mavlink/issues/1584)
  - Design of message covered.
  - [DONE](https://github.com/mavlink/mavlink/pull/1602) AO hamish to post PR.

- [Make static and inline prefixes optional #1563](https://github.com/mavlink/mavlink/issues/1563)
  - AO update close message. 

- [Introduce image groups to allow for correlating images with surveys #1500](https://github.com/mavlink/mavlink/pull/1500#issuecomment-719012383)
  - AO post comment about next steps/invite to meeting.

- 

Not covered

-->





Attendees: HamishW, JulianO, Beatk, JamesP, Lorenz, Kirill Shilov