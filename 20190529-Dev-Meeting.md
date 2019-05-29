## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/labels/Dev%20Call). 

<!--

* Status updates
  * Discussion/progress major proposal: [Events Interface]
  - @WickedShell [File format discussion](https://github.com/mavlink/mavlink/issues/989) - Attempt to re-engage in next two weeks.
  * Upload mission - discuss with GCS vendors what they see as best way to handle lost Drone originating messages
  - JulianO: Report back on possible System ID allocation approaches and GCS discovery mechanisms/publishing heartbeat when not connected.
  * Lorenz/Hamish - What is happening with Rust team (Michal)
  - MichaelDb: PR to update `STATUSTEXT_LONG` with fields to allow longer messages. 
  - Minimal or fully specified XML? Direction of defaults? https://github.com/mavlink/mavlink/pull/1100
  - Doc [Mission partial upload/download](https://github.com/mavlink/mavlink-devguide/pull/157) - I need to update further.
  - [COMMAND_INT/MISSION_ITEM_INT definition danger spot](https://github.com/mavlink/mavlink/issues/1090) - MatthiasG
  - [SET/GET message interval clarifications](https://github.com/mavlink/mavlink-devguide/issues/173) - persistence, what stream?
  - Ways to resolve conflicts in requests from multiple sources - GCS, Developer APIs, etc. Both different telemetry rates and safety critical systems. 

-->

## Notes 
### Call 1
Discussed the following issues

- [Clarify RFC process vs PRs](https://github.com/mavlink/mavlink-devguide/issues/185) - PRs for single message changes. AI HamishW to update the docs to clarify.
- **Done** [#926 Add new PWM output message](https://github.com/mavlink/mavlink/pull/926) - Looks fine - just push in. Done by Hamish in [#1148 Add Actuator output message](https://github.com/mavlink/mavlink/pull/1148)
- **Done** [#1142 OBSTACLE_DISTANCE: add higher angle resolution and angle offset](https://github.com/mavlink/mavlink/pull/1142) - @HamishW to merge - looks sensible.
- **Done** [1101 MAVLink Link status](https://github.com/mavlink/mavlink/pull/1101) - @Lorenz to review and merge
- [#714 Add C++11 headers to c_library_v2](https://github.com/mavlink/mavlink/pull/714) - probably better to create a CPP library. AI @Lorenz to create this.
- [#1138 common: add ACCELERATION message](https://github.com/mavlink/mavlink/pull/1138) - @Lorenz propose LOCAL_POSITION_NED_COV as alternative.
- [#1147 Manual Control add 4 more joystick axes (channels 5-8)](https://github.com/mavlink/mavlink/pull/1147) 
  - Concern that this turns the MANUAL_CONTROL message which has unambiguous purpose independent of flight stack into one that requires separate parameter support/interpretation for flight stacks - ie it is more like RC_OVERRIDE
  - Also there are other messages that do the things this is intended for, so we can use those, and if needed fix missing cases.
  - We would consider an extension where the purpose of each channel is defined in an enum, but leaning towards extra messages to reduce the cost for cases where this is not needed.
  - We don't want to block Mike. He to go back and think on this some more. 
- [#1141 The latest released version is now six years old Dev Call](https://github.com/mavlink/mavlink/pull/1141)
  - The "release story" for MAVLink is confusing for users because there are multiple things that can change 
    - source code for generators (in mavlink/mavlink and ArduPilot/pymavlink repos), and these have different release cycle and numbering from each other and from messgaes
    - built libraries - e.g. for C and Pymavlink
    - MAVLink version - 1 and 2
    - MAVLink subversion - from messages.
  - The source for MAVLink/mavlink is on 1.0.11. This matches nothing, so there is no harm on making release (given above confusion). It is just a blip on the release tab.
  - **Done** AI Hamish to approve a release - see https://github.com/mavlink/mavlink/releases/tag/1.0.12
  - AI Lorenz to clarify release process (or delegate) - issue tracked as [#1149](https://github.com/mavlink/mavlink/issues/1149)
- [#1146 Add a constant to MAV_AUTOPILOT for a COEX Pelican charging station](https://github.com/mavlink/mavlink/pull/1146) - Needs more detailed discussion in dev call. [Invited them to attend](https://github.com/mavlink/mavlink/pull/1146#issuecomment-496816265)

Discussed [Common Flight Modes proposal](https://docs.google.com/document/d/1LIcfOL3JrX-EznvXArna1h-sZ7va7LRTteIUzISuD8c/edit)
- Proposal is pre-alpha/early thinking
- Idea is that:
  - there are a few common flight modes across every stack - mission, position hold, loiter. We would like to make these part of the spec so that a GCS could implement them without having to know anything about the flight stack. 
  - Custom modes could be defined in an definition file (like camera API) so that a GCS could provide a UI without having to understand the semantics.
  - Hope to further refine the idea in the next call. 

Brief discussion of "MAVLink 3"
- Hope to put together a working group in July
- MAVLink 3 is a misnomer - there are a bunch of things that we'd like to do (e.g. in security/encryption) but it may be possible to do them within the MAVLink 2 architecture. TBD


#### AI:

See above!

## Attendees

HamishW, JamesP, JonasV, JulianO, Lorenz, Stone, Mike Lyons, MatejF