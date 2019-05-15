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

* Proposal to change Dronecode SDK to MAVLink SDK

## Notes 
### Call 1
Discussed the following issues

- [MAVLink SDK RFC](https://github.com/mavlink/rfcs/pull/15)
  - Approved by all present to rename and move into MAVLink. JonasV to proceed.
- [1134 Feature request: Mission changed broadcast](https://github.com/mavlink/mavlink/pull/1134) + [1136 common: add mission changed broadcast](https://github.com/mavlink/mavlink/pull/1136)
  - Makes sense. Approved for merging in as WIP
- [1133 Proposal for Improving User-fiendliness of Component Handling](https://github.com/mavlink/mavlink/issues/1133)
  - Lots of discussion. 
  - Agree in principle, but next step is to prototype. 
  - Ollie and JulianO to take offline. May need work to do lightweight version of MAVLink FTP protocol.
  - Julian to chase Gus about repurposing camera messages or new messages.
- [1132 Geofence breach status](https://github.com/mavlink/mavlink/issues/1132)
  - JamesP to verify what (if anything) ArduPilot doing re breaches and the imported enum.
- [1130 Deprecate DO_MOUNT_CONTROL_QUAT](https://github.com/mavlink/mavlink/pull/1130)
  - Can be deprecated.
- [1135 Document signs for DO_MOUNT_CONTROL](https://github.com/mavlink/mavlink/pull/1135)
  - Big discussion. Current signs are wrong/inconsistent across messages, but this message is already in use. 
  - QGC does signs correct way and no special handling for this message. Julian to check what APM does.
  - Number of options raised - new message, new protocol etc. New message probably safest and most likely to be adopted. New protocol would be better architecture, but uptake time is slow.
  - Julian to do further evaluation.
  - Lorenz and JamesP to respond to following:
    - [1125 Add ISBD_LINK_STATUS in common](https://github.com/mavlink/mavlink/pull/1125)
    - [1101 mavlink link status](https://github.com/mavlink/mavlink/pull/1101)

#### AI:

See above!

## Attendees

HamishW, JamesP, JonasV, JulianO, OlliW, Lorenz, Stone