## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).


## Notes 
### Call 1

- Microservice versioning discussion:
  JamesP: Microservice versioning is doing two things: Discovery and versioning and neither very well
  - Discovery: Needs to work with multiple XML-versions
  - Versioning: Needs to account for "optional" messages
  - Message level resolution: We need to ensure that we have the right granularity to make the discovery well-defined, but also not force adopters to implement a lot of messages and logic that are technically not needed.
- WIP messages: Replace "deprecated" with "superseded"