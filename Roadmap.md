
## Introduction

This repository specifies a Wets-Case-Study system using the Shlaer-Mellor (S-M) Method and its associated models and supporting documentation. This Roadmap is intended to help identify where those items are located in this repository and provide an explanation of the conventions used in this application of the method. It assumes the reader is familiar with the S-M Method and its primary deliverables:

* System Domain Diagram
* Domain/Subsystem Class Model
* Class State Model
* Class Collaboration Diagram
* State Activity Model
* External Entity Specification

## System Domain Diagram

The Wets-Case-Study system consists of one domain, the Wets-Management domain. A link to the <u>System Domain Diagram</u> will be available in the right panel of the repository wiki at a future date.

## Domain/Subsystem Class Model

The Wets-Management domain consists of one subsystem, the Wets subsystem. This subsystem has a class model in both a textual and a diagram format. It also has separate documentation for the contents of this model. The textual format of the model is always the formal, primary source. The diagram format is generated from the textual format for this model. The models and associated documentation are found in the following locations.

* **Textual Model**: Located in the wets.xcm file in the repository codeline.
* **Model Diagram**: Accessed via the  <u>Wets Class Diagram</u> link in the right panel of the repository wiki in the “WETS Information” section. 
* **Model Documentation**: 
	Accessed via the &lt;<u>class name&gt;</u> link and the &lt;<u>relationship&gt;</u> link in the right panel of the repository wiki in the “Classes” section

	
NOTE1: The *analysis type* of a class attribute can be defined in either the Textual/Diagram content or the Documentation content, so consider both sources.

NOTE2: The set of legal values for an enumerated type are listed in the Documentation content.

## Class State Model

For each active class in a domain, there is a class state model which specifies the behavior of that class. This model exisits in both a textual and a diagram format. There is no separate documentation for the contents of this model. The textual format of the model is always the formal, primary source. The diagram format is currently created manually for this model. It can be generated from the textual format in the future. The models are found in the following locations.

* **Textual Model**: Located in the &lt;class name&gt;.xsm file in the repository codeline.
* **Model Diagram**: Accessed via the  <u>Class Name</u> link in the right panel of the repository wiki in the “Class State Models” section. 

NOTE: The "transitions" section in a .xsm file following a "state" section is basically a row of the state transition table for this state model with the following conventions:

* event > state : indicates a transition to that state from this state when that event is received
* event > : indicates an "ignore" this event when received in this state
* missing event : indicates the missing event "can't happen" in this state 


## Class Collaboration Diagram

This diagram shows how the Class State Models interact with eachother via events. It is a derived from the Class State Models and manually created. It is found in the following location.

* **Collaboration Diagram**: Accessed via the  <u>Wets Class Collaboration Diagram</u> link in the right panel of the repository wiki in the “WETS Behavior” section.

## State Activity Model

This model specifies the computing done in each State in a State Model. It uses the Scrall action Language and exists in textual format only.

* **Textual Model**: Located in the "activity" section of the associated  &lt;class name&gt;.xsm file in the repository codeline.
* **Model Documentation**: The intended logic behind the computing specified in this activity is documented in Scrall comments.

NOTE: All the state activities for a given State Model are in the one .xsm file for that State Model.

## External Entity Specifications

External entities represent entities outside the scope of a domain that the domain needs to interact with. Here are the conventions followed for specifying those interactions.

* All interactions with external entities are via events generated to, and received from, these external entities in State models. 
* These events signatures are specified exactly as event signatures for events within the domain.
* Outgoing EE events are identified in Scrall by having the recipient of the event specified in all capital letters.
* Outgoing EE events provide a unique identifier for the specific EE they are addressing. The bridging operation knows how to do the instance mapping across domains.
* Incoming EE events are identified as coming from EEs in the Class Collaboration Diagram.
* Incoming EE events either have the 
* Static EE instances are configuted to address their event to the corresponding static Class instance. 
* Dynamic EE instances know in advance which Class instance to address their events to and provides a unique identifier in the event that allows the Class instance to reply.