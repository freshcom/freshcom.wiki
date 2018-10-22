The goal of the customization system is as follow:

- Allow developer that only want to do minimum customization to do so with minimum effort
- Allow developer that want to replace some part of the system to be able to do so
- Allow developer that only want to use a few part of the system to be able to do so

## Mixins

We should provide a way for developer to add mixins to struct. This provides a easy way for developer to add in fields or validations to commands, events and projections.

Let’s say we want to add a `deparment` field to user related commands, events and projections.

```elixir
config :fc_identity, :mixins, %{
  FCIdentity.AddUser: [MyApp.AddUser],
  FCIdentity.UserAdded: [MyApp.UserAdded]
}

config :freshcom, :mixins: %{
  Freshcom.User: [MyApp.User]
}
```

```elixir
defmodule MyApp.AddUser do
  use FCBase.Mixin.Command

  def fields do
    quote do
      field :department, String.t()
    end
  end
  
  def validations do
     quote do
       validates :department, presence: true
     end
  end
end
```

```elixir
defmodule MyApp.UserAdded do
  use FCBase.Mixin.Event
  
  def fields do
    quote do
      field :department, String.t()
    end
  end
end
```

```elixir
defmodule MyApp.User do
  use Freshcom.Mixin.Projection
  
  def fields do
    quote do
      field :department, :string
    end
  end
end
```

## Middleware

We should provide a way for developer to write their own middleware for command handler, process manager and projection

```elixir
config :fc_identity, :middlewares, %{
  FCIdentity.RegisterUser: [MyApp.RegisterUserHandler]
}
```

```elixir
defmodule MyApp.RegisterUserHandler do
  use FCBase.Middleware.CommandHandler
  
  def before_handle(pipeline) do
    pipeline
  end
  
  def after_handle(pipeline) do
    pipeline
  end
end
```