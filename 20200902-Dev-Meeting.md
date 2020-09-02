## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

- Mavlink standard.xml vs common vs profiles ... - [discussion doc on how to proceed](https://docs.google.com/document/d/1Bb0qF_ldeqGpy3OqtECclrKm00TB1rjZNXCmRopgmio/edit)
  - Note, nesting works (thanks PeterB/JamesP). Common import minimal PR in place
  - What about the MAV_CMDS in minimal
  - Everyone OK if I add includes in-line in dialect pages? Increases page size, but makes more useful.
- SMART BATTERY [suggestions from Don](https://github.com/mavlink/mavlink/pull/1456#issuecomment-683161168)
- [Initiating Terrain upload from GCS #1459](https://github.com/mavlink/mavlink/issues/1459) - maybe progress before this.
- File-based protocols for params, missions, etc - Next steps Lorenz?
- PARAM_EXT_TRIMMED - what next?
- Hamish [using with pymavlink with dialects](https://github.com/mavlink/mavlink-devguide/pull/252#issuecomment-646725978)
- [#1166 Add helper function for routing](https://github.com/mavlink/mavlink/issues/1166#issuecomment-506345902) - Ollie Points
  - Incompatibility flags to indicate target address field presence (and remove from payload). - why/costs/benefits? 
  - Can we separate out CRC somehow into valid message vs corrupt message?
- Deprecate old camera control and do camera trigger messages and use new API. Comes out of https://github.com/PX4/px4_user_guide/pull/781/files#r469053481 - also discussion from Don on slack: https://px4.slack.com/archives/C52DXKYLV/p1597784756109500
  - JamesP. New API does not do everything necessary from old API so can't be deprecated yet. 
  - General agreement that for new API to replace old API it must be possible to do the same things, and that you should not have to implement the XML to do those same things.


## Notes




Attendees: ? HamishW, JamesP