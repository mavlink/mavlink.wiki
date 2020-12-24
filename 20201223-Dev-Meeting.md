## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).


## Notes

- Next meeting scheduled for January 20th 2020 6pm AEST.
- [FTP protocol incompatibilities](https://github.com/mavlink/mavlink-devguide/issues/301#issuecomment-747106646) - append vs overwrite + upload in fewest steps question
  - Spec modified as discussed [here](https://github.com/mavlink/mavlink-devguide/issues/301#issuecomment-750007207) to match [opengroup FTP spec](https://pubs.opengroup.org/onlinepubs/9699919799/functions/creat.html). 
  - Changes to bring PX4 compatible with this [here](https://github.com/PX4/PX4-Autopilot/pull/16442).
  - JamesP to follow up required updates in ArduPilot.

- [Correct image transmission documentation #299](https://github.com/mavlink/mavlink-devguide/pull/299)
  - Sanity checked and disclaimer added that for most use cases there are better ways of sending images.

- [Ollie - role of dialects in standardisation](https://github.com/mavlink/mavlink/pull/1537#issuecomment-742350596)
  - New "external" folder where systems add their dialects
  - Small ranges to be allocated.
  - The hope is that this will ultimately lead contributors towards seeing the benefit of, contributing to, and adopting the standards.
  - Hamish to notify Ollie and request changes to PR

- [FLIGHT_INFORMATION stream specifies ms not us](https://github.com/PX4/PX4-Autopilot/issues/16393) - also UUID 
  - Was not discussed - Dagar had already changed PX4 to match the standard.


Did not cover:
- [add messages for events interface #1531](https://github.com/mavlink/mavlink/pull/1531) - James any progress on review? Ditto for component info? Do we need to arrange meeting with Beat again to talk about this with ArduPilot devcall?

- Lorenz did you do Travis fix for building C libraries?
- [MAVlink Governance Policy](https://docs.google.com/document/d/1Bb0qF_ldeqGpy3OqtECclrKm00TB1rjZNXCmRopgmio/edit) - Updates?
- Criteria for inclusion into [supported language list](https://mavlink.io/en/#supported_languages) as [discussed here](https://github.com/mavlink/mavlink-devguide/pull/190#issuecomment-745649507). 
  - IMO must support MAVLink 2. What about test suites column. Getting started guide? etc.
  - Any criteria for removal?
  - Aim is that anything in this list is usable and useful
- [Mission checksum message](https://github.com/mavlink/mavlink/pull/1172#issuecomment-741526478)
- [Fix CRC](https://github.com/ArduPilot/pymavlink/pull/481) - James to follow up getting docs update to CRC merged in generator. i.e. this is not change to code, but to make clear what the CRC we use actually is.
- [Doc outdated: Camera Protocol #298](https://github.com/mavlink/mavlink-devguide/issues/298#issuecomment-742179198) - generic request message - can we drop support for existing cameras. Can I add a protocol bit for this?

Attendees: HamishW, JamesP, Lorenz, Oliver Waldmann