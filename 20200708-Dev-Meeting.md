## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).


- Hamish [#1414 Add auxiliary actuator commands](https://github.com/mavlink/mavlink/pull/1414#issuecomment-652144533) 
  - Proposed replacement for DO_SET_SERVO command - actuators mapped to arbitrary actuators using normalised values (not PWM) via flight stack mechanism (e.g. params)
  - Is this the right message? 
  - There is similarity with [RC_CHANNELS_OVERRIDE](https://mavlink.io/en/messages/common.html#RC_CHANNELS_OVERRIDE), can these evolve into a single path? (and eithe rway, how would we evolve this)?
- COMPONENT_INFORMATION - implementation, anyone? Did the version stuff go back in Julian?
- Gimbal update?
- FYI only [Command Protocol Cancellation/Long running commands](https://mavlink.io/en/services/command.html#long_running_commands) docs complete.
- FYI [MAV_PROTOCOL_CAPABILITY_TERRAIN - to mean "supports frame type"](https://github.com/mavlink/mavlink/issues/1339#issuecomment-648521089) - we agreed not, but Don really wants to reuse this capability. Chasing up with James offline.


## Notes 

- Julian - Gimbal Update 
  - Still some issues with specific deconfliction cases. Decided to put intent in place rather than priorities. This puts some onus on Gimbal to provide interface to set priorities of intent. 
- Hamish [Command: Clarify progress reporting](https://github.com/mavlink/mavlink-devguide/pull/243) - "How to handle missed ACK"
  - Agreed timeout. Not quite as "robust" as being able to re-request status, but has been used in existing cases and is much less work for end users.
- Component information 
- Check out [Ardupilot Alerts](https://docs.google.com/document/d/1vLX0uRuPjPImEvvol0YnI2afBFTTNbcackr2JBIw_yc/edit#heading=h.e11al7ek8xy8)
- Hamish [using with pymavlink with dialects](https://github.com/mavlink/mavlink-devguide/pull/252#issuecomment-646725978)


Attendees: ?HamishW, JulianO, JamesP, RicardoM,