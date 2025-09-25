# WETS Testing Considerations


|   |   |
|:---|:---|
|Document| mint.wets.tn.4 |
| Author | Mike Lee |
|Creation Date|June 24, 2025
|Version|0.7
|Late Update|September 24, 2025

## System Overview
The Wets-Case-Study 1.x, is a simple, 1 domain system that can be characterized by the following configuration and processing capabilities:

* The Domain can be configured to have one-to-many Transit Lanes and two-to many Transit Lane Gates per Transit Lane. 

* All processing that occurs in the domain is in response to two external events received from a Vessel and one internal event generated when a Vessel transfer completes. These events are:
    * Removal request (old license)
    * Transfer request (new license, direction)
    * Transfer completed (free transit lane, completed license)

## Processing Details

* When a **Removal request** is received, there will either be a  Waiting Vessel with a license number that matches the license number of the Vessel requesting the removal or not.
    * If there is a match, the requesting Vessel is deleted from the  Waiting Vessel set and a Request granted event returned to the Vessel.
    * If there isn't a match, no Vessel deletion is done and a Request denied event is returned to the Vessel.

* When a **Transfer request** is received from a new Vessel, there will either be one or more available Transit Lanes to do the transfer or there won't be.
    * If there are available Transit Lanes, 
        * There will either be one or more Transit Lanes with the correct water level for the transfer direction requested by the Vessel or not.
            * If there is one or more Transit Lanes with the correct water level, one will be arbitrarily chosen and an Assigned Vessel will be created and associated with it. 
            * If there isn't one with the correct water level, one will be arbitrarily chosen and an Assigned Vessel will be created and associated with it. Later in the processing, the water level in that Transit Lane will need to be adjusted.
        * The Assigned Vessel is either going up or down the Transit Lane.
            * If it is going up, it is assigned to the lowest Transit Lane Gate. 
            * If it is going down, it is assigned to the highest Transit Lane Gate.
        * The transfer of the Assigned Vessel is initiated and runs to completion.

    * If there is not an available Transit Lane, a Waiting Vessel is created and put in a first-come-first-served queue until a Transit Lane becomes available. 

* When a **Transfer request** is received from a Vessel that is already exists in the system, it is rejected.

* When a **Transfer completed** is received, there will either be one or more Waiting Vessels queued for a free Transit Lane or not.
    * If there are no Waiting Vessels queued, the Domain stops processing and waits for the next external event.
    * If there are one or more Waiting Vessels queued, the Domain will:
        * Migrate the first Waiting Vessel in the queue to an Assigned Vessel and associate it with the newly freed Transit Lane.
        * The Assigned Vessel is either going up or down the Transit Lane.
            * If it is going up, it is assigned to the lowest Transit Lane Gate. 
            * If it is going down, it is assigned to the highest Transit Lane Gate.
    * The transfer of the Assigned Vessel is initiated and runs to completion.



## Scope of Testing
This document is focused on "white box" testing which is a testing approach where the internal structure, design, and implementation of the software are known to the tester. This contrasts with "black box" testing, where the tester only interacts with the software as a user without knowledge of its inner workings. "Black box" testing will be the topic of a separate technical note.


### Testing Strategy
The first thing we want to ensure is that we have an initial test set that covers all the possible execution paths activated by the two external events that drive the system. This coverage can be validated by achieving 100% model (activities plus state transitions) coverage with the initial test set described later.

The next step will be to run this test set on a range of system configurations to ensure that these different configurations are handled correctly on all the execution paths. 


### System Configurations
The minimum configuration for an operative Wets is 1 Transit Lane and 2 Transit Lane Gates. The maximum configuration for an operative Wets is unbound, but we will consider 3 Transit Lanes and 4 Transit Lane Gates to be a sufficient maximum configuration for our testing. This results in the following possibilities.


* 1-to-3 Transit Lanes (3)
* 2-to-4 Transit Lane Gates (3)
* **Configuration Possibilities = 9**

### Execution Paths
This section identifies branching conditions encountered in the Wets state model activities for each of the system stimulation events and from these calculates the number of possible execution paths through these activities. Note that some of the branching conditions are dependent on (need to acces) configuration data and some do not. 
  
* **Remove request**
    * Branching Condition: Vessel requesting removal exists => Yes/No
    * **Execution Paths = 2** (Inependent of configuration)

* **Transfer request** from new Vessel with available Transit Lane
    * Branching Condition: _Requesting Vessel direction_ => Up/Down
    * Branching Condition: _Water level adjustment required_ => Yes/No
    * **Execution Paths = 4** (Dependent on configuration)

* **Transfer request** from a new vessel with no available Transit Lane
    * **Execution Path = 1** (Inependent of configuration)

* **Transfer request** from existing Vessel
    * **Execution Path = 1** (Inependent of configuration)

* **Transfer completed**
    * Branching Condition: _Waiting Vessel exists_ => Yes/No
    * Branching Value: No => Nothing to do
    * Branching Value: Yes => Check for Requested Vessel direction
    * Branching Condition: _Requested Vessel direction_ => Up/Down

    * **Execution Paths = 3** (Inependent of configuration)

    **Note** that we are not concerned here with wether or not a water level addjustment will be required here. That is covered in the the Transder Request from new vehicle with available Transit lane tests.****

### Total Number of Test Cases

The total number of test cases required for our strategy is the number of System Configuration possibilities (9) multiplied by the sum of the execution paths that are configuration delendent (4) plus the sum of the execution paths that are independent of the configuration (7).

Total Test Cases = 9*4+7 = 43

## Coverage Test Cases

The test cases dependent on the configuration (and hence needing to be run against multiple configurations) are noted with an asterisk on the test number. 

### Transfer request Tests (6)

| Test# | Transit Lane Available | Request Direction | Available TL Direction| Pre-Existing Vessel |
|:-------------:|:-:|:-:|:-:|:-:|
|1|No|NA|NA|No|
|2*|Yes|Up|Up|No|
|3*|Yes|Up|Down|No|
|4*|Yes|Down|Up|No|
|5*|Yes|Down|Down|No|
|6|NA|NA|NA|Yes|

### Remove request Tests (2)

| Test# | Matching Vessel Waiting  
|:-------------:|:-:|
|7|No|
|8|Yes|

### Transfer completed Tests (3)

| Test# | Vessel Waiting | Request Direction |
|:-------------:|:-:|:-:|
|9|Yes|Up|
|10|Yes|Down|
|11| No | NA |

**Note** that Test #11 can be accomplished in the context of Tests #2 through 5 as long as when those tests complete, there are no Waiting Vessels.
