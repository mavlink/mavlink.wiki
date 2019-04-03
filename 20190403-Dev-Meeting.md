## Agenda

General:
* Update from [20190320](20190320-Dev-Meeting) (relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings))
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/labels/Dev%20Call).
* New major proposal: https://docs.google.com/document/d/18qdDgfML97lItom09MJhngYnFzAm1zFdmlCKG7TaBpg/edit?usp=sharing

CHECK Status
- @WickedShell [File format discussion](https://github.com/mavlink/mavlink/issues/989) - Attempt to re-engage in next two weeks.
JamesP [Forwarding of unknown messages in C library not supported #1092](https://github.com/mavlink/mavlink/issues/1092) - James to raise with Tridge for discussion. 
* Upload mission - discuss with GCS vendors what they see as best way to handle lost Drone originating messages
* [Added fields for RTL and LAND time estimates #995](https://github.com/mavlink/mavlink/pull/995) - update with message discussed as WIP (Matthias/Alessandro)
- JulianO: Report back on possible System ID allocation approaches and GCS discovery mechanisms/publishing heartbeat when not connected.
* Lorenz/Hamish - What is happening with Rust team (Michal)
- MichaelDb: PR to update `STATUSTEXT_LONG` with fields to allow longer messages. 
- @JamesP and @MichaelS (or Lorenz/Thomas) to engage with [Local and body frames](https://github.com/mavlink/mavlink/issues/861) and add comments. Discuss next week.

HamishW
- Minimal or fully specified XML? Direction of defaults? https://github.com/mavlink/mavlink/pull/1100
- MAVLink over secure hardware link - relevance?
- Doc [Mission partial upload/download](https://github.com/mavlink/mavlink-devguide/pull/157) - I need to update further.
- [COMMAND_INT/MISSION_ITEM_INT definition danger spot](https://github.com/mavlink/mavlink/issues/1090) - MatthiasG
- [SET/GET message interval clarifications](https://github.com/mavlink/mavlink-devguide/issues/173) - persistence, what stream?
- Ways to resolve conflicts in requests from multiple sources - GCS, Developer APIs, etc. Both different telemetry rates and safety critical systems. 


## Notes 
### Call 1



#### AI:

- **DONE** (pinged) Hamish: [Added fields for RTL and LAND time estimates](https://github.com/mavlink/mavlink/pull/995) - Ping owners.
   - Might need to push again.
- **DONE**  Hamish: Grab the Michaels to discuss [Mission Upload robustness](https://github.com/mavlink/mavlink-devguide/issues/171#issuecomment-470353010) - basically Mission Planner does what QGC does. Need to update PR for update. They also do a slight difference in the normal upload in that if it misbehaves half way they do a "partial update".
- **DONE** Hamish: AI to share [Common Test Requirements Missing](https://github.com/mavlink/mavlink/issues/1098) discussion.
- HamishW: Update [message forwarding in C library](https://github.com/mavlink/mavlink/issues/1092#issuecomment-475100521) with next steps.

## Attendees

? HamishW, JamesP, JulianO, StoneB (silent)