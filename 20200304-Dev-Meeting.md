## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).


## Notes 
### Call 1

* BazookaJoe - MAVlink does not have big enough address space for large fleets (255 systems). Would also like target system/component in packet, not payload. As per [1307](https://github.com/mavlink/mavlink/issues/1307)
  * Lorenz 
    - we need more info about the cases they are trying to address.
    - Main options are to add an IPv4 or IPv6 address to header. 
  - AO: Lorenz to capture some options in a doc. Hamish has sent Lorenz summary of devcall discuss in a google doc.
  - AO: Hamish to see if can get more info about use cases.

- [Extend SET_POSITION_TARGET_LOCAL_NED #1310](https://github.com/mavlink/mavlink/pull/1310) - Review proposal by DennisM. 
  - Lorenz votes to close; extension does not make sense in this case.

- Romangligoki - problem with finalising messages. Action is to create PR/walkthrough showing problem. Can't manage as discussion in meeting.

- [Packet Loss Calculation #1315](https://github.com/mavlink/mavlink/issues/1315) - ?




Attendees: JulianO, HamishW, JonasV, Romangligoki, Lorenz