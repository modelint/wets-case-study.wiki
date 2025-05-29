A water elevation transit system (WETS) enables the transit of water vessels through sloped waterways between an upper level of water and a lower level of water. They are also commonly refered to as "canals".

**Behavior**

This class is responsible for managing requests from Vessels for service. A Vessel can request a transit through the system or cancel a requested transit through the system. In that capacity it supports the following behavior:

* When a Vessel request a transit, Wets will create a new Vessel instance and an associated Waiting or Assigned subtype Vessel and initiate a transit when a Transit Lane is available.
* When a Vessel requests a cancel transit, and its requested transit has not been initiated yet, Wets deletes the Vessel and its associated Waiting Vessel subtype classes from the system. Initiated transits cannot be canceled.
* When a Vessel completes a transit, Wets deletes the Vessel and its associated Assigned Vessel subtype classes from the system.

See [Class Collaboration Diagram](https://github.com/modelint/wets-case-study/blob/main/input/wets-management/wets/class-model/wets-ocm.pdf) and [Wets State model] (https://github.com/modelint/wets-case-study/blob/main/input/wets-management/wets/state-machines/Wets/WetsStateModel.pdf)

### Non Referential Attributes

#### - Name
An alpha-numeric string that uniquely identifies the Water Elevation Transit System.

**Type:** String

#### - Last waiting position
This is the waiting position allocated to the last waiting vessel to be created. It is incremented before creating each waiting vessel and set to zero when there are no waiting vessels.

**Type:** Positive integer

### Identifiers

1. Name




