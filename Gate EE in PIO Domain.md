
This describes the behavior this External Entity is to exhibit in testing. All interactions are event based. 

## Events and Responses for EE Gate
* **Event to EE Gate**: Open Gate (Gate name) => GATE
    * **Purpose**: Open the gate identified by Gate name
    * **Response**: Generate "Gate opened" event to the Transit Lane Gate associated with Gate name.

* **Event to EE Gate** Close Gate (Gate name) => GATE
    * **Purpose**: Close the gate identified by Gate name
    * **Response**: Generate "Gate closed" event to the Transit Lane Gate associated with Gate name.




