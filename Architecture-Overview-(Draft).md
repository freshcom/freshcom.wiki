## Goal

> Fast, scalable and customizable eCommerce backend in Elixir with an intuitive Web API.## Code Organization

## Micro Services

Freshcom will follow a micro service architecture where each service will be responsible for a particular domain. Each service will be at least one standalone mix project, and can be scaled individually.

The architecture within a specific service can vary and need not be the same as long as each service follows some conventions and requirements outlined below. For example some service can be further divided into even more services, while some can be a monolithic one, the outside world does not need know the exact shape of a specific service.

### Folder Structure

Each service will be a top level folder. Each top level folder MAY contain multiple mix project. Mix project folder and top level module MUST be prefixed with `fc_` (i.e fc_identity_service) and `Fc` (i.e FcIdentityService).

```
freshcom/
├── identity/
│   ├── fc_identity_service
│   ├── fc_identity_server
├── file/
├── catalogue/
    ...
```

## Service Communication

Service communication is critical in a micro service architecture. There are two type of communication that we need to deal with. Async and sync communication.

### Synchronous

We will use [gRPC](https://grpc.io/) with [Protobuf](https://developers.google.com/protocol-buffers) for synchronous communication. The corresponding library for elixir is [grpc-elixir](https://github.com/elixir-grpc/grpc) and [protobuf-elixir](https://github.com/tony612/protobuf-elixir)

All services that accepts synchronous communication MUST use gRPC with Protobuf. A service that uses gRPC SHOULD follow the convention below for code organization.

- <service_name>_service



An example below
```elixir
syntax = "proto3";

package fc_identity;

message AuthenticateRequest {
  string token = 1;
}

message AuthenticateResponse {
  enum Status {
    OK = 0;
    INVALID_TOKEN = 1;
    EXPIRED_TOKEN = 2;
    USER_NOT_FOUND = 3;
  }

  Status status = 1;
  string user_id = 2;
}

service GRPC {
  rpc Authenticate(AuthenticateRequest) returns (AuthenticateResponse);
}
```












## External Communication




In terms of code organization the Freshcom Project can be separated into 4 layers:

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