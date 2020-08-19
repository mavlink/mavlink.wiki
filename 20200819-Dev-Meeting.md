## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

Agenda

- [PARAM_EXT_TRIMMED: supported or not, how to know and what to do #1449](https://github.com/mavlink/mavlink/issues/1449) and [PARAM_EXT_TRIMMED: move fields to even more optimize for zero byte truncation #1447](https://github.com/mavlink/mavlink/pull/1447)
  - Add protocol bit - upgrade path from old param system too
  - Say no to adding "TRIMMED" read methods.
  - Further reorder
- Deprecate old camera control and do camera trigger messages and use new API. Comes out of https://github.com/PX4/px4_user_guide/pull/781/files#r469053481 - also discussion from Don on slack: https://px4.slack.com/archives/C52DXKYLV/p1597784756109500

<!--  Last week stuff 
- Long discussion about transport protocol alternatives; this was somewhat unintentional, falling out of discussion about needs for reliable protocols, which in turn came out of reasons why we're doing a number of other changes (e.g. using parameters for LTE settings rather than specific messages).
  - Jonas - all the problems have been solved by other protocols
  - Lorenz - these have not been validated on the kinds of rubbish radio links we need to support . They need to be investigated but we need to see if we can work out iterative improvements now to do what is needed.
  - JamesP - agreed that whatever we do, key benefit of MAVLink is working on poor links so that still needs to work.
  - Lorenz - for now, Jonas/Julian look at solutions we can come up with for which lead to a good migration path if we do move to new transports etc. 

- File-based protocols for params, missions, etc
  - Can we benefit from using BSON or other format and sending missions, params as a set in a more compact format.
  - Benefit of "files" is the ability to send a treeview rather than the flat structure that is easy to send with messages. So we can describe the high level definition of a mission and associated it directly with the Geofence and rally points. This also allows round tripping of surveys etc through vehicle - currently not possible. 
  - PX4 already has BSON and looks like a good protocol for this: https://px4.github.io/Firmware-Doxygen/d1/de1/tinybson_8h_source.html
  - ArduPilot using a home cooked but similar protocol https://github.com/ArduPilot/ardupilot/blob/master/libraries/AP_Filesystem/AP_Filesystem_Param.cpp 
  - No firm conclusions - we're going to talk about it next week. 

- Daniele asked about how we can resolve the parameter_ext. For now agreed we'll revert to trimmed messages. Julian has now proposed good solution for that.

Did not cover

- FYI [Terrain protocol docs 259](https://mavlink.io/en/services/terrain.html) went in.
- Hamish [using with pymavlink with dialects](https://github.com/mavlink/mavlink-devguide/pull/252#issuecomment-646725978)
- [mavgen.py: correct handling of includes (updated) #436](https://github.com/ArduPilot/pymavlink/pull/436) - progress?
- [#1166 Add helper function for routing](https://github.com/mavlink/mavlink/issues/1166#issuecomment-506345902) - Ollie Points
  - Incompatibility flags to indicate target address field presence (and remove from payload). - why/costs/benefits? 
  - Can we separate out CRC somehow into valid message vs corrupt message?
- Julian [Gimbal manager extension: add status of a tracked object #1418](https://github.com/mavlink/mavlink/pull/1418/files)
- [FTP protocol extension in ardupilot](https://github.com/ArduPilot/ardupilot/blob/master/libraries/AP_Filesystem/README.md#ftp-protocol-extension) 
  > "To facilitate more efficient file transfer over commonly used SiK radios I have added an extension to the ftp burst protocol where the 'size' field in the burst read request sets the block size of the burst replies. This helps as SiK radios do badly with very large packets. I have found that the best results with SiK radios is achieved with a burst read size of 110. If the size field is set to zero then the default of the max size (239) is used."
  - Can we get more info on this, so we can formalise into the spec? Note the burst protocol not properly documented.
-->


## Notes






Attendees: ?HamishW, JulianO, JamesP, Lorenz, DanieleP, JonasV