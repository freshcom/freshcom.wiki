# Inventory

## Stock Reservation Process

### When a Movement is created in `pending` status

1. Mark Movement as `reserving`
2. Mark all Line Item as `reserving`
3. Reserve Stock for each Line Item according to its quantity
4. Record the quantity reserved for each Line Item
5. Mark Line Item to its correct status

### When a new Line Item in `pending` status is added

1. Mark Movement as `reserving`
2. Mark the newly added Line Item as `reserving`
3. Reserve the Stock according to the Line Item's quantity
4. Record the quantity reserved for that Line Item
5. Mark Line Item to its correct status

### When the quantity of existing Line Item is increased

1. Mark Movement as `reserving`
2. Mark the Line Item as `reserving`
3. Reserve the Stock for the Line Item according to the difference of the quantity between the new and old quantity
4. Record the quantity reserved for the Line Item
5. Mark Line Item to its correct status

