## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

Agenda
- [Doc outdated: Camera Protocol #298](https://github.com/mavlink/mavlink-devguide/issues/298#issuecomment-742179198) - generic request message - can we drop support for existing cameras. Can I add a protocol bit for this? If not, revert/add note to docs?
- [Proposal for more robust COMMAND_LONG response #1558](https://github.com/mavlink/mavlink/issues/1558) - command response might be an information type.
- [1556 Move docs into mavlink/mavlink repo](https://github.com/mavlink/mavlink/issues/1556) - any opinions. I don't see a strong need, but not opposed either.
- Component information - progress!
- [add messages for events interface #1531](https://github.com/mavlink/mavlink/pull/1531) - James any progress on review? Ditto for component info? Do we need to arrange meeting with Beat again to talk about this with ArduPilot devcall?
- Lorenz did you do Travis fix for building C libraries?
- [MAVlink Governance Policy](https://docs.google.com/document/d/1Bb0qF_ldeqGpy3OqtECclrKm00TB1rjZNXCmRopgmio/edit) - Updates?
- Criteria for inclusion into [supported language list](https://mavlink.io/en/#supported_languages) as [discussed here](https://github.com/mavlink/mavlink-devguide/pull/190#issuecomment-745649507).
  - Even mavgen languages not really all "supported". Perhaps rename to "MAVLink Library Implementations" to remove implication that these are all well maintained?
  - IMO must support MAVLink 2. What about test suites column. Getting started guide? etc.
  - Any criteria for removal?
  - Aim is that anything in this list is usable and useful
- [Mission checksum message](https://github.com/mavlink/mavlink/pull/1172#issuecomment-741526478)
- [Fix CRC](https://github.com/ArduPilot/pymavlink/pull/481) - James to follow up getting docs update to CRC merged in generator. i.e. this is not change to code, but to make clear what the CRC we use actually is.

- [FTP protocol incompatibilities](https://github.com/mavlink/mavlink-devguide/issues/301#issuecomment-747106646) - append vs overwrite + upload in fewest steps question
  - JamesP to follow up required updates in ArduPilot.

## Notes



Attendees: ?HamishW, JamesP, Lorenz, Oliver Waldmann