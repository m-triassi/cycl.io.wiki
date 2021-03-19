* Manage Vendors index
* Associate suppliers to inventory items
> 1. Each item of the inventory should have a “Supplier” Field and they should be connected
> 1. Should be able to make an order of a specific inventory item from the inventory item view to the associated supplier

* Make an order to a supplier
> 1. When you click on a supplier
> 1. There should be a button to make a new order
> 1. There should be a list of associated inventory items that this supplier provides
> 1. Pending supplier shipments from that particular supplier should be visible
> 1. There should be an option, when you click on an order:
> 1. When the order is received → increment inventory stock 

* Index of all pending orders
> 1. The Pending Supplier Shipments should be visible
> 1. What item
> 1. Current status
* Generate below minimum stock report
> 1. Status icon, shows if the stock is below minimum
> 1. Bool flag on the inventory item
* Auto-order when stock is below minimum amount

### Supplier Fields
* Purchase orders: Received, Pending, Deleted/Cancelled
* Can be many
* Supplier part number - their part number in their inventory stock
* Lead time (in days) - how long it normally takes once the order is places to the supplier to get it into our hands
> * We can calculate it based on history automatically
> * Priority given to a certain supplier over the other based on
> * Lead time
* How much we normally order from them
* Reorder point(minimum reorder point, maximum in stock amount)
* Order multiples Ex: buying in bulk
* Unit of measure + conversion to how we store
* If number of items in the inventory gets below the min, flag is as needing to be reordered
* Raw cost
* Selling price 
* Quantity in stock 
* metadata log when things are updated in edit history of the inventory items 
* When numInventory increases, we log if it was produced or received from a supplier and which supplier and how many units were received

