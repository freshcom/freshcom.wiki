## Code Organization

In terms of code organization the Freshcom Project can be separated into 4 layers:

- Client Layer
- Web Layer
- Application Layer
- Service Layer

Each layer build on top of the lower layer.


### Client Layer

### Web Layer

### Application Layer

### Service Layer

## FAQ

Q: Why are fields that are unrelated to an aggregate's invariant also kept by the aggregate? For example, the `label` field or the `translations` field of an aggregate is never used to check the invariant it's only used for the read side. Command and events must have these fields because we need to do projection on the read side, but aggregate does not actually need these fields.

A: The reason we kept these fields are because for event that update an aggregate's field we need to keep track of the original value. We need to keep track of the original value because we want to be able to rollback a event if needed.