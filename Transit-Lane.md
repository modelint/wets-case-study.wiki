This is one, of possibly many, pathways through a Water Elevation Transfer System. It consists of a sequence of gates which are used to control the water level between gates and thereby allow vessels to traverse the Transit Lane.

**Behavior**

This class is responsible for adjusting the water levels between gates, prior to initiating a transfer, if that is necessary. When the water levels are correct, the Transit Lane asks each Transit Lane Gate in sequence, from first to last, to transfer the vessel past it. The gates report back transfer completions. When the Vessel has transfered past the last gate, the Transit Lane informs Wets that this Vessel's transfer has been completed.

See [Class Collaboration Diagram](https://github.com/modelint/wets-case-study/blob/main/input/wets-management/wets/class-model/wets-ocm.pdf) and [Transit Lane State Model](https://github.com/modelint/wets-case-study/blob/main/input/wets-management/wets/state-machines/transit-lane/TransitLaneStateModel.pdf)

### Non Referential Attributes

#### -Name
An alpha-numeric string that uniquely identifies the Transit Lane.

**Type:** String

#### -Last transfer direction
Identifies the direction of the last transfer done in this Transit Lane. This determines the level of water in the Transit Lane after the previous transfer.

**Type:** Enumeration (up, down)

### Identifiers
1. Name


