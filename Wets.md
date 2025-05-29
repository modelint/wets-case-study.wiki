A water elevation transit system (WETS) enables the transit of water vessels through sloped waterways between an upper level of water and a lower level of water. They are also commonly refered to as "canals".

**Behavior**

This class is responsible for managing requests from a Vessels for service. A vessel can request a transit or cancel a transit. It that capacity it supports the following behavior:

* When a Vessel request a transit, Wets will create a new Vessel instance and an associated Waiting or Assigned subtype Vessel and initiate a transit when a Transit Lane is available.
* When a Vessel requests a cancel transit, and its requested transit has not been initiated yet, it will be deleted. Initiated transits cannot be canceled.

### Non Referential Attributes

#### - Name
An alpha-numeric string that uniquely identifies the Water Elevation Transit System.

**Type:** String

#### - Last waiting position
This is the waiting position allocated to the last waiting vessel to be created. It is incremented before creating each waiting vessel and set to zero when there are no waiting vessels.

**Type:** Positive integer

### Identifiers

1. Name




