The Airtable Schema Generator is a package developed by Blueprint to aid prior projects. We use it here in this project. It generates helper functions accordance with your Airtable Schema on top of the basic Airtable Javascript client. Overall, it simplifies abstractions between data in Airtable and in the application. The details on how it works and all the settings available can be found [here](https://github.com/aivantg/airtable-schema-generator). 

## Overview

Whenever the schema on Airtable is changed (ie any changes to the columns), it's necessary to run the schema generator in order to keep the local project data and files in sync with Airtable. Since schema changes affect every branch immediately, schema updates should be merged separately from a development branch. 

The command `npnm run generate-schema` regenerates the schema. You must fill in the `AIRTABLE_EMAIL` and `AIRTABLE_PASSWORD` sections of your own .env file and allow password login on Airtable. These credentials are not saved anywhere except on your computer. This allows the schema generator to scrape your schema from Airtable. If you're curious what is happening, change `auto-headless` in the schema generator's settings in `package.json` to `auto`. 

The schema generator's settings are in `package.json`. For the most part, they will not need to be edited. Details are below.

## Generated Files

The schema generator outputs 3 files, and we've added a 4th: 

### `airtable.js`
This file interacts with the airtable client and exposes the core CRUD functions. It also contains the logic that translates the airtable column names to JS-formatted names. `"Tariff Plans"` becomes `"tariffPlans"` etc. 

### `request.js`
This file contains helper functions for _every_ crud operation for _every_ table. It's a convenience layer over `airtable.js`

### `schema.js`
This file is a schema mapping that describes all the table and column names in a JS format. The app should never use this file but it is necessary for `airtable.js` to translate records to JS-readable variable names. It should be used as a reference to know what a column name has been translated to.

### `interface.ts` 
This file is **not auto-generated** and must be maintained by the developer. Whenever a column is added or removed from a table, the developer should update the `interface.ts` of the corresponding table record interface so that they are consistent. This file helps type all the records that are pull in from Airtable.

## Patches
We modify some of the generated files (both `request.js` and `schema.js`) in order to account for offline functionality, hit non-standard endpoints, etc... To save work re-doing this code every time the Airtable Schema Generator is run, we utilize a patch system that stores the diffs from the **base generated files and what's used in main** so that they can be reapplied after each schema regeneration.


## meepanyar

Schema Generator Settings: 
```
"airtable-schema-generator": {
    "mode": "auto-headless",
    "output": "./src/lib/airtable",
    "airlock": true
}
```
- `mode` signifies how to fetch the schema. The options are detailed on the schema generator repo, but `auto-headless` will scrape the schema for you with no unnecessary windows
- `output` signifies where to save the generated files
- `airlock` signifies that we want the `airlock` version of the `airtable.js` file. 

## meepanyar-node

```
"airtable-schema-generator": {
    "mode": "auto-headless",
    "output": "./airtable"
}
```
- `mode` signifies how to get the files
- `output` signifies where to output generated files
```