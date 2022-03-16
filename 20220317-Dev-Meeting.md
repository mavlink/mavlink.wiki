## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Notes

- [common.xml: remove wip from AIS_VESSEL #1817](https://github.com/mavlink/mavlink/pull/1817)
  - Can go in as soon as we confirm that it will also be supported in MAVSDK (2nd supporting platform): https://github.com/mavlink/mavlink/pull/1817#issuecomment-1069679608

- [VTOL - define MAV_TYPE for belly-sitting non tiltrotor #1808](https://github.com/mavlink/mavlink/pull/1808) 
  - Hamish concerned about reserved values being given any meaning by anyone as it means they can't be changed.
  - Julian interprets this like Don - they are reserved _for VTOL_ and it gives you some degree of future proofing. Non-breaking to show VTOL behaviour. Only consequence is to ground station, that has to manage change of ID.
  - James is between two extremes: not particularly harmful, but law of unintended consequences means that it would be better not to.
  - AO - hamish to update message and let Don know. 
  - **HW Done.** Also created https://github.com/mavlink/mavlink/pull/1818

- [common: remove option for relative speed change #1812](https://github.com/mavlink/mavlink/pull/1812) - can the relative-speed param be removed from `MAV_CMD_DO_CHANGE_SPEED`
  - Yes, this would be a good cleanup.
  - AO: Hamish to merge.

- [Component information protocol - move into standard #1806](https://github.com/mavlink/mavlink/pull/1806) - translations/dynamic update.
  - Component message with type and url does not allow scope for fallback URL (simply not enough space to work with).
  - Agree that getting everything from generalinformation metatdata with multiple parsing is a pain, but it does address this case.
  - Beat approach generally approved with following comments:
    - Deprecate `COMPONENT_INFORMATION` and add (replace) it with `<wip>` `COMPONENT_META` or `COMPONENT_METADATA`. Message just has URL and CRC for component metadata.
    - Add the dynamic message (wip)
    - make other changes required in QGC, PX4.
  - Possibly update the general metadata schema 
    - remove the CRC for translations.
    - document that CRC should only be supplied for static files
    - remove the component_information_basic data from metadata IFF @julianoes confirms thsi should be done (dev call thinks the separate message is useful, and doesn't mind the duplication - so this is a call for the implementers to decide)


- [Rename and document parameter encoding protocol bits](https://github.com/mavlink/mavlink/pull/1799) ([Associated docs update](https://github.com/mavlink/mavlink-devguide/pull/436)) 
  - This went in, as did associated docs. Also created RFC for Tridge proposal.
  - AO Julian - PX4 to start emitting the flag.

- FYI only [Enums for FTP follow on](https://github.com/mavlink/mavlink/pull/1801)
  - Approve. Somewhat ambivalent but good to encourage new contributors. Also several people indicated they would rather use these than the magic numbers. 

- [Batteries with more cells](https://github.com/mavlink/mavlink/pull/1747#issuecomment-1048274756) - 
  - Current approach is not scalable - we can't keep adding cells.
  - Need a new battery messages design. Can live in parallel for a while.
  - Cells largely just accumulated to give total voltage - not generally needed. Some people interested in the cells for fault detection - but they only need to indicate problem with a particular cell, so might not need all data. Might just need cumulative fault data or whatever.
  - AO Propose RFC for new battery. Get buy in from Michael du Breuil as good person affected by current design. 


Follow ups 
- [MAV_WINCH_STATUS_CLUTCH_ENGAGED: clarify definition #1781](https://github.com/mavlink/mavlink/pull/1781) 
  - James to follow up with Randy if this is OK. NOt done yet.
- [Document TIMESYNC protocol #433](https://github.com/mavlink/mavlink-devguide/pull/433) - use cases - minor things to close this.

Attendees: JulianO, Hamish, JamesP, Beat.