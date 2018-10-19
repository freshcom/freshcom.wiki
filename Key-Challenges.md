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