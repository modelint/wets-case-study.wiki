## Waiting Vessel
This is a Vessel that has requested a transfer through the Water Elevation Transfer System but has not been assigned to a Transit Lane yet.

### Non Referential Attributes

#### -Waiting position
The Wets class has a counter that gets incremented each time a new transit request is received. That counter is assigned to this attribute when the request is received and no transit late is available, which necessitates the creation of a waiting vessel. This attributr serves to order the waiting vessels so a first-come-first-serve allocation of transit lanes can be effected.

**Type:** Positive integer

### Identifiers
1. Registration
2. Waiting position

