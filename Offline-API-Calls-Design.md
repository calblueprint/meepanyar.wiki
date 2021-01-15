Author: Julian Kung

Updated:
- 1/15/2021

## Related Links
- General Offline Design: [TODO](...)

## Overview & Context
The app will be used in rural Myanmar and so must behave well in offline environments. The user should be able to simulate POST requests by such as creating users or logging meter readings / payments while offline. These actions should be immediately reflected on the client side, and their corresponding API calls to update the backend/Airtable should be propagated when the user re-establishes connection to the internet.

Service workers will be used to run the app while offline. We will be using the [workbox](https://developers.google.com/web/tools/workbox) library for managing offline-related tasks. This document will focus on offline API calls rather than general offline functionality. The document related to general offline functionality is located in the "Related Links" section.

## Goals
- Users should be able to create a customer, meter reading, or payment when offline
- Customers, meter readings, and payments made offline should be immediately reflected on the client side app
- POST/PUT API requests made when offline should be made ASAP once connection to internet is re-established
- Summary statistics, such as financial reports, etc... should update accurately when customers, meter readings, or payments are made offline.
- Data should be refreshed at a regular interval and whenever connection is re-established after previously being offline.
- Implementation should work on most major browsers (and noted on the ones that do not work). 
  - This is relevant for features such as `background-sync` which may only work on Google Chrome.

## Non-goals
- Fixing consistency issues that may occur between 2 users managing the same site.
    - We will naively employ a "last-POST-wins" based on the timestamp when the request was initially made.
- Preserving offline functionality when authentication is required (login)

## Proposed Solution

## Alternatives Solutions Considered

## Milestones
