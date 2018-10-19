# Key Challenges

**Challenge**: How to allow client to filter the resources while satisfying the following:

- Allow filtering on nested resources
- Only allow user with certain role to filter on specific fields
- Hiding the resources that the user do not have access to

**Proposed Solution**: Use [MonkQL](https://github.com/freshcom/freshcom/wiki/Proposal:-MonkQL) and change the permitted fields and mapping depending on user's role

***

**Challenge**: How to allow client to include related resources while satisfying the following:

- Allow including nested resources
- Only include the resources that the user have access to

**Proposed Solution**: Use [JAEctoIncluder](https://github.com/freshcom/freshcom/wiki/Proposal:-JAEctoIncluder)

***

**Challenge**: How to wait for projector to finish projection?

**Proposed Solution**: `Projector.wait`

***

**Challenge**: How to differentiate between a field that is not changed vs a field that is explicitly set to nil in a command that modify existing aggregate?

**Proposed Solution**: Add a `effective_fields` to the command struct

***

**Challenge**: How to solve the unique username problem while following the CQRS/ES pattern?

**Proposed Solution**: Persist some simple state in the command side so username can be checked, then use DynamoDB or something similar that have the ability to fail when a duplicate value is added so that command handler that handle creation of username will have a step that tries to add that username to a database.