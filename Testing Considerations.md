# WETS Testing Considerations


|   |   |
|:---|:---|
|Document| mint.wets.tn.4 |
| Author | Mike Lee |
|Creation Date|June 24, 2025
|Version|0.4
|Late Update|September 16, 2025

## System Overview
The Wets-Case-Study 1.x, is a simple, 1 domain system that can be characterized by the following configuration and processing capabilities:

* The Domain can be configured to have one-to-many Transit Lanes and two-to many Transit Lane Gates per Transit Lane. 

* All processing that occurs in the domain is in response to two external events received from a Vessel and one internal event generated when a transfer completes:
    * Removal request (old license)
    * Transfer request (new license, direction)
    * Transfer completed (free transit lane, completed license)

The details of the processing are described below.

* When a **Removal request** is received, there will either be a  Waiting Vessel with a license number that matches the license number of the Vessel requesting the removal or not.
    * If there is a match, the requesting Vessel is deleted from the  Waiting Vessel set.
    * If there isn't a match, no Vessel deletion is done.
* When a **Transfer request** is received, there will either be one or more available Transit Lanes to do the transfer or there won't be.
    * If there are available Transit Lanes, 
        * there will either be one or more Transit Lanes with the correct water level for the transfer direction requested by the Vessel or not.
            * If there is one or more Transit Lanes with the correct water level, one will be arbitrarily chosen, and the Vessel will be assigned to it.
            * If there isn't one with the correct water level, one of the free Transit Lanes will be arbitrarily chosen, the water level in that Transit Lane will be adjusted and then the vessel will be assigned to it.
        * The transfer of the assigned Vessel will commence and run to completion.


    * If there is not an available Transit Lane, the Vessel is put in a waiting queue until a Transit Lane becomes available. 
* When a **Transfer completedt** is received, there will either be one or more Waiting Vessels queued for a free Transit Lane or not.
    * If there are no Waiting Vessels queued, the Domain stops processing and waits for the next external event.
    * If there are one or more Waiting Vessels queued, the Domain contines to process by allocating a Waiting Vessel to the newly freed Transit Lane on a first-come, first-serve basis.

## Scope of Testing
This document is focused on "white box" testing which is a testing approach where the internal structure, design, and implementation of the software are known to the tester. This contrasts with "black box" testing, where the tester only interacts with the software as a user without knowledge of its inner workings. "Black box" testing will be the topic of a separate technical note.


### Testing Strategy
The first thing we want to ensure is that we have an initial test set that covers all the possible execution paths activated by the two external events that drive the system. This coverage can be validated by achieving 100% code (activity plus state transition) coverage with the initial test set described later.

The next step will be to run this test set on a range of system configurations to ensure that these different configurations are handled correctly on all the execution paths. 


### System Configurations
The minimum configuration for an operative Wets is 1 Transit Lane and 2 Transit Lane Gates. The maximum configuration for an operative Wets is unbound, but we will consider 3 Transit Lanes and 4 Transit Lane Gates to be a sufficient maximum configuration for our testing. This results in the following possibilities.


* 1-to-3 Transit Lanes (3)
* 2-to-4 Transit Lane Gates (3)
* **Configuration Possibilities = 9**

### Execution Paths
Note that the execution paths for a Transfer Request differ based on the availability of a Transit Lane. Also note that not all the execution paths are dependent on (access) the system configuration of Transit Lanes and Transit Lane Gates. 
  
* _Remove request_
    * Vessel Waiting => 2
        * Yes/No
    * **Execution Paths = 2** (Inependent of configuration)

* _Transfer request_ with available Transit Lane
    * Requested Direction => 2
        * Up/Down
    * Water Level Adjustment => 2
        * Yes/No
    * **Execution Paths = 4** (Dependent on configuration)

* _Transfer request_ with no available Transit Lane
    * **Execution Path = 1** (Inependent of configuration)
    
* _Transfer completed_
    * Vessel Waiting Direction => 2
        * Up/Down
    * **Execution Paths = 2** (Inependent of configuration)

### Total Number of Test Cases

The total number of test cases required for our strategy is the number of System Configuration possibilities (9) multiplied by the number of Transfer Request with available Transit Lane execution paths (4) plus the number of Transfer Requests with no available Transit lane execution paths (1) plus the number of Remove Request execution paths (2) plus the number of Transfer completed execution paths (2).

Total Test Cases = 9*4+1+2+2 = 41

## Initial Test Cases

The initial tests will cover all the execution paths each with the same number of Transit Lanes and Transit Lane Gates.
### Transfer request Tests (5)


| Transit Lane Available | Request Direction | Available TL Direction| 
|:-------------:|:-:|:-:|
|No|NA|NA|
|Yes|Up|Up|
|Yes|Up|Down|
|Yes|Down|Up|
|Yes|Down|Down|


### Remove request Tests (2)

| Matching Vessel Waiting  
|:-------------:|
|No|
|Yes|

### Transfer completed Tests (2)

| Vessel Waiting Direction
|:-------------:|
|Up|
|Down|

