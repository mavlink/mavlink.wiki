## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

Agenda

- File-based protocols for params, missions, etc
- Do we need standardised parameters? Parameter ext
- Julian [Gimbal manager extension: add status of a tracked object #1418](https://github.com/mavlink/mavlink/pull/1418/files)
- [FTP protocol extension in ardupilot](https://github.com/ArduPilot/ardupilot/blob/master/libraries/AP_Filesystem/README.md#ftp-protocol-extension) 
  > "To facilitate more efficient file transfer over commonly used SiK radios I have added an extension to the ftp burst protocol where the 'size' field in the burst read request sets the block size of the burst replies. This helps as SiK radios do badly with very large packets. I have found that the best results with SiK radios is achieved with a burst read size of 110. If the size field is set to zero then the default of the max size (239) is used."
  - Can we get more info on this, so we can formalise into the spec? Note the burst protocol not properly documented.
- [#1166 Add helper function for routing](https://github.com/mavlink/mavlink/issues/1166#issuecomment-506345902) - Ollie Points
  - Incompatibility flags to indicate target address field presence (and remove from payload). - why/costs/benefits? 
  - Can we separate out CRC somehow into valid message vs corrupt message?

- FYI [Terrain protocol docs 259](https://mavlink.io/en/services/terrain.html) went in.
- Hamish [using with pymavlink with dialects](https://github.com/mavlink/mavlink-devguide/pull/252#issuecomment-646725978)
- [mavgen.py: correct handling of includes (updated) #436](https://github.com/ArduPilot/pymavlink/pull/436) - progress?




Attendees: HamishW, JulianO, JamesP, Lorenz, DanieleP, JonasV