## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

Agenda
- Start cleanup of common.xml (the easy ones?)
  - Recreate standard by moving common so we get git history?
- UAVCAN/MAVLink integration - Lorenz
- [Make static and inline prefixes optional #1563](https://github.com/mavlink/mavlink/issues/1563) - something we want to support, and if so, in what way?
- [ack waypoints may violate no-fly zone #1566](https://github.com/mavlink/mavlink/pull/1566) - problem for a GCS?
- [Adding external dialects (such as STorM32.xml or OpenHD.xml)](https://github.com/mavlink/mavlink/pull/1537#issuecomment-772104812) - Minor points/can we sign off?



## Notes

<!--
- [Doc outdated: Camera Protocol #298](https://github.com/mavlink/mavlink-devguide/issues/298#issuecomment-742179198) - generic request message - can we drop support for existing cameras. Can I add a protocol bit for this? If not, revert/add note to docs?
  - JamesP does not impact APM but likely it is worth making the break.
  - Lorenz, probably this is amenable to fixing. 
  - **DONE** AO Hamish to ping Lorenz and Gus to find a way forward (added a [note here](https://github.com/mavlink/mavlink-devguide/issues/298#issuecomment-763966863) and in [slack here](https://px4.slack.com/archives/C52DXKYLV/p1611179035012500))
- [Proposal for more robust COMMAND_LONG response #1558](https://github.com/mavlink/mavlink/issues/1558) - command response might be an information type.
  - Not an acceptable solution as every single command requires bespoke handling.
  - The problem of possibly dropping messages is a direct consequence of the fact that MAVLink is deliberately not a reliable transport.
  - The solution is to resend in the application layer. If this is a significant problem we could define a "microservice" for this - effectively just send command, set timeout on ack, wait for second response.
  - **DONE** AO Hamish to post response.
- **DONE** [1556 Move docs into mavlink/mavlink repo](https://github.com/mavlink/mavlink/issues/1556) - opinions?
  - All - no compelling argument presented.
  - AO JamesP to close with reasons.
- Component information and [events interface #1531](https://github.com/mavlink/mavlink/pull/1531)
  - APM review positive; overall can proceed with development with confidence.
  - Two questions for Beat to answer through any channel:
    - CompInfo would be useful for configuring whole device, not just MAVLink stuff. Any thought on configuring UAVCAN etc? 
    - Concern that events definitions might disappear off public servers, resulting in vehicles not working/updating properly. Not mavlink "problem" but would be perceived as such and affect confidence. Possible suggestions are to mandate on-device presence of definitions, or MAVLink hosting. Thoughts please?
  - **DONE** AO Hamish to post above to Beat
  - AO Hamish to provide draft docs of the component information microservice.

- [Mission checksum message](https://github.com/mavlink/mavlink/pull/1172#issuecomment-741526478)
  - ArduPilot makes heavy use of mission updates from companion computer, so AP will have to find some way to turn this off in certain networks/devices. But, notes that this is done for historical reasons, and is probably not the "right" way to do these kinds of things
  - OK with this to proceed. First implementations will provide a better idea of what works/does not.
  - AO James to do final check.
  - **DONE** AO Hamish to update [issue](https://github.com/mavlink/mavlink/pull/1172#issuecomment-764006398) with "please proceed". 
- Lorenz did you do Travis fix for building C libraries?
  - No
  - [**DONE**](https://github.com/mavlink/mavlink/issues/1560) AO HamishW to add issue. 

- [MAVlink Governance Policy](https://docs.google.com/document/d/1Bb0qF_ldeqGpy3OqtECclrKm00TB1rjZNXCmRopgmio/edit) 
  - Looking good - move into the RFC process.

- Criteria for inclusion into [supported language list](https://mavlink.io/en/#supported_languages) as [discussed here](https://github.com/mavlink/mavlink-devguide/pull/190#issuecomment-745649507).
  - Mavgen languages **are supported**. In practice the C and Python libs are "best supported" because of demand. However there are increasing numbers of tests and will take bug reports, fixes on others.
  - There are non-mavgen languages that have varying levels of support. 
  - James suggests that we should engage more with them rather than fire and forget.
  - AO hamish to add the second Java implementation to table.
  - AO Hamish to add a "support statement" to the list.

- [common: add MAV_CMD_CAMERA_TRACK_SCENE](https://github.com/mavlink/mavlink/pull/1559) (JonasV)
  - Adds tracking of whole image. Needed because when tracking a whole image you don't want the highlight rectangle displayed.
  - Lorenz. This is really optical stabilisation - semantically different. Rename.
  - Requires implementation before can be merged. 

- [FTP protocol incompatibilities](https://github.com/mavlink/mavlink-devguide/issues/301#issuecomment-747106646) - append vs overwrite + upload in fewest steps question
  - JamesP not yet had a chance to follow this up. Will continue to do so.
-->

Attendees: HamishW, JamesP, Lorenz, JonasV