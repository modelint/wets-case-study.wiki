
This describes the behavior this External Entity is to exhibit in testing. All interactions are event based. Events from this EE are generated either in response to an input event or are scripted in the test script.

## Response to Inputs to EE
* Request Granted (vessel license) => Do nothing

* Request Denied (vessel license) => Do nothing

* Transfer Completed (vessel license) => Do nothing

## Possible Scripted Outputs from EE
* Transfer Request (new license, direction)
    * vessel license = valid vessel license
    * direction = up or down

* Removal Request (old license)
    * old license = previously submitted new license
