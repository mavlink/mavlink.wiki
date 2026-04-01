General:

* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Agenda

- [#2420 common.xml: adjust description of MAV_CMD_DO_FLIGHTTERMINATION to loosen constraints](https://github.com/mavlink/mavlink/pull/2420/changes#top)
  - I think ArduPilot put itself out of compliance.
  - Flight termination means to me "End flight immediately and permanently but with failsafe actions", as opposed to kill switch "Disable FC and crash", and this definition new definition which means "end flight but you can change your mind".
  - I'd prefer not to modify this, but we do need to agree how important this ideology is vs alignment.
  - ... because otherwise its a lot of work to get agreement for somethign I don't particularly agree with.

FYI
- [#2444 Promote MAV_CMD_NAV_ARC_WAYPOINT (36) out of development](https://github.com/mavlink/mavlink/pull/2444#top) - merged without addressing comments


PREVIOUS WEEK STUFF BELOW - not yet sorted

- [#2426 [development.xml]: add RANGING_BEACON message (ID 513)](https://github.com/mavlink/mavlink/pull/2426#top) - progressing.
  - Still leaks implementation data. If you need to log that send out of channel
    - rssi - make general form suggested by Peter or replace with flags.
    - remove carrier frequency
    - Update the id of beacon to uint16

- [#2439 development: Add estimator sensor fusion control command, enum, and status message](https://github.com/mavlink/mavlink/pull/2439#top)
  - Marco will add the estimator instance. Peter to confirm which version of sensor instance mechanism is acceptable.

Attendees: HamishW, MarcoH

----

Did not cover:

- [#453 common.xml: specify that TUNE_FORMAT.tune is specifically MML](https://github.com/ArduPilot/mavlink/pull/453#top) - see  https://github.com/ArduPilot/mavlink/pull/453#issuecomment-3716614202 and https://github.com/PX4/PX4-Autopilot/pull/26224
  - AO Align PX4 either way https://github.com/PX4/PX4-Autopilot/pull/26224 - to merge.
  - NEXT week discuss alignment of messages. Preference is to deprecate PLAY_TUNE.
- [#2313 GCS Operator control updates](https://github.com/mavlink/mavlink/pull/2313#top) 
  - David ready to give up. 
- [#668 mavftp: Define how virtual drives work](https://github.com/mavlink/mavlink-devguide/pull/668#top) - FYI merged but no implementations 


- Deprecate MAV_COMPONENT - to stop stuff like [#2431 minimal: Add multiple gcs component ids](https://github.com/mavlink/mavlink/pull/2431#top)

FYI only updates:
- [#2434 common(update) ADSB_VEHICLE/AIS_VESSEL.tslc set invalid=0](https://github.com/mavlink/mavlink/pull/2434) ([#2433 Document sentinel value for missing tslc (time since last communication) in ADSB_VEHICLE and AIS_VESSEL](https://github.com/mavlink/mavlink/issues/2433#top)) - ongoing updates to better match spec via mavlink. Pretty close.


Alignment 
- [#2412 Mark message fields as instance/bitmasks, tweak CAN_FORWARD description](https://github.com/mavlink/mavlink/pull/2412#top) - How do we feel about bitmasks?- nothing to do, just FYI


Alignment - FYI merged:
- [#2428 common: document force-save values to PREFLIGHT_CALIBRATION](https://github.com/mavlink/mavlink/pull/2428#top)
- [#2429 common: document NAV_TAKEOFF param3 autopilot-nav requirement](https://github.com/mavlink/mavlink/pull/2429/changes#top)


Attendees: ? HamishW, Julian O, JamesP


<!-- 
Items not discussed: 

- [#2399 [Discussion] MAV_STANDARD_MODE_SAFE_RECOVERY - allow return mode](https://github.com/mavlink/mavlink/pull/2399#top)
  - FWIW great points in that. See https://github.com/mavlink/mavlink/pull/2399#issuecomment-3678721048
  - HamishW - need to understand why existing standard modes hard to create generic UI for before can progress.

- Alignment plan quick overview
  - Aim is to have 
    - standard contain truly shared content
    - common as a library of interfaces implemented in at least one stack that other stacks will take if they implement the use case. No content that the other flight stack explicitly would not take for design approach reasons.
    - Dialects for single stack implementations that aren't generic, or which other flight stack objects to for architectural/idealogical reasons (such as "has not gone through the MAVLink acceptance process".
    - This is the original intent of those files as of early MAVLink.
    - Common is aspirational - we rarely have the review to truly know if both flight stacks would be completely happy with a design. 
    - Common is necessary - without it there is no difference from standard, and not pipeline for anything to become standard.
  - This discussion added because Peter is doing a lot of work to align common, and seemed to be under the impression that we want common to be in both flight stacks. That is impossible with the open source stacks we work with. Pragmatically the above approach is the best we can hope for.
-->



