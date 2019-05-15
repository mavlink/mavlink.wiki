## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/labels/Dev%20Call). Below is subset of the total tagged.
  - MAVLink SDK RFC: https://github.com/mavlink/rfcs/pull/15
  - [1134 Feature request: Mission changed broadcast](https://github.com/mavlink/mavlink/pull/1134) + [1136 common: add mission changed broadcast](https://github.com/mavlink/mavlink/pull/1136)
  - [1133 Proposal for Improving User-fiendliness of Component Handling](https://github.com/mavlink/mavlink/issues/1133)
  - [1132 Geofence breach status](https://github.com/mavlink/mavlink/issues/1132)
  - [1130 Deprecate DO_MOUNT_CONTROL_QUAT](https://github.com/mavlink/mavlink/pull/1130)
  - [1135 Document signs for DO_MOUNT_CONTROL](https://github.com/mavlink/mavlink/pull/1135)
  - [1125 Add ISBD_LINK_STATUS in common](https://github.com/mavlink/mavlink/pull/1125)
  - [1101 mavlink link status](https://github.com/mavlink/mavlink/pull/1101)


# opened on Mar 25 by dagar • Approved  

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

* Proposal to change Dronecode SDK to MAVLink SDK

## Notes 
### Call 1



#### AI:



## Attendees

? HamishW, JamesP, Jonas