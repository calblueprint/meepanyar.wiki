Author: Julian Kung

Updated:
- 1/15/2021

## Related Links
- General Offline Design: [TODO](...)

## Overview & Context
The app will be used in rural Myanmar and so must behave well in offline environments. The user should be able to simulate POST requests such as creating users or logging meter readings / payments while offline. These actions should be immediately reflected on the client side, and their corresponding API calls to update the backend/Airtable should be propagated when the user re-establishes connection to the internet.

Service workers will be used to run the app while offline. We will be using the [workbox](https://developers.google.com/web/tools/workbox) library for managing offline-related tasks. This document will focus on offline API calls rather than general offline functionality. The document related to general offline functionality is located in the "Related Links" section.

## Goals
- Users should be able to create a customer, meter reading, or payment when offline
- Customers, meter readings, and payments made offline should be immediately reflected on the client side app
- Users should be able to create meter readings and payments for customers that were created offline.
- POST/PUT API requests made when offline should be made ASAP once connection to internet is re-established
- Summary statistics, such as financial reports, etc... should update accurately when customers, meter readings, or payments are made offline.
- Implementation should work on most major browsers (and noted on the ones that do not work). 
  - This is relevant for features such as `background-sync` which may only work on Google Chrome.

## Non-goals
- Fixing consistency issues that may occur between 2 users managing the same site.
    - We will naively employ a "last-POST-wins" based on the timestamp when the request was initially made.
- Preserving offline functionality when authentication is required (login)

## Constraints
- Users are expected to have internet connection at least once a day to send and receive data

## Workbox Background Sync
[Workbox background sync](https://developers.google.com/web/tools/workbox/modules/workbox-background-sync) is a method using the `workbox` library that queues network requests to be made when a user re-establishes connection to the internet.

### Using Background Sync
- Incorporates exponential drop off for failed requests (error safe)
- Implementation uses a `sync` event fired by the browser to begin sending requests.
  - **Delivery can happen even if the user has left the application**
  - Backup methods available for browsers without `sync` event

### Offline Cases
Offline functionality is complicated by the existence of [dependent entities](https://s3.amazonaws.com/erwin-us/Support/95/CA+ERwin+Data+Modeler+r9+5-ENU/Bookshelf_Files/HTML/ERwin%20Overview/index.htm?toc.htm?254581.html) in the database schema, such as meter readings, payments, customer updates, and incident report updates. These objects are dependent on the existence of independent entities such as customers, incident reports, etc.

There exists 3 distinct object creation cases that need to be accounted for.
1. An independent object (ie: customer, incident report, etc) gets created while offline
2. A dependent object (ie: meter reading for a customer) gets created while offline from an actualized independent object.
3. A dependent object gets created offline from a non-actualized independent object.
[TODO: Define actualized vs non-actualized. Mention Record IDs]

Using Background Sync out of the box will allow the developers to abstract away the difference between online and offline when creating customers and payments/meter readings from existing customers. This is because if the initial network request fails due to connection problems, the API request will be placed in the Background Sync queue and re-sent at the next available opportunity.

<TODO: introduce special case problem>
Meter readings and payments are linked to a customer via a record ID that is assigned to the customer upon its creation.
Special consideration has to be made for the case where a user is created offline, and meter readings or payments are created for that user.

## Proposed Solution

## Alternatives Solutions Considered

## Milestones
