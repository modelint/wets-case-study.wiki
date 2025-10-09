This describes the behavior this External Entity is to exhibit in testing. All interactions are event based. 

## Events and Responses for EE Vessel
* **Event to EE Vessel**: Move past gate (Vessel license, Gate name) => VESSEL
    * **Purpose**: Instruct the Vessel indicated by Vessel license to move past the gate indicated by Gate name.
    * **Response**: Generate "Moved past gate" event to the Transit Lane Gate associated with Gate name.

* **Event to EE Vessel**: Request Granted (vessel license) => VESSEL
    * **Purpose**: Inform the Vessel indicated by Vessel license that its previous request was granted.
    * **Response**: None.

* **Event to EE Vessel**: Request Denied (vessel license) => VESSEL
    * **Purpose**: Inform the Vessel indicated by Vessel license that its previous request was denied.
    * **Response**: None.

* **Event to EE Vessel**: Transfer Completed (vessel license) => Vessel
    * **Purpose**: Inform the Vessel indicated by Vessel license that its transfer has been completed.
    * **Response**: None.

