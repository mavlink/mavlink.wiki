## Agenda

General:
* Update from last call of other group: [20180711](20180711-Weekly-Meeting)
* Also add Meeting start time information and meeting link to this page.

HamishW:
* [Removing v0.9 messages](https://github.com/mavlink/mavlink/pull/835) (inc removing v0.9 support from pymavlink + single pymavlink repo). How do I get pymavlink change in?
* [Update schema for MAV_CMD params](https://github.com/ArduPilot/pymavlink/pull/7) - move this along
* Resurrecting minor version number + release process? - [MAV_SENSOR_ORIENTATION discussion](https://github.com/mavlink/mavlink/pull/953#issuecomment-406477941)


Name:
* [Insert more here ]


## Notes 
### Call 1

## Agenda

General:
* Update from last call of other group: [20180711](20180711-Weekly-Meeting)

HamishW:
* [Removing v0.9 messages](https://github.com/mavlink/mavlink/pull/835) (inc removing v0.9 support from pymavlink + single pymavlink repo). How do I get pymavlink change in?
* [Update schema for MAV_CMD params](https://github.com/ArduPilot/pymavlink/pull/7) - move this along
* Resurrecting minor version number + release process? - [MAV_SENSOR_ORIENTATION discussion](https://github.com/mavlink/mavlink/pull/953#issuecomment-406477941)


Name:
* [Insert more here ]


## Notes 
### Call 1

* Discussion about reducing common.xml to be true common.
  - Lorenz concerned about fragmentation/GCS
  - Generally agreed the problem is that we need to manage change better. 
  - Leading on to ...
* Discussion about versioning and releases
  - 2 classes of users 
    - Autopilot developers do rapid change/prototyping. Need a flexible method for update
    - Everyone else (consumers). 
  - We need mechanisms to satisfy both groups. Probably release cycle for everyone else, and per message versioning for others.
  - Also discussed options of having GCS handle multiple versions, autopilot just one. General concerns there about maintenance and burden on GCS.
* Lorenz requested we take time to make sure next meeting Agenda includes PRs/Issues we want to discuss.
  - Let's engage to get the participants present so we can unblock problems. 


#### AI:

* AI (Lorenz): Drop mavlink/pymavlink to make management easier for community
* AI (Lorenz): Review [953: Update MAV_SENSOR_ORIENTATION for more entries](https://github.com/mavlink/mavlink/pull/953).
   - In principle will accept this. Will rev the version number in messages from 3 -> 4 (?)
   - Change to rename MAV_SENSOR_ORIENTATION properly held back until we have formal release
* AI (Lorenz): Send meeting members issue number with proposal for message versioning (please update if needed to clarify final proposal)
* AI (Lorenz/Hamish): Make sure agenda up early enough and we chase people to attend on issues that interest us. 


## Call 2

[Discussion]
[Points that need further discussion]

#### AI:
