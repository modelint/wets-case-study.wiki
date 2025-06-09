
## Overview

This repository specified a Wets-Case-Study system using the Shlaer-Mellor (S-M) Method and its associated models. This Roadmap is intended to help identify where those components are located in this repository and provide an explanation of the conventions used in this application of the method. It assumes the reader is familiar with the S-M Method and its primary models:

* System Domain Diagram
* Domain/Subsystem Class Model
* Class State Model
* State Activity Model
* External Entity Specification

## System Domain Diagram

The Wets-Case-Study system consists of one domain, the Wets-Management domain. A link to the <u>System Domain Diagram</u> will be available in the right panel of the repository wiki at a future date.

## Domain/Subsystem Class Model

The Wets-Management domain consists of one subsystem, the Wets subsystem. This subsystem has a class model in both a textual and a diagram format. It also has separate, explanatory information about the contents of these models. The textual format of the model is always the formal, primary source. The diagram format is generated from the textual format when indicated, otherwise it is created manually. The models and separate explanations are located in the following locations.

* **Textual**: Located in the wets.xcm file in the repository codeline
* **Diagram**: Accessed via <u>Wets Class Diagram</u> link in the right panel of the repository wiki in the “WETS Information” section. This diagram is generated from the textual format.
* **Explanatory**: 
	Accessed via the &lt;<u>class name&gt;</u> link and the &lt;<u>relationship&gt;</u> link in the right panel of the repository wiki in the “Classes” section

	
NOTE1: The *analysis type* of a class attribute can be defined in either the Textual/Diagram content or the Explanatory content, so consider both sources.

NOTE2: The set of legal values for an enumerated type are listed in the Explanatory content.
