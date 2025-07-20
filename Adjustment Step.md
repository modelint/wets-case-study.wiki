An Adjustment Step identifies a water level adjustment at a specific Transit Lane Gate. A sequence of these steps is used to raise or lower the water level of a complete Transit Lane. The Transit Lane and Adjustment direction attributes identify this set of steps and the Adjustment step orders them.


**Behavior**

This class is used by the Transit Lane class state model to raise or lower its water level.

See [Class Collaboration Diagram](https://github.com/modelint/wets-case-study/blob/main/input/wets-management/wets/class-model/wets-ocm.pdf), [Transit Lane Gate State Model](https://github.com/modelint/wets-case-study/blob/main/input/wets-management/wets/state-machines/transit-lane-gate/TransitLaneGateStateModel.pdf) and [Water Level Adjustments (mint.wets.tn.5)](https://github.com/modelint/wets-case-study/blob/main/input/wets-management/wets/library/mint.wets.tn.5.pdf)

### Non Referential Attributes

**- Adjustment direction**

The direction of the water level adjustment this step does.

**Type:** Enumeration (raise, lower) 

**- Adjustment step**

The position of this step in the sequence of steps required to raise or lower the water level of a Transit Lane.

**Type:** Positive integer 

### Identifiers
1. Transit lane + Adjustment direction + Adjustmsnt Step
