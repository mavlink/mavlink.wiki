## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).


## Notes 

- Julian - Gimbal Update 
  - Still some issues with specific deconfliction cases. Decided to put intent in place rather than priorities. This puts some onus on Gimbal to provide interface to set priorities of intent. 
- Hamish [Command: Clarify progress reporting](https://github.com/mavlink/mavlink-devguide/pull/243) - "How to handle missed ACK"
  - Agreed timeout. Not quite as "robust" as being able to re-request status, but has been used in existing cases and is much less work for end users.
- Component information - Julian to ask Don to put back the basic version info. It is useful for normal users.
- Hamish [Separate repository for XML files #934](https://github.com/mavlink/mavlink/issues/934) - 
  - AI to create issue on ardupilot Pymavlink asking Amlicar if we can move it into mavlink/mavlink to make it easier for a generator to import. 
- Hamish [MAV_CMD_NAV_LOITER_TIME: xtrack, improve definition #1402](https://github.com/mavlink/mavlink/pull/1402) - can we make MAV_CMD_NAV_LOITER_TO_ALT consistent?
  - AI Hamish to [contact](https://github.com/mavlink/mavlink/pull/1402#discussion_r444725103) Michael Oborne and Michael DuBr to find out if they can manage this impact. 
- **DONE** Hamish [MAV_PROTOCOL_CAPABILITY_TERRAIN - to mean "supports frame type"](https://github.com/mavlink/mavlink/issues/1339#issuecomment-648521089)?
  - Lets not change the meaning.
  - Suggest use the frame support for this. Only applies on boot. 
  - Or we add mechanism to notify of change. 
  - AI Hamish to [raise with Don](https://github.com/mavlink/mavlink/issues/1339#issuecomment-648678163).
- Hamish [Message range for private networks]
  - Decided not a problem that needs resolving.
  - AI Hamish to close issue with note

Omitted:
- Check out [Ardupilot Alerts](https://docs.google.com/document/d/1vLX0uRuPjPImEvvol0YnI2afBFTTNbcackr2JBIw_yc/edit#heading=h.e11al7ek8xy8)
- Hamish [using with pymavlink with dialects](https://github.com/mavlink/mavlink-devguide/pull/252#issuecomment-646725978)


Attendees: HamishW, JulianO, JamesP, RicardoM,