## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).


## Notes 
### Call 1

- JulianOes: [New gimbal messages #1174](https://github.com/mavlink/mavlink/pull/1174)
  - Should we have dedicated messages for gimbal even though the info can be accumulated from elsewhere. General feeling was that with newer gimbals time synchronization will be a real issue, and that we can enable a better experience (and extend if needed) by allowing this. 
  - Result [captured in this comment](https://github.com/mavlink/mavlink/pull/1174#issuecomment-582320219).

- [common.xml: add chunks for statustext #1295](https://github.com/mavlink/mavlink/pull/1295)
  - Better way to do status updates than STATUSTEXT_LONG.
  - Merged this and deleted `STATUSTEXT_LONG`: [Remove STATUSTEXT_LONG (unused)](https://github.com/mavlink/mavlink/pull/1301)

- [common: Set mission yaw mode command #1297](https://github.com/mavlink/mavlink/pull/1297)
  - Agreed this is good idea.
  - Discussion whether should be persistent or last only for duration of mission, or whatever. Agruments:
    - If persistent then can easily be implemented by direct translation to parameter
    - Mission commands reasonably should persist during mission. Ideally should be "cancellable".
  - General agreement to spec with a persistent flag in the second parameter (only mode supported). 
  - AI HamishW to make it happen.


- [Proposal: Support for optional values in MISSION_ITEM_INT.](https://github.com/mavlink/mavlink/issues/1286)
  - Agreed we should do this. 
  - AI HamishW to make it happen
- [Proposal: Deprecate all non MISSION_*_INT usage with a breaking change](https://github.com/mavlink/mavlink/issues/1285) - James, you actively opposed or just not all that interested?
  - Agreed we should do this. 
  - AI HamishW to make it happen


- Attendees: JulianO, HamishW, JonasV, LorenzM, JamesP