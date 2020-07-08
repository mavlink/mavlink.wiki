## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).


- Jae #Cellular modem config 
  - [#1421 Define cellular config messages for configuring Modems](https://github.com/mavlink/mavlink/pull/1421)
  - [#1323 Improve cellular status mavlink message](https://github.com/mavlink/mavlink/pull/1323)
- Hamish [#1414 Add auxiliary actuator commands](https://github.com/mavlink/mavlink/pull/1414#issuecomment-652144533) 
  - Proposed replacement for DO_SET_SERVO command - actuators mapped to arbitrary actuators using normalised values (not PWM) via flight stack mechanism (e.g. params)
  - Is this the right message? 
  - There is similarity with [RC_CHANNELS_OVERRIDE](https://mavlink.io/en/messages/common.html#RC_CHANNELS_OVERRIDE), can these evolve into a single path? (and eithe rway, how would we evolve this)?
- COMPONENT_INFORMATION - implementation, anyone? Did the version stuff go back in Julian?
- Gimbal update?
- [BATTERY_STATUS.voltage: 10 cells to 12 cells #1412](https://github.com/mavlink/mavlink/pull/1412)
- [Add ESC_INFO and ESC_STATUS mavlink messages #1322](https://github.com/mavlink/mavlink/pull/1322) - Beat any reason not to have address and index aligned. Any other issues?
- FYI only [Command Protocol Cancellation/Long running commands](https://mavlink.io/en/services/command.html#long_running_commands) docs complete.
- FYI [MAV_PROTOCOL_CAPABILITY_TERRAIN - to mean "supports frame type"](https://github.com/mavlink/mavlink/issues/1339#issuecomment-648521089) - we agreed not, but Don really wants to reuse this capability. Chasing up with James offline.
- Check out [Ardupilot Alerts](https://docs.google.com/document/d/1vLX0uRuPjPImEvvol0YnI2afBFTTNbcackr2JBIw_yc/edit#heading=h.e11al7ek8xy8)
- Hamish [using with pymavlink with dialects](https://github.com/mavlink/mavlink-devguide/pull/252#issuecomment-646725978)

## Notes 


Attendees: ?HamishW, JulianO, JamesP, RicardoM,