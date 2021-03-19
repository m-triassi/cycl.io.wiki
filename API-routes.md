This section acts as a running list of all available routes, the method they use, a brief description of what they achieve, and the required inputs. Any routes added to the project should be documented here to allow for ease of implentation by other users.

_nb: All routes are protected by auth Middleware, so a user must be authenticated before attempting any actions_

## GET Routes
|Uri | Description| Receieved Variables |
|----|------------|---------------|
| `/materials/{assemblyID}` | Show materials belonging to a specified `assmembly_id`. |A collection of inventory items based on passed `assemblyID` |
| `/token` | Obtain CSRF token allowing API interactions. | A CSRF token |

## POST Routes
|Uri | Description| Request Paramameters|
|----|------------|---------------------|
| `/materials` | Insert one assembly id for one or more material ids as pairs | `assembly_id`: ID of a specified assembly (integer) <br/> `material_ids`: ID for specified materials (integer, comma separated list of integers, or array of integers)|

## PUT Routes
|Uri | Description| Request Paramameters|
|----|------------|---------------------|
| `/inventory/{invetoryID}` | Update an entry in the InvetoryItem table based on one or more parameters | _all optional_ <br/> `supplier_id`: integer <br/> `title`: string <br/> `description`: string <br/> `cost`: double <br/> `sale_price`: double <br/> `stock`: int <br/> `category`: string <br/> `size`: string <br/> `color`: string <br/> `finish`: string <br/> `material`: string <br/> `part_number`: string <br/> `lead_time`: double <br/> `labour_cost`: double <br/> `created_at`: timestamp <br/> `updated_at`: timestamp |


## DELETE Routes
|Uri | Description| 
|----|------------|
| `/inventory/{inventoryID}` | Deletes inventory item row and linked bill of material row(s)|
