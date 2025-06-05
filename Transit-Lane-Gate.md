A Transit Lane Gate is an instance of a Gate that is configured to be in a specific position of a Transit Lane relative to other Gates in that Transit Lane.

**Behavior**

This class is responsible for using the Valve and Gate controls (open/close), along with the Culvert sensing (no water flow) to manipulate water levels so a Vessel can move past it. It is directed to move a Vessel by its associated Transit Lane, it directs the Vessel to move at the appropriate time and it reports the completion of the move past it back to the associated Transit lane.

See [Class Collaboration Diagram](https://github.com/modelint/wets-case-study/blob/main/input/wets-management/wets/class-model/wets-ocm.pdf) and [Transit Lane Gate State Model](https://github.com/modelint/wets-case-study/blob/main/input/wets-management/wets/state-machines/transit-lane-gate/TransitLaneGateStateModel.pdf) 

### Non Referential Attributes

**- Transit position**

The position of this gate in the sequence of gates in the associated Transit Lane. The N gates in a Transit Lane are configuted to be from 1 to N with 1 being the gate at the low end of the Wets and the N being the one at the high end.

**Type:** Positive integer 


### Identifiers
1. Gate
2. Transit lane + Transit position