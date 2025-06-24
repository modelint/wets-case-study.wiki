# Vessel EE - UI Domain
This specifies the behavior to be simulated for the Vessel External Entity during testing. All interactions are event based.

## On Input to EE
* Request Granted (vessel license) => Do nothing

* Request Denied (vessel license) => Do nothing

* Transfer Completed (vessel License) Do nothnig

## Possible Simulation Outputs from EE
* Transfer Request (new license, direction)
    * vessel license = valid vessel license
    * direction = up or down

* Removal Request (old license)
    * old license = previously submitted new license
