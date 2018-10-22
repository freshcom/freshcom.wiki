The goal of the customization system is as follow:

- Allow developer that only want to do minimum customization to do so with minimum effort
- Allow developer that want to replace some part of the system to be able to do so
- Allow developer that only want to use a few part of the system to be able to do so

## Specific Customization Point

We should provide specific customization point for developers to add or change existing behaviour.

### Example: Add fields and validations

Let’s say we want to add a `deparment` field to user and make it require when adding a managed user and we need to normalize it before pubshing the event.

```elixir
config :fc_identity, :mixins, %{
  FCIdentity.AddUser: [MyApp.AddUser],
  FCIdentity.UserAdded: [MyApp.UserAdded]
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
  
  def before_handle(state, event) do
  end
  
  def after_handle(event) do
    %{event | departments: String.downcase(event.department)}
  end
end
```