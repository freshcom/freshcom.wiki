# MonkQL

MonkQL is a lightweight MongoDB style query language where the entire query can be constructed using JSON, URL query string or Elixir map. The goal is to:

1. Provide a unified way that allow client to query for resources on the server.
2. Provide a implementation that can easily and safely convert MonkQL to ecto queries.

Since JSON or URL query string can be easily converted into Elixir map and this is going to be implemented using Elixir all example in this document will use Elixir map as the input.

## Operators

MonkQL will implement a subset of MongoDB operators.

**Comparison Operators**

| Operator | Description                                                         |
|----------|---------------------------------------------------------------------|
| $eq      | Matches values that are equal to a specified value.                 |
| $gt      | Matches values that are greater than a specified value.             |
| $gte     | Matches values that are greater than or equal to a specified value. |
| $in      | Matches any of the values specified in an array.                    |
| $lt      | Matches values that are less than a specified value.                |
| $lte     | Matches values that are less than or equal to a specified value.    |
| $ne      | Matches all values that are not equal to a specified value.         |
| $nin     | Matches none of the values specified in an array.                   |

**Logical Operators**

| Operator | Description                                                                                             |
|----------|---------------------------------------------------------------------------------------------------------|
| $and     | Joins query clauses with a logical AND returns all resources that match the conditions of both clauses. |
| $not     | Inverts the effect of a query expression and returns resources that do not match the query expression.  |
| $or      | Joins query clauses with a logical OR returns all resources that match the conditions of either clause. |

## Query Fields
