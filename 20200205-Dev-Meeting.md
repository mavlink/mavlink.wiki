## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Notes 
### Call 1

- Proposal to start using meeting to discuss big-picture problems through to completion if at all possible. First discussions to be on Common Flight Modes, Microservices.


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
  - **IN PROGRESS** - AI HamishW to make it happen.

- [Proposal: Support for optional values in MISSION_ITEM_INT.](https://github.com/mavlink/mavlink/issues/1286)
  - Agreed we should do this. 
  - AI HamishW to make it happen - [Progressing](https://github.com/mavlink/mavlink/issues/1286#issuecomment-582679516)
- [Proposal: Deprecate all non MISSION_*_INT usage with a breaking change](https://github.com/mavlink/mavlink/issues/1285) - James, you actively opposed or just not all that interested?
  - Agreed we should do this. 
  - AI HamishW to make it happen

- [Common Flight Modes](https://docs.google.com/document/d/1LIcfOL3JrX-EznvXArna1h-sZ7va7LRTteIUzISuD8c/edit) Discussion
  - Having common flight modes removes quite a lot of flight stack specific behaviour. In particular it will make it easier for MAVSDK to be compatible with ArduPilot and other flight stacks, by removing quite a lot of parameter-defined behaviour.
  - Discussion of "what is common set".
  - Lorenz takes view we should all work to define and agree truly common definition and then implement it. API to support non standard variants, and we can in future make these definitions standard too. 
  - JamesP "let's start with small set" and work from there to prove principle.


- Attendees: JulianO, HamishW, JonasV, LorenzM, JamesP