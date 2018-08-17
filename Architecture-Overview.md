## Core
- Entity models and interfaces used only in Engines and below

## Accessors
- Data access layer, interacts with MongoDB and external APIs

## Engines
- Business logic and transformation layer
- Dtos are used as inputs and outputs to this layer
- Core models need to be transformed into DTOs in this layer

## Web
- Controllers act as managers, controlling the logic flow through the application
- Inputs to the controllers are strongly-typed classes in the Params folder. These should be one-off use cases, don't try to make them reusable.
- ClientApp folder contains the front-end