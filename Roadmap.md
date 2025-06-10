
## Introduction

This repository specifies a control system for a Water Elevation Transit System (WETS) using the Shlaer-Mellor (S-M) Method which produces executable models models and supporting documentation. This Roadmap is intended to help identify where those items are located in this repository and provide an explanation of the conventions used in this application of the method. It assumes the reader is familiar with the S-M Method and its primary deliverables:

* System Domain Diagram
* Domain/Subsystem Class Model
* Class State Model
* Class Collaboration Diagram
* State Activity Model
* External Entity Specification

## System Domain Diagram

The WETS control system consists of one domain, the Wets-Management domain. A link to the <u>System Domain Diagram</u> will be available in the right panel of the repository wiki at a future date.

## Domain/Subsystem Class Model

The Wets-Management domain consists of one subsystem, the Wets subsystem. This subsystem has a class model in both a textual and a graphical format. It also has separate documentation for the contents of this model. The textual format of the model is the formal, primary source. The graphical format is generated from the textual format for this model. These models and associated documentation are found in the following locations.

* **Textual Model**: Located in the wets.xcm file in the repository codeline.
* **Graphical Model**: Accessed via the  <u>Wets Class Diagram</u> link in the right panel of the repository wiki in the “WETS Information” section. 
* **Model Documentation**: 
	Accessed via the &lt;<u>class name&gt;</u> and &lt;<u>relationship&gt;</u> links in the right panel of the repository wiki in the “Classes” subsection

	
NOTE1: The *analysis type* (as opposed to the implementation type) of a class attribute can be defined in either the Textual/Diagram content or the Documentation content. So consider both sources when looking for this information.

NOTE2: The set of legal values for an enumerated type are listed in the Documentation content.

## Class State Model

For each active class in a domain, there is a class state model which specifies the behavior of that class. This model exists in both a textual and a graphical format. There is no separate documentation for the contents of this model. The textual format of the model is the formal, primary source. The graphical format is currently created manually for this model. It can be generated from the textual format in the future. The models are found in the following locations.

* **Textual Model**: Located in the &lt;class name&gt;.xsm file in the repository codeline.
* **Graphical Model**: Accessed via the  &lt;<u>class name</u>&gt; link in the right panel of the repository wiki in the “Class State Models” subsection. 

NOTE: The "transitions" section in an .xsm file, which follows and is associated with a "state" section, is basically a row of the state transition table for this state model with the following conventions:

* event > to-state : says a transition to the to-state from this state occurs when the indicated event is received
* event > : says that the indicated event is "ignored" when received in this state
* missing event : says the missing event "can't happen" in this state 


## Class Collaboration Diagram

This diagram shows how the domain's Class State Models interact with eachother and with External Entities (see later section) via events. It is a derived from the Class State Models and manually created. It is found in the following location.

* **Collaboration Diagram**: Accessed via the  <u>Wets Class Collaboration Diagram</u> link in the right panel of the repository wiki at the top of the “WETS Behavior” section.

## State Activity Model

This model specifies the processing done in each State in a State Model. It uses the Scrall action Language and exists in textual format only.

* **Textual Model**: Located in the "activity" section of the associated  &lt;class name&gt;.xsm file in the repository codeline.
* **Model Documentation**: The intended logic behind the processing specified in this activity is documented in Scrall comments.

NOTE: All the state activities for a given Class State Model are in the one .xsm file for that Class State Model.

## External Entity Specifications

External Entities (EEs) represent entities outside the scope of a domain that classes in the the domain needs to interact with. Here are the conventions followed for specifying those interactions which are intended to be sufficient to support EE-Domain bridging in translation.

* All interactions with external entities are via events generated to, and received from, these external entities in State models. 
* EE event signatures are specified exactly as event signatures for events within the domain.
* Outgoing EE events are identified in Scrall by having the recipient of the event specified in all capital letters.
* Outgoing EE events provide a unique identifier for the specific EE they are addressing. The bridging operation knows how to do the instance mapping across domains.
* Incoming EE events are identified as coming from EEs in the Class Collaboration Diagram.
* Static EE instances (e.g. Gates and Valves) are configuted to address their events to a corresponding static Class instance (e.g. Transit Lane Gate) 
* Dynamic EE instances (e.g. Vessel) know in advance which Class instance to address their events to (e.g. Wets.Name). They also provide a unique identifier (e.g., vessel license) in events they send that allows the Wets Class instance to reply to it.