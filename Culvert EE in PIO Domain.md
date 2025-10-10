This describes the behavior this External Entity is to exhibit in testing. All interactions are event based. 

## Events and Responses for EE Culvert
* **Event to EE Culvert**: Indicate no flow (Culvert name, Gate name) => CULVERT
    * **Purpose**: Provide a notification when the flow through the Culvert identified by Culvert name is zero.
    * **Response**: Generate "No flow" event to the Transit Lane Gate associated with Gate name.


