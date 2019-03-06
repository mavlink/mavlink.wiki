## Agenda

General:
* Update from [20190220](20190220-Dev-Meeting) (relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings))
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/labels/Dev%20Call). A few choice items:


HamishW
- Doc [Mission partial upload/download](https://github.com/mavlink/mavlink-devguide/pull/157)
- [COMMAND_INT/MISSION_ITEM_INT definition danger spot](https://github.com/mavlink/mavlink/issues/1090) - MatthiasG
- [SET/GET message interval clarifications](https://github.com/mavlink/mavlink-devguide/issues/173) - persistence, what stream?
- Ways to resolve conflicts in requests from multiple sources - GCS, Developer APIs, etc. Both different telemetry rates and safety critical systems. 

CHECK Status
- @JamesP and @MichaelS (or Lorenz/Thomas) to engage with [Local and body frames](https://github.com/mavlink/mavlink/issues/861) and add comments. Discuss next week.
- @WickedShell [File format discussion](https://github.com/mavlink/mavlink/issues/989) - Attempt to re-engage in next two weeks.

Last week AIs
- JulianO: Report back on possible System ID allocation approaches and GCS discovery mechanisms/publishing heartbeat when not connected.
- **DONE** HamishW: Connect Rust team (Michal) to Lorenz for meeting.
- **DONE** ([ArduPilot#10584](https://github.com/ArduPilot/ardupilot/issues/10584), [PX4#11514](https://github.com/PX4/Firmware/issues/11514)) HamishW: Merge [1083: Update RSSI values to 0-254, 255=not used](https://github.com/mavlink/mavlink/issues/1083) and notify JamesP in AP issue.
- MichaelDb: PR to update `STATUSTEXT_LONG` with fields to allow longer messages.
- **DONE** HamishW - Respond to [RADIO_SETTINGS](https://github.com/mavlink/mavlink/pull/1073) with invite to dev call and reasoning.


## Notes 
### Call 1



#### AI:




## Attendees

? HamishW, LorenzM, JamesP, JulianO, Michael DB, Matthias Grob, AlessandroS