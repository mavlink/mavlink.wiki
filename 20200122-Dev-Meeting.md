- Microservice versioning discussion:	
  JamesP: Microservice versioning is doing two things: Discovery and versioning and neither very well	- Attendees: ?
  - Discovery: Needs to work with multiple XML-versions	
  - Versioning: Needs to account for "optional" messages	
  - Message level resolution: We need to ensure that we have the right granularity to make the discovery well-defined, but also not force adopters to implement a lot of messages and logic that are technically not needed.	
- WIP messages: Replace "deprecated" with "superseded"