# Architecture Patterns


### layered architecture

* presentation layer - user interface
* business layer - business rules and business logic
* persistence layer - persistence ... ???
* database layer - storage

All layers are closed, meaning the presentation layer has to talk to the business layer in order to get something from the persistence layer.

The request always asks down, never up. The business layer will never ask the presentation layer

### event-driven architecture

### service-oriented architecture
