
## Microservice based architecture for all platform services
* Services must be stateless to scale out horizontally
* Services must be idempotent
* Services must have well defined interfaces

This will help achieve modularity, better maintainability and scalability.

## Staged Event Driven Architecture (SEDA) for processing Registration data
* Each processing step must be a stage
* Stages must be connected with event bus
* Process flow must be configured outside code

This will help achieve extensibility and scale out stages independently.

## Thick client architecture for Registration client
* Client must run on a desktop/laptop in offline mode also
* Client must integrate with devices in a secure manner


![Logical Architecture](_images/arch_diagrams/MOSIP_logical_architecture_v0.1.png)