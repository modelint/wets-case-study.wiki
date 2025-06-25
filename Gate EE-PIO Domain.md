
This describes the behavior this External Entity is to exhibit in testing. All interactions are event based. Events from this EE are generated either in response to an input event or are scripted in the test script.

## Response to Inputs to EE
* Open Gate (Gate name) => Generate Gate opened to associated Transit Lane Gate

* Close Gate (Gate name) => Generate Gate closed associated Transit Lane Gate
* Transfer Completed (vessel License) => Do nothnig

## Possible Scripted Outputs from EE
* Valve opened () to desired Transit Lane Gate

* Valve closed () to desired Transit Lane Gate

