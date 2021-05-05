**Audience**: Developer

This guide outlines the main components of the Inventory Tracking features of the app, which includes:
- including creating new products (inventory types)
- adding inventory for a site
- creating inventory updates
- creating and reviewing purchase requests

# Airtable Overview
The Inventory Tracking features rely on the Products, Inventory, Purchase Requests, and Inventory Updates tables in Airtable.

## Products
Products are items that particular sites can have as inventory (also known as 'inventory types').

**Important Fields**
- `Name` (e.g. 'Diesel') is the name of the product
- `Unit` (e.g. 'can'). Note that units should be in singular form, as '(s)' is added where units are used on the front-end.

## Inventory
Inventory relates products to sites and tracks the current quantity of a given product at a site. A site should only have one Inventory record for a given product.

**Important Fields**
- `Site` links to the site for which the inventory is tracked.
- `Current Quantity` represents the most recent quantity of the inventory item. Quantity can be updated through Inventory Updates and Purchase Requests.
- `Product` links to the product that the inventory tracks.
- `Purchase Requests` links to relevant purchase requests for the inventory.
- `Inventory Updates` links to relevant inventory updates for the inventory.
- `Period Start Quantity` was meant to track the quantity of an inventory item at the start of the period, but as of 4/28/21, nothing has been implemented to update at the start of a period.

## Purchase Requests
Purchase Requests are user-submitted requests to purchase a product.

**Important Fields**
- `Amount Purchased` in units based on the product's `Unit` field.
- `Status` of either Pending, Approved, or Denied. In the code, we use the enum `PurchaseRequestStatus` to match the options in the Airtable single select. NOTE: do not edit the labels of these options unless you simultaneously update the `PurchaseRequestStatus` enum in the app, or it will not work.
- `Requester` links to the user who created the request
- `Reviewer` links to the admin user who reviewed the request. This is left blank for requests that have not yet been reviewed.
- `Created At` is the date/time the request was created.
- `Reviewed At` is the date/time the request was reviewed.
- `Receipt` is an image of the receipt or some other form of verification for the purchase.
- `Notes` is an optional field for users to add additional comments when they create purchase requests.
- `Amount Spent` is the amount of money (in MMK) that the user spent on the product that was purchased.
- `Updated Quantity` is the new quantity of the inventory item after adding the `Amount Purchased` to the inventory item's previous `Current Quantity`.

## Inventory Updates
Inventory updates track quantity updates to an inventory item.

**Important Fields**
- `User` links to the user who created the update.
- `Previous Quantity` represents the quantity of the item before the update was created.
- `Updated Quantity` is the new quantity after the update.
- `Created At` is the date/time the update was created.
- `Inventory` links to the inventory item for which the quantity is being updated.