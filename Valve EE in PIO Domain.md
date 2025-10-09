This describes the behavior this External Entity is to exhibit in testing. All interactions are event based. 

## Events and Responses for EE Valve
* **Event to EE Valve**: Open Valve (Valve name, Gate name) => VALVE
    * **Purpose**: Open the valve identified by Valve name
    * **Response**: Generate "Valve opened" event to the Transit Lane Gate associated with Gate name.

* **Event to EE Valve**: Close Valve (Valve name, Gate name) => VALVE
    * **Purpose**: Close the valve identified by Valve name
    * **Response**: Generate "Valve closed" event to the Transit Lane Gate associated with Gate name.
