Certain components within the engine allow to have custom functionality assigned.  Below is the required function signatures for defining these components.  Please see their individual documentation for more information.

####  Background & Overlay
Define custom animation processes for backgrounds & overlays.
```
const entity_id&
```
- __const entity_id&__ - Reference to the Entity ID associated with the calling component.

####  Dispatcher
Define entity message processing.
```
const entity_id&
```
- __entity_id&__ - Reference to the Entity ID associated with the calling component.

####  Ai
Define entity logic.  Has seperate calls for enabled and disabled entities.
```
const entity_id&
```
- __entity_id&__ - Reference to the Entity ID associated with the calling component.
