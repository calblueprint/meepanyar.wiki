This guide covers the structure and workflows of our Redux store.

# Redux store structure

We divide the store into the following slices:
- `userData`
- `siteData`
- `customerData`
- `inventoryData`

## `userData`
- `isLoading`: TODO figure out
 whether the application is loading ***
- `lastUpdated`: date and time when user data was last updated. This is only updated on the initial login (through `refreshUserData` called in `loginUser`).
- `isOnline`: a boolean for whether or not the user is connected to a network. This is updated through the `checkOnline` function in `userData`. Read more about offline workflows here. **TODO ADD LINK**
- `users`: an entity adapter for all users linked to the current site.
- `currentUserId`: the id of the current user (user who is signed in).

### Relevant PRs
- [#86: Refactor UserData and pull filtered user info with sites](https://github.com/calblueprint/meepanyar/pull/86)

## `inventoryData`
- `products` is the list of **all** products pulled from Airtable (not filtered by site).
- `sitesInventory`: map between site ids and `SiteInventoryData`, which is an interface in `inventoryDataSlice.ts` with 3 entity adapters:
    - `siteInventory`: all inventory related to the site
    - `purchaseRequests`: all purchase requests related to inventory from the site
    - `inventoryUpdates`: all inventory updates related to inventory from the site
- `currentInventoryId`: id of the inventory record, used for viewing individual inventory profile pages through `InventoryProfile` screen (/inventory/item)
- `currentPurchaseRequestId`: id referencing the 'current' purchase request, which is used for viewing individual purchase requests on the `PurchaseRequest` screen (`inventory/purchase-requests/purchase-request`)

### Relevant PRs
- [#60: [Inventory] Create and review purchase requests + normalize inventoryData](https://github.com/calblueprint/meepanyar/pull/60)

## `customerData`
- `sitesCustomers`: map between site ids and `SiteCustomerData`, which is a an interface in `customerDataSlice.ts` with 3 entity adapters:
  - `customers`: all customers related to the site
  - `payments`: all payments linked to customers from the site
  - `meterReadings`: all meter readings linked to customers from the site
- `currentCustomerId`: id referencing the 'current' customer, which is used for viewing individual customer profiles through the `CustomerProfile` (customers/customer)

### Relevant PRs
- [#71: [CustomerData Refactor] CustomerData has Payments and MeterReadings as EntityAdapters](https://github.com/calblueprint/meepanyar/pull/71)

# `siteData`
- `isLoading`: TODO figure out
- `currentSiteId`: id of the site that the user is currently viewing (which can be toggled using the dropdown on the `Home` screen (/home)
- `sites`: a map between site ids and site records, which is limited to the sites that the user has access to. Note that this is *not* an entity adapter.


### Relevant PRs
- [#83: Site Data Refactor to make similar to CustomerData and InventoryData](https://github.com/calblueprint/meepanyar/pull/83)

# Accessing the store

We primarily use selectors to access data from the Redux store.

Read more in the Redux documentation about this method.

Each slice listed in the previous section has several selectors dedicated to retrieving various data from the store.